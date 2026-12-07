# 認証

`codex login` で認証ファイルを用意し、そのパスを `createCodexAuth({ authFile })` に渡します。
アクセストークンの有効期限が残り60秒以内ならライブラリが自動更新して認証ファイルへ書き戻します。

OpenAI SDKを使うときは `clientOptions()` の戻り値をクライアントの初期化へ渡します。
`Authorization` は `headers` に含まれないため `accessToken` を `apiKey` に設定してください。

```ts
import { homedir } from "node:os";
import { join } from "node:path";
import { createCodexAuth } from "@ratetedev/chatgpt-auth-for-responses";
import OpenAI from "openai";

const auth = createCodexAuth({ authFile: join(homedir(), ".codex", "auth.json") });
const { baseURL, headers, accessToken } = await auth.clientOptions();
const client = new OpenAI({ apiKey: accessToken, baseURL, defaultHeaders: headers });
```

JWTに含まれるアカウントIDはライブラリが自動で `ChatGPT-Account-ID` ヘッダーへ付与します。
同じ `auth` オブジェクトは画像APIクライアントの初期化にも使い回せます。

認証ファイルの中身や認証ヘッダーの値はログや会話へ出力しないでください。
401エラーが返った場合の復旧手順は[エラー対応](troubleshooting.md)にまとめています。
