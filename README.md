# Lab4-2024113155

开源软件开发实践 Lab4 —— GitHub Actions CI 实践。

- 学号：2024113155
- 姓名：秦源
- GitHub：https://github.com/qinyyyuan

## 项目说明

本仓库由 Lab2 中调试通过的 `Solution6.java`（LeetCode 1452 收藏清单）及其单元测试
`L2024113155_6_Test.java` 迁移而来，使用 Maven 管理依赖并引入 JUnit 5，
配合 `.github/workflows/tests.yml` 实现 push 后自动执行 `mvn test`。

## 目录结构

```
Lab4-2024113155/
├── .github/workflows/tests.yml        # GitHub Actions 工作流
├── pom.xml                            # Maven 配置（JUnit 5）
├── src/main/java/Solution6.java       # 被测程序
├── src/test/java/L2024113155_6_Test.java  # 单元测试（8 个用例）
└── README.md
```

## 本地运行

```bash
mvn -B test
```

## Jenkins CI

本仓库的 `dev` 分支同时接入 Jenkins Freestyle 任务：Poll SCM 每 3 分钟检查一次变更，
检出后执行 Maven 测试，并由 GitHub CLI 自动创建 `dev → main` 的 Pull Request。
