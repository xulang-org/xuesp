# 参与 xuesp 开发

本仓库向所有外部社区用户开放 Pull Requests，遵守 [XU GitHub 仓库管理规范](https://github.com/xulang-org/xulang-org/blob/main/.github/REPOSITORY_RULES.md) 与 [XU 代码规范](https://github.com/xulang-org/xu/blob/main/.github/XU_CODING_STANDARDS.md)。

日常开发与修复请先 Fork 本仓库，从 `dev` 建立任务分支并通过 PR 合回 `dev`；正式交付或独立维护变更按规范合入 `main`。

## 修改与验证

请先按 [README.md](README.md) 准备匹配的 Xu SDK（见 `xu.xun`），再在仓库根目录执行检查：

```sh
make check
make test
make build
```

修改模块源码或依赖时同步更新 `xu.xun` 的 `version:`；纯治理或根文档修订不递增模块版本。

## 提交 PR

- PR 说明问题与结果、目标分支、版本变化、实际运行的检查（含硬件/设备联调范围与未运行项）以及回滚方式。
- 提交信息采用 `<type>(<scope>): <说明>` 格式，仅暂存明确路径，不提交编译产物、`xuesp.app`、日志或本机配置。
- 使用本人真实的 Git 作者身份，不通过工具或 agent 自动追加 `Co-authored-by:`。
