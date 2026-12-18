# deslop

Deslop 让 Codex 直接回答问题，用自然的中文解释判断，少写无关的免责声明。它只调整面向读者的文字，保留项目原有的工程规则和工作流程。

## 0.2.0 调整了什么

- 中文可以自然省略主语。读者可能误解时，再写清楚谁做了什么。
- 用户问“为什么”时，直接说明决定取决于哪些事实。比如，脚本每月只运行一次，每次两秒，缓存一年最多能省 24 秒。
- 汇报结果时，保留影响判断或下一步操作的信息。改完按钮文案并在浏览器里确认后，通常无需再列出哪些文件没动。
- 如果关键场景还没验证，就说清楚改了什么、还不能确认什么。例如，“我改了扣款逻辑。支付平台的测试环境宕机了，还无法确认连续点击会不会重复扣款。”

## 工作方式

Codex 在会话开始时加载[写作规则](plugins/deslop/prompts/session.md)，在每轮提问时追加[简短提醒](plugins/deslop/prompts/turn.md)。子代理启动时会收到[独立的写作规则](plugins/deslop/prompts/subagent.md)。插件通过提示词引导表达，实际效果会随模型和上下文变化。

## 安装与更新

前置条件：设备已安装 `codex` CLI 与 Node.js（`>= 20`，支持 macOS / Linux / Windows）。

### 在任意设备上直接从 GitHub 安装（免克隆推荐）

```bash
codex plugin marketplace add yb3712590/deslop
codex plugin add deslop@deslop
```

更新已安装的插件时，执行：

```bash
codex plugin marketplace upgrade deslop
codex plugin remove deslop@deslop && codex plugin add deslop@deslop
```

### 从本地克隆目录安装或调试

```bash
npm run install:codex
```

（若修改了本地 `plugins/deslop/prompts/*.md`，再次运行 `npm run install:codex` 即可刷新本机 Codex 插件缓存。）

### 信任钩子（首次安装必做）

1. 在 Codex CLI 输入 `/hooks`（或在 Codex Desktop 打开 **Settings → Hooks**，重启桌面端后可见）。
2. 核对并信任 `deslop@deslop` 注册的 3 个钩子（`SessionStart`、`UserPromptSubmit`、`SubagentStart`）。
3. **新开一个会话**即可生效。

## 会话内开关

在任意 Codex 对话中直接发送：

| 命令 | 作用 |
| --- | --- |
| `/deslop` 或 `/deslop status` | 查看当前会话与全局默认开关状态 |
| `/deslop off` | 停止在当前会话追加提醒，历史消息中的规则仍可能影响回答 |
| `/deslop on` | 在当前会话开启并立即注入文风规则 |
| `/deslop default on` / `/deslop default off` | 修改新会话的默认开启状态（默认 `on`） |

## 卸载

```bash
npm run uninstall:codex
```

（等价于执行 `codex plugin remove deslop@deslop` 与 `codex plugin marketplace remove deslop`。）
