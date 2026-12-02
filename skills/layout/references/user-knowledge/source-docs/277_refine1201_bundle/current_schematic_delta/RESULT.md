# TX_FFE_PRE_DRV_SST：原理图差异只读审计

2026-12-01。本审计没有修改任何原理图、symbol、OA、服务器文件或设置。

## 结论

`layout_lvs2` 发布本身没有修改公共原理图。布局验证使用的冻结 CDL 与最初拼接的 CDL，在四个私有副本 cell 名映射回原名后，全部 subckt 端口、实例、连接与参数逐项相同。当前公共 CDL 相对它，仅以下三块定义不同：`SST_DIFF_GROUPS`、`SST_GROUP`、`SST_GROUPB`。`TX_FFE_PRE_DRV_SST` 顶层调用本身仍旧，未随子模块新增端口更新。

FFE/FIR、bk0923、PRE_DRV、INVX192_ulvt、SST_two_stack_slicer 以及其他公共子电路定义未变。这里只报告文件中的事实，不从修改时间推断是谁改的。

## 已确认的电路变化

| 位置 | 与布局相符的冻结源 | 当前公共源 |
|---|---|---|
| `SST_GROUP/C0` | cfmom_2t，nr=70 | nr=80；lr=1 µm、w=s=50 nm、stm=1、spm=7、m=1 保持 |
| `SST_GROUPB/C0` | 同上，nr=70 | nr=80，其余参数保持 |
| `SST_GROUP/R0` | 无，I486 输出直接接 main 总线 | 新增理想 35 Ω，连接 `net26`（I486 输出）与 `net011`（main 总线） |
| `SST_GROUPB/R0` | 无，I497 输出直接接 main 总线 | 新增理想 35 Ω，连接 `net44`（I497 输出）与 `L<1>`（main 总线） |
| `SST_GROUP/I0` | 无 | 新增 `INVX16_lvt`，A 与 Y 同接 `net011`，VDD=VDD_PREDRV、VSS=DVSS；为一侧独有的输入输出短接反相器负载 |
| `SST_GROUP` main 网络 | 内部名 `L<4>`；I486、C0 及22个main slicer连接它 | 改名为 `net011`，并由 R0 接 I486 输出；新增对外 `L<4>` 端口没有接到任何本块器件 |
| `SST_GROUPB` 接口 | `L<1>` 为内部 main 网 | 将 `L<1>` 引为输出端口，内部main连接保留，但前面增加 R0 |
| `SST_DIFF_GROUPS` 接口 | 141 个标量端口 | 新增 `L<1>`、`L<4>`，变为143；两个子组调用已经带这两个观察端口 |

`SST_GROUP` 中 main 的22个 slicer 是 `I487<0:19>` 与 `I485<0:1>`。这22个 VIN 从旧名 `L<4>` 改到 `net011`；不是22个额外器件变化。

I0 展开为 N/P 各 m=8：N 的 w=210 nm，P 的 w=270 nm，L=30 nm。I0 仅出现在 SST_GROUP，SST_GROUPB 没有对应实例。是否故意用作负载需按用户电路意图判断；本审计没有删除或对称补加。

## 父子接口不一致

当前 `TX_FFE_PRE_DRV_SST/I659` 仍给旧的141个节点，而 `SST_DIFF_GROUPS` 定义需要143个。生成 CDL 按位置解释时，例如：

| 子端口 | 当前被传入的父节点 |
|---|---|
| L<1> | P+ |
| L<4> | P- |
| P+ | SDB_OUT<0> |
| P- | SDB_OUT<1> |
| VDDQ | Z_DOWN+<0> |
| VDD_PREDRV | Z_DOWN+<1> |
| Z_PULL-<30>、Z_PULL-<31> | 缺失 |

这是旧父实例/接口未刷新造成的实质网表问题，不能用隐藏告警解决。即使补齐 I659 两个端口，新增 R0、I0、两只 C0 参数以及悬空 L<4> 仍需单独处理，LVS不会仅靠端口修复自动通过。

## LVS 数量差异解释

- 旧布局和冻结源最初各有2716个N、2716个P；当前源各2724，多出的8N+8P完全由 I0 的 m=8 解释。规约后各多1。
- 当前源新增2个理想R，布局为0；这是真新增器件。
- 物理 poly 电阻布局136个、源68个的初始计数，在旧的正确LVS中已经存在；两边均规约成65个匹配电阻。当前也均为65，不是本次新增误差，不应为消掉该初始计数差而改电阻。
- 旧LVS规约后为1003/1003；当前为1003/1007，新增4个规约后器件=I0的2MOS+2个R0。
- 当前LVS明确报两只C0的 nr 70/80 属性不一致。

## 处理边界与建议

继续本轮纯布局压缩时保持冻结电路不变。若要让该版与当前公共原理图对应，须先确定新增35 Ω是否仅用于仿真寄生等效、I0是否有意、C0是否确认80指，并修复L<4>真实连接及I659接口；不能擅自把理想R画成某个工艺电阻或回滚公共电路。

若用户仍要求拼接原版，可在获准范围内为该原版布局提供对应的冻结原理图视图/独立接口；不得再直接绑定到正在被修改的公共SST定义。此处仅提出建议，未实施。

## 证据

- 冻结源：`ffe_tight_work/freeze_validate/source.cdl`。
- 初始源：`ffe_chain_work/chain_schematic/source.cdl`。
- 当前源：`ffe_tight_work/publish_lvs2_probe/source.cdl`，网表头时间 Dec 1 18:48:21 2026。
- 机器差异与完整接口位置表：同目录 `delta.json`；可重复检查脚本 `audit.py`。
- 旧LVS：`ffe_tight_work/lowrc_widen2_pv/lvs.report`，CORRECT。
- 当前源LVS：`ffe_tight_work/publish_lvs2_current_pv/lvs.report`，INCORRECT；初始/规约数量行796起，缺器件行1771起，C0属性错误行1790附近。

私有名称映射仅四项：TX_CHAIN_INV192_ORIG→INVX192_ulvt，TX_CHAIN_SST_P_ORIG→SST_GROUPB，TX_CHAIN_SST_M_ORIG→SST_GROUP，TX_CHAIN_SST_ORIG→SST_DIFF_GROUPS。没有忽略任何实际器件参数或连接差异。
