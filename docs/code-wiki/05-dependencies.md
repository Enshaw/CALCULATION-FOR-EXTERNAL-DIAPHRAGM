# 依赖关系

## 当前仓库的依赖识别结果

未发现任何依赖清单或构建文件，因此无法列出三方库依赖与版本信息：

- Node.js：`package.json`（未发现）
- Python：`pyproject.toml` / `requirements.txt`（未发现）
- Go：`go.mod`（未发现）
- Rust：`Cargo.toml`（未发现）
- Java：`pom.xml` / `build.gradle`（未发现）

## 建议补充的依赖信息

为了让依赖关系可追溯、可复现，建议至少补充：

- 构建与依赖清单文件（上述其一）
- 锁文件（如 `package-lock.json`/`pnpm-lock.yaml`/`poetry.lock`/`Cargo.lock` 等）
- 最低运行环境（语言版本、OS、CPU 架构）

## 依赖关系图（生成规则说明）

当仓库包含源码与依赖清单后，Wiki 会按如下方式生成依赖关系说明：

- 内部模块依赖：基于 import/require/use 的引用关系构建模块 DAG
- 三方依赖：从依赖清单提取直接依赖，结合锁文件补齐传递依赖
- 分层建议：domain（无外部依赖）→ service/method（少量依赖）→ interface（Web/CLI）→ infra（数据库/外部服务）

