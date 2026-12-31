---
name: testing-discipline
description: '在运行测试、E2E 或处理测试现场时使用。'
---

# 测试环境与纪律

## 适用

启动测试环境、写 E2E、收尾时先读。

## 浏览器自动化

浏览器自动化与 CDP 操作约束统一见《自动化与浏览器操作》；本文件保留测试现场、隔离、截图与报告纪律。

## 关键结论

测试必须隔离；同一时刻只跑一个套件；失败保留现场；E2E 结束必须产出含截图与结论的 HTML 报告。

## 隔离

- 服务端：临时 `DATA_DIR` / `LOG_DIR`，测试结束清理。
- 客户端：独立 `--user-data-dir`、独立 CDP 端口。
- 浏览器：优先 `connectOverCDP` 复用实例；新建只用自己的实例，禁止 `browser.close()`。
- 清理只按本次启动的进程组与 userData，禁止按通用进程名或端口范围误杀。

## 串行与幂等

- 同一时刻只运行一个测试套件；共享浏览器/端口/数据库必须串行。
- 并发边界：本条只限制测试执行与共享资源；代码调研、编辑、构建可按项目的批量操作并发规则判定后并发。
- 端口固定：为文档开发服务与组件 E2E preview 分别保留互不共用的固定本地端口；跑 E2E 前先确认目标端口空闲。
- 用例自建前置，连续运行两次都应通过。
- 启动前清理残留进程、端口、临时目录；不依赖上一次状态。

## 现场保留

- 失败用例保留浏览器、日志、截图与报告；通过后才清理。
- 后台任务（监控、定时、队列）用完即关。
- 所有外部调用设超时，另设总时长看门狗，输出唯一结束块。

## 截图

### 强制范围

- 所有 GUI E2E（Playwright / Electron）必须产出关键截图：入口、过程、结果；有错误分支再补错误图。
- 无 GUI 的 CLI/接口 E2E 在报告中声明 `screenshots: not-applicable` 并说明原因。
- 截图是交付证据，不是调试日志；失败保留现场，通过后按需归档。

### 统一高亮

- 每张图只高亮一个用户可见目标；禁止整页/整弹窗蒙层、整页高亮、遮挡文字。
- 焦点色、光环透明度、前后对比色由项目统一定义；不要用黄色/荧光色。
- 高亮样式采用项目统一的 outline、outline-offset、halo 与圆角参数；不要用 border 改布局。
- 高亮样式只在截图时注入，不进入产品 CSS；此场景允许 `!important`。
- 统一使用项目定义的焦点/前/后高亮类，只覆盖 outline、outline-offset、box-shadow、border-radius、position、z-index 等视觉属性，具体类名与色值由项目基线给出。

```css
.shot-focus,
.shot-before,
.shot-after {
  outline: <outline-width> solid var(--shot-focus-color) !important;
  outline-offset: <outline-offset> !important;
  box-shadow: 0 0 0 <halo-width> var(--shot-halo) !important;
  border-radius: <radius>;
  position: relative;
  z-index: 1;
}

.shot-before {
  outline-color: var(--shot-before-color) !important;
  box-shadow: 0 0 0 <halo-width> var(--shot-before-halo) !important;
}

.shot-after {
  outline-color: var(--shot-after-color) !important;
  box-shadow: 0 0 0 <halo-width> var(--shot-after-halo) !important;
}
```

### 视口与内容

- 按项目基线固定桌面、移动、平板与窄屏视口；同一场景固定，不随窗口变化。
- 文字缩放与页面缩放分开测：根字号缩放、浏览器缩放、reflow；不要用 `deviceScaleFactor` 代替文字缩放。
- 容器响应式覆盖项目容器断点（边界 ±1），页面断点覆盖项目页面断点表。
- 浅色/深色按场景覆盖；UI 改动前后使用同一主题、同一视口、同一数据。
- 脱敏：不出现 token、邮箱、真实用户数据；必要时用遮罩或替换为 fixture。

### 路径与命名

- 运行产物统一放 `<artifacts-dir>/<runId>/`（`.gitignore`，CI artifact）：
  - `e2e/<suite>/<case>/01-entry.png`：Playwright 原始截图、trace、日志。
  - `report/index.html`、`report.json`：结论与依据。
  - `unit/`：JUnit/HTML 单元报告。
  - `coverage/`：lcov/HTML 覆盖率。
