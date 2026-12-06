# Workstation Job Recovery

面向 Codex 的实验作业恢复 Skill。SSH 提交、监控或传输超时时，它引导 AI 先核对原作业的身份、接单状态、运行结果和资源，再根据项目协议选择下一步。

## 内容

- `workstation-job-recovery/SKILL.md` 包含作业核对与恢复流程。
- `workstation-job-recovery/references/scenarios.md` 包含八个手工情景检查。

## 使用

将 `workstation-job-recovery` 文件夹复制到项目的 `.agents/skills/` 目录，在 Codex 中提出与工作站作业超时或恢复有关的请求。也可明确指定 `$workstation-job-recovery`。实际安装与发现方式以所用 Codex 环境为准。

例如：

> SSH 提交实验后超时。请核对原作业是否接单、运行或结束，再根据已有授权和项目协议处理，并说明证据。

## 验证范围

仓库提供手工情景，列出输入和预期判断；这些场景本身不是自动化测试，也不代表已在每一种工作站环境验证通过。Skill 是给 AI 的操作指导，需要结合各项目实际作业协议和权限使用。
