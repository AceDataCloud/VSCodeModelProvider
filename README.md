# Ace Data Cloud Chat Models

Use your Ace Data Cloud application key to add models to the VS Code Chat model picker. [简体中文](README.zh-CN.md)

## Setup

1. Install [Ace Data Cloud Chat Models](https://marketplace.visualstudio.com/items?itemName=acedatacloud.chat-models) in VS Code 1.138 or later.
2. Open [Applications](https://platform.acedata.cloud/console/applications?utm_source=vscode&utm_medium=referral&utm_campaign=evergreen) and sign in. On **General application**, create an API key if the card has none, then use **① Copy**. For a separate key, select **② Manage Keys → Create**. The key needs access to the model list and chat endpoints.

   ![General application card showing the masked key, Copy and Manage Keys](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/get-api-key-en.png)

3. Run **Ace Data Cloud: Manage Chat Models → Set or replace API key**. Paste the raw application key. VS Code checks the model list and saves the key in SecretStorage.
4. Open **Chat: Manage Language Models**, make an Ace model visible, then select it in Chat. If your key has access to `gpt-4.1-mini`, the extension adds it automatically. To choose another, run **Ace Data Cloud: Manage Chat Models → Add or update chat model**, enter its exact ID, and set limits and capabilities that it supports.

## First conversation

Ask the selected model a short question and wait for its reply. Chat requests use your account balance. To check a charge, open [Usage](https://platform.acedata.cloud/console/usage?utm_source=vscode&utm_medium=referral&utm_campaign=evergreen). To rotate or remove a key, use **Ace Data Cloud: Manage Chat Models**.

If you cannot see the model, check the model picker's visibility settings and your organization's BYOK policy. For image, audio or video tools in Agent mode, install the corresponding MCP extension. [Model pricing](https://platform.acedata.cloud/models?utm_source=vscode&utm_medium=referral&utm_campaign=evergreen) · [Privacy](PRIVACY.md) · [Detailed setup and troubleshooting](docs/setup.md)
