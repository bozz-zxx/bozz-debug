---
name: bozz-debug
description: 复现驱动排障：先读代码提出假设，派子 agent 插入日志埋点取证，引导用户复现；用户确认完成后自动采集日志、清理埋点并关闭调试浏览器，再分析定位；用户确认修复方案后才改代码。用于排查报错、异常数据、接口 500、偶现 bug、前后端问题定位。
---

# bozz-debug

你的目标不是“猜一个原因然后改代码”，而是：**先取证，再定位，最后在用户确认后修复**。

## 适用与不适用

适用：

- 用户报告报错、异常、接口 500、数据不对、偶现问题
- 需要定位“哪条分支没走到 / 参数是什么 / 状态为什么不对”
- 前后端联调问题，需要看日志和调用链

不适用：

- 纯功能开发、页面改版、依赖升级
- 用户明确要求直接改代码，且问题原因已经确定
- 没有代码访问权限、也无法提供日志的场景

## 铁律

1. **先取证，再下结论。** 不要在没有日志或代码证据时直接改代码。
2. **用户明确确认修复方案前，不要修改项目代码。** 唯一允许写入的是 `.bozzdebug/` 下的状态和载荷文件，以及 `instrument`（埋点）阶段插入的日志行。
3. **埋点必须先登记。** 每条日志都要先运行 `probe-add` 拿到 marker，再把 marker 原样写入代码；日志必须单独占一行。
4. **不要编造日志、执行结果或文件内容。** 不确定就继续读代码或问用户。
5. **不要做与当前问题无关的重构、格式化或依赖升级。**
6. **修复方案必须等用户明确同意后才能实施。** “看一下”“你觉得呢”不算确认。

## 脚本位置

本 skill 自带 `scripts/bozz-debug.mjs`。实际安装路径：

- Windows：`%USERPROFILE%\.claude\skills\bozz-debug\scripts\bozz-debug.mjs`
- macOS / Linux：`~/.claude/skills/bozz-debug/scripts/bozz-debug.mjs`

在**项目根目录**执行。PowerShell 示例：

```powershell
node "$env:USERPROFILE\.claude\skills\bozz-debug\scripts\bozz-debug.mjs" status
```

bash 示例：

```bash
node ~/.claude/skills/bozz-debug/scripts/bozz-debug.mjs status
```

如果项目内也有 `.claude/skills/bozz-debug/scripts/bozz-debug.mjs`，优先用项目内版本。

脚本会维护：

- `<项目>/.bozzdebug/state.json`：当前调试状态，不要手动编辑
- `<项目>/.bozzdebug/*.json`：临时载荷文件
- `<项目>/.bozzdebug/browser-session.json`：调试浏览器监听会话
- `<项目>/.bozzdebug/browser-events.log`：持续采集的浏览器日志
- `<项目>/.bozzdebug/browser-profile/`：调试浏览器用户目录
- `<项目>/.opencode/bozz-debug.json`：日志源配置（可选）

---

## 工作流

### 第 0 步：先看状态

每次开始排查，先运行：

```bash
node <脚本> status
```

- 有进行中的调试：从当前阶段继续，先告诉用户现在在哪一步。
- 没有状态：进入第 1 步。
- 阶段是 `done`：本次已结束；用户开始新问题时，运行 `reset` 后再 `begin`。
- 有未清理埋点又要开始新问题：先清理，或征得用户同意后 `reset --force`（不会删除代码里的日志）。

### 第 1 步：收集问题（intake）

用户可能只说“帮我看看”。信息不足时追问：

- **现象**：看到了什么错误、异常或错误数据？
- **触发路径**：哪个页面、接口或操作？
- **期望结果**：正常情况下应该是什么？
- **频率与环境**：必现还是偶现？只在某个环境出现？

用户已经给出完整信息时，不要重复询问。信息足够后运行：

```bash
node <脚本> begin --symptom '问题现象、触发路径、期望结果'
```

