# layout_lvs2 局部收紧与 guard 收端交付

2026-12-01。已保存到 `USB_TX_HW/TX_FFE_PRE_DRV_SST/layout_lvs2`。

## 本轮实际写入

仅覆盖这三个版图视图：

- `USB_TX_HW/TX_FFE_PRE_DRV_SST/layout_lvs2`
- `USB_TX_HW/PRE_DRV/layout_lvs2_TXCHAIN`
- `USB_TX_HW/SST_DIFF_GROUPS/layout_lvs2_TXCHAIN`

原理图、symbol、原版 layout/calibre、共享原始 SST 及 INV192 没有修改。保存前已归档三个目标视图，备份保留于服务器：
`/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/ffe_tight_20261201/refine1201_publish/before.tar.gz`。

## 几何改变

- PRE 的 12 条长条 MPP 中 10 条按实际器件边缘收短，累计缩短中心线 91.68 µm；其下独立 M1 横条一并裁至相同端点。
- 移除收短区内多余的 24 组低层电源过孔塔及相关金属，并同步裁减相关阱边界；保留实际供电接入、M6 横向电源干线和 M7 主干。
- Guard 仍是真实可编辑 ROD MPP；保存后重开检查通过。14 条被审计 guard 到非连通 M1 最小距离为 0.155 µm。
- DRV 向 PRE 靠近 1 µm，跨模块连线随同缩短。SD_OUT<2>/SDB_OUT<2> 接口用短 M5 连接避开 MOM；两只 C0 保留原模型、参数和原生几何，接入走线按上下镜像微调。
- 仅两处短 M4 连接微调线宽，用于改善真实提取的配对电阻：SD_OUT<2> 竖线宽 0.15→0.245 µm；SDB_OUT<1> 横线宽 0.15→0.19 µm。加宽朝有余量的一侧，不缩小原最近信号间距。
- PRE 内已核查的 22 个 MOS 接口均保持实际两条 dummy。全层级 40,836 个金属 cut / 10,563 个落点，无单 cut 落点、无条形 cut。
- 实际物理外框由 54.84×61.25 缩到 **53.84×61.25 µm**，3358.95→3297.70 µm²，面积降低 **1.82%**。不是额外 25% 或 50% 的整块面积压缩。

圈出的 BK 两处 INV/TG 间隙没有硬压：两侧分别属于 VDD_CLK 与 DVDD，实际不同电位 N-well 间距 0.82 µm，而本工艺 NW.S.2 要求至少 0.8 µm。不能直接合阱/共用 guard；当前只有 0.02 µm 余量。

## 静态寄生比较

同一提取配置，基线为本轮前已发布的 layout_lvs2（lowrc_widen2），最终为 refine1201b7_pv。R 是将对应驱动 drain 集合及接收 gate 集合分别等势合并后的纯布线网络等效值，不是将分段 R 累加；不含 MOS 导通电阻及功能 poly 电阻。总附加 C 是 Cg+全部耦合项，其他节点按静止处理；不含原理图有意 C0 或 MOS 本征电容，不代表传播延时。

| 路径编号 | SD_OUT 等效 R / Ω | SDB_OUT 等效 R / Ω | 当前正反 R 差/平均值 | 总附加 C 变化 SD / SDB |
|---|---:|---:|---:|---:|
| 0 | 126.902 → 124.917 | 125.768 → 123.782 | 0.912% | -0.627% / -0.667% |
| 1 | 45.310 → 41.994 | 45.372 → 42.006 | 0.028% | -2.738% / -2.002% |
| 2 | 91.916 → 89.608 | 91.684 → 89.745 | 0.153% | +0.527% / -0.561% |
| 3 | 90.205 → 88.219 | 90.368 → 88.382 | 0.184% | -0.449% / -0.556% |

八条 PRE→DRV 连接 R 均降低约 1.6%–7.4%。第 1、2 组配对差下降；第 0、3 组绝对差基本不变，不能声称四组匹配都变好。总附加 C 大多下降，SD_OUT<2> 增约 0.53%；其信号 CC 增约 1.29%，这是本轮仍保留的局部代价。FFE→PRE 的 R 不变，C 变化不超过约 0.02%。

DRV 内 main L1/L4 的驱动 drain→gate 集合 R 保持约 24.926/24.920 Ω；总附加 C 略降。C0 接入端寄生网络一阶响应矩仍约增 1.2%–1.3%，不能说所有局部响应都改善。未运行瞬态、眼图、PVT 或性能后仿。

## 验证及边界

最终 refine1201b7_pv：几何 DRC 0、ERC 0，对本版冻结原电路 LVS **CORRECT**；保留工艺原有 `IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1`、`DIODMY_L:WARNING` 两项提示。RCC 提取 0 errors，PDB/FMT 分别保留 45/18 warnings，未隐藏告警、未改公共 PDK 或通用 Calibre 设置。

公开视图保存后重新导出，所有展开后 polygon 和 label 与已验证私有候选逐项完全一致；三个指定视图外受保护 OA 的路径集合及哈希未变化。原有 calibre 视图没有被这次局部查看版覆盖。

**上述 LVS 通过只对应冻结原电路，不对应目前公共 schematic。** 为防止错误对应，三个查看用布局不自动绑定不一致的公共 XL/config source。

## 原理图究竟哪里不同

本轮没有修改原理图。最初拼接的 CDL 与本版冻结源，在四个私有依赖名映射回原名后，端口、连接和器件参数完全一致。当前公共原理图相对冻结源，已存在以下差异：

1. `SST_GROUP/C0`、`SST_GROUPB/C0` 的 `nr`：70→80。
2. 两个组各新增一个理想 `R0=35 Ω`，串在 INV192 输出与 main 总线之间。
3. 只有 `SST_GROUP` 新增 `I0=INVX16_lvt`，其输入和输出均接 `net011`。
4. `SST_GROUP` 的旧内部 L<4> 已改名 net011；新增的对外 L<4> 端口没有连到该 main 网。
5. `SST_DIFF_GROUPS` 接口增至 143 个标量端口，但拼接顶层 `I659` 仍按旧 141 端口调用，父子接口不一致。

因此不能将本查看版直接宣称为当前公共原图的 LVS 通过版。没有擅自实现两个理想35Ω、删除I0、回滚C0或改变公共原图接口。FFE/FIR、bk0923、PRE_DRV、INV192 和 slicer 功能电路未改变。

详见 [逐实例原理图差异](../current_schematic_delta/RESULT.md)、[最终静态 R/C 数值](../refine1201b7_pv/delivery_rc_comparison.json)、[main 路径提取](../compact_geometry_review/main_rc_comparison_refine1201b7_pv.json)、[保存后几何核对](geometry_verification.json)、[dummy/guard 几何审计](../refine1201b/independent_geometry_audit.json)。

最终候选 GDS SHA256：`10c2fc7941d4197c66dfee3893aca547b0d71f6a4cacb18d87100174539c91d2`。
本轮保存前后受保护 OA 文件数：81；与前次发布核对的 schematic OA 后续变化清单：[]。
