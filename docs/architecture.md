# k3s に常駐させる MCP サーバーのアーキテクチャ

selene-mcp-server を自宅の k3s（raspi5）に Pod として常駐させ、Streamable HTTP で公開する構成。スマホやデスクトップの Claude アプリから、ローカルに何も入れずに SELENE の取引を読み書きできるようにする（Riri-Inferno/ServerlessKakeibo#100）。

接続の方法は OAuth だけ。ユーザーは SELENE の既存のログイン（Google / GitHub）で承認するだけでよく、API キーを手で発行して貼る必要がない。

v0.8.0 までは、API キー（`Authorization: Bearer slk_...`）でも接続できた。受け取ったキーをそのまま backend に転送する作りで、MCP の仕様（受け取ったトークンの転送は MUST NOT）に合わないため、v0.9.0 でやめた。API キーは stdio モードでだけ使う。

特定のモデルやクライアントに縛られないように、MCP の標準（Streamable HTTP と MCP Authorization）に沿って作る。

## 全体の構成

```mermaid
flowchart LR
  subgraph Client["クライアント"]
    CA["Claude アプリ<br/>（スマホ / デスクトップ / Web）"]
    CC["Claude Code など<br/>（HTTP の MCP クライアント）"]
    CS["stdio の MCP クライアント<br/>（従来の使い方）"]
  end

  subgraph CF["Cloudflare"]
    DNS["mcp-kakeibo.riri-inferno.com<br/>（DNS: Terraform）"]
    Tunnel["Cloudflare Tunnel"]
  end

  subgraph K3s["raspi5 / k3s（namespace: kakeibo）"]
    CFD["cloudflared"]
    MCP["kakeibo-mcp<br/>MCP_TRANSPORT=http<br/>:3000 /mcp"]
    BE["kakeibo-backend<br/>（ASP.NET Core）:8080"]
    DB[("PostgreSQL")]
  end

  CA -- "HTTPS + OAuth トークン" --> DNS
  CC -- "HTTPS + OAuth トークン" --> DNS
  DNS --> Tunnel --> CFD
  CFD -- "Host: mcp-kakeibo.riri-inferno.com" --> MCP
  MCP -- "クラスタ内の通信<br/>交換したトークン" --> BE
  BE --> DB
  CS -. "子プロセス起動<br/>SELENE_API_KEY" .-> LocalMCP["selene-mcp-server<br/>（ローカル / stdio）"]
  LocalMCP -. "HTTPS" .-> BE
```

ポイント:

- **MCP サーバーは秘密情報を持たない**。受け取ったトークンを backend で交換して使うだけで、認証と認可（`read` / `read write` スコープ）は SELENE 本体が判断する
- **ステートレス**。セッションを持たず、`POST /mcp` のたびに McpServer を作って捨てる。Pod を再起動しても、台数を増やしても、クライアント側には影響がない
- **stdio も残す**。`MCP_TRANSPORT` の既定は stdio なので、ローカルで子プロセスとして起動する従来の使い方はそのまま動く

## OAuth で接続する

Claude アプリのカスタムコネクタや Claude Code から、ユーザーごとに自分の SELENE アカウントで接続できるようにする。SELENE の backend を OAuth の認可サーバーにし、MCP サーバーはリソースサーバーになる。

システム全体の設計（全体の流れ、方式を選んだ理由、満たす仕様）は SELENE 本体にまとめている。

- [mcp-oauth-design.md](https://github.com/Riri-Inferno/ServerlessKakeibo/blob/develop/Document/Architecture/mcp-oauth-design.md)：全体の設計
- [oauth-authorization-server.md](https://github.com/Riri-Inferno/ServerlessKakeibo/blob/develop/Document/Architecture/oauth-authorization-server.md)：backend の認可サーバーの実装

ここでは、MCP サーバーが受け持つことだけを書く（ServerlessKakeibo#109）。

`MCP_RESOURCE_URL` と `MCP_AUTHORIZATION_SERVER` が必須（`src/oauth.ts`）。設定しなければ、HTTP モードでは起動しない。

### MCP サーバーの役割

- **Protected Resource Metadata（RFC 9728）を返す**：`/.well-known/oauth-protected-resource`（`/mcp` 付きのパスでも）で、次の内容を返す
  - `resource`：`https://mcp-kakeibo.riri-inferno.com/mcp`。backend の設定（`OAuth:McpResource`）と**文字列として完全に一致**させる。backend は resource を完全一致で照合するため
  - `authorization_servers`：backend の issuer（`https://api-kakeibo.riri-inferno.com/`）。Claude は先頭の 1 件だけを使う
  - `scopes_supported`：`read`、`write`
- **トークンがないときは 401 を返す**：`WWW-Authenticate: Bearer resource_metadata="..."` を付ける（`scope` も付ける）。Claude はこれを見て OAuth の接続を始める
- **受け取ったトークンを交換する**
  - backend でトークン交換（RFC 8693）をして、backend 宛ての短命なトークンで API を呼ぶ（交換は ServerlessKakeibo#108）。受け取ったトークンをそのまま転送することは、MCP の仕様で禁止されている（MUST NOT）
  - 交換に失敗したら 401、スコープが足りなければ 403 と `error="insufficient_scope"`
- **状態も秘密情報も持たない**：トークンの検証は交換のときに backend が行う。MCP サーバーはトークンの中身を読まず、鍵も持たない

```mermaid
sequenceDiagram
  autonumber
  participant C as MCP クライアント
  participant M as kakeibo-mcp
  participant B as kakeibo-backend

  C->>M: POST /mcp（Authorization: Bearer ...）
  alt トークンなし
    M-->>C: 401<br/>WWW-Authenticate: Bearer resource_metadata="..."
  else トークンあり
    M->>B: トークン交換（RFC 8693）
    alt 交換できた
      B-->>M: backend 宛ての短命なトークン
      M->>B: API を呼ぶ（交換したトークン）
      B-->>M: 結果
      M-->>C: Tool の結果
    else 失効・期限切れ・宛先違い・API キー
      B-->>M: エラー
      M-->>C: 401（Claude がリフレッシュして再試行する）
    end
  end
```

## デプロイ

```mermaid
flowchart LR
  subgraph GH["GitHub"]
    Dev["develop"] -- "マージ" --> Main["main"]
    Main -- "Release を公開<br/>（Target: main）" --> WF["release.yml<br/>arm64 で build"]
    IaC["home-raspi-iac<br/>k3s/apps/kakeibo/mcp/"]
  end
  WF -- "push :latest / :vX.Y.Z" --> GHCR[("ghcr.io/riri-inferno/<br/>selene-mcp-server")]
  IaC -- "マニフェストを同期" --> Argo["ArgoCD"]
  Argo --> Pod["kakeibo-mcp Pod"]
  Keel["keel<br/>（5 分ごとに確認）"] -- ":latest の digest が<br/>変わったら入れ替え" --> Pod
  GHCR -. "pull" .-> Pod
  Keel -. "監視" .-> GHCR
```

- マニフェストの変更は ArgoCD が反映する。イメージの更新は keel が反映する（ArgoCD の Sync ではイメージは更新されない）
- DNS レコードは `home-raspi-iac/terraform/cloudflare/dns.tf`、Tunnel の振り分けは `home-raspi-iac/k3s/apps/cloudflared/configmap.yaml` で管理する
