4b SAR 本轮修改与验证已完成，正式库为 `SAR_4bit_2G_1p9m_hyj`。

- TOP：`SAR_ADC4b_ch1_v2/layout_LVS`，状态 `top252_shortpoly_reuse`。
- 比较器：`StrongARM2_bk/layout_LVS`，状态 `cmp249_final`。
- 提取：`SAR_ADC4b_ch1_v2/calibre`，48 个展开端口，与当前 schematic/symbol 一致。

已有模块全部按当前电路核对后层级调用。TOP 的 44 个实例均为子模块，没有顶层展开 MOS。包括 `SAR_DYN_BITLOGIC_V3`、两类 TSPC、`SDAC_4b`、采样开关及 booster、异步时钟逻辑、INV_CLK 和门电路。`INVX64_lvt` 已绑定 `USB_TX_HW/INVX64_lvt/layout_LVS`，切换前核验了器件参数、几何和端口等效性。参考库没有改动。

比较器尺寸由 6.33 × 4.75 µm 压缩至 6.33 × 4.40 µm，物理面积由 30.0675 降为 27.852 µm²，减少 7.37%。TOP 外框仍为 33.76 × 37.30 µm，本轮没有缩小 TOP 外框。

Poly 接触向栅端靠近：输入管 OD 边缘至最近接触中心由 0.185 降至 0.145 µm，再生 NMOS 由 0.185 降至 0.115 µm，PMOS 由 0.285 降至 0.105 µm。以上是几何距离，不等于电阻或延时下降比例。仅 poly→M1 使用单接触；最新层级检查未发现单 cut 的金属层间过孔或缺失 master。TOP VPP/VPN、on2/op2 的 M1–M5 对应金属镜像面积差为零；这不代表全部寄生完全相等。

比较器与 TOP 的最终 LVS 均为 CORRECT；2724 项 DRC 中几何违规为 0，35 项 ERC 结果为 0。原始 DRC 仍各有两项全局 warning：`IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1` 和 `DIODMY_L:WARNING`。未关闭或修改工艺规则。

最新 xRC 提取无 error，但保留工艺 deck 的映射、兼容性、密度及 ground 配置 warnings，因此不能称整个 PEX 流程零 warning。CalibreView 导入本身为 **0 warning、0 error**。1678 个物理器件、87636 个提取电阻和 36591 个提取电容全部保留；核对 254410 个端点连接、203573 个参数，无差异。

同一 PEX167 基线与 PEX255 当前版的静态比较：

| 网络 | C0+CC 变化 | 最坏端到端提取 R 变化 |
|---|---:|---:|
| on2 | +2.68% | +0.052% |
| op2 | +3.75% | +0.027% |
| COMP_OUTP | +0.053% | 约 0 |
| COMP_OUTN | −0.014% | 约 0 |
| CLKC | −1.13% | 未计算 |
| VPP / VPN | −0.032% / −0.011% | 未计算 |

压缩比较器存在内部节点电容增加的代价，不能据此宣称延时提高。没有运行性能后仿真。

使用当前 TB `test_SAR_buffer_w_FVF_buffer_bk1017` 的原理图连接与 Interactive.526 的模型、参数，验证新版提取 DUT 的 48 个端口和 I108 的 48 个连接一一匹配，全部提取 R/C 进入网表；移除分析命令后只做 Spectre 加载、展开检查，结果为 **0 error、13 warnings**，没有 SFE-46 端口错误。Warnings 包括 Verilog-A、重复 scalefactor、旧 checklimitdest，以及两条针对失效保存项 `I108.I2:7` 的提醒。该内部层级在平坦提取视图中不存在，后仿真观察时应重新选择提取后的节点/器件。未修改用户的 ADE 测量设置。

当前 TB `config` 默认生成的仍是 schematic DUT；本次独立验证明确将 `calibre` 排在 schematic 前并核对全部提取 R/C。用户做后仿真时需要将该 DUT 的绑定选择为正式 `calibre`，然后 Recreate Netlist。自动 CalibreView 导入配置保留，并已验证不再添加旧的 33 个闲置兼容端口。

已按明确授权删除且仅删除 `SAR_ADC4b_ch1_v2/calibre_portfix222`。该 cell 现在只有一个 Calibre 视图 `calibre`。其他版图候选视图及其他电路没有删除。

服务器备份：`/home/hyjiang/compact_digital_20261125/sar4b2g_work/edit242/before.tar.gz`；本次导入前追加备份 `verify256/before_calibre256.tar.gz`。最终校验确认 schematic 未在最终 PV 后变化。

详细证据位于同目录的 [audit255.json](189_audit255.json)、[hierarchy262.txt](190_hierarchy262.txt)、[rc255_comparison.json](191_rc255_comparison.json)、[verify256/final263.json](192_final263.json)、[verify256/audit256.json](193_audit256.json)、[verify256/interface259.json](194_interface259.json)、[verify256/elaboration259.log](195_elaboration259.log) 和 [verify256/cleanup262.txt](196_cleanup262.txt)。最终物理验证报告位于 `../pv/server/s4_final252_cmp` 与 `../pv/server/s4_final252_top`。
