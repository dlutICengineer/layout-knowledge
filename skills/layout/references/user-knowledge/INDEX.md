# 用户版图知识库

**2026-12-08 当前聊天新增布局规范**：[无 symbol 也须先识别熟悉拓扑](user-rules.md#recognized-topology-layout)；先从用户指定的 [USB_TX_HW 反相器基本布局](inverter-layout-usb-tx-hw.md)学习。此次后台只读核对 INVX2、INVX4_lvt、INVX8_lvt、INVX64_lvt 的 schematic/layout/layout_LVS，共 12 个 view；保存原始导出、连接/参数摘要、几何预览和禁止示例，未改源单元或新增签核结论。

**2026-12-08 随后补充优先级**：[短而直接，禁止为省跳层而绕远](user-rules.md#same-layer-routing)。与禁止无必要往返跳层同时执行；不能机械地追求最低层或最少孔，必须检查实际路径与寄生。

**2026-12-08 当前优化聊天再次纠正**：[禁止可同层完成的往返跳层](user-rules.md#same-layer-routing)，明确 M3→M4→M3 为典型禁例，推广所有层对；检查须追踪完整路径，并说明保留换层的实际必要性。本次补充不推进自动归档水位。

**2026-12-08 当前聊天追加硬约束**：[布线横平竖直、等宽加宽对齐，过孔阵列排齐](user-rules.md#rectilinear-uniform-routing)。明确禁止哑铃形、纺锤形、窄颈凸包、塔形台阶及顶部细长凸出；替代旧“尽量方正”表述，保存六张原始教学图。此次只更新技能，自动归档计数与同步水位保持。

**2026-12-08 当前聊天直接补充**：[所有金属层同层直连、非必要不跳层](user-rules.md#same-layer-routing)。用户以 bk0923 `layout_PLACE4_R2L` 中可直接走 M3 的连接纠正无用 M4 跳层，并明确“每一个层都这样”；适用于所有金属层的升降层选择，保留必要换层及既有线宽、双孔要求。[原始标注图](attachments/20261208_same_layer_m3.png)已保存；本次只手动入库，不改变自动归档计数或同步水位。

**当前自动同步频率：每16小时一次**。2026-12-07 用户再次要求将频率减半，应用已从每8小时调整为每16小时并回读确认；仍可手动立即同步。该次频率调整时核对无新增可见消息，未改变当时归档与成功同步水位。

导入基准：2026-11-27，Asia/Shanghai。本库是可检索的持久文件，不是模型权重训练。

**2026-12-09约04:09最新覆盖**：[P90](archive/pad-ota-digital.md#p90--01a25458-5a62-7062-89f9-d8beee913d35)换入DMY并收紧排布，信号预计距离不增长，尚非布线/PEX；[P91](archive/pad-ota-digital.md#p91--01a25475-92f1-7b52-80f0-25ff3a341c47)只FFE固定布局布线并限定修4个NAND，正式`layout_PLACE4_R2L`已完成LVS/ERC/几何DRC复核，两工艺提示保留，未PEX/后仿。[报告535](source-docs/535_RESULT_20261208.txt)。本轮补充2项有范围的用户要求、修订3条既有教训，复制8份资料；此前其他聊天手动写入的全层直连/等宽/INV规范及附件均保留，未扩大自动归档来源。

**2026-12-08约12:04增量检查**：仅新增[P89](archive/pad-ota-digital.md#p89--01a25332-2c3a-7473-b41c-e7b5fccf1b05)、[S106](archive/sst-predrv-ffe.md#s106--01a25331-f28b-7ba0-a583-8c36e7e349bf)两条维护提醒的助手回执；新增准则0、资料0。S106所述AGENTS撤销仅归档为助手陈述，没有本次可见人类新指令，不改变当前准则或项目约定。两来源聊天ID保持不变，其元数据工作目录现为“版图 2”；本自动化仍仅维护知识库。

**2026-12-07约11:57增量检查**：仅新增[P88](archive/pad-ota-digital.md#p88--01a24e0a-b2e8-7543-91cb-94310f2e4855)、[S105](archive/sst-predrv-ffe.md#s105--01a24e0a-70b2-71b3-bdc2-bcab0c59b09b)两条维护提醒的助手回执；无新用户准则、工程执行或验证结论，无新附件。原教学和工程状态保持，未将维护摘要再次提炼为规则。

**2026-12-07约03:55 最新覆盖**：[S104](archive/sst-predrv-ffe.md#s104--01a24c54-7ac2-70f3-94e6-9651858ce601)只优化bk0923四条时钟并完成`layout_LVS4/calibre_LVS4/physConfig_LVS4`写回与一致性检查；最坏上升TT39.52→36.43ps、SS48.60→42.58ps，仍未全15ps且少数边沿回退。**几何DRC0、LVS正确，但仍有5项floating.nxwell_float ERC，旧信号M6/M7段仍存在**，不能称全层分配/可靠性签核。测量固定PRE/DRV提取负载、模块间理想连接，限典型RC/TTSS/2–4ns；不是重拼TOP结果。[最新报告502](source-docs/502_clock_optimization_report.html)。[S103](archive/sst-predrv-ffe.md#s103--01a24c3b-b094-71a2-8eb5-aed0824c6c58)此前LVS3→LVS4对比曾发现时钟退化，最新局部改进应与该LVS4基线区分。[旧新比较499](source-docs/499_edge_comparison.html)。

**手动准则已保留并补齐原始归档**：[S101](archive/sst-predrv-ffe.md#s101--01a24ba6-7325-76c2-ae89-fdb16b22cadb)要求[≥4µm信号≥0.10µm、越长继续加宽](user-rules.md#signal-wire-width)，按连续实际路径，不能拆段规避；[S102](archive/sst-predrv-ffe.md#s102--01a24bac-9420-7ac3-964e-7f026f96c263)进一步要求[图示guard–相邻异网低层金属0.15–0.25µm、缩dummy占用](user-rules.md#compact-dummy-guard-gap)，核心换入bk0923竖排/共合法guard。保留此前直接更新的SKILL/high-speed/准则入口，本次才补足对应自动归档水位。S102当前版先交付供查看时尚在重开核查，**S103后来确认重开/绑定/全部RC通过**；不能将S102当时未完状态永久保留。

**独立DRV dummy/减阻版已交付，尚未接TOP**：[S99](archive/sst-predrv-ffe.md#s99--01a24b59-a9ed-7fb0-b821-b09b2433fd8e)用户重新明确减30Ω并减少dummy，成果`SST_DRV_POSTSIM_V2_DMY`的poly359.088→329.027Ω、N/P dummy300/325nm、272→264，电阻dummy8→4，面积−8.26%；原V2/V3/TOP保留。SD1 C下降但输出C每侧约+2.8fF，未瞬态。[报告484](source-docs/484_RESULT.txt)。此前S88暂停记录仍为历史，S99只恢复本次独立DRV范围。

**FVF guard已完成，ERC不代表动态体安全**：[P86](archive/pad-ota-digital.md#p86--01a24b20-444d-76a3-ab10-af777bb417fb)已正式覆盖FVF_BUFFER2/layout_LVS与calibre，高度−0.45µm；[P87](archive/pad-ota-digital.md#p87--01a24bba-19f7-7260-9c22-ce0f5480e202)核当前NW.S.2为异电位NW边缘≥0.80µm，实际0.81，非guard金属边距。M16/M20 S=B=VOUTP、M17/M21 S=B=VOUTN，独立阱，LVS与原图一致、35项ERC0结果；未验证启动/大摆幅漏体与阱衬底结电压电流。

**眼图目测已被实测纠正**：[S97](archive/sst-predrv-ffe.md#s97--01a24b36-708b-74c1-ae7b-e24d5ef92f05)的“更像下降快”在[S98](archive/sst-predrv-ffe.md#s98--01a24b3c-0d98-7a60-b920-6101f2ab20a3)读取Interactive.185后撤回：TT上升/下降中位12.36/12.94ps、上升过零晚2.61ps，存在电平中点偏移和上游FFE/S2D偏斜。不能凭负交叉点改DRV N/P比例或把中位数当最坏15ps通过。[测量482](source-docs/482_eye_measurements.csv)。

**S95初始长条与S96供电/收紧版LVS3均已交付，仍未全达15 ps**：[S95](archive/sst-predrv-ffe.md#s95--01a249fe-736b-71a1-89ae-33b054a05515)初始top05已完成提参、有限窗口TT/SS及公开几何/网表一致性检查，原LVS2保留。[初始报告461](source-docs/461_layout_LVS3_evaluation.html)。[S96](archive/sst-predrv-ffe.md#s96--01a24a91-0291-7ef0-8243-c686490e53ff)之后加密电源、横向119.815→115.805µm，FFE DVDD诊断R5.764→4.994Ω；实际DRV栅端SD_OUT0/2/3在TT/SS双沿≤15ps，**SD_OUT1仍TT15.38/17.21、SS16.19/17.84ps**；SDB_OUT1、SDB_OUT3及部分时钟也未全部达标。典型RC、4ns运行/2–4ns测量，不是全PVT/码型签核。获本版范围明确允许并由用户Check and Save后已写回，电路改法只建议、未执行。[较新报告465](source-docs/465_layout_LVS3_refined_evaluation.html)、[边沿474](source-docs/474_compact13_edge_compare.csv)。

**S94接口对齐版已获准写回，仍未全达15 ps**：[S94](archive/sst-predrv-ffe.md#s94--01a2495d-7ec0-7a10-86a9-74af07f13124)正式PRE_DRV3/父级`layout-LVS2`、`calibre_LVS2`及绑定已更新，专用INVX128_lvt/layout_TX_LVS2另存；原图/器件尺寸、原排布版及V3保持，写回几何和RC核验通过。DRV栅端rise/fall较慢者，main正相TT19.62→17.37/SS20.24→18.00ps，反相TT23.22→19.98/SS23.88→20.76ps，仍有SS不完整短脉冲。[完整边沿/RC446](source-docs/446_edge_and_rc_comparison.csv)。S2D I565/TGX32翻倍仅独立仿真，main反相最坏TT19.33/SS20.02ps，另一支略慢；保旧线RC、未改正式尺寸，不能视为新尺寸版图结果。[试验447](source-docs/447_s2d_double_comparison.csv)。

**P82补dummy与P83用户删减复验均完成，当前以54个为准**：[P82](archive/pad-ota-digital.md#p82--01a249ca-cc8f-7223-8ddf-287ce7d03a94)用户把“倍增”明确纠正为**横向数量翻倍，非节距翻倍**，同意下方向右扩出；曾交付18×2＋24×2=84个OD/PO dummy。[P83](archive/pad-ota-digital.md#p83--01a24a15-8983-79a3-9a74-a61540824b56)随后用户自行删除30个，当前54个经本模块LVS/ERC/几何DRC通过、两原工艺提示，未恢复删除、未PEX/全芯片密度签核。[当前检查443](source-docs/443_RESULT_20261206.txt)。同轮指定TB `TEST_TX_RX_ALL_TOP_lvt_BW_CAP_POSTSIM/schematic3`的CVSS已加入三条并联`PAD_IO/bonding_2nH`（每支2nH+0.2Ω），连接/网表检查通过，未报告新性能仿真。

**S91历史双版本交付，后续15 ps目标见上**：[S91](archive/sst-predrv-ffe.md#s91--01a24716-36f5-7a02-a29e-9db26934b31c)用户明确**先优化原排布供电，再做PRE接口对齐排布，两版分别保留，不覆盖**；PRE_DRV3也必须保留两个版本，V3继续不动。来源已在USB_TX_HW/PRE_DRV3及TX_FFE_PRE_DRV_SST_V2分别交付`layout_PWR2`和`layout-LVS2`（后者为连字符），父级提取为`calibre_PWR2`/`calibre_LVS2`，配套physConfig及绑定完成；原layout_LVS/calibre、原理图/器件尺寸和66保护文件保持。两版LVS/ERC/几何DRC/PEX通过，仍保两工艺提示；接口对齐版TT/SS受检12网络上升沿均更快，但含完整摆幅计数仅TT4/12、SS5/12满足**TT上升≤13 ps/SS≤16 ps**。main互连R下降伴部分SD网络R、PRE内部C增大；稳定低电平由约6–7增至10–11 mV，TT启动另有FFE Vgd超限，不能称可靠性或边沿全部达标。[完整对照434](source-docs/434_两版对比结果.txt)、[两种排布432](attachments/432_layout_comparison.png)。

**S90供电修复已完成，注意与S91的增量区分**：[S90](archive/sst-predrv-ffe.md#s90--01a246c9-9611-7c72-899b-2f756ba55d20)正式`layout_LVS/calibre`已更新核验，TT/SS稳定低电平51.0/46.2→6.93/6.05 mV，PRE地回路5.47→1.04 Ω；仍有信号负载/栅极分配慢沿和新增耦合，未全达13/16 ps。[报告431](source-docs/431_V2_power_ground_results.txt)。S91电源版进一步加密的收益很小，不能把早先约50 mV的修复重复算给这次。S88较新供电准则仍是guard上密铺、供电自身CC不限制且减R优先，高速信号新增负载仍须检查；暂停的V2 dummy300/325 nm和另减30 Ω未被本轮恢复。S89独立V3的功能W保持/特许dummy单指试验仍单独保留，未瞬态、未替代V2。

**2026-12-04 用户直接更新**：高速信号寄生为首要准则，低于 1G 再优先对称；INV8 等小驱动节点特别限制 C/CC。当前 TX 横向 FFE→PRE_DRV→DRV、长条 guard 局部 0.15–0.20 µm、20 Gb/s/≤12 ps 的适用范围见[优先级和目标](user-rules.md#优先级和目标)。这项来源直接更新已补齐 [S80 原始教学](archive/sst-predrv-ffe.md#s80--01a23fae-dedd-7570-ab5d-004077fdab62)及归档计数；≤12 ps 仍未达标，最新私有候选已完成物理/提取及有限TT检查，正式版未覆盖。

## 来源与覆盖

| 代号 | 来源聊天原名 | ID | 已导入 |
|---|---|---|---|
| P | 版图PAD OTA 数字模块 | 01a20d27-92bc-7420-a5fe-c4ebfa6e2b9a | 91 轮，1331 条可见消息 |
| S | 版图SST_DRV PRE_DRV FFE,部分数字模块 | 01a2077e-5ce5-7f50-8899-b627c4a8c4bf | 106 轮，1680 条可见消息 |

共 197 轮、355 条用户消息、2656 条助手消息。已走完所有轮次与轮内分页，未发现可见正文截断。包括用户纠正、异步回答、过程更新和最终答复。原始工具执行日志留在来源聊天，内部推理不归档。P32一次性设备授权码与P90登录密码已脱敏，正文保留移除标记并附审计记录。本次自动同步覆盖 **2026-12-09约04:09（Asia/Shanghai）**冻结快照，PAD复读P89及完整P90/P91，补齐7个轮内页，新增46条可见消息（9用户/37助手）、76条产物索引，复制8份资料（2用户附件、5过程/最终图、1交付报告），无正文更新、截断或缺失附件。SST元数据变化但S106完整尾部正文哈希不变，跳过归档且不推进该来源导入水位。两来源notLoaded不等于执行中，捕获相关轮次均completed。新增一次登录密码脱敏；原始工具日志/内部推理不归档，历史授权不沿用。保留外部贡献、每日审计、手动新准则和所有附件，每16小时检查、仅失败通知；未操作EDA、服务器或来源聊天。**P27 历史交付（当前物理视图位置见S58）**：44 个 TOP 实例均层级引用已有模块，比较器 6.33×4.40 µm、面积少 7.37%，48 端口 calibre 已更新、获准临时 calibre_portfix222 已删并留备份；独立提取网表加载 0 error，仍有模型/无效保存项提示，未性能后仿。报告说明 TB config 默认仍选 schematic DUT，用户做后仿前须绑定正式 calibre 并 Recreate，不能把独立验证当作 ADE 默认绑定已修好。

**P69四模块TX历史交付与清理；较新压缩正式版见P70**：PRE_DRV2密电源/16个M2信号口、FFE分别归回layout_LVS，父TX正式schematic/symbol/layout_LVS/physConfig为65.11×64=4167.04 µm²、4实例/200标量口绑定；CDF/旧接口已同步，完整TOP LVS/ERC通过、几何DRC0、两工艺提示。批准的25中间view已删，236保留文件哈希保持；**P69当轮未PEX/calibre；S77随后已补当前正式版200口calibre和三角1 ps启动验证，仍无完整性能/峰值IR/EM**。[报告](source-docs/361_TX_ASSEMBLY_RESULT_20261203.txt)、[图](attachments/359_TOP_overview.png)。

**P70面积目标已正式完成；CODE_BUFF范围待答复**：完整layout_LVS为33.99×61.16=2078.8284 µm²（−50.1126%），子模块归回各自layout_LVS，4实例/200口绑定；正式LVS/ERC0/几何DRC0、两提示。新calibre6340物理＋210229R＋113348C=329917实例，修正136展开电阻multi后全参数/RC及原TB200端口顺序通过。**AZ C下降，但SD/SD_OUT多路C/R增加；未完整性能/峰值IR/EM**。CODE_BUFFER_RX参考13组两级INV已读，最新TX TOP30位EN不能套组合32位；缓冲阵列或完整TOP尚待用户选择。[交付报告](source-docs/376_RESULT_20261204.txt)、[正式图](attachments/375_TOP_overview.png)、[P70](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0)。 **S79当前会话194/200端口错配随后由用户亲自Recreate消除**，来源已核实际Interactive.169三角200/200逐序正确；不是仅凭独立TB检查推断修复，见[S79](archive/sst-predrv-ffe.md#s79--01a23f67-ed3c-7143-899c-b8cd9bd591a3)。

**S79端口故障已消除，完整性能未检查**：旧Interactive.168的194/200错配来自增量网表缓存；用户明确“我自己重新生成，已经完成了”。来源随后检查Interactive.169三角200/200及端序/连接均正确，已进入瞬态，检查时约0.8/10 ns无ERROR。用户自己操作不构成助手获准写/data缓存。[历史错误图](attachments/377_codex-clipboard-63632afa-37bb-4a31-a023-ed241cc3edda.png)、[S79](archive/sst-predrv-ffe.md#s79--01a23f67-ed3c-7143-899c-b8cd9bd591a3)。

**S80私有候选已验，12 ps及全部guard间距未达标**：`TX_FFE_PRE_DRV_SST/layout_slew_close`、`PRE_DRV2/layout_slew_close`完成TOP LVS/ERC/几何DRC（两工艺提示）、200端/6340物理器件/211844R/112823C核对及有限TT复测；正式layout_LVS/calibre和原图未覆盖。FFE→PRE互连C约降61%–77%，八条PRE→DRV的R/C均降，但PRE内部4节点C增约1.1–2.2 fF，SDB_OUT<0>/<2>边沿略恶化。SD_OUT<1>接收边沿17.003/17.970 ps、SD_OUT<3>13.303/14.744 ps、SDB_OUT<1>21.618/22.661 ps，**仍未全部≤12 ps**。部分新末级guard间距0.295–0.320 µm未满足0.15–0.20目标；FFE两处TG汇流→INV8只诊断、未重排。仅TT 0–4 ns/选定接收端，不是全PVT/码型签核。[详细结果](source-docs/391_RESULT_20261204.txt)、[物理候选图](attachments/389_verified_native.png)、[S80](archive/sst-predrv-ffe.md#s80--01a23fae-dedd-7570-ab5d-004077fdab62)。

**P72/P73 VCDL固定布局修正完成**：VCDL_ONLY_P_lvt4_bk1201/layout_LVS按新原图尺寸修正且位置/方向/框保持，LVS/ERC/几何DRC通过两提示；layout为无guard核心、5个M1口，在外部guard上下文通过，父级需提供阱/衬底接触。**未新calibre，旧提取仍过时**。[P72](archive/pad-ota-digital.md#p72--01a23f89-d2aa-7813-8709-18ce8a60656c)、[P73](archive/pad-ota-digital.md#p73--01a23fac-7c22-79c0-aba8-4e009e457372)。

**P74/P75 CP时钟链正式交付及清理完成**：CP_CLK_LINE_POSTSIM保留14实例坐标/方向/子引用，M3级间直连、独立CVSS_CP偏置；正式layout/calibre的5口、182物理器件＋4508R＋1741C已核验。LVS/ERC/几何DRC通过两提示，756方cut/350落点无单孔；仅M3与M5候选可比较，未时序/占空比/抖动/PVT后仿。精确确认后删除layout_CPCLK_work、layout_CPCLK_M5，正式文件/备份完整。[完整报告](source-docs/382_RESULT_20261204.txt)、[P74](archive/pad-ota-digital.md#p74--01a23fe5-b872-7303-83cf-b3eb7c26abb8)、[P75](archive/pad-ota-digital.md#p75--01a24013-6b28-78f0-bd60-cbb7595b7b5a)。

**S76 MC诊断完成；S77端口错误已修复**：S76的DCC码变化与纯失配/良率边界见[原诊断](source-docs/364_最新蒙卡诊断.txt)。S77按未改变的正式原图/版图重LVS/PEX，更新calibre为200标量口/305603实例；原TB I83与定义均200端且顺序匹配，网表0错误0告警。原三角各1 ps启动0errors、各27warning，**S77当轮未完整10 ns性能、未重DRC；此旧几何启动验证不覆盖后续P70压缩版**。[修复报告](source-docs/368_修复结果.txt)、[S77](archive/sst-predrv-ffe.md#s77--01a23c64-244d-7902-9b78-981de7230829)。 P70现已另交付新calibre及正式验证，见[报告376](source-docs/376_RESULT_20261204.txt)，不要继续把S77的305603实例当当前压缩提取总数。

**S70新版诊断与S71正式ADC交付**：344/345均含TG/INVX2，TT仍486 ps双高且DFF内部恢复不足，SS另有上游缺码；30–40 ps仅未验证建议。随后当前新原图每相再加2INVX2＋2TGX4，S71正式layout_LVS/calibre更新、798实例/49口绑定、54关键节点、2818物理器件/全RC核验，LVS/ERC/几何DRC通过两提示，导入0/0；未新瞬态。两时钟C约+1.9%/+1.6%、R各+3 Ω，不能称毛刺已修复。[诊断图](attachments/349_tt_latch_comparison.png)、[节点CSV](source-docs/351_关键节点对照.csv)、[S71](archive/sst-predrv-ffe.md#s71--01a23b7b-1521-7c70-868b-2b6e510bb98e)。

**S72五个ADC中间view清理完成**：layout_clock_work、layout_probe_work、calibre_clock_work、calibre_probe_work、physConfig_probe已删，正式view/备份、798绑定54标签保留；**S69的INVX2/layout_ADC_CLK仍无删除回执**。[S72](archive/sst-predrv-ffe.md#s72--01a23ba7-b338-7a10-9169-01e2e114aec7)。S73/S74普通TEXT操作建议与S71后仿电气标签分别归档。

**P28 历史交付（当前物理视图位置见S58）**：按用户指定从 layout_work247 恢复正式 layout_LVS；比较器 6.33×4.22 µm、较 4.40 高度版再小 4.09%，TOP 物理外框不变。外侧 COMP_OUTP/N 限定区域逐层镜像、再生交叉段中心对称；子块 M6 凹口已修，比较器独立及 TOP 均 LVS/几何 DRC/ERC 通过，各保留两项原工艺全局 warning。PEX285 和正式 48 端口 calibre 已更新，CalibreView 零告警/零错误，xRC formatter 仍有 16 warnings。相对 PEX255，COMP_OUTP/N 静态 C 增 6.437%/4.539%，不代表全 TOP 镜像或电气完全匹配；独立加载通过，TB config 默认仍为 schematic DUT，未性能后仿。[本版交付与关联证据](source-docs/199_delivery291.md)。P29–P35 知识库发布记录保持；P36 最终交付证据已归档且本轮来源未变；S51 新三模块拼接最终交付、静态寄生结果与目标差距已归档；P37/S52 维护回执已归档；P38压缩版已交付后被P39布局纠正取代，P39相邻输入对管版已交付，P40仅清理两份FVF中间视图；P41的SST L1/L4引出与正式提取已完成，详细报告已存。P42中断的未完整请求已原样保留；P43独立inv256已交付，但CC和最差布线响应矩仍高于原192版；P44中心汇流试验CC未降且R增约14.6%，已拒绝候选并复验恢复17版。S53最终仅为通过验证的私有候选，正式库未覆盖；S54低R私有候选已完成，部分路径仍较原版更差；S55用户新授权另存layout_lvs2已执行，但对当前公共原理图LVS未通过；S56已完成三份指定查看版图的guard/接口收紧，原calibre未覆盖，对当前公共原图仍不匹配。P45旧原图对应的时钟/ADC数字优化已交付；P46按新原图完成时钟/ADC/4b数字比较器的正式版图与calibre，静态收益有限且有局部代价；P54后续清理CLK/ADC三份临时view，CMP两份仍无清理回执；S57用户明确反向按OTA的layout_OPT_RVIA尺寸同步schematic，5MOS已改、LVS/ERC通过，未新做DRC/PEX。

**P59正式交付及清理完成；后续保存波形检查见P60**：用户自己加完延时后明确要求重画/提取，实际 **ADC1_CODE_DIGITAL每相新增3常导通TG＋2INVX4**，旧“先不改”不再约束这次版图实现。来源报告正式layout_LVS/calibre已更新验证，LVS/ERC/几何DRC通过、两工艺提示，导入0/0和49口/全部器件R/C核对通过；bbox面积+2.64%。本轮M5候选对另一候选两时钟总C约少0.9%/1.0%，反相最坏R增0.18%，不是全电路性能收益。**P59当时未重跑三角瞬态；P60随后检查用户保存的新0–10 ns三角结果，未见旧整拍双高，但仍有SS eql脉冲问题，非完整性能签核**。两个临时view layout_adl_work/calibre_adl_09已按用户精确确认删除，备份保留，正式哈希/重开保持；来源completed。报告补齐bbox684.0893 µm²、114变更via、2710MOS/62804R/29962C及formatter16warning；CK_2G/CK_2GB输入侧C增约1.018%/0.531%、net013布线一阶矩亦增，不能只报末端C下降。[完整报告](source-docs/317_RESULT_20261203.txt)。[09整体图](attachments/316_whole_09.png)、[记录](design-ledger.md#p59按用户已加延时的新原图更新adc版图与calibre正式交付及清理完成时序未复验)。

**S64新组合已正式交付；S63独立EN作为历史基线**：USB_TX_HW/SST_POSTSIM_WITH_EN具schematic/symbol/layout/physConfig，EN layout从17.52×64压到13.92×64 µm（−20.55%），M6行横带128→48（−62.5%，非所有电源面积）。组合37.61×64=2407.04 µm²，128模拟使能逐位实际连接，原TX上级确认SST DVSS/EN CVSS接CVSS，三VDD域保持独立。EN/组合/原SST基线分别本轮LVS/几何DRC/ERC通过、两工艺提示；运行副本补真实电源名，未改通用设置。25保护文件哈希保持、重开组合2实例/84口绑定。**未PEX/组合calibre/后仿/EMIR，未删除view**。[报告](source-docs/325_RESULT_20261203.md)、[实际互连图](attachments/324_parent_final.png)。S63完整TG/裸核心验证范围及旧独立EN见[原报告](source-docs/323_RESULT_20261203.txt)，不可混用各版本数字。

**P64/P65 ADC历史版交付及清理完成；较新实现见S68、S71**：用户撤回误发CML消息继续ADC，正式layout_LVS/calibre更新；49口/2798物理器件/65827R/32001C核验，LVS/几何DRC/ERC通过两提示、xRC零错误，原框27.38×24.985 µm/764旧实例保持。部分时钟互连C较旧版增加约3–11%、交付轮未重跑时序；layout_eql_work/calibre_adu_11已按清单后用户答复删除，正式文件/备份保留。[P64](archive/pad-ota-digital.md#p64--01a23aad-7085-7d93-8aa4-cf04a874c3e6)、[P65](archive/pad-ota-digital.md#p65--01a23ac8-6940-7693-a35a-27c49d4833d3)。

**S65 CLK_BUFFER历史交付及对称性限制；P68要求继续完全对称优化**：按用户无M10条件核查并替换I64为USB_TX_HW/CMLBUFFER2，旧layout3无M10但独立PV不通过，正式使用修正layout。CLK_BUFFER/layout、physConfig与CMLBUFFER2/layout正式交付，6实例/7口绑定、378.896 µm²，两对象本轮LVS/几何DRC/ERC通过两提示、最高M7。新增连线同层等长/via匹配；**输入环境/绕行及QEC内部仍非全镜像、未PEX/性能/EMIR，不宣称RC完全一致**。无原顶层同口径面积基线，未删工作view，LCE-2066仍保留。[报告](source-docs/330_RESULT_20261203.txt)、[图](attachments/329_CLK_BUFFER_layout_overview.png)。

**P66/P67占空比诊断完成，DCC仍为建议**：固定边界去M12/整链失配得到54.10512%/53.11579%，基线55.34922%；链内失配增量2.23343个百分点，去参数不等于删器件或已验证优化，未做等延时/等驱动INV对照。旧115与119整TB不完全同版，DCC/50%±1%未获用户采纳实施。[报告](source-docs/333_RESULT_20261203.txt)、[P67](archive/pad-ota-digital.md#p67--01a23b00-04a6-78a1-9b5c-71a4ec8913a8)。

**P68 CLK_BUFFER副本验证完成，正式覆盖尚待确认**：layout_SYM_WORK面积301.609 µm²、−20.40%，LVS通过/几何DRC0，保留两工艺提示。器件/M1/M2/电源镜像，交叉反馈逐层等长等孔但非逐图形镜像；未PEX/性能。来源自动审批拒绝覆盖layout/layout_QEC_CORE/physConfig，正式版未改、备份保留。[最终副本图](attachments/340_sym06_layout.png)、[P68](archive/pad-ota-digital.md#p68--01a23b08-509b-7f00-9874-12cd981edbf7)。

**S66/S67诊断建议及S68交付为历史；新ADC见S71**：每相+TGX4、前三INV改INVX2，用户要求layout/layout_LVS都修后直接复用，正式ADC layout_LVS/calibre已交付。独立INVX2与ADC集成LVS/几何DRC/ERC通过两提示，导入0/0、49口2794器件65869R32016C核验；裸核心仅父级验证，xRC45/16warning仍保留，未新跑时序。末级外部C约+0.2%、等效R变化<0.1%，局部C降约24%–26%，不代表全寄生下降。[验证报告](source-docs/341_RESULT_20261203.txt)、[S68](archive/sst-predrv-ffe.md#s68--01a23af8-2b46-70f0-97b6-10764175e2a1)。

**S69原三项清单的后续状态**：S72已清ADC的layout_clock_work/calibre_clock_work；INVX2/layout_ADC_CLK没有删除回执，旧layout_ADC_CODE仍不在本次清单。[S69](archive/sst-predrv-ffe.md#s69--01a23b25-df54-76d1-a5b6-930c56749f88)、[S72](archive/sst-predrv-ffe.md#s72--01a23ba7-b338-7a10-9169-01e2e114aec7)。

**P60旧版eql诊断/P61–P62问答；新版交付见P64、故障复现见S66**：同新电路Interactive.341/340、后仿匹配正式calibre。SS短相等窗口69→39 ps、net3低11.25 ps，eql峰0.878→0.181 V；7.85 ns持续高则是CK_2G采样晚30 ps跨理想ADC码界，后仿A=B=0下逻辑正确。P61建议只对I2613专用A/AB分支配套延时，保留共享数据/采样分支，0/20/40/60 ps待扫描；会压缩输出setup，不能解决上游码不同。P62量得SS旧CLK后半链50–57 ps、整链82–89 ps，建议先40 ps再扫30/40/50/60 ps，输入/负载不同不能照搬。**这些问答当时未修改电路或新跑仿真**；P63按用户新版本实现，不把助手建议当用户固定指标。[报告](source-docs/321_RESULT_20261203.txt)、[P61全文](archive/pad-ota-digital.md#p61--01a23a76-0c31-7873-83ec-d2cd7e3db15b)。

**P54三份临时提取清理完成**：CLK_2G_BUF/calibre_acm_10、ADC1_CODE_DIGITAL/calibre_acm_14/15已由来源备份后删除，两块各只留正式 **calibre**；物理版图、原图和保留提取内容未改，未包括four_bits_comparator两份临时view。

**P55–P58历史双高诊断/方案，P59实现新时钟延时；P60已有保存波形的有限复核**。既有Interactive.336的SS/TT/FF证据指向net02/eql→I27/net03毛刺被I31主锁存捕获成约0.49 ns错误输出；同相FF时钟差<0.1 ps，TT D提前5.3 ps回低仍未恢复。TB主动50 mV/100 MHz扰动不等于IR drop，旧前仿INVX2与当前INVX4也不是同版对照。没有改电路/重跑性能仿真。后续助手建议在I2670/Y→CLK及I2673/Y→CLKB各加两级INV、先试额外30–50 ps，**未验证、不是用户固定规则**；换相为半周期量级须查数据竞争/跨拍。P57图上clock_control符号名与P55诊断对象不同，实际实施前重读当前master/接口。[完整诊断](source-docs/309_诊断报告.md)、[三角波形](attachments/308_three_corner_capture.png)。

**P49原192版SST只读CC诊断已完成**：实际第三路为 **SD_OUT&lt;3&gt;/SDB_OUT&lt;3&gt;**，不能直接套用TB中未知层级的SD&lt;3&gt;。L&lt;1&gt;/SD_OUT&lt;3&gt;总CC **55.802085/17.116594 fF**，含对电源耦合、不含另计Cg及MOS本征C；差 **38.685491 fF**，TST内部节点/电源/数据/其他分别贡献差额 **50.58%/27.69%/18.23%/3.50%**。22/4slice的自身负载TST约1.251/1.243 fF每slice；L1额外含内部INV192输出，驱动侧约18 fF且含部分M5连接，第三路外部驱动不在cell内。main主干19.03 µm比第三路26.23短，邻线与电路边界须分开看。报告没有逐电容几何坐标，不能把fF精确归到单条金属；**无改版图、新提取/DRC/LVS或性能仿真**。[完整诊断](source-docs/303_RESULT.txt)。

**P50–P53仍是方案讨论，先不修改**：用户要求先说明降CC方法及走线损失，再决定采纳；后续询问接受面积增加/电源布线取舍时可降多少，未给实施确认。来源提出短栅接入、拉开邻线、局部Y/电源避让与换层，并披露R、供电及其他SD通道的代价。**5–10 fF、降至约46–51 fF（9%–18%）是助手工程估计，实际可能更低，未新PEX验证或获用户认可为保证值**；分区1–3/2–4/2–3 fF是目标分配，不是已算出的可删除电容，不承诺30%/50%。原192/22slice及独立inv256历史分开，未执行候选改版。

**P48 OTA新变体正式交付完成，旧calibre已不适配**：**USB_TX_HW/OTA_NOISE_CC_lvt_2/schematic、layout_OPT_RVIA** 正式重开与已验候选一致，8口LVS正确/ERC0/几何DRC0，保留两工艺提示；22原图/61物理MOS含dummy换LVT，MOS尺寸、m、排布及原图连线保持。R/C外部m1，R0内部2段、R1内部8段并联保持 **799.245/199.81125 Ω**；C1单个92指、lr2.12 µm、M1–M7、**127.476 fF（+0.0036 fF/+0.00282414%）**。C/R0中心x37.115 µm，四对dummyR镜像，底边增 **1.025 µm**，drawing面积 **366.802→386.81025 µm²（+5.45%）**；仅新R/C及接入的对称性已核，不代表整OTA全镜像。484顶层金属via对象共6676cut、每对象≥2，不代表重验全部PCell内部接触。**未PEX/更新calibre/性能仿真，旧calibre不能当新版提取**；旧layout及原OTA_NOISE_CC保持。[正式报告](source-docs/294_RESULT_20261202.txt)、[与正式几何一致的work14图](attachments/293_work14_layout.png)。

**S60独立BACKMON_CP_ADC历史基线；较新压缩结果见S61**：S60 **USB_TX_HW/BACKMON_CP_ADC/schematic、symbol、layout_LVS** 完成，实际drawing **39.65×37.40 µm＝1482.91 µm²**；24口LVS正确/ERC0/几何DRC0，两工艺提示及LVS合并/歧义提示保留。顶层17个层级实例；两组模拟连接新增金属/via逐层镜像，346个新顶层via为280双cut＋66四cut，审计不覆盖全部复用单元内部；无PEX/calibre/性能后仿。原BACK MONITOR未改，父级未替换symbol。[报告](source-docs/298_RESULT.txt)、[终版图](attachments/297_final.png)。

**S61压缩版已写回，50%目标未达，清理仍待确认**：**USB_TX_HW/BACKMON_CP_ADC/layout_LVS** 最终图标 **37.820×29.350 µm、1110.02 µm²**，相对S60的1482.91 µm² **减少25.15%**，没有达到用户整体减半目标≤741.455 µm²。来源最终报告顶层 **LVS正确、几何DRC0、ERC0，保留两条工艺提示**；原图直接截取用户原连线，20功能实例参数/连接核对一致，TG拼接实际两列共享dummy，关键模拟新增连线逐层镜像、金属via双cut或四cut。ADC核心约711 µm²不是整个模块面积；前期998.62 µm²只含器件布局，不可替代最终含布线外框。**未提供新版PEX/性能或calibre更新证据**。[最终图](attachments/301_final.png)。

来源列出 **7个临时view** 等用户确认，**尚未删除**；具体对象见[模块记录](design-ledger.md#s61backmon_cp_adc压缩版写回减2515但50目标未达清理待确认)。来源轮completed不等于面积目标和清理全部完成，本同步只归档清单，不转发确认问题或执行删除。用户原图截取/两dummy/减半准则继续优先。[原始要求图](attachments/299_codex-clipboard-514fd146-74b0-48aa-8747-6c73f1a76058.png)。

**S58 SAR物理视图当前位置**：用户要求两个SAR的layout/calibre先移出原处并暂存USB_TX_HW。来源已将 **SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_5b_400M → USB_TX_HW/ADC5B_PHYS_HOLD**（layout、calibre），**SAR_ADC4b_ch1_v2 → USB_TX_HW/ADC4B_PHYS_HOLD**（layout、layout_LVS、layout_sym273、layout_work247、calibre）；原两个cell只留schematic/symbol。7个目标view经原生复制、内容核对及新进程重开，源原目录移入任务归档保留，未删除。**无新DRC/LVS/PEX/性能仿真**；4b旧layout已有缺失时钟master仍保留，不能称依赖完整。**test_SAR_5b/config仍绑定旧位置calibre，后仿前需调整；本次未改测试平台**。其他子模块保持原库引用，不推广为全项目物理view迁移。[转移报告](source-docs/288_RESULT.md)、[用户指定对象图](attachments/287_codex-clipboard-5a752e08-f0fa-44af-b73d-13e64d9f90ab.png)。

**P29–P35 知识库发布记录**：来源报告已创建私有 [layout-knowledge 仓库](https://github.com/dlutICengineer/layout-knowledge)，首批上传 123 个文件、当时 77 轮/1363 条消息；该数字是发布时快照。用户随后要求每半天更新，并单独创建置顶聊天；来源报告已将每 12 小时发布任务迁至“Layout 知识库 GitHub 自动同步”。本轮仅归档这些记录，没有检查或操作 GitHub/第三段聊天；聊天→技能于2026-12-03由每小时改为每两小时，2026-12-04减半至每4小时、2026-12-06再减半至每8小时、2026-12-07再减半至每16小时，与每12小时技能→GitHub是两个独立任务，不能据此声称实时同步。[过程与边界](design-ledger.md#p29p35知识库-github-发布及独立同步任务)。

**P39 FVF相邻输入对管版已交付，优先采用本轮纠正**：用户要求**不要大改原布局，两个输入对管不要远离，按原图左右相邻**，并明确dummy自行加入原理图。当前 **FVF_BUFFER/layout_LVS** 恢复左右同排输入管、电容在上方、小管与四组关键走线左右镜像，独立源体阱保留；**MD_P/MD_N已同步schematic**，原功能器件参数/连接保持。面积 **35.50×12.05 µm=427.775 µm²**，比最初454.475小 **5.9%**，75%仍未达；来源报告LVS正确、ERC0、几何DRC0，两工艺提示保留，未提供本版PEX/性能结果。[用户布局参考](attachments/255_codex-clipboard-4e2fcd45-4fbc-4039-9351-c73679daa4e3.png)、[本版最终图](attachments/257_fvf55_layout.png)。**P40已清理**本次layout_compact31、layout_pair51，保留最终layout_LVS、原layout、schematic、symbol与备份；本同步只记录，未执行清理。

**P38历史压缩版已被P39取代**：整个bbox75%目标对应≤113.61875 µm²，当前PCell输入有源区与电容约135.21 µm²已超目标。该轮最终294.65 µm²、少35.17%，阶梯整体MPP，guard–异网M1最小0.175 µm，LVS/几何DRC/ERC通过，两提示保留，明确未PEX/后仿。但其上下分离输入管被用户否定，**294.65和0.175均不得冒充P39当前版数值**。[历史终版图](attachments/254_fvf40_layout.png)、[阶梯guard要求](attachments/250_codex-clipboard-a2061734-916a-4de8-8b0d-207ec4cb5f21.png)。

**P43 独立inv256已交付；P44追加试验无净收益，已恢复17版**：**USB_TX_HW/SST_DRV_POST_SIM_inv256** 的schematic/symbol/layout/calibre已保存，原两SST/INV192哈希保持。N/P宽4/3（26.88/34.56 µm、L30 nm）、4×32指，补4条横向M6 VSS到顶层DVSS。用户新教学：**信号线适当加宽且拉开信号间距、优先降CC，仅针对信号线，不套用电源线**；已保留来源直接写入的准则并补可追溯出处。独立INV及TOP LVS/几何DRC/ERC通过，143端口和正式提取网表核对通过；xRC提示保留、未性能后仿。L4等效R **28.1091→25.5421 Ω（−9.13%）**，但CC **55.7531→59.8416 fF（+7.33%）**，总附加C **58.2114→61.9789 fF**，最差布线响应矩也上升，不能称30 ps边沿已修好。[完整对比](source-docs/262_RESULT.txt)、[INV图](attachments/261_inv256_15.png)。**P44追加试验已结束，未净改善**：中心汇流候选20通过INV/TOP LVS/几何DRC/ERC和全耦合PEX，但L4 CC **59.8416→59.8824 fF**、等效R **25.5421→29.2761 Ω（+14.619%）**、最坏布线矩 **2.0170→2.1371 ps**，故拒绝20并恢复17版。恢复后器件/端口/金属/过孔精确一致，INV/TOP复验通过，正式calibre从未被20覆盖且哈希保持。原256较192的前级附加布线C **+10.28%–11.55%** 仍是既有代价；未瞬态/眼图/PVT。[试验及恢复报告](source-docs/267_FURTHER_RC_RESULT.txt)、[已弃用候选20图](attachments/266_inv256_20.png)。

**P41 SST main节点引出与正式提取已完成**：两模块 **L<1>/L<4>** 在现有M5上设输出观察pin，无额外长引线或新增转层；两个顶层及四个子单元schematic/symbol同步，**143标量端口**。**USB_TX_HW/SST_DIFF_GROUPS** 为 **layout_LVS7 / calibre_LVS7**（复用完整TX_CHAIN补原图两电容，TX_CHAIN也加pin），**SST_DRV_POST_SIM** 为 **layout / calibre**（原图无两电容，未加）。独立LVS正确、ERC0、几何DRC0（各两工艺提示），RCC重提后器件及全部寄生R/C端点和值与Spectre一致；**xRC PDB各45、FMT各16 warnings/0 errors**，CalibreView及临时/正式Spectre网表生成均0 warning/0 error，复制后连接检查状态已刷新。旧正式提取替换、仅两份calibre_L1L4_check临时view清理，备份保留；**未做性能后仿**。旧ADE/config端口缓存须刷新绑定并Recreate。[本版详细报告](source-docs/258_RESULT.txt)。

**S53–S56链路当前状态**：S53私有紧凑版面积 **3358.95 µm²（−52.822%）** 但FFE→PRE R较原版增36.9%–103.2%，原定覆盖清单没有执行。S54按“寄生第一、面积可增、暂不写回”完成 **USB_CP_DENSE_PRIVATE/TX_FFE_PRE_DRV_SST/lowrc_native6** 及 **calibre_lowrc1201_review**，对冻结schematic_tight的LVS/几何DRC/ERC通过、258端口/170267R/79732C/5570器件及导入核对通过，CalibreView0告警/0错误，xRC45/18提示保留。PRE→DRV R较原版降18%–34%，成对R差0.137%–0.898%；FFE→PRE较S53 R降33%–42%、信号CC降27%–29%，但 **SD2/3较最初版R仍高8.00%/17.36%、总C高18.16%/63.68%**，未全链性能签核。[详细双基线对比](source-docs/273_RESULT.txt)、[S54最终图](attachments/272_layout_preview.png)。

**S55另存及S56收紧已交付，验证仍限冻结原电路**：S55用户要求另存查看后，S56已更新 **TX_FFE_PRE_DRV_SST/layout_lvs2、PRE_DRV/layout_lvs2_TXCHAIN、SST_DIFF_GROUPS/layout_lvs2_TXCHAIN** 三个指定视图。10条MPP及下方M1收短累计91.68 µm、删去24组多余低层电源塔，实际供电/M6/M7保持，guard最小0.155 µm；DRV靠PRE 1 µm，外框 **53.84×61.25=3297.70 µm²（再少1.82%）**。八条PRE→DRV R降1.6%–7.4%，但SD_OUT2总C+0.527%/信号CC约+1.29%，C0接入布线矩约+1.2%–1.3%。冻结LVS/几何DRC/ERC及RCC通过，保存几何标签一致；**原calibre未覆盖，不对应当前公共原图通过**。[报告及5份关联证据](source-docs/277_refine1201_bundle/refine1201_publish/RESULT.md)、[本版图](attachments/276_layout_preview.png)。

**S56原图差异已核清，本轮未改原图**：C0 nr70→80、两组各加理想35 Ω、仅SST_GROUP加A/Y同接net011的INVX16；main改名net011但新增L4悬空，父I659旧141口对子143口发生位置错配。不能仅补端口就认定LVS会通过，也不擅自实现理想电阻、删INV或回滚电容。两处INV/TG异电源N-well间距0.82 µm、该工艺最低0.8 µm，保留不强压。[逐实例审计](source-docs/277_refine1201_bundle/current_schematic_delta/RESULT.md)；当时用户[空隙](attachments/274_codex-clipboard-4685e52f-24cc-473f-ac5f-39ad5025daa1.png)/[guard](attachments/275_codex-clipboard-de2d093d-d766-4c10-b1ad-ad8030f488e7.png)要求作为历史依据。

**P46最新原图版已交付，时序改善未验证**：CLK_2G_BUF/**layout_LVS_RVIA+calibre（10）**、ADC1_CODE_DIGITAL及four_bits_comparator/**layout_LVS+calibre（15）** 均按当前原图重验/重提；现有INVX4两个版图直接修为2指N210/P270 nm、L30 nm，原布局外框保持。比较器最终仅保留I31/I28 net6各3段M4→2段，net015/net03改M5试验因电源C/RC增大撤回。ADC两net6总C少0.84%/2.87%、信号CC少1.17%/4.02%；**I31/net6、net03及独立CMP CLK布线矩分别+0.40%/+1.20%/+3.32%，最大门极路径R仍约2046.6 Ω，仅少约0.088 Ω**。三块LVS/ERC/几何DRC通过、两原工艺提示保留，6/49/20端口及全部R/C/MOS网表核对通过；未性能后仿。INVX4旧独立calibre未更新，layout仅在ADC上下文验证。**P46当时5个acm临时view保留；P54后续已清理CLK/ADC三份，four_bits_comparator两份无新增清理回执，P45旧许可不能套用**。[详细结果](source-docs/283_RESULT.txt)。

**S57 OTA限定按版图改原图已交付**：用户明确把 **USB_TX_HW/OTA_NOISE_CC/schematic** 管子及R/C尺寸同步到 **layout_OPT_RVIA**。依据实际PCell及新GDS，修改M9/M11的W/L/指数量、M30/M35/M34的L；其余17MOS及R/C已一致，C1 m6、R0 m2、R1 m8保留。33实例的连接/端口/位置/方向/master不变，仅schematic/sch.oa变，Check & Save0错误0警告，新CDL对新GDS **LVS CORRECT、ERC35项结果0**；LVS歧义与ERC运行时提示保留。layout、schematic_POSTSIM、symbol和calibre未动，**无本轮DRC/PEX/性能验证**。此明确反向同步只适用本次OTA，不覆盖P46按原图修版图的方向或其他模块参数保护。[报告](source-docs/286_RESULT.md)、[用户对象图1](attachments/284_codex-clipboard-db97dcef-22d7-461b-baa4-320d345de257.png)、[图2](attachments/285_codex-clipboard-fd3bdb48-623b-4e40-b085-3440fdde80a6.png)。

**P45旧原图对应的时钟与ADC数字优化已交付（新原图见P46）**：用户报告联合后仿时序异常，但指定先优化时钟及触发器寄生，不查具体时序。**USB_TX_HW/CLK_2G_BUF/layout_LVS_RVIA**、**ADC1_CODE_DIGITAL/layout_LVS** 及各自正式calibre已更新，6/49端口和全部寄生/器件网表核对通过，LVS/几何DRC/ERC通过且保留两提示。ck_2gb信号CC降12.146%，ADC net95/net96布线R降7.446%/10.462%，Q3/Q4互耦降39.926%；**net96总C增1.066%、DOUT_delay2及部分FF内部响应仍恶化**。四FF反馈拉直曾拟撤回，隔离比较后最终保留；07几何与已提取05精确一致。未后仿，不宣称时序故障已修复。用户精确批准的3个临时calibre视图已删除，备份保留。[报告](source-docs/270_RESULT.txt)、[对象截图](attachments/269_codex-clipboard-6bf7f6d0-0e31-44e2-8c97-d27b95f7657f.png)。

**P36 FVF_BUFFER/layout_LVS 历史交付（当前版见P39）**：34.30×13.25 µm、454.475 µm²，9端口及器件/源体连接匹配，**LVS 正确、ERC 0、几何 DRC 0**，两项工艺提示保留。左右输入/调节 PMOS 独立 N-well、体接本路源输出，四对被审计关键网的金属/过孔镜像；607组金属过孔均至少双cut，两个阵列交界实际两列dummy。初次DRC通过后仍查出用户guard间距不足0.15 µm，最终修到最小 **0.155 µm** 并复验。原schematic/symbol/layout哈希保持；**明确未做PEX或后仿**。[验证记录](source-docs/241_fvf_delivery.json)、[最终预览](attachments/240_fvf25_layout.png)。

**S51 两项历史交付，目标差距保留（S53继续再压缩）**：bk0923 的 **layout2_lvs / calibre2_lvs** 已交付，原layout保留，**576.905625 µm²、比S50再小21.65%**，额外75%未达到；137处实际两列dummy、21条共享MPP、guard–异网M1≥0.15 µm。新 **USB_TX_HW/TX_FFE_PRE_DRV_SST** 已有 **schematic、symbol、layout_LVS、calibre**，通过新依赖 **SST_DIFF_GROUPS/layout_TX_CHAIN** 补齐当前原图两只70指/1 µm电容，原SST layout_LVS7与PRE版保持。公开拼接版重新导出后 **LVS正确、几何DRC0**（两项工艺提示）、全部图形层XOR0、Calibre导入0 warning/0 error；仍有 **xRC45条提示、0 error，缺密度窗口而用名义金属厚度**。完整cell外框含边界/M9为 **116.24×61.25 µm、7119.70 µm²**，仍约1.90:1，近方形目标未充分满足；FFE→PRE连接1.415–3.160 µm。PRE→DRV四组成对R差 **0.056%/1.526%/0.106%/0.072%**，第0组C差 **10.467%**；PRE第1路INVX128与其他路INVX64等原电路差异保留，不能称四路完全匹配。**未做瞬态、PVT、Monte Carlo或fill后签核**。[bk0923报告](source-docs/243_RESULT.txt)、[拼接简报](source-docs/247_RESULT.txt)、[完整寄生与范围](source-docs/248_RESULT.json)、[最终预览](attachments/246_layout_preview.png)。

**S50 紧凑 layout2_lvs 已交付**：原 layout 保持恢复，另存版为 **56.97×12.925 µm、736.33725 µm²**，较 S49 助手版面积少 **73.427%**；继续调用几何未改的核心。**18 条真实共享 ROD multipart path、80 处实际两列 dummy**，guard–异网 M1 最小 **0.155 µm**，LVS 正确、几何 DRC 0、两项工艺提示保留。原始 PEX 已完成，**已有 calibre 未覆盖**。末级时钟平均 R 约降 36%，但两组 R 极差/均值仍 **8.67%/1.52%**，SD 平均 C **增约4.8%**，未后仿；配套 QEC 子视图依赖父级 guard，不能独立当完整带 guard 的单元使用。[报告](source-docs/235_RESULT.txt)、[最终预览](attachments/234_layout2_lvs.png)。S51 的进一步压缩/拼接另行验证，不能继承这些结果。

**S49 历史交付已完成，FFE 布局随后被 S50 要求恢复重做**：两块正式 layout/calibre 曾通过 LVS、几何 DRC 0（各两项全局提示）、PEX、保存几何和参数/连接核对、正式 Spectre 网表生成。FFE 导入零告警/零错误，但 xRC 仍有 **16 warnings**；counter 导入仍有 **20 条 FDI3034**。末级 CK3/CKB3 的 R 离散 **1.30%/1.85%**，不代表外部 CK——后者仍为 **51.32%**；相比本次内部短线候选，末级平均 C 增 **20.3%/18.9%**，并非旧正式版到新版全链改善。报告已给 R/C 定义与完整数据，仍**未运行后仿，也未创建 FFE→PRE_DRV→DRV 三模块连接顶层**。[S49 完整交付证据](source-docs/230_交付与四路寄生核对.txt)。S50 只明确原 layout 的恢复，未说明 calibre 是否同步恢复，不能假定两者现已配套。

**S48 已交付 counter 与独立 5b 比较器**：`USB_TX_HW/CP_idea_5b_counter`、`5_bits_comparator` 的正式 **layout/calibre** 已写回，counter 的 I2570 恢复层级调用；I31/D、I28/D 的原理图/提取观察节点已核对。两块 LVS CORRECT、几何 DRC 0，各保留两项 deck 提示；正式几何与验证版一致，提取器件/寄生参数及端点核对通过，正式 Spectre 网表生成均 0 error/0 warning。counter 导入仍有 **20 条 FDI3034**，12 个 MOS 长度已纠正，xRC 提示保留。按 nominal 的 **Cg＋ΣCc** 比较，pair_pulse/A_GREATER_D/B_GREATER_D 分别降低 **84.88%/33.72%/58.75%**，pair_pulse 同端点等效寄生 R 约降 **21%–28%**；**未跑瞬态，不能称 -20tt855m 双高故障已消除**。[交付与寄生口径](source-docs/224_交付与寄生对比.txt)。

**S46 已答复定位方法**：来源称核对 IC6.1.8 帮助后，选中完整实例路径，右键 **Highlight on Schematic** 或 **H** 可定位高亮；双击贡献值是下钻。15% 被解释为所选输出指标方差的估计贡献，不是该 MOS 自身失配；截图 R²=N.A.，估计可信度仍需核实。按实例路径添加临时百分比文字仅为方案，没有执行标注或证明原生百分比注释功能。[用户截图](attachments/220_codex-clipboard-2a66ff0f-84f8-499a-9a59-494c852cf8f6.png)。

**S47 已答复单角结果操作**：在指定角的具体结果格右键 **Print** 或 **Direct Plot → Main Form**，来源说明可保留多角仿真、只取该角数据。普通 Printing/Plotting 中未确认“每次自动固定一个角”的默认开关；一次选中不代表持久配置，也未生成自动脚本。截图三角结果均显示 canceled，不能作为成功多角仿真的证据。[用户截图](attachments/221_codex-clipboard-59420cd3-62a7-42f8-b74f-08d49d08b547.png)。

**S44 已核实当前接口**：`back_monitor_5bit_adc_lvt_replica_line` 的 schematic、symbol、Spectre termOrder 均为 **77 端口**，新增的是 **`COUTER_RESET`**（保留实际拼写），父级 `ADC_BASED_CP_WO_MSB_EARLY_16DECODER/schematic` 的 I79 已将其接到 RESET。对截图旧 76 端子调用，来源建议 Check and Save、完整 Recreate，必要时保存后重开会话；旧网表/缓存是优先排查方向，未记录用户重建后的 77/77 结果，不应再声称 symbol 少 pin。[原报错截图](attachments/213_codex-clipboard-ae0170b6-7d43-49ec-a919-2b44db42d016.png)。

**S45 两处启动故障已修复**：TEST_BACK_monitor 的实际故障是 counter calibre 的 **OSSHNL-109 连接检查状态过期**，与 S44 端子数量错误不同；核对 150,072 个实例后更新状态，参数/端点及寄生保持，三个角网表/模型展开/拓扑检查均 0 error。MC 测试平台四组等效并联理想电压源形成回路，已在用户释放编辑锁后停用四个重复项，保留全部 180 个原图实例。**仅 1 个 mismatch 采样点的 DC 与 1 ps 瞬态通过**，未验证完整 30 ns/全部样本/良率，SOA 等 warning 保留，ADE 正式设置未改。[修复报告](source-docs/216_RESULT.txt)。

**S43 已交付**：counter 按新原图局部更新，278 个原有物理组件及端口位置、26.325×22.700 µm 外框保持；clock 上下外侧 guard 各内收 **0.12 µm**，最近异网 M1 间距 **0.185 µm**，外框/端口不变，不宣称整体面积缩小。两块 LVS 正确、几何 DRC 0，各保留两项工艺提示，R/C/CC 已提取并回写原 cell 的正式版图和 calibre。counter 导入保留 **20 条 FDI3034 层级提示、0 error**；曾把 12 个 40/60 nm MOS 长度误取为 30 nm，已按提取网表修正并核对器件参数/寄生值，正式版与验证版属性/端点及版图 XOR 一致。clock 导入零告警/零错误；未瞬态后仿。[详细交付记录](source-docs/212_RESULT.txt)。

**S42 已完成配置恢复**：通用入口恢复原工艺 calibre.rcx、默认 calibre 和原 Arrayed 设置，专用规则不再污染通用入口；同份 PEX 原生导入零错误/零告警、连接/RC 一致，已后台加载并回读三个主 Virtuoso 会话，现有电路和 calibre_LVS7 未改。91,940 条 warning 主要是导入许可状态重复提示，并非同等数量版图违规。P22 5b 的 9 个时钟口 DRC、标准单元副本/5 实例请求及 m=9 编辑锁仍未解决；P21 父草稿状态保持。覆盖边界以清单和同步状态为准。

**2026-11-30 首次每日重点核对**：既有 guard 共用/跨阵列边界、域隔离、长条 guard–异网 M1 ≥0.15 µm、clock 局部 0.15–0.20 µm、实际两条 dummy、S41 一条 poly 局部例外、真实 MPP、双独立 cut/poly→M1 例外、短 poly、真实走线对称、层级复用和参数保护均可在必读准则定位。只读检查 S 最新轮次又发现用户要求恢复原布局、助手版另存 `layout2_lvs`，压紧两条 dummy、敏感节点优先短接，并再次要求 FFE/FIR guard 共用；已在准则更新 S24 的历史范围，S49 写回不能视为用户接受。[每日核对原始证据](daily-audits/2026-11-30-first.json)保存原始用户消息和逐项审计；**此为独立每日核对，当时完整归档覆盖 P35/S49，未推进小时同步水位；本轮小时同步已补齐 S49 最终答复及 S50 已有全部可见消息，保留该审计证据**。

**P37 / S52 维护提醒确认**：此前两轮均completed，各只有1条可见助手答复，表示下次操作前重读准则、不扩大局部例外或沿用历史验证；S明确本提醒不触发重画/重复验证。来源触发元数据为codex_app.send_message_to_thread，未出现新的可见用户教学消息。仅按维护确认归档，不新增或重复提炼用户规则、不触发工程操作/跨聊天通知。[对应来源](design-ledger.md#p37--s52维护提醒的助手确认)。

## TOP decap 与 dummy 专题（2026-12-03）

用户明确要求学习三 CHIPLET 库和被引用的 decap，并保存到 skill。[只读核查与使用方法](chiplet-decap-dummy.md)：M1–M2 是 MOS 去耦，M1–M10 参考版增加 M2–M8 MOM；RX 的 806 个去耦按域计数与原图相符；记录插空阵列、DMEXCL/POBLK、BLOCKER、局部 PO 补齐和多层装配。含精确视图差异、DRC/LVS/PEX 边界和原生证据位置；**未运行本次签核，独立 DUMMY 库未展开**。专题在来源S75工程学习中直接保存，当时未推进归档水位；本次自动同步已完整归档S75并保留专题/原图字节，水位按已读来源更新。[S75完整来源](archive/sst-predrv-ffe.md#s75--01a23bc3-4843-7c62-9596-3438f06650d2)。

## 读取顺序

来源中的维护摘要须按上下文识别：即使位于 user 角色，“用户授权的版图重点每日提醒”“用户授权的 GitHub 版图知识更新”也不自动等于用户亲自新增教学或工程操作授权。全文可归档；外部贡献与重复提醒不反复提炼为用户准则，实际用户的后续认可/纠正再按既定优先级处理。外部贡献入口、接收目录及接收/投递状态由相应任务维护，本定时同步保留而不改写。

1. [用户优先准则](user-rules.md)：每次版图任务必读，包括例外和修改权限。
2. [错误修正与工程教训](lessons.md)：操作、验证、PEX、MPP、面积与寄生的真实教训。
3. [模块与版本记录](design-ledger.md)：定位历史 cell/view、参数、结果和未完成项。
4. [逐轮检索索引](turn-index.md)：覆盖 P01–P76、S01–S81，每轮指向完整来源。
5. [报告与附件目录](artifact-catalog.md)：相关报告快照、用户附件副本和未能复制的来源路径。

## 按主题找原始记录

| 主题 | 来源轮次 |
|---|---|
| 高速寄生优先、低于1G对称优先、INV8低C/CC、20Gb/s与12ps | S80最新教学已入库；私有候选物理/PEX/有限TT已验，SD_OUT1约17/18ps、3约13.3/14.7ps，目标/部分guard未达；未正式写回，报告391 |
| VCDL固定摆放修尺寸、裸核心复用及外部guard上下文 | P72/P73两view已完成、未新calibre；5M1端口齐全，父级负责阱/衬底接触 |
| CP_CLK_LINE_POSTSIM固定14级、M3/M5比较、偏置隔离与正式calibre | P74正式layout/calibre交付，报告382；P75精确两临时view已清理，未时序后仿 |
| 当前ADE 194/200端口缓存与用户Recreate | S79已核Interactive.169三角200/200逐序正确、约0.8/10ns无ERROR，完整性能未检查 |
| 新TX后仿194/130端口错误与旧calibre | S77已修：正式重LVS/PEX、200口calibre/305603实例，原TB 200端逐序匹配、三角1ps启动0errors/各27warning；未完整性能/未重DRC，报告368 |
| 最新MC样本3、DCC_EN/ENB与四相时隙/眼宽 | S76报告364，121/122固定失配但控制码不同；MC0 50点/MC1 11点及各指标最差点分开，有限眼宽非BER/良率 |
| 数字主干横竖方向、CHIPLET TX 参考 | [实测专题](digital-routing-directions.md)：P70参考 M4/M6 横、M5 竖；当前信号 ≤M5 时采用 M4 横/M5 竖，电源 M6 横/M7 竖保持；参考学习不授予M6信号使用 |
| 当前四模块TX、PRE密电源/低层pin、反向共享VDD与bias | P69当前新原图、AZ＋EN/ENB及CDF已同步，子模块各回原cell；4实例/200口正式TOP验证交付，25项清理完成；P69无新calibre为当轮状态，S77已补正式200口提取；P70正式压缩−50.1126%与新calibre交付，原TB200口/全RC通过、SD类寄生恶化；报告376 |
| ADC 54后仿节点标签、全部器件绑定、新版提取与清理 | S70新的344/345诊断；S71当前798实例/49口/54标签/2818物理器件交付，CSV351，两时钟C/R代价及未瞬态；S72五ADC临时view已删，INVX2旧项未确认 |
| TOP去耦、插空、layout_dum/DMEXCL/POBLK/PO填充 | S75；[专门知识页](chiplet-decap-dummy.md)，三CHIPLET库＋实际引用PAD_IO decap masters只读，精确view/域/工艺区别，无当前签核 |
| PAD普通TEXT注释及不依附图形的文字 | S73–S74 Create→Label/Manual/text-drawing建议，非后仿网络标签或已执行GUI |
| LVT TG尺寸、模拟EN贴SST、绑定及两模块拼接 | S63完整TG与独立EN已交付，裸核心按父级验证；S64正式SST_POSTSIM_WITH_EN 37.61×64、128实际模拟线，EN13.92×64/−20.55%、行M6横带−62.5%，EN/组合/原SST分别LVS/几何DRC/ERC通过两提示；无PEX/EMIR，不再是仅摆放图 |
| 4b比较器双高、DFF主锁存恢复、时钟补延时/换相 | P55既有三角波形只读诊断：net02/eql→I27/net03毛刺被I31锁成整拍；供电源扰动/INVX2→X4对照限制；P56–P58两支路30–50 ps只是历史建议；P59用户已加真实TG/INV延时并授权版图/提取，正式view已更新，未验证双高消除 |
| CLK与ADC最新calibre及临时提取清理 | P54明确两块各只留calibre，备份后删除CLK acm10及ADC acm14/15；不包括CMP临时view、不构成新验证 |
| 原版SST的CC归因、面积/供电取舍 | P49完成原192诊断：55.802085/17.116594 fF，TST/电源/数据/其他差额占50.58/27.69/18.23/3.50%；P50明确先不改，P51/P53仅条件讨论面积与供电，5–10 fF降幅为助手未验证估计 |
| MOS工作点ron的Y/K后缀 | S62截图问答：来源解释9.423Y Ω为9.423×10²⁴ Ω、403.2K为403.2 kΩ，并结合PMOS VGS为+479.4 mV解释近似关断；限定该工作点，不是用户设计Ron目标或新验证 |
| FVF/input buffer、源体短接、独立阱与动态体节点 | P36/P38历史交付；P39纠正不要大改原布局、输入对管左右相邻，电容在上；MD_P/MD_N同步原图，当前layout_LVS为427.775 µm²、比原始小5.9%，LVS/ERC/几何DRC通过，75%未达；P40仅删两中间view |
| FVF_BUFFER2、两侧dummy、bias对称与guard压缩 | P84初版layout_LVS/calibre交付；P85按最新原图L150nm补22MOS+2Rdummy、182器件版交付；P86不同体节点隔离下压环候选PV/PEX通过，正式写回未完成；报告454 |
| SST_DIFF_GROUPS / SST_DRV_POST_SIM 的 main 观察端口 | P41已交付；L<1>/L<4>现有M5观察pin，143标量口/13总线列项；DIFF为layout_LVS7/calibre_LVS7，POST为layout/calibre，四子单元接口及TX_CHAIN pin同步；LVS/DRC/ERC/提参网表通过，xRC提示保留，无性能后仿 |
| L1/L4慢边沿、INV256 ULVT独立变体及RC取舍 | P43已交付独立inv256及calibre，R降9.13%但CC仍增7.33%/7.76%，最差布线矩增加，未后仿；信号加宽须同时拉开信号间距，优先降CC且不套电源；P44试验20使R增约14.6%且CC未降，已拒绝并复验恢复17/正式calibre保持；前级布线C较192增10.28%–11.55% |
| 知识库 GitHub 发布、12 小时同步及置顶聊天 | P29–P35；来源报告私有仓库首次发布及独立任务创建；本自动化只维护两聊天到本地技能的同步（2026-12-07起每16小时） |
| 已有子版图优先复用、指定库选择、4b Calibre/TB 端口 | P24–P28；完整模块复用；P28 PEX285/正式 48 端口 calibre 已交付，TB 默认仍为 schematic，后仿须重新绑定 |
| 短 poly、poly→M1 单孔例外、比较器压缩与单一正式 calibre | P25–P28；P28 高度 4.22 µm 已交付，子单元 M6 已修并独立通过，新提取记录输出 C 增加 |
| 两段聊天所画版图的名称汇总（含初稿） | P23；按库列 68 个名称，不能作为完成或签核清单 |
| P/N 分区、物理层次展开、dummy 拼接、合法旋转 | S01–S04、S07、S09；S40/P21 明确 dummy 重叠后实际两条，P22 延续用于 SAR；S41 对 clock/window 新提出内部一条 poly |
| 信号层、电源方向、宽线与电容权衡、PAD M9 例外 | P02–P04、S14–S17、S20–S22 |
| Guard 共用/融合、跨阵列重复边界、供电域隔离、真实整体 MPP、双孔与 0.15 µm 间距 | P07–P12、P20、S23–S26、S39–S40；S40 的 NANDX8_lvt 窄双独立方孔参考；S43 clock 上下 guard 目标 0.15–0.20 µm，需同时满足注入层边界；S50 新纠正 FFE/FIR guard 共用，完整来源与每日核对证据均已保留 |
| OTA map、Miller 电容、GBW/PM 与 PEX | P01–P06、原始 OTA lessons 文档；S57原OTA尺寸同步已完成；P48新OTA_NOISE_CC_lvt_2全LVT/R-C m1正式PV及重开验证完成，C+0.00282414%、面积+5.45%，旧calibre未重提，不能用作新版提取 |
| SST 等效 R/C、跨 slicer 匹配、poly 450 Ω | S05–S06、S18–S19、S27–S30 |
| PRE_DRV、FFE 四路径与顶层链 | S16–S17、S20–S26；S49 复用核心并报告正式写回，14 组局部布线匹配、末级时钟 R 离散约 1.3%/1.9%；时钟平均 C 增 19%–20%，完整链路延时/蒙卡未验证；S50 原 layout 恢复、layout2_lvs 紧凑版已交付且有残余 RC 差；S51 用户明确先完成 bk0923 面积压缩、再做低寄生近方形拼接；圈出位置后定位为四组 PI；layout2_lvs/calibre2_lvs 已交付、再小21.65%，SD寄生下降但输入/部分时钟增加；随后TX_FFE_PRE_DRV_SST四view已交付，缺电容/电源接入问题已修；116.24×61.25 µm仍偏长方形，成对R最大差1.526%、第0组C差10.467%，xRC45提示/名义厚度，未后仿；S53新一轮分别再压子模块≥25%/拼接≥50%，要求跨单元/模块接口实际两dummy，子模块约426 µm²/少26.19%、LVS/几何DRC通过，3962组落点双孔、PEX导入0告警0错误；S53私有候选LVS/DRC/ERC/提参通过、正式未覆盖，FFE→PRE R增36.9%–103.2%；S54明确不准写回、寄生优先于面积，S54最终lowrc_native6通过冻结原图LVS/DRC/ERC及提参导入，较紧凑版FFE R降33%–42%/信号CC降27%–29%，SD2/3仍较最初版更差；S55新授权另存layout_lvs2已执行，当前公共原图LVS失败；S56三个查看view已更新为53.84×61.25 µm，10guard/M1收短，PRE→DRV八路R降1.6%–7.4%且有局部增C；冻结LVS通过但公共原图存在C0/35Ω/I0/L4/141vs143差异，原calibre未更新 |
| PAD ring、SPI、54 个 PAD、ESD、容量 | P15–P19 |
| TSPC、CLK_2G_BUF、div5、decoder、ADC 数字 | P06–P13、S08；P45旧原图时钟/FF优化交付且有局部代价；P46已按新原图补CLK两级INVX8及ADC四INVX4，修原INVX4两view并保持布局，三模块正式LVS/DRC/ERC/PEX与calibre交付；只留net6短接、M5试验撤回，有限RC收益及局部代价；P54已清理CLK/ADC三份，CMP两份未见清理；P55完成双高只读诊断，P59按用户新延时电路更新layout/calibre，P60保存三角10 ns未见旧整拍双高但eql仍异常；P63/P64新ADC加8支INV-TG-INV/删两时钟TG、保原框，正式layout/calibre交付，P65两临时view已清；S66新343三角双高、前342还含I8/I9，先统一拓扑再诊断；S66/S67诊断/延时建议完成，S68按新原图增TG/改INVX2，两正式view直接修；正式提取/网表核验交付完成（报告341），时序未验；S69原三项清单后由S72清两个ADC项，INVX2项无回执；S71较新版54标签/798绑定/2818器件正式交付，时序未验 |
| CLK_BUFFER、CMLBUFFER2/QEC差分链、同名INV复用 | S65旧正式378.896 µm²/非全镜像；P68 layout_SYM_WORK为301.609 µm²，LVS/几何DRC通过两提示，交叉段只层等长等孔；正式覆盖待来源确认，未PEX |
| CP_CLK_LINE_POSTSIM、10 GHz MC占空比 | P66/P67完成固定边界重放、M12敏感性及DCC问答；去失配非删管，旧115/119非全TB同版，等效INV比较/DCC设计未实施；报告333 |
| SAR ADC、CDAC dummy、m=9、Calibre 自动设置 | P13–P14、P21历史；S60独立BACKMON_CP_ADC交付1482.91 µm²、24口LVS/ERC/几何DRC通过；S61正式压缩版1110.02 µm²（−25.15%）、顶层LVS/ERC/几何DRC通过；50%目标未达，7临时view尚未删除 |
| 4b 2G SAR、比较器短路径、5b/4b 子 cell 的 layout_LVS 同步 | P22历史子块状态；P27/P28历史4b交付；S58将两个SAR父cell的7个物理view暂存到USB_TX_HW/ADC5B_PHYS_HOLD及ADC4B_PHYS_HOLD，原处留schematic/symbol，未新验证DRC/LVS/PEX，5b旧config绑定待使用前调整 |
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
- [脱敏审计](archive/redactions.jsonl)：仅记录凭据移除的消息标识、类型和原因，不保存凭据内容。
- [同步状态](sync-state.json)及[同步日志](sync-log.jsonl)：增量边界、变更统计及验证结果。
- 两个 `*-artifacts.json` 保存历史文件修改与图像引用，作为追溯线索；不表示这些文件现在仍存在或仍为最新版。

检索示例（把路径设为本技能目录）：

```powershell
rg -n 'M9|multi_path|0\.15|450|m_ov_nf|OSSHNL' references/user-knowledge
```

原始对话、附件及项目报告为用户私有工程资料，不因基础技能采用 MIT 许可而自动公开或重新授权。需要实际服务器连接时沿用当前可用的授权连接方式；知识库不保存登录密码。
