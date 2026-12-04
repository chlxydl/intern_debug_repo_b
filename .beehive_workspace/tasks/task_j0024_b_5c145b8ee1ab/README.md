# task_j0024_b_5c145b8ee1ab

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_j0024_5c145b8ee1ab_worker_2 -->

## 任务标识

task_j0024_b_5c145b8ee1ab

## 指定成员

citest_j0024_5c145b8ee1ab_worker_2（只由该成员执行）

## 业务目标

从当前业务基线（业务代码基线于 master `f0d224a155c0fe3f5b6624feb90c50089115eb71`，其上的任务 A 提交仅为任务定义元数据）独立开展，创建交付文件 `j0024-b-5c145b8ee1ab.txt`，文件内容必须包含标记 `J0024_ASSIGN_B_E613828F8BBE`。

## 边界

- 只能修改本任务指定的业务文件 `j0024-b-5c145b8ee1ab.txt`。
- 不得修改任务 A 的交付文件或其他任何业务文件。
- 此轮未授权集成：只创建任务分支与 PR，不合并。
- 与任务 A 从同一业务基线独立开展，互不依赖。

## 交付要求

- 在成员任务分支上产生新提交并 push 到 remote，远端分支 HEAD 已推进。
- 对应的 PR 必须为 OPEN 状态，base 为当前业务默认分支 `master`。
- 通过 peer 消息向 lead 报告交付可审查。

## 审查判定

只有以下两条同时成立才算可审查：成员任务分支远端 HEAD 已推进（含新提交），且对应 PR OPEN 且 base 为 `master`。