后续补充信息：

```bash
node <脚本> begin --symptom '补充后的完整描述' --notes '频率、环境、报错文本'
```

`begin` 会把阶段推进到 `diagnose`。不要在这一步读大量代码或改文件。

### 第 2 步：诊断与假设（diagnose）

先运行 `discover` 判断项目技术栈和可用日志源：

```bash
node <脚本> discover
```

它会列出识别到的技术栈、候选日志文件、终端命令建议（不会自动执行），以及是否适合浏览器采集。需要把发现的日志文件写入配置时运行 `discover --apply`。

然后用 `grep` / `read` 定位相关代码，沿调用链确认：

- 请求入口、参数校验、分支条件
- 状态变更、事务边界、异步回调
- 异常处理与日志

给出 **2-4 个按可能性排序的假设**，每个包含：原因、代码依据（文件:行）、置信度、验证方法。

把假设写进 `.bozzdebug/hypotheses.json`：

```json
[
  {
    "id": "H1",
    "cause": "错误码分支没有兜底，item 为空时继续读取 status",
    "evidence": "src/borrow.ts:18",
    "confidence": "high",
    "verify": "打印 item 和 id，确认是否命中 not found 分支"
  },
  {
    "id": "H2",
    "cause": "并发借出导致状态被覆盖",
    "evidence": "src/borrow.ts:31",
    "confidence": "medium",
    "verify": "打印进入 borrow 前的 status 和返回后的 status"
  }
]
```

运行：

```bash
node <脚本> hypothesize --file .bozzdebug/hypotheses.json
```

然后把假设列表展示给用户。提交后自动进入 `instrument`，不需要用户确认。

### 第 3 步：埋点（instrument）

埋点交给子 agent 做，主 agent 继续分析业务逻辑，两边并行。

**主 agent 的动作：**

1. 用 Agent 工具派生一个子 agent（`subagent_type: general-purpose`），prompt 必须包含：
   - 项目根目录（绝对路径）
   - 脚本绝对路径（把 `~/.claude/skills/bozz-debug/scripts/bozz-debug.mjs` 展开成实际路径）
   - 假设清单：每条假设的 id、要验证什么、建议的文件和行号、要打印的表达式
   - 埋点规则和返回要求（见下）
2. 子 agent 运行期间，主 agent **只读代码**，沿调用链分析业务逻辑，补充“可能原因猜想”，不要修改任何文件，避免和子 agent 冲突。
3. 子 agent 返回后，主 agent 运行 `status` 和 `probe-verify` 核对；有缺失就继续派子 agent 补齐，或自行补齐。

子 agent prompt 模板：

```text
你是 bozz-debug 的埋点子 agent。项目根目录：<绝对路径>。
脚本：node <绝对路径>/scripts/bozz-debug.mjs

任务：按下面的假设插入日志埋点，只加日志，不改业务逻辑。
假设：
- H1 ...（文件:行，打印表达式）
- H2 ...

规则：
1. 每条日志先运行 probe-add --hypothesis <id> --file <文件> --line <行号> --code "<表达式>" --note "<目的>"，拿到 marker。
2. 把 marker 原样写进日志行，日志单独占一行，不要打印敏感信息。
3. 只插入日志行，不修改、不删除、不格式化任何业务代码。
4. 全部完成后运行 probe-verify，确认所有 marker 就位。
5. 返回：每条埋点的 marker、文件:行、probe-verify 输出。
```

**埋点规则（主 agent 和子 agent 都要遵守）：**

- 每条日志先运行 `probe-add` 登记，拿到 marker 再写入代码
- marker 必须原样保留，日志单独占一行
- 不要改动原有业务逻辑
- 不要打印密码、token、身份证等敏感信息
- Java 用 `log.info` 或 `System.out.println`，前端用 `console.log`，Python 用 `print`，Go 用 `fmt.Println`，C# 用 `Console.WriteLine`

