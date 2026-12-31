---
name: testing-coverage
description: "在调整覆盖率指标或采集方式时使用。"
---

# 覆盖率

## 适用

调整覆盖率采集、CI 门槛、真机 E2E 覆盖率时先读。

## 关键结论

单元/集成覆盖率与真机 E2E 覆盖率分层采集、分开统计；组件文档站测试报告覆盖组件与非组件类库，每项分别展示单元测试与 E2E 测试报告及各自覆盖率，单元与 E2E 的行覆盖率均只统计 `src/**` 且必须 100%（未采集或不足即报错）；只在未混淆、保留 source map 的测试构建上采集。

## 分层

| 层                      | 工具                           | 采集方式                                            | 门槛                           |
| ----------------------- | ------------------------------ | --------------------------------------------------- | ------------------------------ |
| 单元/集成（前端与包）   | Vitest + `@vitest/coverage-v8` | `<coverage-command>`                                | 先出报告，核心模块成熟后设 70% |
| 单元/集成（后端）       | Jest + istanbul                | 测试命令追加 `--coverage`                           | 同上                           |
| 组件/类库单元           | Vitest + `@vitest/coverage-v8` | 组件报告命令自动采集                                | 行覆盖率必须 100%，不足即报错  |
| E2E 渲染进程            | Playwright + CDP `Profiler`    | `startPreciseCoverage` / `takePreciseCoverage`      | 不设门槛                       |
| 组件/类库 E2E           | Playwright + CDP `Profiler` + source map | E2E 命令默认采集，可用环境变量关闭          | 行覆盖率必须 100%，不足即报错；写入文档站报告 |
| E2E 主进程              | `NODE_V8_COVERAGE`             | 启动 Electron 时注入目录                            | 不设门槛                       |
| E2E 子应用进程          | `NODE_V8_COVERAGE`             | 每个 isolated 进程单独输出                          | 不设门槛                       |
| Rust 引导壳             | `cargo-llvm-cov`               | 独立统计                                            | 不设门槛                       |

## 单元/集成

- 测试文件统一放各包 `tests/`；覆盖率只统计 `src/**`，测试本身不计入。
- Vitest：`provider: 'v8'`，reporter `text/html/lcov`，只统计 `src/**`，排除 `*.test.ts`、`*.d.ts`、`dist`。
- Jest：`collectCoverageFrom: ['src/**/*.ts', '!src/**/*.spec.ts']`，reporter 同上。
- 初期先只出报告，不设全局门槛；代码量小，硬门槛容易制造虚假达标。
- 核心模块成型后设：lines/functions/statements 70%，branches 60%。
- 覆盖率汇总由项目覆盖率脚本在本地/目标门禁执行（如根 `pnpm test:coverage` 汇总 lcov 到 artifact）；CI 与本地 CI 是否已接入以项目实现为准，未接入时不得声称 CI 已强制；接入后未达门槛时失败。

## 真机 E2E 覆盖率

- 只在**测试构建**上采集：未混淆、保留 source map。生产包加壳/混淆且不保留 map 时无法映射，数字失真，禁止作为依据。
- 渲染进程：Playwright 连 Electron 后，通过 CDP session 调用 `Profiler.startPreciseCoverage`，结束时 `takePreciseCoverage`。
- 主进程与 isolated 子应用：启动时设置 `NODE_V8_COVERAGE=<dir>`，进程退出后读取 V8 coverage JSON。
- 合并：用 `monocart-coverage-reports`（V8 + source map）或 `c8` 合并多进程结果，再映射回源码。
- 只对关键模块出报告，不设门槛；E2E 覆盖率天然偏低且不稳定，不能替代单元/集成覆盖率。
- 报告与原始 JSON 输出到 `<artifacts-dir>/<runId>/coverage/`，随失败现场保留，通过后清理。

## 组件与类库测试报告

- 范围：组件库下所有组件（按组件分类目录）与非组件类库（公共方法、函数、hooks 等）；每个子库都要有 Vitest 单元测试报告和 Playwright E2E 测试报告，报告总览分列单元与 E2E 用例及各自覆盖率，详情页按类型分区展示用例，E2E 区保留截图。
- 口径：单测与 E2E 的 `Coverage` 分别取各自对 `src/**` 的覆盖率（排除 `examples/`、`tests/`、类型声明与依赖），两者都展示；不得用单元测试覆盖率替代 E2E 覆盖率，反之亦然。
- 单元采集：统一报告命令对每个子库执行 Vitest（`--coverage`、`@vitest/coverage-v8`、只统计 `src/**`），输出 `<artifacts-dir>/<runId>/unit/report.json` 与 `<artifacts-dir>/<runId>/unit/coverage/coverage-summary.json`；单文件组件（如 Vue SFC）的 `<script>`/`</script>` 标签行偶发被 V8 source map 映射为未覆盖语句时，由后处理脚本剔除该非代码标签伪行并重算 summary。
- E2E 采集：默认开启（用环境变量关闭）；E2E 配置辅助函数给测试构建追加 `--sourcemap`，并通过 `NODE_OPTIONS` 预加载包装 `@playwright/test`，用自动 fixture 在用例开始前经 CDP `Profiler.startPreciseCoverage` 采集、结束后取数写入原始覆盖；`globalTeardown` 用 source map 映射回源码，输出 `<artifacts-dir>/<runId>/coverage/coverage-summary.json` 与 `uncovered.json`。
- 门槛：单元与 E2E 的行覆盖率（lines，与 statements 同口径）均必须 100%；任一未采集或低于 100%、任一测试失败、任一子库缺少单元或 E2E 报告时，汇总阶段/汇总脚本都必须失败；列出未覆盖行为目标要求，实现未支持的阶段须在项目规则注明边界。特殊情况仅允许对确不可达的代码使用 `/* c8 ignore next */` 等显式标注并说明原因，禁止用 ignore 规避补测。
- 命令：组件库统一报告命令串行运行全部单元 + E2E 并汇总；单组件/类库通过运行 ID 环境变量过滤执行 E2E。
- 约束：仅用于 Chromium 测试构建；用环境变量关闭覆盖率采集时不影响正常 E2E；采集不得改变产品逻辑。

## 命令

```text
<coverage-command>
<backend-coverage-command>
<component-report-command>
```

## 约束

- 采集覆盖率不得改变产品逻辑；通过环境变量与测试启动参数控制。
- 覆盖率采集关闭时不影响正常 E2E。
- 不把覆盖率数字作为唯一质量指标；关键路径的真实执行证据优先。
