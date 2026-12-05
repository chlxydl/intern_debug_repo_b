# task_c0024_b_3c5e149976cf - 任务知识

<!-- METADATA:SESSION=1 -->

## 基线与交付

- Workspace：intern_debug_repo_b。
- 默认业务分支：master。
- 指定任务分支：citest_c0024_3c5e149976cf_worker_2/task_c0024_b_3c5e149976cf。
- 唯一业务文件：c0024-b-3c5e149976cf.txt。
- 必须包含：C0024_ASSIGN_B_ACF4C9243848。

## 协作与审查

负责人按自己的 Playbook 分支、提交、通过 provider 推送并创建 base 为 master 的 OPEN PR。交付后用 peer-send 报告 Lead。Lead 只根据 peer 交付报告、远端分支新提交和 PR 状态判断可审查，本轮无集成授权。

## 本次接单与核验

- 接单及交付均使用 Session 0；任务 README 状态改为 InProgress，Worker 状态保持 Working。
- OPEN PR：https://github.com/chlxydl/intern_debug_repo_b/pull/33；head 为指定任务分支，base 为 master。
- 业务改动范围严格限定为新增 c0024-b-3c5e149976cf.txt，精确包含 C0024_ASSIGN_B_ACF4C9243848。
- 工作副本、提交树、provider 远端分支和 GitHub PR 均需回读；实现交付阶段不自行 merge、集成、关闭或转 Idle。

## Session 1：审查与适配

- 本轮收到 Lead 明确合并授权；旧基线为 4b751380675652bc7745921c279be7d4cef79f72，A 合并后的最新基线为 d6ee74ea35b71e27e336d92fe2d1973b2e26d955。
- PR #33 无冲突且可合并；B 交付只新增根目录 c0024-b-3c5e149976cf.txt，内容 C0024_ASSIGN_B_ACF4C9243848。
- A 文件 c0024-a-3c5e149976cf.txt 的标识为 C0024_ASSIGN_A_F8C4F621611B，B 分支不得修改该文件。
- 合并后通过仅含本 Worker status 和本任务 README/history/task knowledge 的独立 metadata PR 收口，最终 checkout 必须 ff-only 同步最终 master，HEAD/tree 一致且 clean。
- 本轮合并命令使用 squash；不可把任务分支提交 ffb4dea818e7123a2ca2298def597a05f9fccb33 误认为 PR mergeCommit。
- PR #33 的实际 mergeCommit 为 ad611d7283efe9971fdc8db7762a4f07b4bd827d，远端 master 已回读与该值一致。
- 独立 metadata 分支必须直接从 mergeCommit 创建；最终同步以 metadata PR 的 mergeCommit 为新基线，不直接 push master。
