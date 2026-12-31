---
name: testing-framework
description: '在新增测试、选框架或配置测试环境时使用。'
---

# 测试框架

## 适用

新增测试、调整测试配置、选择测试层时先读。

## 关键结论

组件与平台包单元测试统一用真实浏览器模式（Vitest Browser Mode + Playwright Chromium，headless），禁止新增 DOM 模拟环境；后端服务单元/集成用 Jest + Supertest，依赖集成用 Testcontainers，端到端用 Playwright，原生壳用 cargo test；测试文件统一放各包 `<path>/tests/`，禁止放 `src/`；每个子包必须可完整运行并有规范测试。

## 分层

| 层            | 工具                                         | 位置                                                                    | 说明                                                                                                       |
| ------------- | -------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 单元          | Vitest（Browser Mode + Playwright Chromium） | 各包 `<path>/tests/**/*.test.ts`                                        | 纯函数、组件、类库；同一浏览器串行执行                                                                     |
| 后端单元/集成 | Jest + ts-jest + Supertest                   | `<server-package>/tests/**/*.spec.ts`                                   | 依赖注入装饰器元数据无坑                                                                                   |
| 依赖集成      | Testcontainers                               | `<server-package>/tests/integration`                                    | 真实 Postgres / Redis                                                                                      |
| Electron E2E  | Playwright                                   | 应用包 `<app-package>/tests/e2e`                                        | 开发态用 `_electron.launch`，安装包用 `connectOverCDP`                                                     |
| 视觉          | Playwright screenshot                        | `<app-package>/tests/e2e/visual`                                        | 关键页面固定视口；桌面/移动/平板/窄屏基线按项目定义；截图与高亮标准见《测试环境与纪律》                    |
| 原生壳        | cargo test + assert_cmd                      | `<native-package>`                                                      | 检测、安装、唤起                                                                                           |
| API 契约      | OpenAPI + Schemathesis（可选）               | `<server-package>`                                                      | 向后兼容属性测试                                                                                           |

## 浏览器模式（强制）

- 组件、hooks、平台包一律跑真实浏览器：`browser: { enabled: true, provider: 'playwright', name: 'chromium', headless: true }`，禁止新增或保留 `environment: 'jsdom'`。
- 配置同时设置 `fileParallelism: false`（同一浏览器串行，避免多页面并发挂起）、`optimizeDeps.include` 包含被测框架与测试工具（如 Vue 工程的 `vue`、`@vue/test-utils`，避免运行中重新优化触发 reload 挂起）、设置 `testTimeout`（禁止无限等待）。
- 用例内不得触发真实导航：`history.go / back / forward / pushState / replaceState`、`window.open`、`location.href / assign / replace` 必须 spy 并 `mockImplementation`；`<a>` 点击用例给锚点加 `onclick="event.preventDefault()"`。
- 组件运行在 runtime-only 模式（如 Vue 运行时构建）时，组件 stub 与测试组件不得用 `template` 字符串，改用 `render` / `h`（如 `{ render: () => h('a', null, slots.default?.()) }`）。
- 不得在用例内 `vi.useFakeTimers()`（会冻结 Vitest 超时导致挂死）；时间/节流断言改用 `vi.spyOn(Date, 'now')`，渲染与异步用 `vi.waitFor` 条件轮询，禁止固定 sleep。
- 包独立验证需在仓库外副本或临时安装后进行；多包仓库内各包分别安装依赖可能产生嵌套框架副本，必须清理后再跑全量测试。

## 共享测试工具库

- 统一依赖 `@scope/test-utils`（`<package-dir>`），禁止各包复制隔离目录、等待/重试、脱敏、截图高亮与 HTML 报告逻辑。
- 核心入口纯 Node；Playwright 能力走 `@scope/test-utils/playwright`，报告器走 `@scope/test-utils/reporter`，`@playwright/test` 为可选 peer。
- 包保持无内部私有依赖、MIT、语义化版本与 README，设计为可复用；对外发布方式按项目确认。新增能力先补包内测试。

## 子包完整运行与测试要求

"完整运行"判定：新 clone 到本机后，按项目安装脚本安装依赖 → 对每个子包按下表运行入口，全部成功。

