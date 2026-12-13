---
title: AI 助手
---
# AI 助手

pokeldn 可以让本机上的 AI 助手（Claude、ChatGPT、Gemini、Cursor、LM Studio…）替你使用应用：主持或加入交换、排队神秘礼物、制作宝可梦、开始和停止会话、读取日志、更改设置，以及打开固件安装。它使用多数助手都支持的 Model Context Protocol（MCP）。默认关闭。

## 打开

1. 打开 **设置 > AI 助手**，打开 **允许 AI 助手使用 pokeldn**。
2. 按 **添加到 Claude Desktop**，然后退出并重新打开 Claude Desktop。若用其他应用，按 **其他应用…**，把显示的那一行粘贴进去。
3. 向助手提问，例如：「主持一次朱/紫交换，给一只闪光皮卡丘」「剑里我能领哪些神秘礼物？」或「上次会话为什么失败？」

若助手需要时应用已关闭，命令会打开它。使用期间请保持 pokeldn 开着。

网页浏览器里的 ChatGPT 和 Gemini 无法访问本机应用。它们的桌面版和命令行应用可以，前提是支持 MCP 服务器。

## 能做什么

| 工具 | 作用 |
| --- | --- |
| `app_status` | 开发板、密钥、无线电、正在运行的会话、是否有更新 |
| `list_tools`、`describe_tool` | 游戏及其工具，每个工具的选项和控制台步骤 |
| `set_tool_options` | 更改工具选项，与「选项」面板相同 |
| `list_mystery_gifts`、`queue_mystery_gift` | 在 PKHeX 活动数据库中查找礼物，并排队一份新副本 |
| `build_pokemon`、`list_bank`、`queue_bank_pokemon`、`queue_pokemon_file`、`clear_offers` | 填充交换队列 |
| `start_session`、`stop_session`、`session_status` | 按开始或停止，跟踪会话及其日志 |
| `list_received` | 从控制台收到的宝可梦 |
| `get_settings`、`update_settings` | 训练家、交换和日志设置。密钥路径、插件和无线电仍由你本人处理 |
| `list_boards`、`install_firmware` | 查看开发板并打开固件安装，由你在应用中确认 |
| `open_page` | 显示应用的某一页 |

启动会话会经过与按「开始」相同的检查。控制台前的人仍需按控制台步骤操作，助手会把这些步骤读给你听。

## 安全

- **默认关闭。** 未打开前不会监听。关闭后服务器立即停止。
- **仅限本机。** 服务器监听 `127.0.0.1`，需要只有本机配置才持有的令牌，并拒绝来自网页的请求。
- **由你批准操作。** 助手更改任何内容或启动会话前，应用会询问：**拒绝**、**允许**，或 **允许直到关闭 pokeldn**。只读操作不会询问。**助手更改任何内容前先询问** 可关闭此提问。
- **固件** 不会在未经你在应用自带的「安装」对话框上确认的情况下写入。

## 工作原理

服务器在 `pokeldn/app/mcp.py`。它只用 Python 标准库，因此不增加体积或启动时间。它以 MCP 的 Streamable HTTP 传输、JSON 回复，地址为 `http://127.0.0.1:47615/mcp`；该端口被占用时用其他端口。运行时，数据文件夹里的 `mcp.json` 写明 URL 和令牌。`pokeldn --mcp`（`pokeldn/app/mcp_bridge.py`）是 stdio 客户端启动的桥：把每一行转发给应用，需要时先打开应用。工具在 `gui/assistant.py`。它们驱动与按钮相同的视图，因此窗口会显示助手做的一切。
