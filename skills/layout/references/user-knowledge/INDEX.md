# 用户版图知识库

导入基准：2026-11-27，Asia/Shanghai。本库是可检索的持久文件，不是模型权重训练。

## 来源与覆盖

| 代号 | 来源聊天原名 | ID | 已导入 |
|---|---|---|---|
| P | 版图PAD OTA 数字模块 | 01a20d27-92bc-7420-a5fe-c4ebfa6e2b9a | 28 轮，628 条可见消息 |
| S | 版图SST_DRV PRE_DRV FFE,部分数字模块 | 01a2077e-5ce5-7f50-8899-b627c4a8c4bf | 49 轮，735 条可见消息 |

共 77 轮、143 条用户消息、1220 条助手消息。已走完所有轮次与轮内分页，未发现可见正文截断。包括用户纠正、异步回答、过程更新和最终答复。原始工具执行日志留在来源聊天，内部推理不归档。本次自动同步截至 2026-11-30 17:59（Asia/Shanghai）左右。**P27 已交付**：44 个 TOP 实例均层级引用已有模块，比较器 6.33×4.40 µm、面积少 7.37%，48 端口 calibre 已更新、获准临时 calibre_portfix222 已删并留备份；独立提取网表加载 0 error，仍有模型/无效保存项提示，未性能后仿。报告说明 TB config 默认仍选 schematic DUT，用户做后仿前须绑定正式 calibre 并 Recreate，不能把独立验证当作 ADE 默认绑定已修好。

**P28 已交付**：按用户指定从 layout_work247 恢复正式 layout_LVS；比较器 6.33×4.22 µm、较 4.40 高度版再小 4.09%，TOP 物理外框不变。外侧 COMP_OUTP/N 限定区域逐层镜像、再生交叉段中心对称；子块 M6 凹口已修，比较器独立及 TOP 均 LVS/几何 DRC/ERC 通过，各保留两项原工艺全局 warning。PEX285 和正式 48 端口 calibre 已更新，CalibreView 零告警/零错误，xRC formatter 仍有 16 warnings。相对 PEX255，COMP_OUTP/N 静态 C 增 6.437%/4.539%，不代表全 TOP 镜像或电气完全匹配；独立加载通过，TB config 默认仍为 schematic DUT，未性能后仿。[本版交付与关联证据](source-docs/199_delivery291.md)。本轮 P 对话元数据未变，跳过其已完成尾部重读。

