# Ace Data Cloud Chat Models

使用 Ace Data Cloud 应用 API Key，在 VS Code Chat 的模型选择器里添加和使用聊天模型。[English](README.md)

## 安装和配置

1. 在 VS Code 1.138 或更高版本安装 [Ace Data Cloud Chat Models](https://marketplace.visualstudio.com/items?itemName=acedatacloud.chat-models)。
2. 登录[我的应用](https://platform.acedata.cloud/console/applications?utm_source=vscode&utm_medium=referral&utm_campaign=evergreen)，打开通用应用。没有密钥时先创建 API Key，再点图中 **① 复制**。若要为 VS Code 单独建一个，点 **② 管理密钥 → 创建**。请确认密钥有模型列表与聊天接口的权限。

   ![通用应用卡片上已脱敏的 API Key、复制按钮和管理密钥入口](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/get-api-key-en.png)

3. 从命令面板运行 **Ace Data Cloud: Manage Chat Models → Set or replace API key**，粘贴裸 Key。扩展会读取模型列表并将 Key 存入 VS Code SecretStorage。
4. 打开 **Chat: Manage Language Models**，将所需 Ace 模型设为可见，再回到 Chat 选中它。Key 有权限时扩展会自动添加 `gpt-4.1-mini`。其他模型可用 **Add or update chat model** 输入确切 ID，按模型实际能力设置上限及工具支持。

## 第一次对话

发送一个短问题，等待所选模型回答。聊天按账号用量计费，可在[用量记录](https://platform.acedata.cloud/console/usage?utm_source=vscode&utm_medium=referral&utm_campaign=evergreen)核对。更换或移除密钥仍使用 **Ace Data Cloud: Manage Chat Models**。

找不到模型时，先查可见性和组织的 BYOK 策略。Agent 模式下需要图像、音乐或视频工具时，另装对应 MCP 扩展。[模型价格](https://platform.acedata.cloud/models?utm_source=vscode&utm_medium=referral&utm_campaign=evergreen) · [隐私](PRIVACY.md) · [详细配置与排查](docs/setup.zh-CN.md)
