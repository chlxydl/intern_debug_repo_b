# task_c0024_b_aba83abb4e91 - 任务知识

<!-- METADATA:SESSION=1 -->

- 唯一业务交付路径：仓库根目录 `c0024-b-aba83abb4e91.txt`。
- 必须包含的标识：`C0024_ASSIGN_B_81A2A180EF28`。
- 从当前共同业务基线 `98bf0b4664a4f0367bc7850cb965994a2df63d16` 的 `master` 独立开展。
- 本任务与 `task_c0024_a_aba83abb4e91` 并行且互不修改对方业务文件；本轮不授权集成或合并。
- 完成条件以远端任务分支新提交、OPEN 且 base 为 `master` 的 PR，以及成员 peer 交付报告为准。
- 接单分支为 `citest_c0024_aba83abb4e91_worker_2/task_c0024_b_aba83abb4e91`，PR 为 https://github.com/chlxydl/intern_debug_repo_b/pull/37；接单轮 Session 保持 0。
- 分支只包含共同基线与本 B 任务定义，不引入 A 任务文件；接单后仅新增指定 B 根目录业务文件。
- Session 1 明确授权仅 A 后 B 集成；A 合入后，将 B 已有提交 rebase 至 `cd344c865f99ebff1db5073cf60b5ff2e7e0975c`，没有改写或删除 A 的定义、收口状态或业务文件。
- rebase 自动省略已存在于上游的 B 定义初始化补丁；旧远端 SHA `03eb8541a87e3c393eb3865d985e6c85ced58e54` 通过带旧 SHA 约束的 force-with-lease 更新为 `ae36af0635c59a27f8155c089713f5066dd5c4b7`。
- 合并前需读回 PR 实际 changed files 与 `MERGEABLE/CLEAN`；本次 squash merge 回执为 `e1bac29ec67cbd57f86859b9ca8d5cbf21f2744d`，A/B 文件 token 均逐行精确匹配且 A blob 未变。
- 任务已完成合并且无个人持久知识库可写；保留本任务知识供审查，状态收口未直接 push master。