- 部分项目的 CI/发布门禁脚本可能使用专用目录（如 `ci/<runId>/`、`<runId>/release-gate/`）；差异须在项目规则中列明并作为待统一项，不得声称已统一。
- `runId` 由运行 ID 环境变量固定（E2E 兼容变量仅对实际支持回退的工具生效；各工具变量不一致时须在项目规则写明现状与统一目标，避免同一次运行产物分裂），同一次运行的所有产物共用一个目录。
- 归档证据：
  - 截图 `<screenshots-dir>/e2e/<suite>/<case>/01-entry.png`。
  - 发布证据报告 `<reports-dir>/e2e/<version>/`（只归档发布验收/门禁结果，运行产物不入库）。
- 命名：`01-entry`、`02-process`、`03-result`、`04-error`、`before`、`after`；一图一要点。
- 报告引用相对路径，并记录视口、主题与断言结果。

### 校验

- 脚本显式调用 `page.screenshot` / `locator.screenshot`；截图后断言文件存在且非空，缺失即失败。
- 高亮目标必须可见；目标不可见时直接报错，不钳制坐标、不截空图。
- PR / 发布证据必须附入口→过程→结果三张图；缺任一张视为未完成。

## HTML 报告

- 每次 E2E 结束（通过、失败、跳过都算）必须自动生成 HTML 报告：`<artifacts-dir>/<runId>/report/index.html`；同目录 `report.json` 为可复核的机器依据。
- 统一 E2E 入口固定 runId，产物在 `<runId>/e2e` 与 `<runId>/report`；面板或 CI 直接调用 Playwright 时必须自行传入同一个运行 ID 环境变量（兼容已有 E2E 运行 ID 环境变量；兼容范围以项目规则列明的实际支持为准）。
- 报告必须含：结论（通过 / 未通过 / 通过但有证据缺口）、用例状态与耗时、失败错误（剥离 ANSI）、截图缩略图、环境（Node、平台、commit）、证据路径。
- 单文件离线可打开（截图内嵌 base64），不得依赖外网 CDN；报告写入失败视为本次 E2E 未完成。
- 用例无截图时必须标注 `screenshots: not-applicable`；未标注且无截图在报告中记为证据缺口，发布前视为未通过。
- 失败保留现场与报告；通过后运行产物可清理，发布证据按需归档到 `<screenshots-dir>/e2e/`、`<reports-dir>/e2e/`。

## 数据口径

- 测试账号、联系人、地址只来自环境变量或本地 `.env.test.local`（已忽略）。
- 仓库内只放合成 fixture；文档与示例不写明文凭据与真实信息。
- CI 用 secrets；缺凭据的用例跳过并标注。

## 通用执行纪律补充

- 每次缺陷修复或行为改动必须新增或更新自动化测试（用户明确说不需要测试或改为手工验证除外）；新增/修复功能先写最小本地测试复现完整行为（请求/渲染→校验→响应/断言），不得 mock 掉被测对象本身或跳过关键断言。
- 测试/调试脚本必须能自校验：优先用开发服务器或独立 runner 一键跑同构端到端，或由脚本自校验真实结果；禁止“跑完没报错但实际未验证”的脚本并当作测试。
- GUI、自动化与桌面相关验证必须真实运行并优先通过 CDP 验证；禁止用静态分析或单测替代真机验证。浏览器自动化约束见《自动化与浏览器操作》。
- UI/调试改动必须有前后对比截图；测试脚本默认串行执行；共享资源（端口、数据、目录、构建产物）不并行；破坏性探索或带副作用的测试先写 dry-run/隔离脚本，默认不提交不可逆副作用。
- 测试行为通过环境变量控制；测试脚本输出子进程日志重定向到文件，失败或结束时在终止块输出诊断；不得吞掉退出码或隐藏失败，失败时继续收集证据而不是静默中止。
- 临时脚本用完即删；测试结束后只清理本轮测试启动/拥有的应用实例与进程，端口被占用先排查归属，不得直接 kill 他人进程。
- Playwright 必须使用精确、语义化定位（`getByRole`、`getByTestId`、稳定的 `aria-*`/属性 selector），禁止脆弱 CSS 路径、位置和易变文本定位；修复前先做最小复现，再扩大到全量排查。
