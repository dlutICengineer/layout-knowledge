# CW/BM50 迁移、清理与面积实测

本轮迁移及清理已完成；父版图仍是待集成布线的草稿，面积缩小目标 50% 尚未达到。

## 查看位置

父版图：`USB_TX_HW/back_monitor_5bit_adc_lvt_replica_line/layout_DRAFT50`。
ADC 实例：`SAR_4bit_2G_1p9m_hyj/SAR_ADC_5B_POST_SIM/layout`（m=9）。按用户确认，仅替换版图实例；父原理图及 symbol 的 OA 哈希保持不变，采样电路由用户随后调整。

| 电路 | 保留的正式 view | 验证依据 |
|---|---|---|
| USB_TX_HW/CP_idea_5b_counter | layout | [ch32_counter_counter](145_ch32_counter_counter_validation.json) |
| USB_TX_HW/CP_idea_5b_counter_COMPACT | layout_LVS | [ch32_compact_counter](146_ch32_compact_counter_validation.json) |
| USB_TX_HW/testwindow_switch_COMPACT | layout_LVS | [ch32_compact_window](147_ch32_compact_window_validation.json) |
| USB_TX_HW/delay_passive_100p_gjy | layout_LVS | [ch11_delays_svt](148_ch11_delays_svt_validation.json) |
| USB_TX_HW/delay_passive_ulvt_pvt | layout_LVS | [ch11_delays_ulvt](149_ch11_delays_ulvt_validation.json) |
| USB_TX_HW/backmonitor_clk_sample | layout_LVS | [wc71_delivered_clock](150_wc71_delivered_clock_validation.json) |
| USB_TX_HW/testwindow_switch | layout_LVS | [wc71_delivered_window](151_wc71_delivered_window_validation.json) |

表中 7 个版本均为 LVS 正确、几何 DRC 0、ERC 0。counter/COMPACT 为本轮最终修复后检查；clock/window 正式版未改，沿用其已验证报告。原生 2724 项 DRC 与 35 项 ERC 均运行，未关闭规则。两条工艺提示 `IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1`、`DIODMY_L:WARNING` 保留，LVS 的等价节点匹配提示及运行日志诊断可在对应报告中追溯。

## 面积

- 比较对象：上述父版图全部物理图形的外包络，不只比较 prBoundary。
- 原面积：3178.56 µm²；当前：44.86 × 60.595 µm = 2718.2917 µm²，减少 **14.48%**。
- 145 个实例、76 个端口；模块与端口边界最小间隔 0.15 µm。ADC 与两路外置采样块保持相邻。
- 保留现有子模块外框时，外框面积和为 2598.6182 µm²，已占父外包络的 95.60%。最后又尝试 438 组排布，未发现更小且保持采样组相邻的结果。这个外框面积和不是器件级压缩的极限；进一步大幅缩小必须改子模块内部边界/guard/布线。
- 本次未运行顶层布线和顶层 LVS；不得将子块通过当作父版图通过。采样原理图尚待用户调整，也未运行电气后仿。

## 删除和保留

已删除精确清单中的 18 个 CW + 117 个 BM50，共 135 个 cell；删除前原生反向引用为 0，497 个目标文件已与归档逐项核对。删除操作前后 1382 个保留 OA 文件哈希相同；没有删除其他电路。旧 COMPACT、RPL2 和 backend recovery 文件保留。
备份：`/home/hyjiang/compact_digital_20261125/cell_home_work/before_migration02/original_cells.tar.gz`

SHA256：`4eb2103494d0af46ed36b2284fb87b11d8e7de3bb02478a6a17bf1518826aeda`

迁回原 cell 的两个 delay 已补 VT 内连与双 cut；counter 的原始原理图器件宽度差异已修正，dummy 的 0.01 µm 接缝已补齐，COMPACT 两个浮置局部地轨已接回 DVSS。

Dummy 审核按真实 poly 统计。已检查的 abutted MOS 中未发现 4 条 dummy 边界；反相器拼接使用共用的两条 dummy，部分原生复杂门内部为一条。没有为面积删除 PDK 必需结构，也不宣称每一对原生 MOS 都恰好两条。

## 证据

- [最终保留文件与备份核对](152_final_audit35.json)
- [删除清单及保留文件核对](153_cleanup_result28.json)
- [最新原生父版图面积核对](154_parent_audit33.json)
- [原理图别名等效检查](155_alias_equivalence04.json)
- [展开 CW 前后物理图形一致性](156_geometry_equivalence07.json)
- [BM50 叶单元与原 cell 等效核对](157_parent_geometry_equivalence11.json)
- [实际 dummy 拼接统计](158_dummy_audit29.json)
- [最终顶层排布搜索](159_packing_search34.json)