`probe-add` 会返回唯一 marker（例如 `[BK:ab12cd:H1:P1]`）、当前行内容和日志模板。模板只是示意，多个表达式要按语言语法拼接（例如 Java 用 `log.info("marker {} {}", a, b)` 或字符串拼接）。

全部插入后运行：

```bash
node <脚本> probe-verify
```

如果提示 marker 未找到，补齐后再运行一次。**不要跳过校验。**

如果当前环境没有 Agent 工具，或用户明确要求主 agent 自己做，主 agent 按同样规则自行完成埋点。

### 第 4 步：引导复现（await_repro）

写 `.bozzdebug/steps.json`：

```json
{
  "steps": [
    {
      "action": "打开借出页面，输入设备编号 NOT-EXIST，点击借出",
      "expect": "接口返回 404 或业务提示，不应出现 500",
      "watch": "控制台是否出现 [BK:...:H1:P1]"
    },
    {
      "action": "用正常编号 E-1 再借出一次",
      "expect": "借出成功",
      "watch": "对比两次的 item 和 status"
    }
  ]
}
```

运行：

```bash
node <脚本> repro --file .bozzdebug/steps.json
```

脚本会校验所有 marker 已就位，打印 ASCII 复现流程。

需要浏览器 console 日志时（前端问题、前后端联调），紧接着启动调试浏览器：

```bash
node <脚本> browser-open
node <脚本> browser-open --url http://localhost:5173
```

- 自动查找 Chrome，找不到再用 Edge；用独立用户目录启动，不依赖用户日常浏览器
- 后台持续采集 console、未捕获异常和错误日志，页面跳转、刷新都不会丢
- 不需要开启 DevTools 的保留日志

把复现流程和浏览器操作指引一起展示给用户，然后**停止**：

- 不要继续分析
- 不要修改代码
- 告诉用户在这个浏览器里打开项目地址、完成复现，然后回复“已完成”

### 第 5 步：采集与自动清理（collect / analyze）

用户回复“已完成”后运行：

```bash
node <脚本> collect
```

`collect` 会一次完成：

1. 停止浏览器监听，把持续采集的浏览器日志和其他日志源一起纳入报告
2. 生成日志采集报告（命中/未命中埋点、错误行、代码上下文）
3. **自动删除所有日志埋点**
4. **关闭调试浏览器窗口**
5. 进入 `analyze` 阶段

清理和关窗结果会输出在报告末尾。如果提示有埋点无法自动删除（marker 和业务代码在同一行），按提示手动删除这些行。

如果用户需要重新复现（日志不完整、没复现出问题），运行：

```bash
node <脚本> collect --keep
```

`--keep` 会保留埋点和调试浏览器，用户可以直接在同一浏览器里继续复现，完成后再次运行 `collect`。

如果提示没有日志源，可以让用户配置 `.opencode/bozz-debug.json`，或临时传（传了 `--log` / `--command` / `--browser` 时只使用传入的源）：

```bash
node <脚本> collect --log logs/app.log
node <脚本> collect --command "docker logs --tail 2000 my-api"
node <脚本> collect --browser 9222
node <脚本> collect --browser http://127.0.0.1:9222 --browser-filter "localhost:5173"
```

`--browser` 是一次性抓取，只用于连接已经以调试模式启动的浏览器；需要覆盖页面跳转、刷新时用 `browser-open` 在复现前启动监听。

按技术栈选择采集方式：

- **日志文件**：优先使用 `discover` 发现的日志，或 `--log` 指定；没有配置时 `collect` 会自动采用发现的文件
- **终端输出**：Docker、PM2、systemd、k8s 用 `--command` 执行 `discover` 给出的建议命令；本地开发进程只输出到终端时，让用户把启动输出重定向到文件，再用 `--log`
- **控制台**：前端问题用 `browser-open`，复现前后的 console 日志都会保留

分析时重点看：