**S49 正在完成 counter ECO 与四路 FFE 外围**：用户明确**复用现有 4_tap_FFE_FIR，不另画核心，并考虑 PRE_DRV/DRV 的相接**。来源已核对核心 `layout_POWER`、修复后的 PI 及所需子块独立 LVS/几何 DRC，核心保留两条全局提示；最初“电容组漏放”的判断已改为原图设置 `nlAction=ignore`，保持排除。counter 增八级 INVX4、删四级 INVX2，局部几何通过；计划保留 348 条未变网络、重接 14 条。完整四路组合/布线刚开始，尚无新版整体验证、PEX 或失配测量，S48 结果仍仅属上一版。[本轮要求与过程](archive/sst-predrv-ffe.md#s49--01a22bb0-efe9-79d3-9569-2fd5ea0ef516)。

**S48 已交付 counter 与独立 5b 比较器**：`USB_TX_HW/CP_idea_5b_counter`、`5_bits_comparator` 的正式 **layout/calibre** 已写回，counter 的 I2570 恢复层级调用；I31/D、I28/D 的原理图/提取观察节点已核对。两块 LVS CORRECT、几何 DRC 0，各保留两项 deck 提示；正式几何与验证版一致，提取器件/寄生参数及端点核对通过，正式 Spectre 网表生成均 0 error/0 warning。counter 导入仍有 **20 条 FDI3034**，12 个 MOS 长度已纠正，xRC 提示保留。按 nominal 的 **Cg＋ΣCc** 比较，pair_pulse/A_GREATER_D/B_GREATER_D 分别降低 **84.88%/33.72%/58.75%**，pair_pulse 同端点等效寄生 R 约降 **21%–28%**；**未跑瞬态，不能称 -20tt855m 双高故障已消除**。[交付与寄生口径](source-docs/224_交付与寄生对比.txt)。

**S46 已答复定位方法**：来源称核对 IC6.1.8 帮助后，选中完整实例路径，右键 **Highlight on Schematic** 或 **H** 可定位高亮；双击贡献值是下钻。15% 被解释为所选输出指标方差的估计贡献，不是该 MOS 自身失配；截图 R²=N.A.，估计可信度仍需核实。按实例路径添加临时百分比文字仅为方案，没有执行标注或证明原生百分比注释功能。[用户截图](attachments/220_codex-clipboard-2a66ff0f-84f8-499a-9a59-494c852cf8f6.png)。

**S47 已答复单角结果操作**：在指定角的具体结果格右键 **Print** 或 **Direct Plot → Main Form**，来源说明可保留多角仿真、只取该角数据。普通 Printing/Plotting 中未确认“每次自动固定一个角”的默认开关；一次选中不代表持久配置，也未生成自动脚本。截图三角结果均显示 canceled，不能作为成功多角仿真的证据。[用户截图](attachments/221_codex-clipboard-59420cd3-62a7-42f8-b74f-08d49d08b547.png)。

**S44 已核实当前接口**：`back_monitor_5bit_adc_lvt_replica_line` 的 schematic、symbol、Spectre termOrder 均为 **77 端口**，新增的是 **`COUTER_RESET`**（保留实际拼写），父级 `ADC_BASED_CP_WO_MSB_EARLY_16DECODER/schematic` 的 I79 已将其接到 RESET。对截图旧 76 端子调用，来源建议 Check and Save、完整 Recreate，必要时保存后重开会话；旧网表/缓存是优先排查方向，未记录用户重建后的 77/77 结果，不应再声称 symbol 少 pin。[原报错截图](attachments/213_codex-clipboard-ae0170b6-7d43-49ec-a919-2b44db42d016.png)。

**S45 两处启动故障已修复**：TEST_BACK_monitor 的实际故障是 counter calibre 的 **OSSHNL-109 连接检查状态过期**，与 S44 端子数量错误不同；核对 150,072 个实例后更新状态，参数/端点及寄生保持，三个角网表/模型展开/拓扑检查均 0 error。MC 测试平台四组等效并联理想电压源形成回路，已在用户释放编辑锁后停用四个重复项，保留全部 180 个原图实例。**仅 1 个 mismatch 采样点的 DC 与 1 ps 瞬态通过**，未验证完整 30 ns/全部样本/良率，SOA 等 warning 保留，ADE 正式设置未改。[修复报告](source-docs/216_RESULT.txt)。

**S43 已交付**：counter 按新原图局部更新，278 个原有物理组件及端口位置、26.325×22.700 µm 外框保持；clock 上下外侧 guard 各内收 **0.12 µm**，最近异网 M1 间距 **0.185 µm**，外框/端口不变，不宣称整体面积缩小。两块 LVS 正确、几何 DRC 0，各保留两项工艺提示，R/C/CC 已提取并回写原 cell 的正式版图和 calibre。counter 导入保留 **20 条 FDI3034 层级提示、0 error**；曾把 12 个 40/60 nm MOS 长度误取为 30 nm，已按提取网表修正并核对器件参数/寄生值，正式版与验证版属性/端点及版图 XOR 一致。clock 导入零告警/零错误；未瞬态后仿。[详细交付记录](source-docs/212_RESULT.txt)。

**S42 已完成配置恢复**：通用入口恢复原工艺 calibre.rcx、默认 calibre 和原 Arrayed 设置，专用规则不再污染通用入口；同份 PEX 原生导入零错误/零告警、连接/RC 一致，已后台加载并回读三个主 Virtuoso 会话，现有电路和 calibre_LVS7 未改。91,940 条 warning 主要是导入许可状态重复提示，并非同等数量版图违规。P22 5b 的 9 个时钟口 DRC、标准单元副本/5 实例请求及 m=9 编辑锁仍未解决；P21 父草稿状态保持。覆盖边界以清单和同步状态为准。

## 读取顺序

1. [用户优先准则](user-rules.md)：每次版图任务必读，包括例外和修改权限。
2. [错误修正与工程教训](lessons.md)：操作、验证、PEX、MPP、面积与寄生的真实教训。
3. [模块与版本记录](design-ledger.md)：定位历史 cell/view、参数、结果和未完成项。
4. [逐轮检索索引](turn-index.md)：覆盖 P01–P28、S01–S49，每轮指向完整来源。
5. [报告与附件目录](artifact-catalog.md)：相关报告快照、用户附件副本和未能复制的来源路径。

## 按主题找原始记录

| 主题 | 来源轮次 |
|---|---|
| 已有子版图优先复用、指定库选择、4b Calibre/TB 端口 | P24–P28；完整模块复用；P28 PEX285/正式 48 端口 calibre 已交付，TB 默认仍为 schematic，后仿须重新绑定 |
| 短 poly、poly→M1 单孔例外、比较器压缩与单一正式 calibre | P25–P28；P28 高度 4.22 µm 已交付，子单元 M6 已修并独立通过，新提取记录输出 C 增加 |
| 两段聊天所画版图的名称汇总（含初稿） | P23；按库列 68 个名称，不能作为完成或签核清单 |
| P/N 分区、物理层次展开、dummy 拼接、合法旋转 | S01–S04、S07、S09；S40/P21 明确 dummy 重叠后实际两条，P22 延续用于 SAR；S41 对 clock/window 新提出内部一条 poly |
| 信号层、电源方向、宽线与电容权衡、PAD M9 例外 | P02–P04、S14–S17、S20–S22 |
| 整体 MPP、不要额外外圈、双孔、0.15 µm 间距 | P07–P12、P20、S23–S26、S39–S40；S40 的 NANDX8_lvt 窄双独立方孔参考；S43 clock 上下 guard 目标 0.15–0.20 µm，需同时满足注入层边界 |
| OTA map、Miller 电容、GBW/PM 与 PEX | P01–P06、原始 OTA lessons 文档 |
| SST 等效 R/C、跨 slicer 匹配、poly 450 Ω | S05–S06、S18–S19、S27–S30 |
| PRE_DRV、FFE 四路径与顶层链 | S16–S17、S20–S26；S49 明确复用 4_tap_FFE_FIR 并考虑 PRE_DRV/DRV 接口；子块独立检查通过，完整四路组合/失配仍待验证 |
| PAD ring、SPI、54 个 PAD、ESD、容量 | P15–P19 |
| TSPC、CLK_2G_BUF、div5、decoder、ADC 数字 | P06–P13、S08 |
| SAR ADC、CDAC dummy、m=9、Calibre 自动设置 | P13–P14；P21 已选 POST_SIM，仅替换父版图实例，父原理图采样由用户随后调整 |
| 4b 2G SAR、比较器短路径、5b/4b 子 cell 的 layout_LVS 同步 | P22；两条 dummy 要求保持，4b 再压缩版通过 DRC/LVS/ERC 且有静态 RC 取舍；5b m12 LVS/ERC 通过但 DRC 余 9 处，副本替换待来源用户确认，m=9 仍有编辑锁 |
| VGA 匹配/面积、800k 支路、R/C 调整 | S31–S34 |
| 5b 数字比较器独立模块、D 输入标签、判决重叠与寄生 | S48；独立层级/正式 layout、calibre 已交付，LVS/几何 DRC 通过，观察节点和静态 RC 改善已核对；未瞬态后仿 |
| CP、testwindow、back monitor、replica、保留电路 | S35–S43、P20；S43 counter 新原图局部更新、clock 外侧 guard 0.185 µm 及 RCC/正式视图已交付，未瞬态后仿 |
| 原 cell 迁移、辅助库清理纠正、实际双 cut、标准单元碎行 | P20–P21、S39–S40 |
| Back monitor 仿真端口数量不一致 | S44；当前 77 端口及 COUTER_RESET→RESET 已确认，旧 76 调用优先重建网表/刷新缓存；未记录用户重建结果 |
| Monte Carlo 失配贡献、MOS 定位与标注 | S46；来源查 IC6.1.8 帮助后给出 Highlight on Schematic/H；贡献为输出方差估计份额，临时百分比标注未执行 |
| ADE XL 多角结果、单角打印/绘图与默认设置 | S47；指定角结果格进入 Print/Direct Plot；永久自动单角默认未确认或配置 |
| OSSHNL-109、提取视图检查状态、MC 理想源回路 | S45；counter 状态修复、四重复源停用；三角启动与单点 1 ps 验证通过，完整性能和良率未验证 |
| 原理图入口、Calibre warning、清理权限 | S11–S13、S30、S36、P05、P11、P14；S42 恢复通用配置；S43 识别并修正导入 MOS 长度默认值，保留层级提示 |
| 走线对称、work247 恢复、顶层覆盖子块 DRC 的限制 | P28；限定区域外侧 COMP_OUTP/N 与再生交叉线分别核对；子块/顶层已独立复验，几何对称与静态 RC 取舍分列 |

## 完整可见对话

- [P 对话全文](archive/pad-ota-digital.md)，机器可读版本为同目录 `pad-ota-digital.jsonl`。
- [S 对话全文](archive/sst-predrv-ffe.md)，机器可读版本为同目录 `sst-predrv-ffe.jsonl`。
- [导入清单](archive/manifest.json)：轮数、消息数、分页完成状态。
- [同步状态](sync-state.json)及[同步日志](sync-log.jsonl)：增量边界、变更统计及验证结果。
- 两个 `*-artifacts.json` 保存历史文件修改与图像引用，作为追溯线索；不表示这些文件现在仍存在或仍为最新版。

检索示例（把路径设为本技能目录）：

```powershell
rg -n 'M9|multi_path|0\.15|450|m_ov_nf|OSSHNL' references/user-knowledge
```

原始对话、附件及项目报告为用户私有工程资料，不因基础技能采用 MIT 许可而自动公开或重新授权。需要实际服务器连接时沿用当前可用的授权连接方式；知识库不保存登录密码。
