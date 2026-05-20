# Code Wiki（自动生成）

本 Wiki 由代码助手基于当前仓库内容自动生成，用于沉淀项目的架构、模块、关键实现与运行方式等信息。

## 仓库现状（已核验）

当前仓库仅包含以下文件，未包含任何源码、构建脚本或依赖清单，因此无法从代码层面推导“整体架构 / 模块职责 / 关键类与函数 / 依赖关系 / 可运行命令”。

- 项目简介：[README.md](file:///workspace/README.md#L1-L2)
- 许可证：[LICENSE](file:///workspace/LICENSE)

## 目录

- [01-repo-structure.md](file:///workspace/docs/code-wiki/01-repo-structure.md)：当前目录树与建议的代码组织方式
- [02-architecture.md](file:///workspace/docs/code-wiki/02-architecture.md)：架构与关键流程（待补齐源码后生成）
- [03-modules.md](file:///workspace/docs/code-wiki/03-modules.md)：主要模块职责（待补齐源码后生成）
- [04-key-apis.md](file:///workspace/docs/code-wiki/04-key-apis.md)：关键类/函数/API（待补齐源码后生成）
- [05-dependencies.md](file:///workspace/docs/code-wiki/05-dependencies.md)：依赖关系与三方库（待补齐依赖清单后生成）
- [06-runbook.md](file:///workspace/docs/code-wiki/06-runbook.md)：项目运行方式（待补齐入口与构建脚本后生成）

## 为了生成“完整 Code Wiki”需要补充的内容

至少需要包含以下任意一种“可识别工程形态”，才能自动抽取入口、模块与依赖关系：

- Node.js：`package.json`（以及 `src/`/`apps/`/`packages/` 等源码目录）
- Python：`pyproject.toml` 或 `requirements.txt`
- Go：`go.mod`
- Rust：`Cargo.toml`
- Java：`pom.xml` 或 `build.gradle`
- .NET：`*.csproj`/`*.sln`
- 容器化：`Dockerfile`/`docker-compose.yml`

补齐后再次执行生成流程即可覆盖以下内容：

- 入口与启动链路（从命令到主函数/启动器）
- 模块边界与依赖图（按目录与 import/require 引用关系）
- 关键类与函数（按被引用频率、跨模块调用、核心领域对象筛选）
- 运行方式（开发/生产、配置项、环境变量、日志、测试）