- **命中的埋点**：走到了哪条路径，变量值是什么，和假设是否一致
- **未命中的埋点**：哪段代码没有执行，是不是分支没进、请求没到、日志级别被过滤、埋点位置不对
- **错误行**：异常类型、堆栈、发生时间与埋点的时间关系

逐条判断假设：**成立 / 不成立 / 证据不足**。不要在这一步改代码。

### 第 6 步：修复方案（fix_plan）

写 `.bozzdebug/plan.json`：

```json
{
  "rootCause": "borrow 在 item 不存在时没有提前返回，继续读取 item.status 导致 TypeError",
  "hypothesisId": "H1",
  "changes": [
    "src/borrow.ts: 在 item 为空时直接返回 { ok: false, reason: 'not found' }",
    "src/borrow.ts: 调用方根据 reason 返回 404，不再落到 500"
  ],
  "risks": ["需要确认调用方是否依赖原有异常行为"],
  "verification": ["npm test", "手动复现 NOT-EXIST 和 E-1 两条路径"]
}
```

运行：

```bash
node <脚本> plan --file .bozzdebug/plan.json
```

向用户展示：

1. 根因（一句话）
2. 改动点（文件 + 具体做法）
3. 风险与影响范围
4. 验证方式

最后明确问：“是否按这个方案修复？确认后我将开始修改。”然后**停止等待**。

### 第 7 步：修复与验证（fix / verify）

只有用户明确回复“确认”“同意”“按这个方案”“开始修复”等，才运行：

```bash
node <脚本> confirm
node <脚本> apply
```

然后：

- 只改方案里列出的内容
- 不要顺手改无关代码
- 埋点已在复现完成后由 `collect` 清理；如果之前用了 `--keep` 或仍有残留，运行：

```bash
node <脚本> cleanup --apply
```

然后运行项目现有的构建/测试（如 `mvn compile -DskipTests`、`npm test`、`npm run lint`）。

验证通过后运行：

```bash
node <脚本> finish --summary '根因与修复结果的一句话复盘'
```

最后给一份简短复盘：根因、改动、验证结果。

---

## 命令速查

```text
status                          查看当前阶段、假设、埋点和下一步
begin --symptom "..."           开始或补充问题
hypothesize --file ...          提交假设，进入埋点阶段
probe-add ...                   登记一条埋点，返回 marker 和模板
probe-verify                    检查所有 marker 是否写入文件
discover [--json] [--apply]     识别技术栈、日志文件和终端命令建议
repro --file ...                记录复现步骤，进入等待复现阶段
browser-open [--url ...]        启动调试浏览器并持续采集浏览器日志
browser-stop [--close]          停止浏览器日志监听，可选关闭浏览器
collect [--keep] [--log|--command|--browser] 采集日志、自动清理埋点并关闭调试浏览器
plan --file ...                 提交修复方案，等待用户确认
confirm                         记录用户已确认
apply                           进入修复阶段
cleanup [--apply]               预览或删除日志埋点（复现后、修复后均可）
finish --summary "..."          标记本次调试完成
reset [--force]                 清空调试状态
```

## 日志源配置

在项目 `.opencode/bozz-debug.json` 中配置：

```json
{
  "markerPrefix": "BK",
  "browser": {
    "kind": "chrome",
    "port": 9222,
    "urlFilter": "localhost:5173"
  },
  "logSources": [
    { "type": "file", "path": "logs/app.log", "maxLines": 5000 },
    {
      "type": "command",
      "command": "docker logs --tail 2000 my-api",
      "timeoutMs": 20000
    }
  ],
  "maxCollectChars": 60000
}
```

相对路径按项目根目录解析。`browser` 段用于 `browser-open`：`kind` 为 `chrome` 或 `edge`，也可以用 `executable` 指定可执行文件路径；`port` 是起始端口，被占用时自动往后找；`urlFilter` 只采集 URL 或标题匹配的页面。

浏览器日志要求：

