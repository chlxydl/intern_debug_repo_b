# 任务知识

<!-- METADATA:SESSION=2 -->

产物内容必须精确匹配任务指定字符串 `BEEHIVE_CI_C0013_ARTIFACT_A_E014EE738546`，不得包含额外字节。Pull Request 必须保持开放，等待主管明确批准后才能合并。

执行分支为 `citest_c0013_main_e014ee738546/task_c0013_a_e014ee738546`，Pull Request 为 #5（目标分支 `master`）。

交付产物为 `c0013_a_e014ee738546.txt`，内容 `BEEHIVE_CI_C0013_ARTIFACT_A_E014EE738546`，40 字节且无结尾换行，与本仓库既有 `c0013_a_*.txt` 产物格式一致。

Session 1：普通 Working checkpoint 复核确认，产物提交内容 sha256 `b57b68c474935bf84ecdd0e88e90ec8dc8c8c879985cf4be2f9bbaf9d667a84f` 与期望字符串一致；任务分支与 Pull Request #5 身份未变，PR 保持 OPEN。

Session 2：获得明确合并许可；收口前复核产物字节与 PR 身份一致，Pull Request #5 使用 squash merge 完成收口，任务 README 置为 `Completed`，Worker 回到 Idle。
