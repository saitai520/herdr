# Herdr 使用手册（中文）

Herdr 是一个面向编码代理（coding agent）的终端运行时。它在后台维持一个持久会话：终端面板（pane）、标签页（tab）和工作区（workspace）都在服务器进程里运行，你用客户端随时接入（attach）或断开（detach），代理在断开后继续干活。

一句话理解：**tmux 的持久能力 + 鼠标优先的现代化界面 + 对 Claude Code / Codex 等代理的自动状态识别**。

> 本文是面向使用者的中文手册。英文文档站（安装、参考、勘误）以 `docs/next/website/src/content/docs/` 为准；本文与站点文档不一致时，以站点文档为准。

---

## 目录

1. [启动与退出](#1-启动与退出)
2. [核心模型：工作区 → 标签 → 面板](#2-核心模型工作区--标签--面板)
3. [鼠标操作](#3-鼠标操作)
4. [键盘操作](#4-键盘操作)
5. [运行编码代理](#5-运行编码代理)
6. [Worktree：并行代理的隔离工作区](#6-worktree并行代理的隔离工作区)
7. [远程使用与多机管理](#7-远程使用与多机管理)
8. [会话状态与恢复](#8-会话状态与恢复)
9. [CLI 驱动与代理自动化](#9-cli-驱动与代理自动化)
10. [Socket API](#10-socket-api)
11. [插件系统](#11-插件系统)
12. [插件市场](#12-插件市场)
13. [配置](#13-配置)
14. [常见问题](#14-常见问题)
15. [附：五分钟上手清单](#附五分钟上手清单)

---

## 1. 启动与退出

### 启动

在任意项目目录下运行：

```bash
herdr
```

首次运行会自动创建并接入默认后台会话，无需手动管理 socket。

### 断开与恢复

- 按 `ctrl+b` 然后 `q`（即 `prefix+q`）断开客户端；或者直接关闭终端窗口。
- 断开后，服务器和所有面板里的进程**继续运行**（服务器忽略 `SIGHUP`，启动它的 shell 退出不会杀掉面板）。
- 重新运行 `herdr` 即可接回原会话。

### 彻底结束

```bash
herdr server stop
```

这会终止服务器及其中所有面板。脚本中请用 `herdr server stop` 或 `SIGTERM`，不要依赖 `SIGHUP`。

### 命名会话

想要多个互相独立的服务器时，用命名会话。每个命名会话有自己的面板、标签、工作区、socket 和运行时状态，共享同一份全局配置：

```bash
herdr session list                 # 列出会话（--json 供脚本使用）
herdr session attach work         # 接入指定会话
herdr session stop work           # 停止指定会话
herdr session delete side-project # 删除会话（名称需与 list 显示完全一致，区分大小写）
```

---

## 2. 核心模型：工作区 → 标签 → 面板

- **工作区（workspace）**：项目级容器。建议每个活跃项目一个工作区，侧边栏状态一目了然。
- **标签（tab）**：工作区内的一屏布局。
- **面板（pane）**：真正的终端，你在里面跑 shell、服务器、测试、代理。

没有工作区时 Herdr 会自动开一个；创建工作区会同时创建它的第一个标签和根面板，创建标签同理。

---

## 3. 鼠标操作

Herdr 是鼠标优先（mouse-first）的 TUI，大部分操作不需要记快捷键：

| 想做什么 | 怎么做 |
| --- | --- |
| 聚焦面板 / 标签 / 工作区 | 直接点击 |
| 分割面板、新建标签 | 右键打开上下文菜单 |
| 调整面板大小 | 拖动分割边框 |
| 复制文本 | 拖选后松开鼠标即复制，无需 Ctrl+C |
| 选中一个词 / 按词扩展 | 双击；双击后按住并拖动 |
| 打开链接 | Ctrl+单击（`http(s)://` 链接和 OSC 8 超链接，含折行链接） |
| 折叠/展开某台机器的工作区列表 | 点击侧边栏中机器旁的箭头 |

鼠标捕获说明：`ui.mouse_capture = true`（默认）时 Herdr 接管鼠标和 Ctrl+点击，已匹配的插件链接处理器优先；`false` 时显式超链接交给外层终端处理，但 Herdr 的鼠标控制（点标签、拖边框）也随之关闭。Windows Terminal 会拦截它自己识别到的 URL，要可靠触发插件请在其 `settings.json` 里设 `"experimental.detectURLs": false`。

某些面板应用（如全屏 TUI）自己也用鼠标时，可以让右键直达该应用：从该面板菜单选 **Send right-clicks to pane**，或在其内部运行 `herdr pane input --current --right-click pane`。右键面板边框可随时唤回 Herdr 菜单。

---

## 4. 键盘操作

键盘控制是可选的，鼠标已覆盖一切。需要时先按前缀键 `ctrl+b`，松开，再按动作键。

### 最先记住这五个

| 动作 | 按键 |
| --- | --- |
| 新建标签 | `prefix+c` |
| 右分 / 下分 | `prefix+v` / `prefix+-` |
| 面板间移动 | `prefix+h/j/k/l` |
| 工作区导航 | `prefix+w` |
| 断开（保持运行） | `prefix+q` |

### 面板

| 动作 | 按键 |
| --- | --- |
| 放大当前面板 | `prefix+z` |
| 关闭面板 | `prefix+x` |
| 交换面板 | `prefix+shift+h/j/k/l` |
| 调整大小模式 | `prefix+r` |
| 复制模式 | `prefix+[` |

### 标签

| 动作 | 按键 |
| --- | --- |
| 下一 / 上一标签 | `prefix+n` / `prefix+p` |
| 跳到标签 1–9 | `prefix+1..9` |
| 重命名标签 | `prefix+shift+t` |
| 关闭标签 | `prefix+shift+x` |

### 工作区与会话

| 动作 | 按键 |
| --- | --- |
| 新建 / 重命名 / 关闭工作区 | `prefix+shift+n` / `prefix+shift+w` / `prefix+shift+d` |
| Goto 跳转选择器 | `prefix+g` |
| 切换侧边栏 | `prefix+b` |
| 查看全部快捷键 | `prefix+?`（`/` 可过滤） |

### Goto 选择器

`prefix+g` 按工作区分组列出每个代理和终端，点行或回车直达。`/` 按名称、类型、标签、工作区、分支、路径搜索；`b/w/i/d` 分别过滤 blocked / working / idle / done 的代理，`a` 显示全部；左右方向键跳到上/下一个工作区分组。

### 复制模式

`prefix+[` 进入后：`h/j/k/l` 移动，tmux 风格 `w/b/e` 按词移动，`{`/`}`、PageUp/PageDown 翻页，`/` 或 `?` 前后搜索（`n`/`N` 重复，含大写则区分大小写），`v` 或空格开始选择，`y` 或回车复制，`q` 或 Esc 退出。复制模式**不会暂停**面板进程，输出保持实时。鼠标拖选复制根本不用进复制模式。

### 文本框编辑

Herdr 自己的命名对话框、过滤输入框支持光标编辑：`Ctrl+A/E` 行首行尾、`Alt+B/F` 按词移动、`Ctrl+W/` `Alt+D` 按词删除、`Ctrl+U/K` 删到行首/行尾、`Ctrl+Y` 粘贴刚剪切的文本（剪切内容不进系统剪贴板）。

---

## 5. 运行编码代理

在面板里像平常一样启动你的代理即可：

```bash
claude     # 或 codex、pi、opencode、gemini、cursor、copilot、kimi 等
```

Herdr 会自动识别已支持的代理，并在侧边栏显示每个代理的状态：

- `working` — 正在工作
- `blocked` — 等待你确认 / 回答
- `done` — 已完成（未被查看过的 idle）
- `idle` — 空闲
- `unknown` — 有代理但无法可靠判断状态

状态跨所有工作区向上汇总：一个代理 blocked，它的面板、标签、工作区都显示 blocked。扫一眼侧边栏就知道哪个项目需要你。

### 支持的代理

Herdr 识别的代理包括：Claude Code、Codex、GitHub Copilot CLI、Cursor Agent CLI、OpenCode、Pi、OMP、Droid、Devin、Kimi、Kilo、Hermes、Qoder、Qwen、Letta、MastraCode、Grok、Antigravity、Amp、Kiro、Maki、Gemini CLI、Cline 等。另有 Crush、Command Code、Muse Code 等代理主动上报自身状态，无需安装任何东西。

不在列表里的代理也能正常跑在面板里，只是显示为普通终端。

### 集成（integration）

集成改善两件事：**状态准确度**和**服务器重启后恢复原会话**：

```bash
herdr integration install claude   # 支持的名称见 herdr integration install --help
herdr integration status           # 查看版本是否过期
herdr integration uninstall claude
```

各代理的最小可用集成版本和恢复命令以官方文档为准；过期就 `herdr integration install <agent>` 重装。

### 代理状态的工作方式

对 Herdr 支持的代理，Herdr 在面板里找到代理进程，读取面板底部实时画面（不是你滚动到的位置），用检测清单（manifest）判断状态。装了集成的代理以集成上报为准。

blocked 检测是**故意从严**的：只有实时底屏匹配到已知的批准 / 提问 / 权限 UI 才标记 blocked，否则回退为 idle。**idle 不是批准授权**——自动化脚本在发送输入前先检查面板，别对着一个没识别出来的批准对话框打字。

用 `herdr agent explain` 诊断状态判断：

```bash
herdr agent explain w1:p1        # 显示命中的规则、清单来源、证据等
```

检测清单支持远程自动更新（无需重启）；本地覆盖放在 `~/.config/herdr/agent-detection/<agent>.toml`，本地覆盖优先级最高，改完用 `herdr server reload-agent-manifests` 热加载。

### 重命名与自定义

```bash
herdr agent rename w1:p1 reviewer   # 给代理起可读别名（小写字母开头，[a-z0-9_-]）
herdr agent rename reviewer --clear
```

代理退出、被替换后别名自动清除。还可以用元数据 token 加显示标签（不影响 waits/通知的语义状态）：

```bash
herdr pane report-metadata w1:p1 --source custom:indexer-display --token summary=indexing
```

### 直连单个代理

不开整个 Herdr UI，把当前终端直接接到某个代理终端：

```bash
herdr agent attach reviewer          # 或 herdr terminal attach <terminal_id> 接任意终端
herdr agent attach reviewer --takeover   # 接管已被占用的输入权
```

`ctrl+b q` 断开；`ctrl+b ctrl+b` 发送字面 `ctrl+b`。同时只有一个可写客户端拥有输入权。只需要只读帧流的第三方桥接可用 `herdr terminal session observe w1:p1 --cols 120 --rows 40`。

### VM 与沙箱包装

Linux/macOS 上，包装器会藏住真实代理进程时，用 `HERDR_AGENT=<agent>` 提示，例如 `HERDR_AGENT=claude fence -- claude`。只对前台进程生效，不要全局导出。

---

## 6. Worktree：并行代理的隔离工作区

多个代理同时改同一个仓库会打架。Herdr 内置 git worktree 支持，为每个代理创建独立的工作副本：

```bash
herdr worktree list                                  # 列出 worktree
herdr worktree create --cwd /srv/project --branch review    # 新建并挂到工作区
herdr worktree open --workspace w1 --branch hotfix   # 打开已有 worktree
herdr worktree remove --workspace w1 --force
```

`worktree create/open` 支持 `--label`、`--focus/--no-focus`、`--path`、`--base`。首次在仓库上使用会询问信任确认（或加 `--trust-repository`）。侧边栏按 worktree 分组显示，可以在设置里配置。

---

## 7. 远程使用与多机管理

三种连接路径，按需选择：

| 场景 | 用哪个 |
| --- | --- |
| 本地干活 | `herdr` |
| 已在 SSH shell 里 / 手机 / 平板 | 先 `ssh`，再 `herdr`（界面自适应窄屏） |
| 想要本地 UI + 远程会话 | `herdr --remote <host>` |
| 多台机器进同一个窗口 | `herdr machine add` 保存的机器 |

### 7.1 SSH 里跑（像 tmux）

```bash
ssh you@server
herdr
```

服务器、代理、面板全部在远程机器上。手机 SSH 客户端（如 iPhone 上的 moshi）同样适用。

### 7.2 本地客户端接远程会话

```bash
herdr --remote workbox
herdr --remote ssh://you@server:2222
herdr --remote workbox --session agents   # 接远程命名会话
```

远程面板在远程服务器上运行，本地客户端用**你本地的主题、侧边栏设置和键位**渲染（默认用本地键位，想要远程配置加 `--remote-keybindings server`）。因为客户端在本地，图片剪贴板粘贴等桌面功能能桥接到远程会话。常用主机写进 `~/.ssh/config` 后直接 `herdr --remote <host>`。

远程二进制的处理：Herdr 优先用远程 `PATH` 上兼容的 `herdr`，其次检查常见安装路径；都没有时交互模式会询问是否安装（装到 `~/.local/bin/herdr`）。非交互模式直接失败，不会动远程主机。自定义二进制用 `HERDR_REMOTE_BINARY=/path/to/herdr`。

认证用你正常的 OpenSSH。密钥有 passphrase 且环境无法弹提示（脚本、CI、手机）时，先 `ssh-add`。远程认证失败先验证 `ssh workbox` 本身通不通。

需要替换不兼容的远程服务器时，默认会询问（默认答案是 No，停服务器会杀掉面板进程）；显式接受实验性的无缝交接加 `--handoff`。

### 7.3 保存的机器（多机一窗口）

```bash
ssh workbox                          # 先确认 SSH 本身可用
herdr machine add workbox            # 交互式安装/发现，--label 改显示名
herdr machine add workbox --remote-session agents   # 指定远程命名会话
herdr machine list                   # 列出 profile（用 profile-id 管理别猜）
herdr machine rename <profile-id> --label "Build machine"
herdr machine disable <profile-id>   # 保留配置暂时断开
herdr machine remove <profile-id>    # 忘掉这台机器（不影响远程会话）
```

在侧边栏点选机器或其工作区即可切换。**只有当前选中的机器**接收输入和流式画面；其他机器继续更新工作区信息、代理状态和通知。连接断开的机器显示为灰色的缓存状态，输入被禁用，重连后恢复；一台机器失联不影响其他机器。重连自动进行，失败间隔最长两分钟。侧边栏出现 `! auth`（认证失败）或 `! error` 时点击徽章重试；认证问题先查裸 `ssh`。

保存的 profile 只存 ID、标签、SSH 目标和会话名，**不存密码、私钥**。Git 认证需要在远程面板里用 `ForwardAgent yes`（Herdr 不会替你开）。

远程自动化：

```bash
herdr --machine "Build machine" agent list
herdr --machine "Build machine" agent prompt w1:p1 "review this change"
```

注意：工作区/面板 ID 和代理名是**按服务器隔离**的，两台机器都可以有 `w1:p1`；在 TUI 里切换机器不会改已运行 CLI 命令的目标，脚本用 `--machine` 显式指定。

---

## 8. 会话状态与恢复

不同情况下的存活能力：

| 情形 | 进程存活 | 布局恢复 | 屏幕内容恢复 | 代理会话恢复 |
| --- | --- | --- | --- | --- |
| 断开再接回 | 是 | 是 | 是（活终端） | 是（进程从未停） |
| 服务器重启 | 否 | 是 | 需开启面板历史 | 需代理原生会话恢复 |
| `herdr update` | 兼容服务器继续跑 | 重启后是 | 需开启面板历史 | 需代理原生会话恢复 |
| `herdr update --handoff` | 尽力保持（实验性） | 是 | 是 | 是 |

- **活持久化**：`prefix+q` 断开是最强路径，原始进程从未停止。
- **快照恢复**：服务器彻底重启后，进程没了，但工作区、标签、面板、cwd、布局、焦点会恢复；无法更强恢复的面板以新 shell 回到原目录。目录丢失的面板保留在布局里并报错，不会悄悄跑回 home。`session-snapshots/` 保留最多 48 份历史布局，`session-backups/` 保留损坏 `session.json` 的恢复副本（最多 3 份，不自动恢复）。
- **面板屏幕历史**（默认关，因为终端输出可能含密钥）：配置 `[experimental] pane_history = true` 后重启可重放最近画面，且只在布局完全一致时回放。
- **代理原生会话恢复**（默认开）：装了官方集成且代理支持 `--resume` 的面板，服务器重启后自动续接原会话。Claude Code 需集成版本 ≥6，Codex ≥5，其余见文档。用 `[session] resume_agents_on_restore = false` 关闭。
- **活交接（handoff）**：实验性，`herdr update --handoff` 或 `herdr --remote workbox --handoff`，把活面板移交给新服务器，进程不中断。普通 `herdr update` 不需要它。Homebrew/mise/Nix 安装由包管理器更新，`herdr update` 被禁用。

---

## 9. CLI 驱动与代理自动化

Herdr 的状态不只是画在界面上，CLI 可以直接查询和操控，适合脚本编排代理——包括让一个代理给其他代理派活。

### 三种原语

| 原语 | 职责 |
| --- | --- |
| Layout（workspace/tab/布局） | 创建和组织终端位置 |
| Pane | 控制裸终端：跑命令、发输入、读输出、等输出 |
| Agent | 控制一个被识别的编码代理（按名字或面板 + 生命周期状态） |

面板里有没有代理都存在；代理是面板当前被识别出的进程。`agent start` 需要**已存在且停在 shell 提示符**的面板，不会自己创建布局。

### 创建布局并取 ID

创建命令输出 JSON，从响应里取 ID，不要自己猜：

```bash
created=$(herdr workspace create --cwd ~/project --label api --no-focus)
pane_id=$(printf '%s\n' "$created" | jq -r '.result.root_pane.pane_id')

split=$(herdr pane split "$pane_id" --direction right --no-focus)
review_pane=$(printf '%s\n' "$split" | jq -r '.result.pane.pane_id')
```

### 控制面板（普通进程）

```bash
herdr pane run w1:p3 "cargo test"                 # 提交命令并回车
herdr pane send-text w1:p3 "text"                 # 发文本不回车
herdr pane send-keys w1:p3 ctrl+c                 # 发按键/组合键
herdr pane wait-output w1:p3 --regex "passed|failed" --timeout 120000
herdr pane read w1:p3 --source recent --lines 50
```

### 启动与控制代理

```bash
herdr agent start reviewer --kind codex --pane "$review_pane" -- -m gpt-5.4
herdr agent prompt reviewer "Review the current diff" --wait --timeout 120000
herdr agent wait reviewer --until blocked --timeout 120000
herdr agent read reviewer --source recent-unwrapped --lines 120
herdr agent send-keys reviewer esc
```

要点：

- `--kind` 支持 `claude`、`codex`、`pi`、`gemini`、`cursor` 等全部已识别代理；`--` 后的参数原样传给可执行文件。
- `agent start` 只有在检测到代理就绪后才返回；启动中检测到 blocked 会立即返回 `agent_not_ready`。
- `agent prompt --wait` 把提示和回车按顺序提交后等待；目标已 blocked 时返回 `agent_blocked` **不发送任何输入**——先用 `agent read` 看对话框再决定。
- `--until` 可重复指定多个状态，如 `--until idle --until done`。默认 `idle/done/blocked` 都算完成。
- `done` 是"没被看过的 idle"：`pane focus` / `agent focus` 会标记已读，读取不会；各客户端的 done 徽章互相独立。
- 超时不代表没发送成功——重试前先 `agent read`，避免重复提交同一提示。
- 全屏代理（Claude Code、OpenCode）的历史在备用屏，`agent read --lines N` 超过一屏时会自动通过代理的鼠标滚动接口翻页收集（仅限 idle 代理；否则报 `agent_not_idle`）。
- 等待命令默认无超时，可无限等。

### 完整示例：派活给一个 reviewer

```bash
split=$(herdr pane split --current --direction right --no-focus)
review_pane=$(printf '%s\n' "$split" | jq -r '.result.pane.pane_id')
herdr agent start reviewer --kind codex --pane "$review_pane" -- -m gpt-5.4
herdr agent prompt reviewer "Review the current diff" --wait --timeout 120000
herdr agent read reviewer --source recent-unwrapped --lines 120
```

### 其他常用命令

```bash
herdr status                        # 服务器/客户端状态
herdr agent list                    # 所有代理及状态
herdr api snapshot                  # 一次性会话快照 JSON（缓存引导用）
herdr pane zoom --on --current
herdr pane layout --current
herdr workspace focus <id> / herdr tab focus <id>
```

---

## 10. Socket API

CLI 之上的编程接口。大多数自动化从 CLI 开始；需要原始请求/响应控制或长期事件订阅时才用 raw socket API。

### 集成层次

| 层 | 适用 |
| --- | --- |
| Agent skill | 教面板里的编码代理使用 Herdr |
| CLI 封装 | shell 脚本、简单编排、人工调试 |
| Raw socket API | 自定义工具、协议客户端、事件订阅者 |

### Schema

```bash
herdr api schema                # 摘要
herdr api schema --json         # 完整 JSON Schema（请求/响应/事件/订阅）
herdr api schema --output herdr-api.schema.json
```

### 传输与路径

Unix 上是 Unix socket 路径，Windows 上是命名管道。插件和脚本建议用 `HERDR_BIN_PATH` 调 CLI 规避差异；需要自己发 JSON 时再连 socket。

### 方法概览

方法名用点分格式，完整列表以 `herdr api schema` 为准：

| 领域 | 方法（节选） |
| --- | --- |
| Server | `ping`、`server.stop`、`server.reload_config` |
| Workspace | `workspace.create/list/get/focus/rename/move/close` |
| Worktree | `worktree.list/create/open/remove` |
| Tab | `tab.create/list/get/focus/rename/close` |
| Pane | `pane.split/swap/move/zoom/read/send_keys/wait_for_output/...` |
| Agent | `agent.list/get/read/explain/prompt/wait/start/rename/focus` |
| Events | `events.subscribe`、`events.wait` |
| Integrations | `integration.install`、`integration.uninstall` |
| Plugins | `plugin.link/list/enable/disable/action.invoke/pane.open/...` |
| Layout | `layout.export`、`layout.apply`、`layout.set_split_ratio` |

事件订阅模式：先订阅，再调 `session.snapshot` 对账；重连或怀疑缓存过期时重新 snapshot。`agent.wait` 是服务器端事件驱动的，会钉住解析出的面板占有者，替换进程不能蒙混过关。

---

## 11. 插件系统

插件是可分享、可执行的工作流包——Bash 脚本、JavaScript、Lua、Rust 二进制，任何你机器能跑的 argv 命令都行。Herdr 负责宿主面（安装、清单校验、键位、面板、事件、调用上下文、socket 访问），插件负责自己的实现语言、依赖和持久状态。

**没有单独的插件 SDK。整个 Herdr CLI 就是插件 API。**

### 信任与安全

插件是以你用户身份运行的普通代码，可调完整 CLI，Herdr 不沙箱。安装前看一眼 `herdr-plugin.toml` 和它要跑的命令；`herdr plugin install` 在交互终端会预览来源和命令，`--yes` 跳过确认，`--ref` 可锁定版本。

### 清单（manifest）

插件是含 `herdr-plugin.toml` 的目录：

```toml
id = "example.layout"
name = "Layout"
version = "0.1.0"
min_herdr_version = "0.7.0"
platforms = ["linux", "macos", "windows"]

[[actions]]
id = "apply"
title = "Apply layout"
contexts = ["workspace"]
command = ["node", "dist/apply.js"]

[[events]]
on = "worktree.created"
command = ["herdr", "workspace", "list"]

[[panes]]
id = "board"
title = "Project board"
placement = "overlay"          # overlay | popup | split | tab | zoomed
command = ["herdr-board"]

[[link_handlers]]
id = "github-issue"
title = "Open GitHub issue"
pattern = "^https://github\\.com/[^/]+/[^/]+/(issues|pull)/[0-9]+$"
action = "apply"
```

`command` 是 argv 数组，不经 shell。`min_herdr_version` 必填。

### 安装与开发

```bash
herdr plugin install owner/repo[/subdir]      # GitHub 简写，克隆+构建+注册
herdr plugin install owner/repo --yes         # 非交互
herdr plugin update                            # 刷新 GitHub 来源的插件
herdr plugin list
herdr plugin action list --plugin example.layout
herdr plugin action invoke example.layout.apply
herdr plugin pane open --plugin example.layout --entrypoint board
herdr plugin log list --plugin example.layout
herdr plugin config-dir example.layout         # 打印配置目录

herdr plugin link /path/to/plugin              # 本地开发：链接工作目录（不跑构建）
herdr plugin unlink example.layout             # 只取消注册，不动文件
```

更新和卸载会保留安装文件让运行中的插件收尾；配置和状态目录不受影响。

### 插件运行时环境

运行时命令注入的环境变量：

- `HERDR_BIN_PATH` — 调回 Herdr 的可移植方式（**优先用它**，别直接拼 socket）
- `HERDR_SOCKET_PATH`、`HERDR_ENV=1`
- `HERDR_PLUGIN_ID`、`HERDR_PLUGIN_ROOT`（安装目录，别在这里存状态）
- `HERDR_PLUGIN_CONFIG_DIR`（用户配置）、`HERDR_PLUGIN_STATE_DIR`（运行时状态）
- `HERDR_PLUGIN_CONTEXT_JSON` — 工作区/标签/焦点面板/代理/选中文本/被点击 URL 等上下文
- 各类 hook 另有 `HERDR_PLUGIN_ACTION_ID` / `HERDR_PLUGIN_EVENT` / `HERDR_PLUGIN_EVENT_JSON`

### 生命周期

- `[[build]]`：仅 GitHub `plugin install` 时跑，失败则中止安装。
- `[[startup]]`：服务器恢复会话、socket 就绪后运行一次（活交接后重跑）；做一次性初始化然后退出，不是守护进程；失败不阻塞服务器。
- `[[actions]]`：可绑定键位、由右键菜单等触发。
- `[[panes]]`：插件拥有的终端面板；`popup` 是会话级单例弹窗（无面板 ID），其余 placement 打开后就是普通面板，可被标准面板 API 移动缩放。
- `[[link_handlers]]`：拦截匹配 URL 的 Ctrl+点击（仅 `ui.mouse_capture` 开启时；所有平台统一 Ctrl，包括 macOS）。

键位绑定插件动作：

```toml
[[keys.command]]
key = "prefix+l"
type = "plugin_action"
command = "example.layout.apply"
description = "apply layout"
```

---

## 12. 插件市场

社区插件市场在 [herdr.dev/plugins](https://herdr.dev/plugins)，自动索引打了 GitHub topic `herdr-plugin` 且默认分支含可解析 `herdr-plugin.toml` 的公开仓库。每 30 分钟刷新一次。

- **浏览**：按星数、活跃度、时间排序；一张仓库卡片可包含多个可独立安装的插件。
- **安装**：市场只负责发现，安装仍是 `herdr plugin install owner/repo[/subdir]`。
- **上架自己的插件**：给公开仓库加 topic `herdr-plugin`，把 `herdr-plugin.toml` 放在默认分支的根或子目录即可，无需审核流程。
- **注意**：索引是自动未审核的，上榜不代表 Herdr 背书，安装前按插件信任指南自行审查。

---

## 13. 配置

查看完整默认配置：

```bash
herdr --default-config
```

配置文件改完可在 UI 里执行 `reload config` 动作热加载，或 `herdr server reload-config`。日志和会话数据位置见配置参考；配置/会话目录请当终端历史对待（可能含敏感输出）。

### 键位

改前缀、给常用动作加"无前缀"直连键：

```toml
[keys]
prefix = "ctrl+a"

focus_pane_left = ["prefix+h", "ctrl+alt+h"]
next_tab = ["prefix+n", "ctrl+alt+]"]
```

直连键推荐 `ctrl+alt` 系：终端和桌面环境几乎都留着它，且不受 macOS option 键合成影响。避开已被占用的：`ctrl+alt+t`（Ubuntu/Fedora 启动终端）、`ctrl+alt+l`（KDE 锁屏）、`ctrl+alt+方向键`（GNOME/Ghostty/Konsole 切工作区）、`ctrl+alt+f1..f12`（虚拟控制台）。直连键没反应就是被外层吃掉了，两边改一边。

自定义命令也能绑键（`[[keys.command]]`），插件动作用 `type = "plugin_action"`。

### 主题与侧边栏

支持主题（含自定义主题色）、侧边栏行布局（自定义 token、颜色、机器标签）、外层终端窗口标题模板。详见配置参考文档。

### 通知与声音

代理完成或需要你时弹通知、放声音；可按代理覆盖。测试：

```bash
herdr notification show "标题" --body "内容" --sound done
```

### 其他

- `[update] manifest_check = false` 关闭检测清单的后台远程检查
- `[experimental] pane_history = true` 开启面板屏幕历史回放
- `[session] resume_agents_on_restore = false` 关闭代理原生会话恢复
- `[remote] manage_ssh_config = false` 用裸 `ssh` 而非 Herdr 生成的配置
- IME 光标跟踪、Kitty 图形协议、输入法前缀切换等见配置参考

### 更新渠道

```bash
herdr channel show            # 当前渠道
herdr channel set preview     # 尝鲜预览版
herdr channel set stable      # 回到稳定版
herdr update                  # 从当前渠道更新
herdr --version
```

---

## 14. 常见问题

| 现象 | 处理 |
| --- | --- |
| 直连快捷键没反应 | 被外层终端或系统吃掉了，两边改一边的绑定 |
| Ctrl+点击打不开链接 | 确认终端把修饰键点击传给 Herdr；Windows Terminal 设 `"experimental.detectURLs": false` |
| 代理状态不准 / 显示 idle 但其实在问 | 跑 `herdr agent explain` 看命中规则；装集成 `herdr integration install <agent>`；**idle 不是批准授权，发输入前先读面板** |
| 服务器重启后代理会话没了 | 装对应集成且版本够新（`herdr integration status`），原生会话恢复默认开启 |
| tmux 嵌套在 Herdr 面板里自动启动 | shell 启动规则加 `HERDR_ENV` 判断：`[[ -z ${TMUX:-} && ${HERDR_ENV:-} != 1 ]]` |
| 机器侧边栏显示 `! auth` | 先验证裸 `ssh`；passphrase 密钥先 `ssh-add`；点徽章重试 |
| 服务器重启后目录丢失的面板报错 | 面板保留原目录引用，修好目录或 shell 配置后重启服务器即可重试 |
| 需要完整命令/方法参考 | `herdr --help`、`herdr api schema --json`、官方 cli-reference |

---

## 附：五分钟上手清单

1. 项目目录里运行 `herdr`
2. 面板里启动 `claude`（或你的代理）
3. `prefix+v` 右分一个面板跑测试；`prefix+c` 开新标签
4. `prefix+g` 用 Goto 选择器在项目间跳转
5. 多代理并行：每个代理一个 worktree（`herdr worktree create`）
6. 干别的去——`prefix+q` 断开，代理继续跑
7. 回来再运行 `herdr`，看侧边栏哪个代理 blocked / done；手机上 SSH 进来一样能看
