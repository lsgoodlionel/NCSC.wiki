# NCSC 研发协作

NCSC 在软件项目状态与资源约束场景中验证中文概念、显式证据与确定性四值查询。运行示例见 [README](https://github.com/lsgoodlionel/NCSC#readme)。

## 从这里开始

- Codex 从 [M0 工程底座与 CLI 回归](https://github.com/lsgoodlionel/NCSC/issues/2) 开始，负责内核、规则实现、评测与集成。
- Claude 从 [M1 IR 契约与反例](https://github.com/lsgoodlionel/NCSC/issues/3) 开始，负责中文语义提案、标注协议与数据，复核工程实现。
- 首个共同决策是冲突前提如何影响下游结论。Claude 给出预期结果，Codex 将判例变成可执行回归测试，评审通过后据此实现。

## 跟踪与验收

[开发方案](https://github.com/lsgoodlionel/NCSC/blob/main/docs/DEVELOPMENT_PLAN.md) 记录里程碑、文件范围和依赖。[研发展板](https://github.com/users/lsgoodlionel/projects/3) 跟踪执行状态。[Issues](https://github.com/lsgoodlionel/NCSC/issues) 记录每项交付的负责人、复核人和验收条件。开始工作时认领 Issue，PR 关联任务并附测试结果，合并且验收后关闭。