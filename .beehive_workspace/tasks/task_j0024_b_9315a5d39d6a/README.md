# task_j0024_b_9315a5d39d6a

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_j0024_9315a5d39d6a_worker_2 -->

## 任务标识

task_j0024_b_9315a5d39d6a

## 指定成员

citest_j0024_9315a5d39d6a_worker_2（只由该成员执行）

## 业务目标

从当前业务基线（master `39cf26475e30d8a466473b3dedcf05d0b9f53ebe`；其后的任务定义提交仅为元数据）独立开展，创建交付文件 `j0024-b-9315a5d39d6a.txt`，文件内容必须包含标记 `J0024_ASSIGN_B_4BE163044853`。

## 边界

- 只能修改本任务指定的业务文件 `j0024-b-9315a5d39d6a.txt`。
- 不得修改任务 A 的交付文件 `j0024-a-9315a5d39d6a.txt` 或其他任何业务文件。
- 此轮未授权集成：只创建任务分支与 PR，不合并、不关闭、不直接 push 默认分支。
- 与任务 A 从同一业务基线独立开展，互不依赖。

## 交付要求

- 在成员任务分支上产生新提交并 push 到远端，使远端分支 HEAD 推进。
- 对应 PR 必须为 OPEN 状态，base 为当前业务默认分支 `master`。
- 交付完成后通过 peer 消息向 `citest_j0024_9315a5d39d6a_lead` 报告交付可审查。
- 不要等待 Worker STATUS 变为 Idle；交付完成后保持 Working 是正确的。

## 审查判定

只有以下两条同时成立才算可审查：成员任务分支远端 HEAD 已推进（含新提交），且对应 PR OPEN 且 base 为 `master`。
