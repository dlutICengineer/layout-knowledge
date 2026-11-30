# Layout Knowledge

个人模拟芯片版图 skill 和两个来源聊天的可检索文字知识库。建议仅保存在私有仓库。

## 内容

- [可安装的 layout skill](skills/layout/SKILL.md)
- [知识索引](skills/layout/references/user-knowledge/INDEX.md)
- [用户准则与纠正](skills/layout/references/user-knowledge/user-rules.md)
- [版图PAD OTA 数字模块全文](skills/layout/references/user-knowledge/archive/pad-ota-digital.md)
- [版图SST_DRV PRE_DRV FFE,部分数字模块全文](skills/layout/references/user-knowledge/archive/sst-predrv-ffe.md)
- 同目录 JSONL 用于检索和后续增量处理，source-docs 保存工程记录。

导出于 2026-11-30（Asia/Shanghai），包含本地已归档的 77 轮、1363 条可见消息。未重新抓取实时聊天；正在进行的工作仍以来源聊天为准。原始工具日志及内部推理不在归档范围内。

截图、PDF 等二进制附件仍保留在本机，此版没有上传；对应引用可能无法在 GitHub 打开。历史交付中的服务器/本地文件路径只是追溯线索，不代表文件包含在仓库内。排除项、脱敏计数与文件哈希见 EXPORT_MANIFEST.json。

## 安装

将 `skills/layout` 整个目录复制到自己的 `~/.codex/skills/layout`。已有同名 skill 时先备份，再决定是否合并或替换。新聊天可用 `$layout` 调用。

知识库中的自动同步说明属于原电脑的历史配置。克隆仓库不会创建自动化，也不会自动读取其他人的聊天或推送到 GitHub。后续同步需另行配置。

## 使用和许可

用户当前要求优先，历史授权仅对应当时的具体范围。历史验证报告不能代替当前版本的 DRC/LVS/PEX。不得把片上工艺数值当成其他工艺的通用规则。

基础 skill 保留其原 MIT 许可和署名，见 `skills/layout/LICENSE`。用户聊天、附件引用、工程记录及个性化规则不因此获得 MIT 许可，不授权公开传播或用于第三方项目。仓库整体不作统一开源授权。

本次导出自动遮蔽了常见凭据格式，未改变原 skill。自动检测不保证排除所有私密工程信息，因此默认采用私有仓库；没有加入 PDK、OA/GDS 数据库或仿真原始波形。
