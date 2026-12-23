# WorkBuddy 本地 API

把 WorkBuddy 的模型能力转换成本机可用的 **OpenAI 兼容 API**（仅监听 `127.0.0.1`），让任意支持 Chat Completions 的客户端都能调用 WorkBuddy 的模型。

> 独立的第三方本地适配工具，非腾讯官方产品。模型推理在腾讯服务端进行，受腾讯服务规则、账号模型权限与额度限制。

## 下载

前往 [Releases](../../releases) 下载 `WorkBuddy本地API_3.0_分享版.zip`，解压后双击 `WorkBuddy本地API.exe`。

- 运行环境：64 位 Windows、.NET Framework 4.8、Node.js 20 或更高版本（优先使用系统或 WorkBuddy 自带的 Node.js）
- 内置腾讯官方 CodeBuddy CLI 2.191.3 组件，首次运行会解压到 `%LOCALAPPDATA%\WBFlashAPI`

## 功能

- 控制面板一键启动本地 API 服务，右上角显示「本机监听中」
- 「网页登录」调用腾讯官方登录流程，授权成功后自动读取候选模型并同步到 WorkBuddy 自定义模型
- 模型跟随：`wb-local` 跟随面板当前模型，也可以填写具体模型 ID 固定调用
- 每个模型可分别设置思考强度与上下文窗口
- OpenAI 兼容的 Chat Completions：支持 JSON 与 SSE 流式输出、用量统计、stop 停止词
- 仅绑定 `127.0.0.1`，不开放网页跨域访问；本地密钥使用 Windows DPAPI 加密保存

## 快速开始

1. 双击 `WorkBuddy本地API.exe`，等待右上角显示「本机监听中」
2. 如需登录或更换账号，点「网页登录」，在腾讯官方页面完成扫码或授权
3. 在 WorkBuddy 对话的模型选择器里选择「本地 API · …」（没有看到就先点面板「同步」，或重启 WorkBuddy）

默认接口信息（改过端口请以面板为准）：

| 项目 | 值 |
| --- | --- |
| Base URL | `http://127.0.0.1:18641/v1` |
| API Key | 面板「API Key」行点「复制」 |
| 模型 ID | `wb-local` |

接口列表：

- `GET /health` — 检查进程是否监听（无需密钥）
- `GET /v1/models` — 获取候选模型及跟随 ID
- `GET /v1/status` — 查看当前模型、参数和本次启动以来的请求统计
- `POST /v1/chat/completions` — 文本对话（JSON / SSE）

最小请求示例：

```bash
curl http://127.0.0.1:18641/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <本地密钥>" \
  -d "{\"model\":\"wb-local\",\"messages\":[{\"role\":\"user\",\"content\":\"你好\"}]}"
```

可选参数：`reasoning_effort`（minimal / low / medium / high / xhigh / max / auto）与 `context_window`（32000–32000000 整数、`600K`、`1M` 等简写或 `max` / `auto`），仅覆盖本次请求。`stream: true` 可接收增量输出。

## 限制

- 仅支持纯文本聊天（system / developer / user / assistant 消息及 text 内容块）
- 不支持图片、工具调用、强制 JSON 输出、Responses API、多个候选回复
- `temperature`、`top_p`、`max_tokens` 等参数不会直接控制上游
- 最多同时处理 2 个请求，每次最多 512 条消息、12 MiB，超时 240 秒

## 数据与隐私

- 服务仅监听本机 `127.0.0.1`，不对外网开放
- 本地密钥经 Windows DPAPI 加密保存在 `%LOCALAPPDATA%\WBFlashAPI\client.dpapi`
- 不主动保存对话正文；CLI 已配置为不保留会话并关闭自动记忆
- 程序只维护 `%USERPROFILE%\.workbuddy\models.json` 中的 `wb-local` 条目，保留其他模型；首次修改前会将原文件加密备份为 `workbuddy-original.dpapi`
- **请勿分享 `models.json`、`%LOCALAPPDATA%\WBFlashAPI` 目录或带密钥的截图**
- 登录 profile 由腾讯官方 CLI 管理，可能包含账号数据与诊断日志，请妥善保管

## 详细文档

完整说明见 [使用说明.txt](使用说明.txt)。

## 免责声明

本工具为独立的本地适配工具，与腾讯公司无关联。使用本工具即代表你同意遵守腾讯服务规则及适用法律法规；模型可用性、权限与额度由你的腾讯账号决定。