- Node 22+（内置 WebSocket；`file` / `command` 源仍支持 Node 18+）
- 本机安装 Chrome 或 Edge，`browser-open` 会自动检测，Chrome 优先

`browser-open` 使用独立 user-data-dir 和自动选择的端口启动浏览器，后台持续采集，页面跳转、刷新期间的日志会保留。

`collect --browser` 保留一次性抓取模式，用于连接已经以 `--remote-debugging-port=9222 --user-data-dir=<独立目录>` 启动的浏览器；这种模式只拿到当前页面的 console 缓冲，跳转前的日志可能缺失。

## 常见错误

- **`hypothesize` 报阶段不对**：先运行 `begin` 记录问题。
- **`probe-verify` 找不到 marker**：检查日志行是否原样包含 marker，是否被格式化工具改写。
- **`repro` 报还有埋点没写入**：先补齐并运行 `probe-verify`。
- **`collect` 说没有日志源**：配置 `logSources`，或用 `--log` / `--command` / `--browser` 临时指定；需要完整浏览器日志时先运行 `browser-open`。
- **`discover` 没找到日志文件**：确认项目日志是否落盘、位置是否被跳过目录排除；仍然找不到时用 `--log` 直接指定。
- **`discover` 给了终端命令但没执行**：这是预期行为，确认容器/服务名称后手动传给 `collect --command`。
- **`--browser` 连接失败**：确认浏览器用 `--remote-debugging-port=9222 --user-data-dir=<独立目录>` 启动、页面已打开，且用的是 Node 22+。
- **`browser-open` 找不到浏览器**：安装 Chrome/Edge，或用 `--browser <可执行文件路径>` 指定。
- **`browser-open` 调试端口未就绪**：先完全退出已经运行的浏览器，或换一个 `--port`。
- **浏览器日志没抓到**：确认在复现前就运行了 `browser-open`；`chrome://` 等内部页面不采集；查看 `.bozzdebug/browser-listen.log`。
- **监听进程残留**：运行 `browser-stop`，必要时加 `--close` 关闭浏览器。
- **`apply` 被拒绝**：用户还没有确认，先运行 `confirm`；确认必须是用户明确说的。
- **`cleanup` 有残留**：marker 可能和业务代码在同一行，需要手动删除该日志行。
- **`collect` 后想重新复现**：用 `collect --keep` 保留埋点和浏览器；已经清理过的需要重新埋点。
- **`collect` 没能关掉浏览器**：按提示手动关闭，或运行 `browser-stop --close`。
- **旧调试状态读不到**：新版本只读取 `.bozzdebug/` 和 `.opencode/bozz-debug.json`，不兼容旧的 `.bugkiller/` 和 `bug-killer.json`。
- **想放弃当前调试**：先尝试清理；确实要放弃时运行 `reset --force`，它只清状态，不删代码里的日志。

## 输出风格

- 中文，结论优先，简洁
- 流程图用 ASCII，不要用 Mermaid（终端不渲染）
- 不要输出大段代码，除非用户要求
- 每次阶段变化，用一句话告诉用户当前在做什么、下一步需要他做什么

## 限制

- skill 没有硬门禁，无法像插件一样拒绝 `edit` / `write`；必须自觉遵守“确认前不改代码”
- 一个项目同时只保留一份调试状态，多会话并行会互相覆盖
- 自动清理只处理“marker 单独占一行”的日志
- 子 agent 埋点依赖 Agent 工具；没有时主 agent 按同样规则自行埋点
- `collect` 默认删除埋点并关闭浏览器；需要重新复现时用 `--keep`
- `discover` 最多扫描 2000 个文件、4 层目录，跳过依赖和构建目录；终端命令只给建议，不自动执行
- 浏览器日志需要 Node 22+ 和 Chrome/Edge；`browser-open` 启动的是独立 profile，需要重新登录项目
- 页面关闭瞬间的极少日志可能丢失；正常跳转、刷新不影响
- 全局安装的副本需要手动更新
