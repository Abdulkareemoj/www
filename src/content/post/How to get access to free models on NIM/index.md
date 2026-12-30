---
title: "Using NVIDIA's Free NIM Models in VS Code"
description: "Get a free NVIDIA NIM API key and add hosted models such as Nemotron 3 Ultra to VS Code Chat."
publishDate: "10 Dec 2026"
tags: ["nvidia", "nim", "vscode", "ai"]
draft: false
---

# Using NVIDIA's Free NIM Models in VS Code

NVIDIA offers free trial access to hosted NIM models through [NVIDIA Build](https://build.nvidia.com/), including models such as `nvidia/nemotron-3-ultra-550b-a55b`. Modern VS Code includes a built-in **NVIDIA NIM** provider, so you no longer need to configure a custom endpoint or edit `chatLanguageModels.json` manually.

This guide shows how to get an API key, add NVIDIA NIM to VS Code, and start using the models in Chat.

## Before you begin

- A current version of VS Code.
- An [NVIDIA account](https://build.nvidia.com/).
- Access to the model you want to use. Free access is subject to NVIDIA's API Trial terms, rate limits, and possible key expiry—it is not unlimited free usage.

## 1. Get your NVIDIA API key

1. Go to [build.nvidia.com](https://build.nvidia.com/) and sign in.
2. Open your profile menu and choose **API Keys**.
3. Click **Generate API Key**.
4. Give the key a name such as `vscode` and generate it.
5. Copy the key value immediately. It starts with `nvapi-` and store it in a password manager.

![NVIDIA Build API Keys page with no keys yet](./nvidia-dashboard.png)

![Generated NVIDIA API key](./nvidia-apikey.png)

Don't share the key or commit it to source control.

## 2. Add NVIDIA NIM to VS Code

1. Open the Chat view (`Ctrl+Alt+I` / `Cmd+Option+I`).
2. Open the model selector and choose **Manage Language Models**, or run **Chat: Manage Language Models** from the Command Palette.
3. Click **Add Models**.
4. Choose **NVIDIA NIM**.

![Choosing the NVIDIA NIM provider](./select-provider.png)

5. Enter the group name `NVIDIA NIM` and press Enter.

![Entering the provider group name](./select-model.png)

6. Paste your `nvapi-...` API key and confirm.

![Pasting the NVIDIA NIM API key](./add-apikey.png)

VS Code should then list the available NVIDIA NIM models automatically.

![Available NVIDIA NIM models in VS Code](./view-models.png)

If the models don't appear, reload VS Code and open the Language Models editor again.

## 3. Choose a model

1. Open the model selector in Chat.
2. Choose **NVIDIA NIM**.
3. Select a model, for example **Nemotron 3 Ultra**.

![Selecting an NVIDIA NIM model in the model picker](./pick-model.png)

The model list shows capabilities such as **Tools** and **Vision**, along with context size. Nemotron 3 Ultra supports up to 1M tokens.

## 4. Start chatting

Send a message such as:

> Explain how to optimize a TypeScript bundle, then suggest three concrete changes with code examples.

The response footer shows the selected model. Models with tool calling enabled can be used for agent tasks in Chat.

## Tips

- **Rate limits**: Free NVIDIA NIM access has quotas. Check [NVIDIA Build](https://build.nvidia.com/) for current limits.
- **API key expiry**: Generated keys can expire. Create a new key in Build and update it in VS Code's Language Models editor when needed.
- **Multiple models**: You can add several NVIDIA NIM models under the same provider group and switch between them in the model picker.
- **Security**: Treat the API key like a password. Never paste it into Chat or commit it to a repository.

## Resources

- [NVIDIA Build Platform](https://build.nvidia.com/)
- [Nemotron 3 Ultra model card](https://build.nvidia.com/nvidia/nemotron-3-ultra-550b-a55b)
- [NVIDIA NIM models](https://build.nvidia.com/models?orderBy=weightPopular%3ADESC&filters=nimType%3Anim_type_preview)
- [VS Code language models documentation](https://code.visualstudio.com/docs/agent-customization/language-models)
- [VS Code model providers documentation](https://code.visualstudio.com/docs/agent-customization/model-providers)

Happy coding with NVIDIA NIM in VS Code! 🚀
