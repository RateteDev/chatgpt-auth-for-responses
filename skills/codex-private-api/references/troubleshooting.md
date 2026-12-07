# エラー対応

401が返ったときは `auth.forceRefresh()` でトークンを強制更新します。
OpenAI SDKクライアントは初期化時の `apiKey` を保持し続けるため、`auth.clientOptions()` を呼び直して新しいクライアントを生成してください。
画像APIクライアント（`createCodexImagesClient`）はリクエストごとに `clientOptions()` を呼び出すため再生成は不要です。

400が返った場合は[Responses APIの入力条件](responses.md)と送信内容を照らし合わせてください。
画像APIで断続的に404が返るときは少し時間をおいて再試行します。

エラー本文をログや会話へ共有する前にトークンや認証ヘッダーが含まれていないか確認してください。
