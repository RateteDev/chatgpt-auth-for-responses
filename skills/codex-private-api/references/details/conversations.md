# 会話履歴

過去の `user` メッセージには `input_text` を指定します。
過去の `assistant` メッセージには `output_text` を指定してください（`input_text` を渡すと400になります）。
あわせて `assistant` メッセージには `ResponseOutputMessage` 型に沿って `type`・`id`・`status` も含めます。

```ts
const stream = await client.responses.create({
  model: "利用できるモデルのslug",
  instructions: "You are a helpful assistant.",
  input: [
    { role: "user", content: [{ type: "input_text", text: "My name is Alice" }] },
    {
      type: "message",
      id: "msg_prev_0",
      role: "assistant",
      status: "completed",
      content: [{ type: "output_text", text: "Nice to meet you, Alice!", annotations: [] }],
    },
    { role: "user", content: [{ type: "input_text", text: "What is my name?" }] },
  ],
  stream: true,
  store: false,
});
```
