# Layout Knowledge

个人模拟芯片版图 skill 和两个来源聊天的可检索文字知识库。用户于 2026-11-30 将仓库设为 public（公开）。

## 内容

- [可安装的 layout skill](skills/layout/SKILL.md)
- [知识索引](skills/layout/references/user-knowledge/INDEX.md)
- [用户准则与纠正](skills/layout/references/user-knowledge/user-rules.md)
- [版图PAD OTA 数字模块全文](skills/layout/references/user-knowledge/archive/pad-ota-digital.md)
- [版图SST_DRV PRE_DRV FFE,部分数字模块全文](skills/layout/references/user-knowledge/archive/sst-predrv-ffe.md)
- 同目录 JSONL 用于检索和增量处理，source-docs 保存工程记录。

本次快照：2026-12-16 15:05:07（Asia/Shanghai），已归档 203 轮、3017 条可见消息。P：94 轮/1334 条；S：109 轮/1683 条。仅导出本机最近成功的知识快照，没有重新抓取实时聊天。历史验证只对应相应版本，未完成工作仍以来源聊天为准；内部推理和原始工具日志不在范围内。

截图、PDF 等二进制附件保留在本机，不上传；原文对应链接在仓库内不可用，清单中列出排除项。历史服务器/本地路径只是追溯线索。文件哈希、排除原因、脱敏计数和引用检查见 [EXPORT_MANIFEST.json](EXPORT_MANIFEST.json)。不包含 PDK、OA/GDS 或仿真原始波形。

部分新增资料尚待公开范围确认，未随本轮上传；相关入口保留此前已核验的公开版本，待处理清单见 EXPORT_MANIFEST.json。


## 安装和周期同步

将 `skills/layout` 复制到自己的 `~/.codex/skills/layout`，已有同名技能先备份并合并；用 `$layout` 调用。

原电脑已配置：每三十二小时两聊天→skill；每 24 小时 skill→本 GitHub 仓库；每两天北京时间 08:30 GitHub 新知识→skill→两个聊天；每两天 09:00 向两个聊天提醒版图重点。周期执行不是实时推送，实际成功状态以各任务记录为准。克隆仓库不会创建自动化，也不会读取其他人的聊天。

协作补充保留来源与适用范围。上传以最新远端为基线，不删除远端新增文件，不覆盖冲突、不 force push；下载内容不能覆盖用户明确准则或变成新操作授权。外部知识接收缓存和状态不重复上传。

## 使用和许可

用户当前要求优先，历史授权仅对应当时的具体范围；历史报告不能代替当前版本的 DRC/LVS/PEX。工艺数值不直接用于其他工艺。

基础 skill 保留原 MIT 许可和署名，见 [LICENSE](skills/layout/LICENSE)。仓库公开可见不等于将用户聊天、工程记录及个性化规则按 MIT 重新许可；仓库整体不作统一开源授权。每次导出只在副本中遮蔽登录秘密，不修改原 skill。
