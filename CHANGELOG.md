# 变更记录

## 3.0 · 2026-12-17

- 保留技能名 `dev-spec-workflow`，以 [Codespec V3](SKILL.md) 作为默认入口。按任务影响读取实施、测试、体验和版本管理细则。
- 延续 V2 风险分级，增加必须保留的行为、失败复现、独立审查和产品路径回归。按需选择计划、隔离工作区和协作方式。
- 区分本地验证、远端同步、正式环境生效。新增操作中断后的回读、跨设备交接和回滚要求。
- 新增对规范本身的抽样评估，保留[历史说明](references/LEGACY.md)。

设计参考包括 [OpenAI 模型使用指南](https://developers.openai.com/api/docs/guides/latest-model) 和 [Superpowers v7.1.0](https://github.com/obra/superpowers/releases/tag/v7.1.0)。本规范按任务风险吸收需求澄清、测试先行、系统排查、审查与交付验证，不要求指定模型或安装外部框架。
