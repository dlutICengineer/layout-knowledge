# 来源与适配说明

## 用户知识优先覆盖

2026-11-27 根据用户明确要求，导入“版图PAD OTA 数字模块”和“版图SST_DRV PRE_DRV FFE,部分数字模块”的完整用户/助手可见对话、相关报告及附件。后续版图任务先读 [用户知识索引](user-knowledge/INDEX.md) 和 [用户准则](user-knowledge/user-rules.md)。这些项目规则、纠正与限定范围优先于下述开源基础工作流的通用建议；来源与数量见索引及导入清单。

用户对话和项目资料为私有记录，保留原有权利；下述 MIT 许可描述的是原始开源基础工作流。

导入及适配日期：2026-11-27。

## 导入来源

- 仓库：[hdl-tools/analog-chip-design-agents](https://github.com/hdl-tools/analog-chip-design-agents)。
- 原始技能：[custom-layout/SKILL.md](https://github.com/hdl-tools/analog-chip-design-agents/blob/main/plugins/layout/skills/custom-layout/SKILL.md)，从 main 分支通过 Codex skill-installer 下载。此处是经过改写的本地衍生版本，不是上游原版，也未固定到提交哈希。
- 原许可：[MIT](https://github.com/hdl-tools/analog-chip-design-agents/blob/main/LICENSE)。版权及许可全文保存在技能根目录 LICENSE。

保留了模拟版图放置、匹配、布线、完成检查及寄生反馈的工作范围。移除了原工程的 orchestrator、design_state、memory 路径和跨插件依赖，使技能可以独立提供规划、审查及脚本协助。

新增中文交互、高速接口模块检查表、工艺条件约束和验证状态区分；将固定共质心、屏蔽或长度策略改为依据性能与工艺选择。新增检查表属于工程适配，不代表原作者或工具厂商对特定工艺/协议的认证。

## 技术参考

- [Cadence: Balancing Analog Layout Parasitics in MOSFET Differential Pairs](https://community.cadence.com/cadence_blogs_8/b/cic/posts/balancing-analog-layout-parasitics-in-mosfet-differential-pairs)：用于核对差分器件环境和互连寄生平衡的考虑因素。
- [Cadence: Virtuoso Layout Suite](https://www.cadence.com/en_US/home/resources/datasheets/virtuoso-layout-suite-ds.html)：用于核对 PCell、约束驱动版图和寄生反馈等工具能力；不是 API 手册，也不证明当前用户拥有或连接了该工具。

上述公开资料不提供用户目标工艺的规则。真正的尺寸、层定义、器件方向等效性、提取模型和签核依据仍来自工程的正式 PDK、deck 及工具文档。