| 子包类型                | 运行入口                                      | 测试要求                                    |
| ----------------------- | --------------------------------------------- | ------------------------------------------- |
| 应用（桌面应用等）      | `<dev-command>` 可启动                        | 组件/单元测试 + Playwright E2E 关键场景     |
| 后端                    | `<dev-command>` 可启动、`<build-command>` 可运行 | Jest 单元 + Supertest + Testcontainers 集成 |
| 库/工具包                | `<build-command>` 产出可用 dist               | 单元测试覆盖导出的公共 API，禁止 0 断言     |
| CLI                     | `<build-command>` 后命令可执行（如 `--version`） | 至少一条命令级测试走真实命令                |
| 原生壳（Rust）          | `cargo build`                                 | `cargo test` + assert_cmd 行为测试          |

- 所有子包 `package.json` 必备：`dev`（应用类）或 `build`（库/CLI/壳）、`typecheck`、`lint`、`test`，且命令真实可用。
- 骨架期未实现业务的包，至少提供一条冒烟测试（导出/命令/渲染），不允许长期 0 断言。
- 每个子包要有 README：记录用途、运行命令、环境变量与测试命令；按应用/后端/库/CLI/壳五类样板先立，各包随后补齐。
- 外部服务依赖（Postgres/Redis 等）只在集成与 E2E 层要求，单元层不得依赖外部服务；浏览器渲染单元测试仍按前述浏览器模式执行（Vitest Browser Mode + Playwright Chromium）。
- 谁的包跑不起来，先修复运行环境或补命令再提交功能改动；不允许带着"这台机器跑不起来"的包继续开发。

## 编排原则：父包只转发，不重复实现

- 测试逻辑在每个子包只实现一次：脚本、断言、fixtures 都属于子包，可执行命令挂在子包 `package.json`。
- 父仓只做编排与聚合：`<workspace-test-command>` 逐包转发子包命令；聚合校验、发布门禁等父仓脚本只做命令齐全性、静态校验与场景编排，禁止复制子包的测试实现。
- 命令名对父仓保持稳定（如单元测试、E2E、发布门禁入口名）；父仓 CI 只认稳定命令名，子包内部实现方式可自由调整。
- 禁止双轨执行：同一测试不允许既能被子包脚本跑到、也能被父仓全局配置跑到两套结果；在子包目录内运行单元测试时必须真实执行该包测试，不允许 `--passWithNoTests` 掩盖"测试被父仓配置抢占"。

## 约定

- 不 mock 数据库：服务端集成测试用 Testcontainers。
- 单元测试不依赖网络与真实账号。
- E2E 必须隔离数据目录、userData、端口。
- 视觉回归只在关键页面启用，避免整站快照噪声。
- 组件级与非组件类库 E2E 都在各自子包 `<path>/tests/e2e`，每个子包 `<e2e-command>` 独立可跑；父仓用 `--workspace-concurrency=1` 串行聚合调用，禁止集中到父仓。
- GUI E2E 必须产出入口/过程/结果关键截图；高亮色、视口与命名按《测试环境与纪律》执行。
- 所有测试文件放在项目 `tests/` 目录，按被测路径镜像组织；`src/` 内不得出现 `*.test.*` / `*.spec.*`。
- 所有运行产物放 `<artifacts-dir>/<runId>/`（`e2e/`、`report/`、`unit/`、`coverage/`），统一由运行 ID 环境变量（如 `<TEST_RUN_ID>`）指定；该目录不入库，CI 作为 artifact 上传；各子包 `.gitignore` 必须包含运行产物目录。
- 每个子包自带测试配置文件（如 `vitest.config.ts` 或 Jest 配置）匹配 `tests/**`，保证按包过滤运行测试时真实执行。
- 测试脚本必须可自校验：优先给开发服务器/测试 runner 增加一键入口跑同构端到端，或让脚本自行校验真实请求/结果；不得以“没报错”替代断言。
- 缺陷修复与行为改动必须新增或更新自动化测试（用户明确不需要或改为手工验证时除外）；测试行为用环境变量控制，默认 dry-run，不产生未声明的副作用。
- 每次 E2E 结束必须自动生成含结论与截图的 HTML 报告；报告器放在 `@scope/test-utils/reporter`，入口固定为项目的 E2E 命令。
- 覆盖率口径见《覆盖率》规则：单元/集成是主指标，真机 E2E 只作参考。

## 命令

```text
<local-ci-command>          # 本地 CI：格式化 / lint / 类型 / 测试 / 规则校验
<typecheck-command>
<unit-test-command>         # 各包单元测试（工作区聚合）
<filtered-unit-command>     # 按包过滤执行单元测试
<e2e-command>
<i18n-key-check-command>    # 语言 key 一致性（含脚本单测）
<rules-check-command>
<gate-command>
```

E2E 报告：`<artifacts-dir>/<runId>/report/index.html`（同目录 `report.json`）；应用包与桌面壳包的精确路径由项目定义。
