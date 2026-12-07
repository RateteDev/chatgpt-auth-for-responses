<p align="center">
  <br>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img src="assets/logo-light.svg" alt="chatgpt-auth-for-responses のロゴ" width="400">
  </picture>
  <br>
</p>
<p align="center">
  <a href="https://bun.sh/"><img src="https://img.shields.io/badge/runtime-Bun-f9f1e1?logo=bun&logoColor=black" alt="実行環境: Bun"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F" alt="ライセンス: MIT"></a>
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/@ratetedev/imagegen"><img src="https://img.shields.io/npm/v/@ratetedev/imagegen?label=imagegen&color=CB3837&logo=npm" alt="バージョン: @ratetedev/imagegen"></a>
  <a href="https://www.npmjs.com/package/@ratetedev/chatgpt-auth-for-responses"><img src="https://img.shields.io/npm/v/@ratetedev/chatgpt-auth-for-responses?label=library&color=CB3837&logo=npm" alt="バージョン: @ratetedev/chatgpt-auth-for-responses"></a>
</p>
<p align="center">
  日本語 ・ <a href="docs/readme/README.en.md">English</a>
</p>
<br/>

# chatgpt-auth-for-responses

Codex CLIの認証でChatGPTの非公開APIをBunから呼び出すライブラリとCLIです。

- 🔑 Codex CLIの認証をそのまま利用
- 🖼️ `imagegen` コマンドで画像を生成・編集
- 🧩 Responses APIと画像API向けのライブラリ
- 🤖 エージェントスキルを2つ同梱

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/flow-light.svg">
    <img src="assets/flow-light.svg" alt="codex login が保存する ~/.codex/auth.json を @ratetedev/chatgpt-auth-for-responses が読み取り、トークン更新とヘッダー付与を行って imagegen CLI や Bun アプリから ChatGPT の非公開 Responses API と Image API を呼び出す構成図">
  </picture>
</p>

動作にはBun（1.4.0以上）が必要です。
Node.jsでは動きません。

## 画像を作る

BunとCodex CLIが必要です。

```sh
# Codex CLIでログインする（~/.codex/auth.json に認証ファイルが保存される）
codex login
# 画像生成コマンドを導入する
bun add -g @ratetedev/imagegen
# 画像APIで画像を生成する（--output 未指定なら generated_images/ へ保存）
imagegen "青空の下の猫"
```

## ライブラリ

```sh
# Responses API・画像API向けライブラリを導入する
bun add @ratetedev/chatgpt-auth-for-responses
```

APIの制約やコード例は[Codex非公開APIスキル](skills/codex-private-api/SKILL.md)にまとめています。

接続先はOpenAIの公開APIではなくChatGPTの非公開APIです。
仕様や挙動が予告なく変わる可能性があります。

## スキル

使いたいスキルをエージェントのスキルディレクトリへ配置してください。

<table>
  <tr>
    <td><a href="skills/imagegen/SKILL.md"><strong>imagegen</strong></a></td>
    <td>画像の生成・編集</td>
  </tr>
  <tr>
    <td><a href="skills/codex-private-api/SKILL.md"><strong>codex-private-api</strong></a></td>
    <td>認証とAPIの制約</td>
  </tr>
</table>

## ライセンス

[MIT License](LICENSE)
