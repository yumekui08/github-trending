tag: v1.4.3
name: v1.4.3
published_at: 2026-12-09T21:43:54Z
prerelease: False

### 清理技能安装目录并统一测试与发版打包结构

• 将 `neat-freak` 的评测与假项目样本移至仓库根目录 `tests/evals/neat-freak/`，将 `agent-cast` 的测试与静态校验移至根目录 `tests/`，用户安装技能或下载独立压缩包时不再附带开发测试与评测假文件。
• 删除 `agent-cast` 中与仓库根目录重复的 `LICENSE` 与 `.gitignore`，并同步修正协议链接。
• 完整技能集压缩包通过 `.gitattributes` 自动排除维护文档、脚本与测试目录；补充防复发自动检查并移除校验脚本中的本机路径残留。
• 其余技能核心行为与 `aihot` 官方镜像内容不变。

附件包含完整技能集、七个独立技能包和 SHA256 校验文件。