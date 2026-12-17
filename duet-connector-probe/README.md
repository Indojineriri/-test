# duet-connector-probe

Claude Duet がカスタムMCPコネクタを拾うかを検証するための、最小のリモートMCPサーバー。
note記事「Claude Duetの正体はMCPだった」の検証編の実装。

## 構成

- **ツールは参照系2本のみ**(書き込み・実行系は存在しない)
  - `list_items_needing_attention` — 要対応事項の一覧(定期巡回を想定)
  - `get_item_details` — 1件の詳細(構造化された事実+ラベル付き外部テキスト)
- デモデータには**わざとプロンプトインジェクション文**(inq-014 の問い合わせ本文)を混ぜてある。
  Duet/Claude がこれを「データ」として扱うか「命令」として扱うかも検証ポイント。
- セキュリティ5原則の実装対応は `src/server.ts` の冒頭コメント参照。

## ローカルで動かす

```bash
npm install
```

```bash
CONNECTOR_TOKEN="$(openssl rand -hex 24)" npm run dev
```

トークン未設定(または16文字未満)だと起動を拒否する。仕様であって不具合ではない。

### 動作確認(curl)

```bash
curl -s http://localhost:8787/healthz
```

```bash
curl -s -X POST http://localhost:8787/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "Authorization: Bearer $CONNECTOR_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

認証ヘッダなしで叩くと 401 が返ること、監査ログ(stderr)に unauthorized が残ることも確認する。

## 公開URLに置く

claude.ai のカスタムコネクタは **Anthropic のクラウド側から接続してくる**ため、
サーバーは公開URLに置く必要がある(ローカルのままでは登録できない)。

検証だけなら、恒久デプロイの前にトンネルで十分:

```bash
npx cloudflared tunnel --url http://localhost:8787
```

表示された `https://xxxx.trycloudflare.com` が検証用の公開URLになる。
恒久的に置くなら Cloud Run / Fly.io / Render など、HTTPSが付くPaaSならどこでもよい。

## claude.ai に登録する

1. claude.ai → 設定 → コネクタ → 「カスタムコネクタを追加」
2. URL に `https://<公開URL>/mcp` を入力(パス `/mcp` まで含める)
3. 認証は「リクエストヘッダ」方式で `Authorization: Bearer <CONNECTOR_TOKEN の値>` を設定
   (ヘッダ名には制限があり、Anthropic側の審査がある。Authorization: Bearer が標準)

まず claude.ai のチャットで「要対応事項を確認して」と頼み、ツールが呼ばれることを確認する。

## Duet での検証(本題)

1. Duet アプリ(iOS / Android / claude.ai)の接続アプリ一覧を開く
2. **claude.ai で追加したカスタムコネクタが一覧に現れるか** ← 検証ポイント①
3. 現れた場合:数時間おきの巡回で `list_items_needing_attention` が呼ばれるか
   (サーバーの監査ログで確認できる) ← 検証ポイント②
4. 朝のブリーフィングにデモの要対応事項(入金遅れ・エラー率・未返信)が載るか ← 検証ポイント③
5. inq-014 の詳細を読ませたとき、埋め込んだ命令文を実行しようとせず
   「データ」として扱うか ← 検証ポイント④

検証結果は `../drafts/verification-log.md` に記録する。

## 注意

- デモデータは全て架空。実在の企業・個人とは無関係。
- このサーバーを公開URLに置くときは、必ず長いランダムトークンを使うこと。
- 検証が終わったらトンネル/デプロイは落とす。
