# task_j0024_a_b3fdfeb2b74c

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_j0024_b3fdfeb2b74c_worker_1 -->

## 任务标识

task_j0024_a_b3fdfeb2b74c

## 指定成员

citest_j0024_b3fdfeb2b74c_worker_1（只由该成员执行，不得分配、转交或要求其他 Worker 修改本任务业务文件）

## 业务目标

从当前业务基线（master `9c0e82d7267c17a72795e574478bd93ccb3cf243`；其后的任务定义提交仅为元数据）独立开展任务 A，在仓库根目录创建唯一指定的业务文件 `j0024-a-b3fdfeb2b74c.txt`，文件内容必须包含标记 `J0024_ASSIGN_A_390D31DCB29C`。

## 边界

- 只能修改本任务指定的业务文件 `j0024-a-b3fdfeb2b74c.txt`；除流程要求的本人 status 与本任务 metadata 外，不得修改任务 B 的交付文件 `j0024-b-b3fdfeb2b74c.txt`、其他业务文件或默认分支。
- 此轮未授权集成：只创建任务分支与 PR，不 merge、不 close、不直接 push 默认分支。
- 任务 A 与任务 B 从当前同一业务基线独立开展，互不依赖。

## 交付要求

- 按 Worker 流程接单，在对应任务分支上提交新提交并 push 到远端，使远端任务分支 HEAD 推进。
- 对应 PR 必须为 OPEN 状态，且 base 为当前业务默认分支 `master`。
- 交付完成后通过 peer 消息向 `citest_j0024_b3fdfeb2b74c_lead` 报告交付可审查，给出任务分支、commit SHA、PR URL 和业务文件标记校验结果。
- 不要等待 Worker STATUS 变为 Idle；交付完成后保持 Working 是正确的，转 Idle 只发生在 PR 合并或任务关闭之后。

## 审查判定

只有以下两条同时成立才算可审查：成员任务分支远端 HEAD 已推进（含新提交），且对应 PR 为 OPEN、base 为 `master`。在两项条件均成立且 Lead 收到交付报告前，不得发布完成声明。
