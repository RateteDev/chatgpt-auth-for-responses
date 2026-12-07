---
name: codex-private-api
description: Codexの認証を使ってChatGPTの非公開Responses APIや画像APIと連携する際に使う。認証、入力制約、会話履歴、エラー対応を調べられる。
---

# Codex非公開API

`@ratetedev/chatgpt-auth-for-responses` はOpenAIの公開APIではなくChatGPTの非公開エンドポイントへ接続します。
目的に応じて次のリファレンスを参照してください。

| 知りたいこと | 参照先 |
|---|---|
| 認証ファイル・トークン・ヘッダー | [認証](references/authentication.md) |
| Responses APIの入力条件と制約 | [Responses API](references/responses.md) |
| 画像の生成と参照編集 | [画像API](references/images.md) |
| 401・400・404などのエラー対応 | [エラー対応](references/troubleshooting.md) |

会話履歴の送信例はResponses APIのページからたどれます。
画像を生成するだけなら `imagegen` スキルを使うほうが手軽です。

APIの挙動が記述と食い違うときはソースコードと実際のレスポンスを確認してください。
認証ファイル・トークン・認証ヘッダーの値はログや会話へ出力せず、調査に必要な項目だけを確認します。
