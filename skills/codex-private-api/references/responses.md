# Responses API

このライブラリが担当するのは認証と接続設定です。
リクエスト自体はOpenAI SDKや `fetch` を使って呼び出し側で組み立てます。
公開APIとは入力の制約が異なるため次の指定を含めてください。

```ts
const stream = await client.responses.create({
  model: "利用できるモデルのslug",
  instructions: "You are a helpful assistant.",
  input: [{ role: "user", content: [{ type: "input_text", text: "hello" }] }],
  stream: true,
  store: false,
});
```

- `input` は必ず配列で渡します（文字列だけの指定は400になります）。
- `stream: true` と `store: false` の指定が必須です（省略すると400になります）。
- `instructions` はトップレベルに置きます（`input` 内の `system` や `developer` ロールは400になります）。
- 利用できるモデルは契約プランによって異なるため `~/.codex/models_cache.json` の `slug` を確認します。

複数ターンの会話履歴を送るときは過去の `assistant` メッセージの形式にも制約があります。
詳細は[会話履歴の例](details/conversations.md)を確認してください。

400が返ったらエラー応答で指摘された項目と送信したリクエストを照らし合わせます。
