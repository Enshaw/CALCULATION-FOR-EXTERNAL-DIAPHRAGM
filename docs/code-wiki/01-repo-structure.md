# 仓库结构

## 当前目录树（已核验）

```
/workspace
├── LICENSE
└── README.md
```

## 推荐的代码组织（通用模板）

由于当前仓库缺少源码与构建系统文件，无法判断实际技术栈。以下为通用的组织建议，你可以按项目实际情况选用其一，并在落地后重新生成 Wiki：

### 单体应用（示例）

```
.
├── src/                    # 业务源码
├── tests/                  # 单元/集成测试
├── configs/                # 配置模板（不放密钥）
├── scripts/                # 构建/发布/数据脚本
├── docs/                   # 文档（含本 Wiki）
└── <build file>            # 构建与依赖清单（如 package.json / pyproject.toml / go.mod / Cargo.toml）
```

### 多包/多服务（示例）

```
.
├── apps/                   # 可运行应用（web、cli、worker 等）
├── packages/               # 可复用库（domain、utils、sdk 等）
├── infra/                  # 基础设施（docker、k8s、terraform 等）
├── docs/
└── <workspace config>       # monorepo 配置（如 pnpm-workspace.yaml、turbo.json 等）
```

## 入口文件的常见位置

补齐代码后，Wiki 会优先尝试从以下位置定位“入口/启动器”：

- Web 服务：`apps/*/main.*`、`apps/*/server.*`、`src/main.*`、`src/app.*`
- CLI：`src/cli.*`、`cmd/*`（Go 常见）、`bin/*`（Node 常见）
- Worker/Job：`src/worker.*`、`jobs/*`、`scripts/*`

