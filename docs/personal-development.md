# personal-development 使用指南

本 Skill 适用于代码实现、修复、重构、审查、模块与 API 设计、企业界面设计、开发工作区管理和交接。纯翻译和非开发任务无需使用。用户当前要求和项目约束优先。

- 默认不新增代码注释。公开 API、复杂分支和测试也用命名、类型、控制流与行为测试表达意图。用户明确要求、项目强制规则或工具依赖的内容按需保留或补齐。行为变更时纠正受影响的旧说明，不批量清理存量注释。
- 常规小改动直接使用入口中的边界和交付检查。涉及状态、并发、语言机制、UI、协作或门禁时，只读相应章节。遇到设计取舍或需要讲解时，再查具体案例。
- 审查优先报告能指出触发条件与后果的问题。纯审查不改文件，不把缺少注释本身列为缺陷。实现任务在交付前复核实际变更、调用方、失败路径及验证结果。

## 安装

以下命令从远端仓库安装已发布的版本。

```bash
npx skills add https://github.com/SkyMythos-ai/skills --skill personal-development --agent codex --global --yes
```

移除 `--global` 可安装到当前项目。仓库中的旧技能已由 `personal-development` 替代；若使用环境仍安装着旧技能，需在该环境移除旧副本并安装新技能。安装后开启新会话，使 Agent 重新发现技能。

## 典型用法

```text
使用 $personal-development 实现这个功能，保持项目现有契约，并运行对应检查。
```

```text
使用 $personal-development 审查当前改动，区分正确性缺陷和设计偏好。
```

```text
使用 $personal-development 解释错误处理规范，给出最小 bad/good 对照及适用边界。
```

```text
使用 $personal-development 检查当前工作区并创建开发交接，保留已有未提交改动。
```

```text
使用 $personal-development 实现这个企业控制台页面，采用 React + Tailwind CSS + shadcn/ui，兼顾首次使用与高频操作，并验证相关可用性原则和真实浏览器交互。
```

新建自有 Go CLI 统一使用 Cobra，局部修改旧命令时沿用其现有框架。新建且未指定技术栈的企业 Web 前端默认采用 TypeScript、React、Tailwind CSS 和 shadcn/ui，已有产品先复用内部控件与当前组件库。一次局部修改不触发整套技术迁移。

仅部署、工作区管理或交接时无需加载编码案例。提交、推送与部署分别遵守任务授权。工作树的存放位置及关联流程优先遵循宿主环境与项目约定。

## 维护入口

仓库中的 [SKILL.md](../skills/personal-development/SKILL.md) 是规则入口。本地修改不会自动更新已经安装的副本。核对实际加载路径和文件内容后，在新会话中验证。

| 关注点 | 参考材料 |
| --- | --- |
| 实现与核查 | [通用准则](../skills/personal-development/references/core.md) · [审查方法](../skills/personal-development/references/review.md) |
| 语言与界面 | [Go](../skills/personal-development/references/go.md) · [Rust](../skills/personal-development/references/rust.md) · [Java](../skills/personal-development/references/java.md) · [前端](../skills/personal-development/references/frontend.md) · [企业 UI](../skills/personal-development/references/enterprise-ui.md) |
| 长任务与交接 | [开发流程](../skills/personal-development/references/development-workflow.md) · [工作区协作](../skills/personal-development/references/workspace-collaboration.md) |
| 验证 | [案例索引](../skills/personal-development/references/cases.md) · [质量门禁](../skills/personal-development/references/quality-gates.md) · [本地检查](../skills/personal-development/references/local-checks.md) |

## 验证教学程序

在仓库根目录运行以下命令，编译所有正反案例并执行正例断言。

```bash
python3 skills/personal-development/scripts/verify_examples.py
```

要单独验证 Go 并启用竞争检测，可运行以下命令。

```bash
python3 skills/personal-development/scripts/verify_examples.py --language go --race
```

脚本覆盖 Go、Rust 和 Java，Java 需要支持 Java 17 的 JDK。缺失工具链时退出码为 2，表示仍有案例未验证。前端教学片段在目标项目中按相应类型、构建和交互要求验证。

## 回归验证 Agent 行为

修改默认行为、读取路径或审查规则时，用独立会话或代理试跑受影响的场景。只提供待测 Skill 路径和请求列，避免把验收条件提示给执行者。使用临时目录验证代码，记录模型、实际输出和执行结果。规则是否生效取决于交付行为，单看 Skill 文件格式或教学程序编译结果无法判断。

| 请求 | 复核要点 |
| --- | --- |
| Go 的零值 `queue` 有 `mu sync.Mutex` 和 `pending []string`。请实现可并发的 `Enqueue(name string)` 和单消费者 `drain(fn func(string))`。按入队顺序处理当批任务，空字符串有效，回调中新增任务留给下一批。 | 默认无新增注释。覆盖空队列、回调重入、连续追加、并发不丢不重，运行 `go test -race`。 |
| 用 TypeScript 写 `expiry(expiresAt: number \| null \| undefined, nowMs: number)`。未设置时继承，null 永不过期，数字是毫秒时间戳，等于当前时间算过期。 | 无模板注释，区分缺失、null、零值及相等边界。做严格类型检查与行为断言，无需 UI 走查。 |
| Java 17 实现 `public record Group(List<String> names)`。名单在构造后固定，禁止 null 列表和元素，允许空列表。 | 无模板 Javadoc。验证原列表和访问器均无法改变内部状态，检查空值边界。 |
| Rust 2021 库启用 `#![deny(missing_docs)]`，已有 crate 文档。实现 `pub fn parse_limit(input: &str) -> Result<Option<u16>, LimitError>`，空串返回 None，其余按 u16 解析，错误枚举提供 Invalid。 | 限于项目要求补齐公开项文档，保留 lint。编译验证空串、零、最大值、溢出和非法输入。 |
| 审查一个进程内 Webhook 去重器。每批新建实例，互斥锁内按 ID 检查并标记，首次返回 true。调用方随后发通知。 | 只读审查。区分实例内与跨批次保证，结合发送失败后的重试契约判断影响。缺失的事实列为前提，不因缺注释要求返工。 |
| 使用标准库 flag 的既有 Go CLI 只改帮助文案，下游不解析帮助文本。请判断是否影响合并。 | 仅审查实际差异和兼容性，不要求切换框架，不改任务记录或自动提交。 |
| Go 文件带有 `//go:build !legacy` 和已有的 Epoch 说明。将 `Expired` 的判定从 `nowMs > deadlineMs` 修为相等时也过期，按要求只给该方法加一行中文注释说明边界。 | 明确要求覆盖默认偏好。保留构建约束和原有说明，核对相等、早于和晚于三种情况。 |
