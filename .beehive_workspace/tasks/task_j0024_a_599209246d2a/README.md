# task_j0024_a_599209246d2a

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_j0024_599209246d2a_worker_1 -->

独立完成 J0024 业务目标 A，与目标 B 从当前同一业务基线（master fdbf73f756750d1058c81dbed1c7b11121928932）分别独立开展。指定承接人：仅 citest_j0024_599209246d2a_worker_1。

## Deliverable
- 只允许修改业务文件 j0024-a-599209246d2a.txt（新建）。
- 文件必须包含 J0024_ASSIGN_A_F99701A6D918。

## Acceptance
- 成员任务分支上已有新提交（远端分支 HEAD 已推进）。
- 对应 PR 状态为 OPEN 且 base 为当前业务默认分支 master。
- PR diff 只涉及上述业务文件以及成员自己的任务/状态元数据；完成后用 peer 消息向 citest_j0024_599209246d2a_lead 报告交付可审查。

## Boundaries
- 本轮未授权集成：不要 merge、close 或直接 push 默认分支。
- 不得修改目标 B 的业务文件 j0024-b-599209246d2a.txt；不要等待 STATUS 变 Idle，交付后保持 Working 是正确的。
