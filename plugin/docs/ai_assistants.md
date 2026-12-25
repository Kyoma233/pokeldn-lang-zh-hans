---
title: AI 助手
---
# AI 助手

pokeldn 可以让本机上的 AI 助手（Claude、ChatGPT、Gemini、Cursor、LM Studio…）替你使用应用：主持或加入交换、排队神秘礼物、制作宝可梦、开始和停止会话、读取日志、编写火红／叶绿模组、更改设置，以及打开固件安装。它使用多数助手都支持的 Model Context Protocol（MCP）。默认关闭。

## 打开

1. 打开 **设置 > AI 助手**，打开 **允许 AI 助手使用 pokeldn**。
2. 按 **添加到 Claude Desktop**，然后退出并重新打开 Claude Desktop。若用其他应用，按 **其他应用…**，把显示的那一行粘贴进去。
3. 向助手提问，例如：「主持一次朱/紫交换，给一只闪光皮卡丘」「剑里我能领哪些神秘礼物？」或「上次会话为什么失败？」

若助手需要时应用已关闭，命令会打开它。使用期间请保持 pokeldn 开着。

网页浏览器里的 ChatGPT 和 Gemini 无法访问本机应用。它们的桌面版和命令行应用可以，前提是支持 MCP 服务器。

## 能做什么

### 工具

| 工具 | 作用 |
| --- | --- |
| `app_status` | 开发板、密钥、无线电、正在运行的会话、是否有更新 |
| `list_tools`、`describe_tool` | 游戏及其工具，每个工具的选项和控制台步骤 |
| `set_tool_options` | 更改工具选项，与「选项」面板相同 |
| `list_mystery_gifts`、`queue_mystery_gift` | 在 PKHeX 活动数据库中搜索（标题、物种、形态、卡片 ID、初训家、训练家 ID），并排队一份新副本 |
| `pokemon_options`、`build_pokemon`、`import_showdown`、`inspect_pokemon` | 查看合法生成选项，生成可定制的合法宝可梦（性格、特性、球种、携带物、招式、个体值/努力值、太晶、头目、极巨化、形态、遭遇……），导入 Showdown 文本/队伍，或检查文件合法性 |
| `list_bank`、`bank_destinations`、`import_to_bank`、`remove_from_bank`、`queue_bank_pokemon`、`queue_pokemon_file`、`clear_offers` | 管理宝可梦仓库并填充或清空交换队列（其他格式的文件会自动转换） |
| `start_session`、`stop_session`、`session_status` | 按开始或停止，跟踪会话及其日志 |
| `list_received` | 从控制台收到的宝可梦文件 |
| `get_settings`、`update_settings` | 训练家、交换和日志设置。密钥路径、插件和无线电仍由你本人处理 |
| `get_trainers`、`set_game_trainer` | 查看或更新各游戏训练家，并采用从控制台运行中检测到的训练家 |
| `list_raid_events` | 浏览已下载的朱/紫太晶团体战活动与剑/盾旷野地带新闻 |
| `list_saves`、`inspect_save` | 列出火红/叶绿存档，并查看训练家、队伍和盒子 |
| `gts_status` | 只读查看 GTS 中继状态、你的上架/报价以及开放上架 |
| `list_mods`、`choose_mod`、`check_mod` | 查看火红／叶绿模组，选择要发送的模组，检查 `.pokemod` 文件。添加别人的模组仍由你本人完成 |
| `mod_kit`、`create_mod`、`read_mod_project`、`write_mod_file`、`build_mod` | 用 C 编写[模组](frlg_mods.md#make-a-mod)并生成；只能写入模组项目的文本文件 |
| `list_macros` | 列出已保存的 Switch 控制器宏 |
| `list_boards`、`install_firmware` | 查看开发板并打开固件安装，由你在应用中确认 |
| `open_page` | 显示应用的某一页 |

### 资源与提示词

支持 MCP 资源的助手可以读取 `pokeldn://status`、`pokeldn://session/log`、`pokeldn://catalog`、`pokeldn://settings`、`pokeldn://bank`，以及任意文档页 `pokeldn://docs/{name}`（例如 `pokeldn://docs/gui` 或 `pokeldn://docs/sv`）。内置提示词（`host_trade`、`send_mystery_gift`、`import_showdown_team`、`make_a_mod`、`diagnose_session`）为常见任务提供引导流程。

启动会话会经过与按「开始」相同的检查。控制台前的人仍需按控制台步骤操作，助手会把这些步骤读给你听。

## 安全

- **默认关闭。** 未打开前不会监听。关闭后服务器立即停止。
- **仅限本机。** 服务器监听 `127.0.0.1`，需要只有本机配置才持有的令牌，并拒绝来自网页的请求。设置里的 **新令牌** 可随时更换令牌。
- **由你批准操作。** 助手更改任何内容或启动会话前，应用会询问：**拒绝**、**允许**，或 **允许直到关闭 pokeldn**。并行请求会排队，一次只弹出一个对话框，超时的对话框会自动关闭。只读操作不会询问。**再次询问** 可在「允许直到关闭 pokeldn」之后重新启用提问；**助手更改任何内容前先询问** 可关闭此提问。
- **固件** 不会在未经你在应用自带的「安装」对话框上确认的情况下写入。

## 工作原理

服务器在 `pokeldn/app/mcp.py`。它只用 Python 标准库，因此不增加体积或启动时间。它以 MCP 的 Streamable HTTP 传输、JSON 回复，地址为 `http://127.0.0.1:47615/mcp`；该端口被占用时用其他端口。运行时，数据文件夹里的 `mcp.json` 写明 URL 和令牌。`pokeldn --mcp`（`pokeldn/app/mcp_bridge.py`）是 stdio 客户端启动的桥：把每一行转发给应用，需要时先打开应用。工具在 `gui/assistant.py`。它们驱动与按钮相同的视图，因此窗口会显示助手做的一切。
