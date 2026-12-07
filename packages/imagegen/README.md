# @ratetedev/imagegen

<a href="https://www.npmjs.com/package/@ratetedev/imagegen"><img src="https://img.shields.io/npm/v/@ratetedev/imagegen?color=CB3837&logo=npm" alt="バージョン: @ratetedev/imagegen"></a>

Codex CLIの認証を使ってChatGPTの画像APIから画像を生成・編集できるCLIです。

動作にはBun（1.4.0以上）とCodex CLIが必要です。
Node.jsでは動きません。

```sh
# Codex CLIでログインする（~/.codex/auth.json に認証ファイルが保存される）
codex login
# 画像生成コマンドを導入する
bun add -g @ratetedev/imagegen
# 画像APIで画像を生成する（--output 未指定なら generated_images/ へ保存）
imagegen "青空の下の猫"
```

オプションや使い方は `imagegen --help` で確認できます。

接続先はOpenAIの公開APIではなくChatGPTの非公開APIです。
仕様や挙動が予告なく変わる可能性があります。

ライブラリや同梱スキルの詳細は[リポジトリのREADME](https://github.com/RateteDev/chatgpt-auth-for-responses#readme)に記載しています。

## ライセンス

[MIT License](LICENSE)
