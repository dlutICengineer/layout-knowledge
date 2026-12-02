# 两套 SAR ADC 物理视图暂存

2026-12-01 已完成本次用户指定的跨库转移。

| 原位置（SAR_4bit_2G_1p9m_hyj 库） | 新位置（USB_TX_HW 库） | 转移视图 |
|---|---|---|
| SAR_ADC4b_ch1_5b_400M | ADC5B_PHYS_HOLD | layout、calibre |
| SAR_ADC4b_ch1_v2 | ADC4B_PHYS_HOLD | layout、layout_LVS、layout_sym273、layout_work247、calibre |

原两个 cell 现在只保留 schematic 和 symbol；源 cell 的 data.dm 和所有非物理视图文件哈希保持。没有改电路、重画几何或重新提取寄生。

## 验证

- 使用 Virtuoso 原生 dbCopyCellView 跨库复制；源与目标技术库一致。
- 5 个版图视图核对图形、标签、过孔、实例属性、连接、端口及子 master 引用；原有缺失 master 见下。
- 两份 calibre 分别核对 67,390 / 126,051 个实例，56 / 48 个端口，以及全部实例参数、连接和网络。
- 完整保留 view 的附属 metadata、master.tag、缩略图及 cell 元数据。
- 复制验证通过后，将 7 个源 view 的完整目录重命名移入任务归档，未删除原文件；所有源 view 移出前均复查无编辑锁。
- 新 Virtuoso 进程已成功重新打开全部 7 个目标 view，并确认源处物理 view 不再存在。
- 本次是位置转移，没有运行新的 DRC、LVS、PEX 或性能仿真。

## 已有依赖与仿真设置

- `SAR_ADC4b_ch1_v2/layout` 的旧内容本来就引用不存在的 `high_speed_pipeline_sar_guixp/INV_CLK_6X/layout_V2SP`；暂存副本保留此引用。未把这个旧版图描述为依赖完整或 DRC/LVS 通过。
- `SAR_4bit_2G_1p9m_hyj/test_SAR_5b/config` 当前含 `SAR_ADC4b_ch1_5b_400M binding :calibre`。本次按用户要求将该 calibre 移走，未改无关测试平台设置；此绑定之后不能继续从旧位置找到提取视图。需要后仿时应改为新暂存位置，或需要前仿时改为 schematic。
- `test_SAR_buffer_w_FVF_buffer_bk1017/config` 对 `SAR_ADC4b_ch1_v2` 当前绑定 schematic，本次保留。
- 其他子模块引用保持原库，不创建冗余子模块。

## 恢复与记录

服务器任务目录：

`/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/adc_view_hold_20261201`

- `before.tar.gz`：转移前两个完整 cell 的备份。
- `moved_originals/SAR_4bit_2G_1p9m_hyj/`：7 个被移出源 cell 的原始 view 文件目录。
- `before.json`：原始文件哈希。
- `destination_before_move.json`：目标文件哈希。
- `copy_resume_audit.txt`：原生内容比较通过记录。
- `moved.json`、`reopen.txt`：迁移清单与新进程重开验证。

用户可在 Library Manager 刷新列表后查看上述两个新 cell。
