<p align="center">
  <img src="assets/readme/hero.zh.svg" width="100%" alt="dsh-rea — 将 REA 7.1.0 全量 285 个工具、6 个任务模板与原版 Skill 接入 DeepSeek Harness，默认 0 KB 占用直至运行 /rea"/>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>中文</strong> ·
  <a href="#安装">安装</a> ·
  <a href="#指令">指令</a> ·
  <a href="#类别按需加载">类别</a> ·
  <a href="#配置">配置</a> ·
  <a href="#验证与边界">验证</a>
</p>

把 [REA](https://github.com/morluto/rea) **7.1.0** 全量 MCP 工具（285 个）、6 个原版任务模板与动态补全、以及同版本 `reverse-engineer-anything` Skill 接入 **DeepSeek Harness**——普通对话 **0 KB** 上下文开销，直到你运行 `/rea`。

## 实测对比

| 模式 | 模型侧工具 JSON | 额外 SDK 文本 | 触发时机 |
|---|---:|---:|---|
| **默认门控（Lazy）** | **0 B** | **0 B** | 未运行 `/rea`（或 `/rea off` 后） |
| **native（仅 `native` 类）** | 126,294 B（97 个） | 0 B | 运行 `/rea on native` 后（比全量少约 69%） |
| **native（全量类别）** | 411,766 B（285 个） | 0 B | 运行 `/rea on all` 后 |
| **PTC（全量类别）** | 944 B（`run_code`） | 239,889 B | DSH 工具 preset 启用 PTC 时 |

以上为 REA `7.1.0` 下 `node verify/measure.mjs` 与 `verify/integration.mjs` 实测字节数（非 tokenizer 计数）。当前验证通过：**169/169** 单元与面板测试、**36/36** 差分校验、**10/10** 按需加载校验、**12/12** HTTP 通道校验。

---

## 安装

推荐从 npm 安装，也可使用 GitHub Release tarball：

```text
@jwbo6/dsh-rea
```

```text
https://github.com/JeremyWangCY/dsh-rea/releases/download/v7.1.0/jwbo6-dsh-rea-7.1.0.tgz
```

- **包名说明**：npm 包名为 `@jwbo6/dsh-rea`（未加 scope 的 `dsh-rea` 是无关的第三方包）。
- **DSH 兼容**：`engines.dsh` 支持 `0.1.5-rc.3`、`0.2.0` / `0.2.1` / `0.2.2`、`0.2.3-alpha.2` 以及 `0.3.0`（`^0.3.0-alpha.1`，含 `0.3.0-rc.2`）。`@deepseek-ai/dsh-*` 为 `peerDependencies`，由宿主提供。
- **Node 要求**：`^22.23.4 || ^24.22.1 || >=26.12.1`（直接读取 `rea-agents` 的 `engines.node`；不支持 23/25，或通过 `nodeCommand` 指定可执行文件）。
- **从 v0.5 以前升级**：需重启一次 DSH 让宿主识别客户端 bundle；`0.5+` 与 `7.x` 沿用同一入口，装好即生效。

---

## 指令

在需要逆向分析的会话中运行 `/rea`：

```text
/rea                       按 defaultCategories 解锁（默认全量）
/rea 看看这个 apk           解锁并把你的请求原样发给模型
/rea on native,android     只解锁指定类别（逗号或空格分隔）
/rea add web               在已解锁的基础上追加 web 类
/rea on all                解锁全部类别
/rea off                   重新隐藏目录
/rea status                查看当前已加载类别、工具数、KB 及剩余类别开销
/rea list                  列出所有类别说明、工具数与大小（* 表示已加载）
```

斜杠命令本身不会进入模型，因此 `/rea <请求>` 会先解锁再把后续文本作为普通用户消息投递，确保当轮即可使用工具。含未知类别名的列表会被整条拒绝；`/rea on this binary` 因包含非类别词会作为普通请求转发。

---

## 工作原理

<p align="center">
  <img src="assets/readme/gate-architecture.zh.svg" width="100%" alt="dsh-rea 架构图：按 agent 掩码隐藏 schema，同时保持单个 REA 7.1.0 进程与 /dsh-rea-prompts HTTP 路由始终在线"/>
</p>

- **按 agent 掩码**：每个会话默认带 `tools.restrict({ deny })` 掩码，同时屏蔽 native schema 与 PTC SDK 投影。
- **Skill 按需生命周期**：原版 `reverse-engineer-anything` Skill（v63，含 8 篇参考文档）仅在首个会话解锁时注册，最后一个会话 `/rea off` 后自动释放。
- **会话恢复**：恢复会话时按顺序重放 `command/run` 与成功的 `rea_load`/`rea_unload` 记录；单独 `/rea` 跟随当前 `defaultCategories`。历史不可读时默认保持隐藏。
- **`/` 菜单任务模板**：6 个原版 MCP prompts（`investigate_feature`、`compare_application_versions`、`verify_reconstruction`、`trace_crash`、`audit_residual_unknowns`、`prepare_bounded_process_capture`）及 25 个参数、动态补全通过宿主 HTTP 载体与 Connection 信任栅栏提供，与工具共用同一 REA 进程与 Evidence 台账。预览不执行分析，插入仅写入草稿框。

---

## 类别按需加载

每个上游工具精确映射到一个类别（`test/categories.test.mjs` 会在 REA 升级后仍有工具落入 `other` 时失败）。REA `7.1.0` 实测分布：

| 类别 | 工具数 | Schema 字节 | 适用范围 |
|---|---:|---:|---|
| `native` | 97 | 126,294 | 函数、字符串、交叉引用、反编译、PE/ELF/Go/Rust |
| `reconstruction` | 39 | 62,092 | 应用图谱、特性追踪、版本对比、Evidence |
| `android` | 33 | 38,724 | APK/DEX、资源、apktool、adb |
| `web` | 32 | 65,987 | 页面、打包产物、JS 运行时、浏览器、Electron |
| `dynamic` | 26 | 32,521 | Frida、调试器、进程采集与采样 |
| `firmware` | 16 | 31,479 | 固件镜像、签名、SQLite、UEFI/NVRAM |
| `apple` | 14 | 11,890 | ObjC/Swift、Mach-O、plist、Asset Catalog |
| `managed` | 13 | 24,059 | .NET、BAML、Protobuf、Java、IL2CPP、pyc、BEAM |
| `providers` | 7 | 5,908 | Cutter、rizin、JEB 外部前端 |
| `capture` | 6 | 8,601 | 抓包与信号记录（上游仅支持 Linux） |
| `wasm` | 2 | 3,925 | WebAssembly 产物与接口 |

*（各行之和 411,480 B + JSON 数组标点 286 B = 411,766 B。）*

Windows 做 native 分析的推荐配置（屏蔽仅 Linux 可用的 `capture`）：

```yaml
- id: dsh-rea
  config:
    defaultCategories: [native]
    keywordCategories: [native]
    alwaysDeny: [capture]
```

可选模型自加载：开启 `modelLoader: true`（仅 lazy 模式）后向模型提供 `rea_load({ categories })` 与 `rea_unload()`，单次最多新增 `loaderMaxPerCall`（默认 `3`）个类别。

---

## 配置

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `enabled` | `true` | 是否启用插件 |
| `serverName` | `rea` | MCP 服务名（决定 `mcp__rea__*` 前缀） |
| `exposure` | `lazy` | `lazy`（按需解锁）或 `always`（常驻全量） |
| `keywordUnlock` | `false` | 是否允许用户消息中的逆向关键词自动解锁 |
| `defaultCategories` | `['all']` | 单独 `/rea` 或 `/rea <请求>` 揭示的类别 |
| `keywordCategories` | `['native']` | `keywordUnlock: true` 时自动揭示的类别 |
| `alwaysDeny` | `[]` | 始终屏蔽的类别（仅 lazy 模式） |
| `modelLoader` | `false` | 是否向模型暴露 `rea_load` / `rea_unload` |
| `loaderMaxPerCall` | `3` | 单次 `rea_load` 最多新增的类别数 |
| `nodeCommand` | `""` | 当宿主 Node 版本不满足要求时指定 Node 路径 |
| `env` | `{}` | 传给 REA 子进程的额外环境变量 |
| `toolCallTimeoutMs` | `300000` | 单次 MCP 调用超时（毫秒） |
| `failOnStartupError` | `true` | REA 启动失败时是否直接中止插件激活 |

---

## 验证与边界

- **单元与面板测试（`pnpm test`）**：169 项测试覆盖门控掩码、日志重放、`/rea` 指令解析、全量工具分类覆盖、`rea_load`/`rea_unload`、Skill 生命周期、前端 `/` 面板及 Node 版本门禁。
- **差分校验（`pnpm verify`）**：在真实 Cordis `ToolRuntime`、DSH worker-thread PTC 与直连 MCP 客户端间逐字段对比全部 285 个工具、6 个 prompts、补全、超预算 `agent-budget-summary` + `resource_link` 交付、retained-evidence 视图、错误透传与调用取消。
- **按需加载校验（`pnpm verify:lazy`）**：10 项测试挂载真实 `dsh-system-prompt`、`dsh-tools`、`dsh-skill` 与 `dsh-commands`。
- **HTTP 载体校验（`pnpm verify:connection`）**：12 项测试挂载真实 `WebServer` 与 `Connection` 信任栅栏。
- **Vendored 桥接（`lib/vendor/mcp-bridge.js`）**：基于 `@deepseek-ai/dsh-mcp-client`（MIT）仅做三处受审查补丁（`onClient` 钩子、`cordis.root` 符号回退、stdio 退出码与 stderr 诊断），`test/plugin.test.mjs` 逐字节校验。
- **未声称范围**：不覆盖全部 285 个工具及外部引擎（IDA、Ghidra、Hopper、JEB、ADB、Frida）的实机执行、重型引擎中途取消，或 native 与 PTC 的模型回答一致性。

### 升级固定 REA 版本

```sh
pnpm add rea-agents@<new-version>
node verify/measure.mjs
pnpm test && pnpm verify && pnpm verify:lazy && pnpm verify:connection
```

## 授权

MIT。上游 [REA](https://github.com/morluto/rea)（`rea-agents`）由 morluto 及贡献者以 MIT 协议发布。
