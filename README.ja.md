# Lolipop MCP Server

[English README here](./README.md)

[ロリポップ！レンタルサーバー](https://lolipop.jp/)（[GMOペパボ株式会社](https://pepabo.com/)が運営する共用レンタルサーバー）の公式リモート [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) サーバーです。

ドメイン・サブドメイン・無料SSL・WordPress の管理を、AI アシスタントとの自然な会話で操作できます。

## エンドポイント

```
https://lolipop.jp/api/v1/mcp
```

トランスポート: Streamable HTTP。認証: パーソナルアクセストークン（PAT）を `Authorization: Bearer` ヘッダで渡します。

## 機能

- **ドメイン管理** — 独自ドメインの追加・一覧・公開フォルダ変更・解除
- **サブドメイン管理** — サブドメインの追加・一覧・解除
- **SSL** — 無料SSL証明書の一覧取得・発行リクエスト（Let's Encrypt）
- **WordPress** — インストール一覧の取得・簡単インストール
- **アカウント情報** — 認証中のAPIキーのアカウント情報（プラン・サーバー・レート制限）の取得

料金: **MCP サーバーの利用は無料です。** ロリポップ！レンタルサーバーの契約が必要です。

## 認証

Lolipop MCP サーバーは、ユーザー専用ページで発行する **パーソナルアクセストークン（PAT）** で認証します。

1. [ロリポップ！ユーザー専用ページ](https://user.lolipop.jp/)にログインし、APIキー（PAT）を発行します。トークン（`lp_pat_...`）をコピーしてください。
2. MCP クライアントに、エンドポイント URL と **`Authorization: Bearer <PAT>` ヘッダをセットで**登録します（下記クイックスタート参照）。

スコープは発行時に選択します（`domains:read` / `domains:write` / `ssl:read` / `ssl:write` / `wordpress:read` / `wordpress:write`）。トークンのスコープを超えるリクエストは `403 insufficient_scope` を返します。

> **注意:** claude.ai（Web版のカスタムコネクタ）は現状 OAuth が前提で、静的な `Authorization` ヘッダを渡せないため非対応です。カスタムヘッダを設定できるクライアント（Claude Code / Cursor / Gemini CLI / OpenAI Codex）、または下記の `mcp-remote` stdio ブリッジをご利用ください。

## クイックスタート

> **PAT はコミットするファイルやシェル履歴に残さないでください。** 環境変数（例: `LOLIPOP_PAT`）に保存して参照する形にし、設定ファイルやコマンドラインに生のトークンを直接書かないようにします。以下の例は `${LOLIPOP_PAT}` を使います。

```bash
export LOLIPOP_PAT="lp_pat_..."   # 発行したトークン
```

### Claude Code

```bash
claude mcp add --transport http lolipop https://lolipop.jp/api/v1/mcp \
  --header "Authorization: Bearer ${LOLIPOP_PAT}"
```

### Cursor

`.cursor/mcp.json` に追加。Cursor は `${env:VAR}` を展開するため、生のトークンはファイルに残りません:

```json
{
  "mcpServers": {
    "lolipop": {
      "url": "https://lolipop.jp/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer ${env:LOLIPOP_PAT}"
      }
    }
  }
}
```

### Gemini CLI

`~/.gemini/settings.json` に追加。Gemini CLI は環境変数の `$VAR` / `${VAR}` を展開します:

```json
{
  "mcpServers": {
    "lolipop": {
      "httpUrl": "https://lolipop.jp/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer ${LOLIPOP_PAT}"
      }
    }
  }
}
```

### OpenAI Codex CLI

Codex はリモート MCP サーバーに対応し、`bearer_token_env_var` で環境変数からトークンを読めます。[Codex の MCP ドキュメント](https://developers.openai.com/codex/mcp)に従って登録してください:

```toml
[mcp_servers.lolipop]
url = "https://lolipop.jp/api/v1/mcp"
bearer_token_env_var = "LOLIPOP_PAT"
```

### stdio ブリッジ（カスタムヘッダ非対応のクライアント向け）

[`mcp-remote`](https://www.npmjs.com/package/mcp-remote) を使ってリモートエンドポイントに橋渡しします。トークンは環境変数で参照し、設定ファイルに残さないようにします:

```json
{
  "mcpServers": {
    "lolipop": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "https://lolipop.jp/api/v1/mcp",
        "--header", "Authorization: Bearer ${LOLIPOP_PAT}"
      ]
    }
  }
}
```

## ドキュメント

- [公式 MCP 利用ガイド](https://lolipop.jp/developers/rentalserver/mcp/)
- [公開API リファレンス](https://lolipop.jp/developers/rentalserver/api/)

## 動作要件

- 対象プランの[ロリポップ！レンタルサーバー](https://lolipop.jp/)アカウント
- ユーザー専用ページで発行したパーソナルアクセストークン（PAT）
- カスタムリクエストヘッダに対応した MCP クライアント（Claude Code / Cursor / Gemini CLI / OpenAI Codex CLI 等）

## サポート

- サービスに関するお問い合わせ: [ロリポップ！サポート](https://lolipop.jp/support/)
- 本リポジトリに関する問題: [GitHub Issue](https://github.com/pepabo/lolipop-mcp/issues) を作成してください

## ライセンス

[MIT](./LICENSE)
