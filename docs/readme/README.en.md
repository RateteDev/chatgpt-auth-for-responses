<p align="center">
  <br>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../../assets/logo-light.svg">
    <img src="../../assets/logo-light.svg" alt="chatgpt-auth-for-responses logo" width="400">
  </picture>
  <br>
</p>
<p align="center">
  <a href="https://bun.sh/"><img src="https://img.shields.io/badge/runtime-Bun-f9f1e1?logo=bun&logoColor=black" alt="Runtime: Bun"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F" alt="License: MIT"></a>
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/@ratetedev/imagegen"><img src="https://img.shields.io/npm/v/@ratetedev/imagegen?label=imagegen&color=CB3837&logo=npm" alt="Version: @ratetedev/imagegen"></a>
  <a href="https://www.npmjs.com/package/@ratetedev/chatgpt-auth-for-responses"><img src="https://img.shields.io/npm/v/@ratetedev/chatgpt-auth-for-responses?label=library&color=CB3837&logo=npm" alt="Version: @ratetedev/chatgpt-auth-for-responses"></a>
</p>
<p align="center">
  <a href="../../README.md">日本語</a> ・ English
</p>
<br/>

# chatgpt-auth-for-responses

Call ChatGPT's private APIs from Bun using your Codex CLI credentials.

- 🔑 Reuse your Codex CLI authentication
- 🖼️ Generate and edit images with `imagegen`
- 🧩 Library for the Responses API and Image API
- 🤖 Includes two agent skills

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/flow-en-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../../assets/flow-en-light.svg">
    <img src="../../assets/flow-en-light.svg" alt="Flow diagram showing how codex login saves ~/.codex/auth.json, @ratetedev/chatgpt-auth-for-responses refreshes tokens and adds headers, and imagegen CLI or Bun apps call ChatGPT private Responses and Image APIs">
  </picture>
</p>

Requires Bun (1.4.0 or later).
Node.js is not supported.

## Generate an image

You need Bun and the Codex CLI.

```sh
# Log in with the Codex CLI (saves the auth file to ~/.codex/auth.json)
codex login
# Install the image generation command
bun add -g @ratetedev/imagegen
# Generate an image with the image API (saved to generated_images/ unless --output is given)
imagegen "a cat under a blue sky"
```

## Library

```sh
# Install the library for the Responses API and the image API
bun add @ratetedev/chatgpt-auth-for-responses
```

See the [Codex private API skill](../../skills/codex-private-api/SKILL.md) for API constraints and code examples.

Requests go to ChatGPT's private API rather than OpenAI's public API.
Behavior may change without notice.

## Skills

Copy the skill you want to use into your agent's skill directory.

<table>
  <tr>
    <td><a href="../../skills/imagegen/SKILL.md"><strong>imagegen</strong></a></td>
    <td>generate and edit images</td>
  </tr>
  <tr>
    <td><a href="../../skills/codex-private-api/SKILL.md"><strong>codex-private-api</strong></a></td>
    <td>authentication and API constraints</td>
  </tr>
</table>

## License

[MIT License](../../LICENSE)
