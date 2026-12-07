# 画像API

`createCodexImagesClient(auth)` で画像API用のクライアントを作成します。
新規生成には `generate({ prompt })` を使い、参照画像からの編集には `edit({ images, prompt })` を呼び出します。

```ts
import { homedir } from "node:os";
import { join } from "node:path";
import { createCodexAuth, createCodexImagesClient } from "@ratetedev/chatgpt-auth-for-responses";

const auth = createCodexAuth({ authFile: join(homedir(), ".codex", "auth.json") });
const images = createCodexImagesClient(auth);
const response = await images.generate({ prompt: "a red fox in a meadow" });
const png = Buffer.from(response.data[0]!.b64_json, "base64");
```

`edit` の `images` には `{ image_url: string }` の配列を渡します。
ローカル画像を使う場合はMIMEタイプを含むdata URL形式（`data:image/png;base64,...` など）へ変換してください。
レスポンスの `data` 配列には画像ごとのBase64文字列 `b64_json` が入ります。

既定のモデルは `gpt-image-2` です。
`background`・`quality`・`size` の既定値は `"auto"` になります。
型定義や既定値の詳細は `@ratetedev/chatgpt-auth-for-responses` の `src/constants.ts` と `src/images.ts` にあります。
コマンドラインから手軽に生成・編集したい場合は `imagegen --help` を確認してください。
