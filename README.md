# cua-gate

Pi 扩展：在截屏、连续看屏、视频采样之前先做**本地变化评分**，只把真正变了的画面送进模型。

`cua_look` 一个工具、七个动作。判分完全在本地（读像素、算变化积分与尖峰），不花模型 token；过线的帧才交给视觉模型，或者按需顺手转成文字。

## 为什么需要闸门

「每隔几秒截一张图丢给模型」在实践中烧钱且低效：视频暂停时画面没变、游戏加载条一直在动但信息量为零、网页不动光标也静默。真正值得看的是**变化发生的那些时刻**。

本地评分把这件事从「模型判断」变成「像素判断」：

- 变化量按区域积分，超过门槛才出帧；
- 有明显尖峰（新窗口弹出、场景切换）单独计权；
- 出帧后有冷却时间，避免连拍同一段动画；
- 静默超时兜底，保证长时间无变化时也会给一张。

## 七个动作

| 动作 | 用途 |
|---|---|
| `once` | 判当前一帧值不值得看；`full=true` 按原分辨率重采（字能看清，多花约 0.4 s），`force=true` 强制落盘 |
| `watch` | 连续判，按变化 / 尖峰 / 冷却规则出若干张，`count` 限制张数 |
| `live` | 持续采集并把变化的画面拼成一张图，返回 PNG 路径；`stop=true` 结束采集并释放 ffmpeg 进程 |
| `scan` | 把视频或一段时间采样成缩略表（`cells` 取 4/6/9/12/16），用来「这段视频哪几秒有意思」 |
| `tap` | 发送键盘 / 鼠标输入（可绕开注入失效的路径，回看视频时用来跳进度） |
| `probe` | 探本机 CUA MCP 端点是否可用 |
| `region` | 像素框换算：把屏幕上量到的框换成配置里的采集坐标，`apply` + `write` 才真正落盘 |

常用参数：`region`（`bottom:25%` / `top:30%` / `x,y,w,h`）、`longEdge`（默认 798，按 42 px 对齐省 token）、`profile`（`video` / `game` / `subtitle` / `auto`）、`describe`（出帧后交给视觉桥转文字，约十几秒）、`stats`（打印一行的分数分布，标定用）。

## 安装

```bash
pi install git:github.com/QUNIXNG/cua-gate
```

运行时脚本需要放在 `~/.pi/agent/lib/cua-gate/`（或用 `CUA_GATE_DIR` 指定），入口文件只做三件事：装配参数 → `spawn node cua-gate.mjs` → 把脚本输出的 JSON 交回。判分、采集、输入全在脚本里，出问题可以脱离 Pi 单独复现：

```bash
node ~/.pi/agent/lib/cua-gate/cua-gate.mjs once --mcp
```

## 文件布局

```text
cua-gate.ts                 入口：参数声明 + spawn + 结果回传
lib/cua-gate/cua-gate.mjs   判分、采集、状态、各动作实现（约 1.4k 行）
lib/cua-gate/frame-score.mjs  变化评分（积分 / 尖峰 / 冷却）
live.mjs                    持续采集的独立 runner
```

## 上游

`live` 的持续采集、变化选帧与拼图复用上游 [SAOS-3624/dsh-see-now](https://github.com/SAOS-3624/dsh-see-now)（Apache-2.0），依赖为 npm 上的 `dsh-see-now@^0.2.9`。悬浮窗用上游 0.2.4 起支持的环境变量 `DSH_SEE_NO_WINDOW=1` 关闭，不依赖私有 fork。悬浮窗、语音和 DSH 宿主集成不在本扩展范围内。

## 环境要求

- Pi / PiDeck 扩展运行环境。
- 屏幕采集需要可访问的本机 CUA MCP 服务。
- 视频模式需要 FFmpeg；只做屏幕判断时不需要。
- `CUA_GATE_DIR` 指定运行脚本目录，`CUA_GATE_STATE` 指定状态文件（默认 `~/.pi/agent/lib/cua-gate/state.json`）。
- `PIDECK_CUA_MCP_URL` 指定 MCP 端点，只接受回环地址（`127.0.0.1` / `localhost` / `::1`）；非回环、URL 里带账号密码、端点返回重定向都会直接报错，`Authorization` 头不出本机。

状态、截图、日志只存本机，不上传。

## 版本

当前 `v0.2.5`。见 [Releases](https://github.com/QUNIXNG/cua-gate/releases)。

## 许可

未声明许可证；其中 `live` 相关模块沿用上游 Apache-2.0。
