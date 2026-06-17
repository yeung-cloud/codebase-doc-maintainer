# Codebase Doc Maintainer Skill

一个用于约束 AI 在修改代码时同步维护中文代码文档的 Codex/Agent skill。

这个 skill 的目标很直接：代码库只要被 AI 改过，不管是业务代码、测试、配置、依赖、脚本还是构建文件，都必须同步记录到中文项目文档里，让后来的人能快速理解项目结构和每次改动的影响。

## 语言约定

- `SKILL.md` 使用英文编写，方便更多 Agent/Codex 环境识别和复用。
- `README.md` 使用中文编写，方便中文团队在 GitHub 上阅读和维护。
- `examples/CODEBASE_DOC.md` 是中文项目文档模板，因为该 skill 的目标输出是中文代码文档。

## 适用场景

- AI 正在实现新功能、修复 bug、重构代码或调整配置
- 项目需要持续维护中文架构文档、代码说明或变更记录
- 团队希望每次代码改动都留下“为什么改、改了哪里、影响什么、如何验证”的记录
- 代码库经常由 AI 协作修改，需要降低上下文丢失和重复摸索成本

## 仓库结构

```text
.
├── SKILL.md
├── README.md
└── examples/
    └── CODEBASE_DOC.md
```

## 安装方式

把本仓库放到支持 skills 的 Agent/Codex skills 目录中，并确保目录名稳定，例如：

```bash
~/.agents/skills/codebase-doc-maintainer/
```

或在 Codex 环境中把该目录作为一个本地 skill 使用。核心文件是 `SKILL.md`，其中的 frontmatter 会告诉 Agent 在什么场景下触发这个 skill。

## 使用方式

安装后，在涉及代码编辑的任务中让 AI 使用该 skill，例如：

```text
请修复这个接口的鉴权问题，并使用 codebase-doc-maintainer 维护中文代码文档。
```

也可以把它作为团队约定写入项目级 `AGENTS.md`：

```markdown
任何 AI 对代码进行新增、修改、删除、调试、重构、配置或依赖调整时，必须使用 `codebase-doc-maintainer`，并同步更新中文代码文档。
```

## 推荐文档位置

优先使用项目已有文档：

- `docs/CODEBASE_DOC.md`
- `docs/ARCHITECTURE.md`
- `CODEBASE_DOC.md`
- `README.md` 中专门说明代码结构的章节

如果没有现成文档，默认创建：

```text
docs/CODEBASE_DOC.md
```

如果项目不希望创建 `docs/` 目录，则使用：

```text
CODEBASE_DOC.md
```

## 推荐文档内容

中文代码文档建议至少包含：

- 项目总览
- 模块索引
- 关键流程
- 配置与环境变量
- 依赖与外部服务
- 运行、构建与测试命令
- 变更记录

可以参考 [examples/CODEBASE_DOC.md](examples/CODEBASE_DOC.md)。

## 每次变更必须记录

每次 AI 修改代码后，文档中的“变更记录”至少要写清楚：

- 日期
- 变更摘要
- 涉及文件
- 影响范围
- 验证情况

示例：

```markdown
### 2026-06-17 - 修复登录接口鉴权校验

- 变更摘要：在登录流程中补充 token 过期判断，避免过期 token 继续访问用户接口。
- 涉及文件：`src/auth/session.ts`、`tests/auth/session.test.ts`
- 影响范围：登录态校验逻辑发生变化；过期 token 会返回 401。
- 验证情况：`npm test tests/auth/session.test.ts` 通过。
```

## 维护规范

- `SKILL.md` 是 Agent 执行规则，修改时要保持触发描述清晰。
- README 面向 GitHub 读者，说明用途、安装和使用方法。
- 示例文档只作为模板，不绑定具体项目。
- 不要把一次性项目背景写进 skill；skill 应该适用于多个代码库。
- 如果新增规则，优先说明“什么时候触发”和“为什么必须这样做”。

## 发布到 GitHub 前检查

发布前建议检查：

```bash
test -f SKILL.md
test -f README.md
test -f examples/CODEBASE_DOC.md
```

同时确认：

- `SKILL.md` frontmatter 包含 `name` 和 `description`
- `description` 描述触发条件，而不是一次性任务总结
- README 中的安装路径和示例符合你的实际使用方式
- 需要开源时，补充合适的 `LICENSE`
