# 模块、版本与历史结果

时间边界：2026-11-27 初次导入，并于同日约 20:53（Asia/Shanghai）捕获 P21/S40 的自动增量快照。下表是来源聊天及所链接报告中的交付记录，不是本次重新跑工具的结果；活跃工程可能继续变化。正式修改前从服务器/当前文件核对 cell、view、原理图、哈希及真实报告。

## 工程环境

- 主要库：`USB_TX_HW`；SAR 工作库：`SAR_4bit_2G_1p9m_hyj`。
- 历史工程根：`/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U`。
- 参考库/单元：`PAM3_TAPE` 的 NN_DRV_lvt、TSPC_svt_X4_DQ/Layout_LVS_V2；`PAM3_TAPE_LAYOUT` 的 DFE；`CHIPLET_HD/TX_ALL_TOP` 和 DATA_RX_TOP。用户口头 DATA_TX_TOP 经确认实际为 TX_ALL_TOP。
- MPP 参考实际为 `USB_TX_HW/INVX4_lvt/layout_LVS`。
- 所有服务器写入限 `/home/hyjiang/`，复用已安装工具及原 PDK。日志中出现的版本、license 路径仅为历史环境，当前需只读确认，不改系统。

## 版图名称汇总入口

P23 用户要求“名字即可”，来源助手按库列出 **68 个名称**：`USB_TX_HW` 32 个、`SAR_4bit_2G_1p9m_hyj` 36 个，同一 cell 的多次改版合并列名并包含初稿。[完整按库名单](archive/pad-ota-digital.md#p23--01a22000-32e7-7c20-aec3-28819e713828)。名单是来源助手依据知识库整理的检索入口，不是本次核对服务器后生成的现存 cell 清单，也不证明所有版图已经交付或通过 DRC/LVS；各对象仍以其版本记录为准。该轮没有批准 P22 的 5 个实例替换，也没有报告 m=9 解锁或 5b 剩余 DRC 清零。

## SST / PRE / FFE

| 对象 | 历史交付/状态 | 来源 |
|---|---|---|
| SST_GROUP/SST_GROUPB | 早期 layout_sym_pnr、layout_compact_r270 是布局阶段；后续合法器件方向取代旋转方案 | S02–S04 |
| SST_DIFF_GROUPS | 后期使用 `layout_LVS7` / `calibre_LVS7`；P+/P− 右侧局部 M9；默认内部信号≤M5、电源M6横/M7竖 | S20–S24 |
| PRE_DRV | `layout_OPT_DRV` / `calibre_OPT_DRV`，保持横排，左入右出；0.15 µm 长条 guard 微调已在 S26 交付 | S16–S17、S26 |
| 4_tap_FFE_FIR | `layout_POWER` / `calibre_POWER`；M6/M7 网格，S22 新增94组M1→M6连接；长条guard间距S26已更新 | S21–S26 |
| SST_DRV_POST_SIM | `schematic/symbol/layout/calibre`；64有效slicer、4边缘dummy；poly合成449.914 Ω，原版约601.217 Ω；两条W=0.475、L=0.630 µm，每条约899.828 Ω | S30 |

SST_POST 保持整体排布和 MOS，电阻中心每侧外移0.075 µm、外围每侧外移0.15 µm，总宽增加0.30 µm，不能说总面积缩小。LVS CORRECT、几何DRC 0且保留两项提示；GDS 5248处连接无单孔；78,454 R、41,196 C与PEX一致。网表生成已验证，波形后仿未运行。

历史 R/C 数字必须带版本和测量口径：

- INVX256_lvt：等电位漏极边界下输出互连约P侧1.3266 Ω/N侧1.2283 Ω；C0=0.505726 fF，CC=13.788522 fF。手工近似1.3 Ω、Y对地7.85 fF、A–Y耦合6.45 fF；21 fF只适用等幅反向切换粗估。[S05–S06]
- LVS3 的VDDQ 3.021→0.289 Ω、90.4%改善依赖M9主引脚及所述激励，不能代表完整后仿；后续M5/M6/M7约束版本取代该高层方案。[S14–S15]
- LVS5 对内P+/P− R差<0.1%，但跨编号P支路133.42–146.29 Ω、N支路132.93–150.99 Ω；MIDDLE C2.521–3.142 fF。LVS6改善离散，仍不等于所有路径完全一致。[S18–S19]
- LVS7在25组、编号0–24等流下每侧附加R约8.82–8.96 Ω、完整差分约17.8 Ω；32组约7.75–7.87 Ω。单slicer约132.69–135.37 Ω，不含MOS/功能poly。[S27]
- “每条poly减445 Ω”已撤回。600−25×8.9≈378 Ω仅为条件算式；实际采用用户指定的约450 Ω。[S28–S30]
- PRE四对输出C仍有残差，FFE四路R相近也不能推出整体tap延迟完全相等；外部PRE→DRV/整TX互连另需验证。[S16–S24]

## OTA / 数字模块 / SAR

| 对象 | 版本与历史状态 | 来源 |
|---|---|---|
| OTA_NOISE_CC | 从SYM3、MILLER3、POWER2/3到新原理图REV1，再到保留版 `layout_OPT_RVIA`；整体MPP已做。P12那次0.15µm覆盖因活跃GUI锁未完成，不要当已完成 | P01–P12 |
| OTA Calibre | cell专用 `OTA_NOISE_CC_pex.runset`，修复59条_noxref；0导入warning/error不等于无工艺提示 | P05 |
| TSPC_lvt_X4_DQ/X8_DQ | `layout_LVS`，参考SVT结构，M1–M3；参数按实际LVT原理图，不复制参考器件型号 | P06–P11 |
| div5_TSPC / CLK_2G_BUF / QEC | 保留`layout_LVS_RVIA`；div5紧凑实例8.135×3.345µm、CLK9.825×3.345µm；边界2 dummy、连续guard、双孔 | P07–P11 |
| NOR | `layout_LVS_TSPC`；原生MPP与双孔核对 | P08–P11 |
| 4_16decoder | `layout`，历史LVS/几何DRC/ERC通过 | P12 |
| four_bits_comparator | `layout_LVS`；作为ADC数字子模块，168晶体管版本在该轮检查 | P12 |
| ADC1_CODE_DIGITAL | `layout_LVS`；面积671.72→559.07µm²，减少16.77%，28条MPP；记录见P13过程更新，不能因该轮最后暂停SAR而漏掉数字完成状态 | P12–P13 |
| SAR_ADC4b_ch1_5b_400M | P22 再压缩 m12 为 34.20×23.945 µm、约小 8.8%；LVS/ERC 通过，DRC 余 9 个时钟口问题，DFCND4BWP30P140 副本替换尚未获确认/执行 | P13–P14、P22 |
| SAR_ADC_5B_POST_SIM | SAR工作库中的独立schematic/CDAC/layout；C8 m由12改9，dummy补齐，890.87µm²、缩20.58%；LVS/几何DRC/ERC通过，未后仿 | P14 |
| SAR_ADC4b_ch1_v2 | P28 从 work247 恢复正式 layout_LVS，比较器 6.33×4.22 µm，子块与 TOP LVS/几何 DRC/ERC 通过；PEX285/48 端口 calibre 已更新，输出 C 较 PEX255 增 6.437%/4.539%；独立加载通过但 TB 默认仍 schematic，未性能后仿 | P22、P24–P28 |
| usb_tx_comparator_4bit/5bit | 普通SVT、schematic/symbol/layout_LVS；500ps周期、200ps高脉宽、5fF输出、nominal RC。尺寸8.235×7.8与9.045×8.7µm；SS setup 150.1/171.6ps。历史TT/SS/FF/SDF通过，未包括完整耦合及下游系统 | S08 |

OTA早期SYM3以x=37.115µm为中轴、35个下部实例右移4.915µm，是特定版本操作。MILLER3固定75个非MOM实例、6个MOM镜像。POWER3增强金属后M9源端回流R下降17.55%，net032 C增1.42fF/11.79%；这些取舍不构成性能改善声明，后续原理图已更新。

- P22 用户要求修复 5b SAR 子单元未跟随顶层更新的问题，4b 2G 同样回写各自 cell 的 `layout_LVS`；来源确认此前顶层展开/局部修补留下部分旧子版图。工作库备份已报告完成，不能把逐批回写进度当所有子单元已完成。
- P22 来源核对：4b 实际比较器为 `StrongARM2_bk`，输入对管和尾管均 6.4 µm；CDAC 固定电容倍数 125，按当前原理图保留，已标忽略的理想比较器/测试器件不绘入物理电路。比较器到 CDAC、再生输出到判决逻辑优先安排短路径，器件/连线环境成对核对。125 与 5b C8 的 m=9 属不同版本/对象。
- P22 当前局部结果：5b `StrongARM2_review/layout_LVS` 和 4b `StrongARM2_bk/layout_LVS` 均已由来源报告按各自当前原理图 LVS 通过、DRC/ERC 无违规；4b 首轮尾管时钟/公共源极短接及 via 凹口问题已修复后复验。另有 10 个采样开关、位逻辑、异步时钟及共用门电路子单元报告回写 `layout_LVS`、分别 DRC/LVS 通过。这里记录来源声明，未由同步重新运行 EDA。
- P22 本次 CDAC 进度：5b m=12/m=9 分别回写 `SDAC_SW5b/layout_LVS`、`SDAC_SW5b_POST_SIM/layout_LVS` 并报告 DRC/LVS 通过；两版 CDAC 父单元已建 `layout_LVS` 直接调用子单元，成对连接先通过 LVS、两处对称金属间距后续修好，已报告两版 CDAC 拼接 DRC/LVS 通过。
- P22 的 4b CDAC 采用共质心、外围一圈和内部补位共 **55 个接地 dummy**，功能电容数量不变；Calibre 已识别 **187 个电容**，同网端板紧凑拼接未报电容规则错。电源落点碰地线立柱、开关区间距/连接、局部台阶和 PMET 边界经修整后，来源报告 **4b CDAC 完整 DRC/LVS 通过**。TSPC 三级换层单孔已补双孔，伴随阱缝修复后也报告新的 DRC/LVS 通过；另三个小单元独立通过，未提供可据此推断全部子单元完成的清单。
- P22 当前局部/5b 结果：4b 采样开关已按原图尺寸、相邻两条共享 dummy 完成，DRC/LVS 通过；异步时钟保持原图较强驱动，采用 `asclk_dylogic3_CI1st_2G` 的方案，阱间距/台阶/电源孔规则修整后也报告 DRC/LVS 通过。原 NAND 版图宽度与当前 schematic 不符，已修正并 DRC/LVS 通过。**5b 两版顶层及已更新子单元重新通过 DRC/LVS**；此前仅有 label、缺原生端口的小单元已进入补齐/核对流程，不能把“已更新子单元”夸大为所有层级均已无遗漏。
- P22 前阶段：4b 顶层已写入 **`SAR_ADC4b_ch1_v2/layout_LVS`**，但仍在布线：左右 CDAC 镜像、比较器嵌中间、采样开关贴近阵列，比较器侧缓冲就近，`valid→CLKC` 反馈尽量短。三条 CDAC 参考跨接上 M5 后报告该局部 DRC/LVS 通过，为比较器保留更直接低层通道。比较器输入/采样节点成对采用同层次/线宽/过孔数量，最新仍是镜像连线规划和电源集成状态。[顶层阶段图](attachments/165_top70_floorplan.png)
- P22 引用归库进展：4b/5b 等价 schematic 引用已归回 hyj 并核对连接/器件参数，4b 时钟明确使用 `asclk_dylogic3_CI1st_2G`。归回后 5b 的 m=12/m=9 两版顶层再次 DRC/LVS 通过；这不代表 P21 back monitor 父级采样拓扑或未布线问题已解决。
- P22 前阶段：**4b 顶层完整 LVS 已通过**，先前两处对称采样输出断点修复后，器件数量/参数/端口均对应。几何 DRC 在补齐互连后曾从 420→46→**17 处**，最后两组双孔仍有包围与邻线间距冲突，正在调整孔阵方向；此前未完成互连时的 DRC 0 属过时阶段，不能作最终结论。当前候选主要外框约 **35.74×39.48 µm**，来源报告修复中未扩大，尚无最终面积/交付验收。[最新局部过程图](attachments/168_detail98.png)
- P22 关键路径数据：比较器输出到完成检测逻辑两支路规划长度约 **3.65/3.625 µm**、换层次数一致，需以写入后的真实几何及提取核对，不能称完全等长或已证明延时。M6 横/M7 纵电源继续避开采样开关内部 M6 电容；拼接处阱区/M6 间距亦曾修整。[阱区过程图](attachments/167_vt86.png)
- P22 窄 NAND 控制端口靠 guard 的问题采用局部留足 0.15 µm 接入余量；可调延时子单元局部 guard 外移 **0.05 µm**，保持整体 multi-path，已独立 DRC/LVS 通过，顶层 LVS 保持通过。该阶段尚有几何 DRC；下述前一版清零结果随后取代它。关键路径 PEX/提取延时及性能验证仍未报告完成。
- P22 **再压缩前的 4b 版本已完整通过 DRC/LVS，ERC 为 0**，来源报告外框保持约 **35.74×39.48 µm**；5b 两版及相关子单元验证记录齐全。33 个有效子单元均有各自 cell 下的 `layout_LVS`，备份核实、原有文件无缺失。VPP/VPN、比较器 on2/op2 的顶层金属及过孔逐层镜像一致，**988 组顶层过孔至少双孔**；这是顶层审计范围。[该阶段版图](attachments/170_final107_layout.png)及[比较器路径](attachments/171_final107_comparator_path.png)
- P22 前阶段静态 RC 尚未完成：独立提取流程的模板层次过滤设置需要修正。该配置问题不影响对应版本 DRC/LVS，但该阶段未给出 R/C；下述再压缩版已有静态 RC 对比，仍无性能后仿结论。
- P22 用户后续要求 **5b/4b 参考 CP counter 再压缩、MOS 交接两条实际 dummy**。新 4b 电容列距和采样器 guard 收紧后，相关子单元及 CDAC 层级已报告 DRC/LVS 通过，连续 multi-path/局部电源与完整 dummy 环保留；这更新此前新 CDAC 尚有局部 DRC 的状态，不等于新顶层已通过。[counter 参考](attachments/172_compact110_counter_layout.png)
- P22 两版 5b CDAC 开关已由侧边竖排改成紧密横排，保留两条共享 dummy 与整圈电容 dummy。小台阶、过孔包围不足、电源横线间距以及电源端口标注先后修正后，**两版压缩 CDAC 子单元均报告 DRC/LVS 通过**。新 5b 顶层把时钟驱动放到底部逻辑两端，输出触发器排一行，仍在同步子单元和布线验证，旧顶层报告不覆盖新排布。[m=12 顶层阶段图](attachments/175_top5b131_m12_floorplan.png)
- P22 4b 曾拟把时钟驱动旋转放入两侧采样器之间，并估算再缩面积约 15%；**整体验证发现旋转违反栅极方向规则，来源已决定恢复原朝向，15% 估算需修正**。仍利用采样器中间空位、压紧底部逻辑，关键连线重新配镜像；新顶层电源/信号和整体验证未完成。[该次候选规划图，非最终合法版](attachments/174_top124_floorplan.png)
- P22 前次报告的写入限制（尚无解除回报）：`SAR_4bit_2G_1p9m_hyj/SAR_ADC_5B_POST_SIM/layout`（m=9）被现有 Virtuoso 窗口以编辑方式锁定。来源已请用户保存关闭后回复，同时继续 4b/另一版 5b；**截至本快照未收到解锁答复**，询问中的“先保留当前版”选项不是用户已选择。不能删锁/杀进程绕过，也不能把计划中的 m=9 紧凑顶层写回当已完成；本同步未介入 GUI 或发送催问。
- **P22 4b 再压缩版当前结果**：来源已报告 LVS 通过、几何 DRC/ERC 均为 0，尺寸 **33.76×37.30 µm**（相乘约 1259.25 µm²），较前一版约缩小 **10.7%**。压缩后的浮阱/采样互连、窄 M1 线端宽度、落点与局部间距已逐项修复；比较器相关两组顶层差分金属/via 镜像一致，新增顶层过孔至少双孔。先前旋转违规的约 15% 估算不可沿用；前一版 988 组 via 数也不能自动作为新版计数。
- **P22 当前静态 RC 比较**：来源报告 4b 比较器输出和主时钟电容略降，关键路径 R 基本持平；压紧 CDAC 后 **VPP/VPN 提取电容增加约 2.4%–3.0%**。这是面积与寄生的已报告取舍，未提供可据此承诺性能的波形/延时结果，**没有运行后仿真**。同步只归档来源数据，未独立执行提取或验证。
- P22 5b 新进度：两版 CDAC 总成已经 DRC/LVS 通过；旧顶层做过的 dummy 裁减/guard 拼接未完整回到子单元，这轮继续回填。采样器多余 dummy 裁减后及两个边界调整子单元均重新 DRC/LVS 通过；保持 MOS 接口两条实际 dummy，不能由局部裁减推导全局删除许可。
- P22 来源曾尝试只在 `SAR_ADC4b_ch1_5b_400M/layout` 展开 **27 个逻辑实例**并整理复制端口，自动审批因改动范围及连通风险拒绝，随后向用户询问但未见同意。**后续保留层级的方案消除了 guard 接触孔冲突，来源明确“不再需要展开那 27 个实例”**；该提议已经被替代，不作为待同步执行或待用户批准的必要步骤。审批事件仅记录当次范围，不建立全局禁止展开规则。[拼接冲突过程图](attachments/176_top166_conflict.png)
- **P22 5b m12 当前结果**：保留原层级，逻辑行共用重合 guard、寄存器行两端补衬底接触；电源、比较器对称连线和控制互连已接入。`SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_5b_400M/layout` 当前 **34.20×23.945 µm**（相乘约 818.919 µm²），较前版约小 **8.8%**，来源报告 **LVS 通过、ERC 为 0**，比较器关键差分线镜像一致；**几何 DRC 尚余 9 个时钟口问题**，没有宣称最终通过，未报告本版完整静态 RC/后仿结果。当前版本已备份。[当前 m12 版图过程图](attachments/177_progress210_m12_layout.png)
- P22 本阶段修正：密集电容控制端口先用 M3 横向引出再换层；局部缩窄引出线、将双孔移到开阔处，未撑大整体外框。DRC 标记从约 590→70→35→9，剩余为标准单元内部金属限制下的时钟口双孔接入；此前“新 5b 未报面积/未通过 LVS”被上述结果取代，不能把过程下降趋势写成清零。
- **P22 新的单元副本请求尚未执行**：来源拟在 **`SAR_4bit_2G_1p9m_hyj/DFCND4BWP30P140/layout_LVS`** 创建标准单元副本，仅调整一处内部金属接入，并仅替换 **`SAR_ADC4b_ch1_5b_400M/layout` 中 5 个对应实例**；原 PDK 单元和原理图不改，之后需子单元/顶层 DRC/LVS。来源自动审批以可能影响其他设计为由拒绝，随后请求明确确认，**截至本快照没有用户答复，未获许可且替换未执行**。这与此前已被替代的“展开 27 个逻辑实例”是两个不同提议，不能混淆或沿用授权。[来源询问 `call_2cfb39e563bd4d41bd9c1a85f27efe58` 与 P22 最终答复]
- P22 最终答复再次确认 4b **33.76×37.30 µm、约小 10.7%、DRC/LVS 通过**；m=9 `SAR_ADC_5B_POST_SIM/layout` 仍需来源用户保存关闭以解除编辑锁。**轮次状态为 completed、来源聊天 idle，仅表示该次答复已结束；5b m12 DRC 与副本授权、m=9 写入仍未解决**。同步仅归档，不代为确认、改版图或操作 GUI。


### P24：4b Calibre 接口修复与后续复用

**版本边界**：以下 81/81 和 PEX 数量是 P24 当时原图的修复记录；P25 用户删 pin 后目标已更新为 48，不能作为 P27 新版接口或新 PEX 的结论，见后续记录。

- 用户报告后仿端口报错及 Calibre 导入问题；实际对象 `SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_v2/calibre`，TB 为同库 `test_SAR_buffer_w_FVF_buffer_bk1017/config`。[SFE-46 截图](attachments/178_codex-clipboard-f3b88493-5f92-4e3d-af3c-54a62be39ce9.png)、[TB 窗口标题](attachments/179_codex-clipboard-55c9b0c9-e43d-4f76-9b52-21e301e4bc82.png)。旧调用 **75 对 48** 的错误包括额外 DOUTA/DOUTB/Din 测试总线，当前原图/symbol 实为 **81** 个展开端口，物理 PEX 仍为 **48**。
- 来源最初对 Calibre view 写入被自动审批拒绝，随后用户明确选择 **“允许修复并验证”**（`01a22081-2d1a-7ef2-8cc7-fcca765271b0`），仅对应该 4b cell 的 Calibre view 和专用导入配置：先备份、临时视图核验，保留 schematic/symbol/物理版图。此项已获许可并在来源执行，不能保留为未答复，也不能将其用于 P22 的 DFCND4BWP30P140 副本/5 个实例替换。
- 来源已更新正式 **calibre**：48 个物理接口加 33 个原图已有、未连接有效电路的兼容端口，最终 **81 个定义端口对应 81 个实例连接**，逐端口映射与当前原图一致。CalibreView 导入 **128 warnings / 0 errors → 0 warnings / 0 errors**；未新增物理器件、走线或人为寄生。
- [交付说明快照](source-docs/180_交付说明.md)记录保留 **1,678 个提取器件、50,586 个寄生 R、22,548 个寄生 C**；**152,224 项连接、152,480 项参数**核对通过。实际 TB 全量网表 0 errors / 0 warnings；原 TB 模型/参数下 Spectre 展开和静态信息检查 0 errors，保留 **11 条模型、Verilog-A 和选项提示**。这不是性能后仿，未运行瞬态/DC/AC；本同步没有独立执行任何 EDA。
- 原理图、symbol、物理版图保持，未删除文件。来源备份路径为 `/home/hyjiang/compact_digital_20261125/sar4b2g_work/port222/before.tar.gz`。导入配置已持久化，保留既有 5b 配置及无关单元的原生行为；**已打开的 Virtuoso 仍需用户按来源说明加载一次 `sar_calibreview_auto.il`，然后 TB 使用 config → Netlist → Recreate**，正常后续启动自动加载。没有来源回报说明该手动步骤已完成；同步不执行该历史命令。
- 用户新增后续复用优先级：已有子版图能调用就优先按层级调用；`INV_CLK_6X` 等时钟基础单元用 hyj 库，`INVX64_lvt` 优先 `USB_TX_HW`，先核对器件参数和端口。来源已写入项目 AGENTS.md，**本轮没有批量修改已有版图实例**。P22 m12 剩余 9 个时钟 DRC、其副本请求与 m=9 编辑锁没有在本轮解决。

### P25–P27：短 poly、比较器压缩及 48 端口更新

- P25 用户要求从 **4b SAR 比较器**开始：poly 尽量短，只有 poly→M1 可单孔，压紧上下间距、提高对称性，按既有库复用并更新其删掉的 pin，最终只保留一个正式 calibre。[比较器整体局部截图](attachments/181_codex-clipboard-867a89a8-e898-4f4e-9103-a8c19feb07ee.png)、[用户标注的 poly/接触区域](attachments/182_codex-clipboard-1819974a-c5d7-431f-959a-83beceb843c7.png)。本轮要求不授权擅改器件参数或放宽金属双孔准则。
- 来源核对最新 schematic/symbol **均为 48 个展开端口**，与物理版图一致；P24 补入的 **33 个兼容端口现在应移除**。`INV_CLK_6X` 已调用 hyj 的 `layout_LVS`，并继续核对 USB 库 `INVX64_lvt` 的等效性。
- P25 上方两排器件合计下移 **0.35 µm**，保留尺寸及横向排布，poly 接触靠近栅端并改为允许的单孔，金属层间双孔。P25 轮次 interrupted，P26 是无新增用户指令的 completed 状态答复：当时仅临时比较器候选，DRC/LVS 未确认、正式 `layout_LVS` 未覆盖、临时 Calibre 未删；不能把 P26 completed 误认为设计完成。
- P27 用户明确继续到 SAR ADC TOP；后续来源报告 **比较器 LVS、几何 DRC、ERC 通过**，高度 **4.75→4.40 µm**，**比较器面积约减 7.4%**，器件参数不变。这不是整个 ADC 面积下降 7.4%，尚无本阶段新顶层尺寸或静态 RC/性能结果。
- P27 已核对 **`USB_TX_HW/INVX64_lvt/layout_LVS`** 的器件、金属、过孔与当前版本一致，可切换引用；来源随后进行顶层集成，但截至本快照没有单独宣称正式引用已回写。用户另以[位逻辑截图](attachments/183_codex-clipboard-5e2c7878-43db-4148-ac03-6134cecf794f.png)强调完整模块直接用，来源确认顶层 **`I1<1:3>`、`I82<4>` 已调用 hyj `SAR_DYN_BITLOGIC_V3/layout_LVS`**，保留层级复用。
- **P27 上次捕获阶段（后续已交付，见下）**：来源报告集成顶层 **LVS、几何 DRC、ERC 均通过**，全层级未发现单孔金属跨层连接；比较器 poly 接触按例外单孔。接下来才回写正式 `layout_LVS`、重新提取 **48 端口 calibre**、验证 TB 并清理获准临时视图。**截至本快照这些正式回写/重提取/新 TB 核验与删除均未报告完成，P27 仍 inProgress**；P24 旧 81/81 TB 验证、旧 PEX 计数和 P22 旧静态 RC 不覆盖本次新版。
- **清理授权已明确但执行有前提**：来源询问 `call_43c8eab3034a4cc5ae6e67b1d0915337` 指定只删除 **`SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_v2/calibre_portfix222`**，条件是本次重提取并验证通过、备份保留；用户 `01a220c3-79f7-7980-97ef-0771b75eaf10` 已答复允许。该对象当时不再待确认，后续 P27 已报告仅删除它并留备份；不扩展到其他 cell 的 Calibre，也不变成同步进程的删除任务。P22 5b DRC/副本询问/m=9 锁仍未解决。

### P27 最终交付与 P28 再优化

- **P27 已交付**，取代前述未回写/未重提取/未清理的阶段状态：[交付报告及 8 份关联证据](source-docs/186_delivery263.md)。正式 TOP `SAR_ADC4b_ch1_v2/layout_LVS` 为 `top252_shortpoly_reuse`，比较器 `StrongARM2_bk/layout_LVS` 为 `cmp249_final`；44 个 TOP 实例均为子模块，没有顶层重画 MOS，`I257` 已引用 `USB_TX_HW/INVX64_lvt/layout_LVS`。参考库未改。[比较器](attachments/184_cmp252.png)、[TOP](attachments/185_top252.png)
- 比较器 **6.33×4.75→6.33×4.40 µm，30.0675→27.852 µm²，减少 7.37%**。报告和 audit255 的 TOP 物理外框为 33.76×37.30 µm；hierarchy262 的原生 bbox 为 x=±17.035、y=−9.87…27.43（宽 34.07 µm），两种边界口径未由本同步核定，保留原证据，不混算面积。此轮仅比较器缩小，报告明确 TOP 外框未缩小。
- Poly 接入几何：输入管 OD 边到接触中心 0.185→0.145 µm，再生 NMOS 0.185→0.115、PMOS 0.285→0.105 µm；这是具体版本距离，不是 R/延时下降比例或通用设计值。只有 poly→M1 单孔，全层级无单 cut 金属转层/缺失 master。比较器/TOP LVS CORRECT、几何 DRC/ERC 为 0，各保留两条全局工艺 warning；未修改 deck。
- **P27 PEX255 对 PEX167 静态取舍**：on2/op2 的 C0+CC 分别 **+2.68%/+3.75%**，最坏提取 R **+0.052%/+0.027%**；COMP_OUTP/N C **+0.053%/−0.014%**、各自最坏 R 基本不变，CLKC C **−1.13%**，VPP/VPN C **−0.032%/−0.011%**。C0+CC 求和不是工作点有效电容，R 来自显式电阻网络、不含晶体管沟道。两个外侧输出的绝对最坏 R 仍明显不同（约 2145.53/959.00 Ω），不能由各自变化约零推导两支路匹配，更不能宣称速度提升。[RC 明细](source-docs/191_rc255_comparison.json)
- **P27 正式 calibre 已为 48 端口**，CalibreView 导入 0 warning/0 error，1,678 物理器件、87,636 R、36,591 C 完整保留，254,410 端点/203,573 参数核对无差异；xRC 自身仍有工艺映射、兼容性、密度、ground 配置提示，不能称整个 PEX 零告警。独立 TB 检查按 Interactive.526 模型/参数及当前连接，48/48 映射、全部提取 RC 进入网表；只加载/展开，**0 errors、13 warnings**，未性能后仿。
- **P27 TB 使用限制**：报告明确当前 config 默认仍生成 schematic DUT，独立验证才把 calibre 置于 schematic 前；用户后仿须绑定正式 calibre 并 Recreate。旧 `I108.I2:7` 在平坦提取视图无效，模型/Verilog-A/scalefactor/checklimitdest 提示保留，未暗改 ADE 测量设置。已按精确授权**只删除 calibre_portfix222，备份保留，4b cell 仅留一个正式 calibre**；其他候选 view/电路未删除。
- **P28 用户再次纠正走线对称性并要求缩间距**。来源发现正式 TOP layout_LVS 已不在、当前 layout 为原始参考，不能拿旧版自动覆盖；用户 `01a220e2-7767-7c43-a6f1-cab08a831bb8` 明确选择 **“按照那个work247优化，恢复layout_LVS”**，以 `layout_work247` 继续。此为当次基线选择，不是恢复其他丢失 view 的全局许可。
- P28 诊断外侧 **COMP_OUTP/N 扇出左右绕行/转层不同**，比较器内部再生交叉线也需配平。当前比较器 **6.33×4.22 µm**，高度从 4.40 降到 4.22、局部面积再减约 **4.1%**，TOP 外框暂不变。外侧扇出对应金属逐层镜像、再生交叉段配平，[布线过程图](attachments/187_routes280.png)。这些新改版结果不由 P27 的局部镜像面积指标替代。
- **P28 先前阶段（后续已解决，见下）**：正式 layout_LVS 恢复且 TOP LVS/几何 DRC/ERC 通过时，比较器独立仍有 4 处 M6 标记，被 TOP 电源金属覆盖；当时新提取/端口验证未完成。该阶段说明子单元必须独立检查，不能以旧 P27 报告覆盖新版本。

### P28 最终交付：限定区域走线对称与 PEX285

- **本轮已完成**：[交付报告及 10 份关联核验](source-docs/199_delivery291.md)。正式 TOP 为 `top284_symmetric_routes`，比较器为 `cmp284_symmetric_smooth`，分别写入原 cell 的 `layout_LVS`；用户指定的 `layout_work247`、原始 `layout`、schematic、symbol 哈希未变，本轮没有删除。44 个现有子模块继续层级调用，无缺失 master、无单 cut 金属转层，poly→M1 单接触例外及短 poly 保留。[最终走线](attachments/197_routes287.png)、[比较器](attachments/198_cmp284.png)
- 比较器尾管上移 **0.10 µm**、再生器件组下移 **0.08 µm**，**6.33×4.40→6.33×4.22 µm，面积减少 4.09%**；TOP 物理外框仍 **33.76×37.30 µm**。这些是本版局部几何结果，不是全 ADC 缩小比例。
- **镜像检查范围**：COMP_OUTP/N 外侧分支 **|x|>1.5 µm、−10<y<0 µm** 的 M1–M5 金属/过孔镜像差为零；比较器 on2/op2 再生段为 M3 接入及 M4 横线中心对称。中央驱动/异步逻辑入口受现有端点约束，不能扩大为整个 TOP 所有网络镜像、全部内部 C 匹配或动态延时相等。[几何核验](source-docs/200_audit287.json)、[交叉段](source-docs/202_audit287c.json)
- **子块独立 M6 问题已解决**：凹口在比较器子单元内补平，比较器和 TOP 最终均 LVS CORRECT、几何 DRC 0、ERC 0；两份 DRC 各保留 `IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1`、`DIODMY_L:WARNING` 两项原工艺全局 warning，未关闭规则。[PV 结果](source-docs/205_pv291.json)
- **本版 PEX285（typical RCC）与正式 calibre**：CalibreView 导入 0 warning/0 error，xRC formatter 0 error/**16 warnings**；保留 **1,678 物理器件、87,744 R、36,629 C**，**254,702 端点、203,719 参数**全部对应。正式 **48 端口**与当前 schematic 和 TB `I108` 逐项匹配，未加回 P24 的 33 个旧兼容端口。[导入结果](source-docs/206_final291.json)、[完整性](source-docs/207_audit286.json)、[接口](source-docs/208_interface289.json)
- **PEX285 对 PEX255，同一配置的静态取舍**：on2/op2 的 C0+CC **−1.921%/+0.331%**，最坏测量路径 R **+0.019%/+0.030%**；COMP_OUTP/N 的 C **+6.437%/+4.539%**，R **+0.005%/+0.813%**；CLKC C **+1.341%**，VPP/VPN C **+0.003%/−0.001%**（后三项 R 未计算）。输出绝对最坏 R 约 **2145.643/966.796 Ω**，各自变化小不等于两支路相等。C0+CC 不是工作点有效负载，R 为选定接入至接收栅的显式静态电阻网络、不含沟道；未宣称速度改善。[本版 RC 明细](source-docs/204_rc285_comparison.json)
- **只完成加载/展开，未性能后仿**：Spectre **0 errors、13 warnings、7 notices**，无 SFE-46，仍含无效旧保存项 `I108.I2:7`。当前 TB config 默认仍生成 schematic DUT，独立验证才显式选择 calibre 并核对全部提取 RC；用户后仿需绑定正式 calibre、Recreate 网表及重选平坦内部节点，ADE 测量设置未改。[加载日志](source-docs/209_elaboration289.log)
- 来源修改前及 Calibre 导入前备份分别位于 `sar4b2g_work/edit264/before.tar.gz`、`sar4b2g_work/verify286/before_calibre286.tar.gz`（完整服务器路径见报告）。这是来源历史交付，本同步未执行 EDA 或服务器操作；P22 的 5b DRC/副本请求/m=9 锁状态保持。

## P29–P35：知识库 GitHub 发布及独立同步任务

- **P29 创建请求**：用户要求把 layout skill 和这两段聊天建成 GitHub 仓库，并说明目前没有仓库。来源默认拟建私有 layout-knowledge，整理当时 **77 轮、1363 条可见消息**及准则、教训、交付文本；图片不上传。首次登录/设备授权未完成，不能以本地准备完成冒充已上传。
- **P30–P32 登录过程**：P30 提供登录入口；P31 用户表示已登录，但来源不能在自己的浏览器会话核实。P32 用户要求后台操作，[截图](attachments/225_codex-clipboard-eb60a7cd-9cd4-4f74-8d07-39f16980094b.png)显示账号 **dlutICengineer**；来源解释网页会话未共享给后台发布工具，并请求 Git Credential Manager 设备授权。本归档将该助手消息中的**一次性设备码移除**，原位置保留标记，身份/轮次及原因写入[脱敏审计](archive/redactions.jsonl)。
- **P33 来源报告上传完成**：用户确认授权并附[成功页面](attachments/226_codex-clipboard-63ee7047-24db-47a4-82f0-3693bbc7adc7.png)。来源称中间凭据读取中断、Git 推送连接重置，随后改用 API 完成上传和云端完整性核对；结果是私有仓库 **https://github.com/dlutICengineer/layout-knowledge**，**123 个文件**、上述 77 轮/1363 条消息的发布时快照。该数字不能作为后续本地库或远端当前计数；本次同步未独立查询 GitHub。
- **P34 用户要求每半天更新**，来源报告已创建启用“Layout 知识库 GitHub 同步”：每 **12 小时**检查技能变化，有变化才推送；原每小时两聊天→技能任务保持。来源说明排除密码/token/密钥、截图及版图数据库，不自动删除远端，失败通知。每 12 小时是周期性检查，不称实时；这里记录历史配置声明，不将它执行为本轮新授权。
- **P35 用户要求单独聊天并置顶**：来源报告创建并置顶 **Layout 知识库 GitHub 自动同步**，ID **01a22c11-2aa5-7a30-a861-cd0b0423e01b**，把 12 小时任务迁过去并保持启用、失败通知。本知识同步来源仍仅 P/S 两聊天，未读取第三段聊天、管理任务或重做发布；该聊天 ID 只供追溯。
- P29–P35 均 completed，共新增 **33 条可见消息、6 项文件修改引用、2 张截图**。prepare_layout_repository.py、publish_layout_repository.py、publish_layout_via_api.py 仅作为来源文件索引，不复制或执行，也不保存登录凭据。

## P36：FVF_BUFFER 输入 buffer 与源体短接（已交付，未 PEX/后仿）

- 用户要求按此前放大器类似布局绘制 input buffer、补 dummy，特别提醒**输入管源和体短接**。[目标截图](attachments/238_codex-clipboard-ef62d1cc-dc4b-436a-89e3-e6d94fcf69b5.png)指向 **SAR_4bit_2G_1p9m_hyj/FVF_BUFFER**。用户消息 **01a22ce4-c9b9-7fa0-a48d-9837f23b6baf**；截图所带旧日志只是截图内容，不作为当前删除授权或新操作要求。
- **原图/器件识别由来源核对**：输入为 **PMOS**，左右两路体分别接 **VOUTP/VOUTN**，新增补偿/调节输入管也同样连接。来源方案将左右分别置于独立 N-well，各自 tap 接本路源/输出节点，并与 VDD 阱隔离；不能把动态体节点接公共地/VDD，也不能在未验证时声称阱隔离与源体连接已完成。
- **旧版与早期进度**：旧 **FVF_BUFFER/layout** 只有未布线的旧器件摆放，缺新增两只调节输入管且部分网名过时。来源据最新原图重建对称 **layout_LVS**、保留原版，两侧输入管已放入；主阵列与调节管边界已报告重叠后实际两列 dummy。当时还需源体连接、局部阱环、左右对应栅双端引出、多孔源漏及对称布线；后续验证/交付如下。
- **C0/C1 原位修正**：来源曾准备删除并重建新视图里的两电容实例，自动审批因删除前确认偏好拒绝；随后选择**原位修正参数、未删除实例**。问题已用原位方式继续处理，不是本知识同步失败，也不代表用户另行授权删除。来源工程的任何审批问题不由本任务代问或执行。
- **闭合MPP失败及恢复**：阱环生成曾遇multi-path闭合端点规则，连续失败后再次整段脚本执行在来源被审批拦截。来源先只读确认失败未留下部分图形，再修端点参数，**四组multi-path阱环保存后通过ROD完整性检查**；不是未经检查盲重试，也不是本同步待处理审批。
- **首轮问题与逐项核对**：栅接触包围、poly/dummy边界、金属台阶/过孔间距、偏置短接、端口标签层及不同电位N-well间距曾不通过；来源称该工艺不同电位N-well需至少0.8 µm，数值只限当前工程。之后LVS确认最新原图 **9端口、全部器件/连接、源体短接及电容参数**；最后偏置M2台阶修正后完成LVS/ERC/几何DRC。
- **用户准则在DRC之外独立复查**：第一次“最终通过”后又查出电容接地落点到输出阱环M1间距 **0.145 µm**，小于用户0.15 µm要求，继续修正而未把DRC通过当成豁免。最终报告：VOUTP/VOUTN guard–异网M1均最小 **0.155 µm**，VDD为 **0.195 µm**，GND为 **0.345 µm**；输出guard网络由ROD master识别。最终已复验，0.145不是仍待解决项。
- **成品及几何审计**：**SAR_4bit_2G_1p9m_hyj/FVF_BUFFER/layout_LVS**，外框 **34.30×13.25 µm**、面积 **454.475 µm²**，bbox(-17.15,-5.65)–(17.15,7.6)。输入PMOS分别独立N-well、体接各自源输出且与VDD阱隔离。**607组金属via阵列无单cut、无M5以上信号**；M12/M14、M11/M15两交界均2列实际dummy。被审计的 **VINP/VINN、VOSP/VOSN、VOUTP/VOUTN、net102/D** 各对所用金属层镜像面积误差0、via镜像一致；这是指定关键网几何证据，不是全部电气性能匹配证明。
- **最终验证与保存**：LVS **CORRECT**、ERC **0**、几何DRC **0**，保留 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING** 各1项。物理验证run为fvf25_fvf，最终原生快照fvf26仅元数据更新、几何保持一致；原schematic/symbol/layout相关文件哈希均未变、changed_original_files为空。备份路径及最终文件哈希见[JSON报告](source-docs/241_fvf_delivery.json)。
- **明确没有PEX/后仿**：报告字段pex_or_postlayout_simulation为not_run，不宣称已有新calibre、寄生下降、GBW/相位裕度/时延结果。[早期预览](attachments/239_fvf23_layout.png)与[最终预览](attachments/240_fvf25_layout.png)分开保留。
- 轮次 **01a22ce4-c1e1-7560-ba24-0612779c5dae** 已 **completed**，完整17条消息（1用户、16助手）、15项产物引用（14文件修改、1图像工具引用），轮内补读3页。本轮新增9条助手消息、2张图、1份报告；来源脚本仅存引用，本任务不运行。

## VGA / CP / Back monitor

- `VGA_FOR_ALL_PVT_5b_MATCH`：64统一增益电阻共心+40dummy；理想R/C换`rupolym_m`和`cfmom_2t`。后续压缩9000.34→4492.88µm²（50.08%），反馈互连12档降R、4档增约5–24Ω。[S31–S32]
- 原800k支路可拆30串联单元成6组×5填空，总约800.021kΩ；电容16单元共16.24496pF。保持R、C分别不变时没有验证再缩30–40%的方案。[S33]
- `VGA_FOR_ALL_PVT_5b_MINAREA`是获准实验：C8.122pF、偏置R1.60MΩ、面积3768.58µm²，较4492.88缩16.1%；关键反馈匹配保留，未性能后仿。[S34]
- `CP_idea_5b_counter_COMPACT`：42.39×28.40µm，1203.88µm²；`testwindow_switch_COMPACT`：12.15×8.80µm，106.92µm²；当时配套版本的 LVS/几何 DRC 通过，原接线疑点未修。[S35] **S39/P20 后续核查纠正**：CP 用过综合比较器，window 将原 NAND/INV、NOR/INV 组合换成标准门，不能宣称与原 cell 的原始 schematic 器件实现完全相同，也不能直接迁回而沿用旧 LVS 结论。
- CP 587.992µm²候选用了标准DFF/QEC，时序/再生未验证。S39用户已选“保持现有电路，接受实际压缩极限”，所以不能默认正式采用此候选。[S36–S39]
- Back monitor初版`BM5_USB_TX_HW/.../layout_DRAFT` 196×48µm；后续`USB_TX_HW/back_monitor_5bit_adc_lvt_replica_line/layout_DRAFT50` 48×67µm=3216µm²，缩65.8%，尚未顶层布线/DRC/LVS且存在旧引用缺失。[S37–S38]
- `USB_TX_HW/replica_line2/layout_LVS`：16.2×15.1µm=244.62µm²，历史已布线、LVS/几何DRC通过。[S38]
- S39 已完成交付：`USB_TX_HW/CP_idea_5b_counter/layout` 关联原 schematic，保持原始 DFF/QEC/逻辑电路；最终约 30.105×25 µm，面积 **752.6 µm²**，较 COMPACT 的 1203.876 µm² 缩小约 **37.5%**。来源最终答复报告 LVS CORRECT、几何 DRC 0、保留两条工艺提示，保存版与验证版几何一致。早期 723 µm²、30.01×25 µm 和 37.7% 是被最终结果取代的过程估算；曾提前宣称 DRC 清零，随后发现 VIA2 包围错误并更正，最终复核后才交付。[S39]
- **S40 已完成交付**：来源最终报告覆盖 `USB_TX_HW/CP_idea_5b_counter/layout`，面积 **752.625→597.578 µm²，减少 20.60%**，外框过程实测 26.325×22.7 µm。164 处 MOS 拼接实际共用两列 dummy，采用 **10 条共享 MPP guard**；新增布线过孔至少两颗独立方孔并直接保存。**LVS 通过、几何 DRC 0，保留两条全局工艺提示**；旧版已备份，schematic/symbol 未改，回库几何与验证版一致。这取代 S40 各阶段“仍待完整验证/未覆盖”的状态，未报告性能后仿。[最终预览快照](attachments/163_layout_review.png)
- S40 过程面积约 570 µm²、597 µm²，以及 3174→3235 个新增落点均属阶段计数，不能取代最终版本面积/实际审计范围。此前双孔候选 77 类、37 类有效栅核对、自绘 25 个引脚由 23 个局部通过到最后两个通过，属于接入收敛过程。底部增加一行为合法双孔留空间，51 个仍需 M1 出线单元局部留通道；DFF 2.60→2.08 µm 节距不可推广成通用值。
- S40 窄双孔采用用户指定 NAND 参考，实际 cell `USB_TX_HW/NANDX8_lvt`：`M2_M1` **2 行×1 列，孔宽 0.05 µm、孔间距 0.08 µm，横向包围 0、纵向 0.03 µm，整体宽度 0.05 µm**。这是对应原生实例参数，使用时需核对上下层几何/工艺语义。条形孔提议未获用户批准；M1 拐角、M2/M3 最小面积、端部/邻网间距须通过真实连接复验。[接入过程图](attachments/162_access_regions.png)
- S40 连接教训：共享电源条移位留下 17 NAND+1 NOR 的 70 段源极漏接，后补齐；DFF 左 Q 碰右内部节点通过局部 M4 跨接处理。阵列 514 个端口/器件数对应时电源还未由顶层联合，后续共享 VDD/VSS 均连通。顶层 4 处短接、落点移动产生的小台阶最终修复并复验后才交付，局部 DRC/计数不能冒充完整 LVS。[DFF 过程图](attachments/161_dff_edge.png)
- S40 的用户间距限制仍应单列：新增共享 guard–异网 M1 最小 **0.155 µm**；过程明确原有 passive delay 内 **两处 0.11 µm** 未改，最终答复未报告该项更正或用户豁免。几何 DRC/LVS 通过不等于满足全层次 0.15 µm 用户准则，也不能用 P20 对其他版本的修复覆盖此记录。来源曾遭完整提取 SPICE 下载自动审批拒绝，后用已有本地几何/LVS 报告排查；这是历史操作范围记录，不是本知识库新增权限或下载动作。
- S39 辅助库清理的最新记录：`USB_CW_CP_PHYS` 与 `USB_CW_COMPACT_PHYS` 在用户明确更正后已由来源助手报告整体删除并移除注册；使用处的 VIA 内嵌，标准单元改引用 PDK，原 counter/window 版图留在 `USB_TX_HW`，图形/端口/下级引用核对通过。该记录不等于本次独立复验或任何新的删除许可。
- P20 已完成交付：`USB_TX_HW/backmonitor_clk_sample/layout_LVS`（实际 OA 名 `back` 后无下划线），11.475×10.88 µm、**124.848 µm²**；`USB_TX_HW/testwindow_switch/layout_LVS`，12.96×16.4 µm、**212.544 µm²**。两者正式保存版已复验 LVS CORRECT、几何 DRC 0、ERC 0，各保留两条工艺提示；原 schematic/symbol 保留，未性能后仿。报告分别记录 102/220 个 PCell、27/26 条 MPP、guard–M1 最小间距 0.15 µm，单孔/条形孔/孤立 cut 均为 0。**面积缩减 50% 未达到**；原 cell 没有版图基线，旧 COMPACT 电路实现不同，不能做等价比较。详见[交付与清理报告快照](source-docs/138_delivery70.json)。
- P20 的 M6 审查纠正：window 保留 22 个原有浮置 M6 电容 dummy 图形及原 MOM PCell 内部 M6；经核查不是器件间信号短连，实际器件间 M6/M7 路由仅电源。不能继承中途“M6 信号违规”的误判，也不能把保留原生电容结构扩展成 M6 信号许可。
- P20 经用户精确批准后已报告删除 6 个私有中间库：`CODEX_WC_20261127`、`CODEX_WC_IMPORT11/21/28/31/43`，备份保留。旧 `testwindow_switch_COMPACT` 有并发改动，BM50 仍被其他父版图引用，两者保留；该次授权和清理仅作为历史记录，不由同步重做。
- P21 迁移/清理已结束：**18 个 CW + 117 个 BM50，共 135 个 cell** 已按精确清单删除；删除前反向引用为 0、497 个目标文件与归档逐项一致，删除前后 1382 个保留 OA 文件哈希相同。真实电路版图归回原 cell，旧 COMPACT、RPL2 与 backend recovery 保留。两个 delay 的 VT 内连/双 cut、counter 原理图对应宽度与 dummy 0.01 µm 接缝、COMPACT 两处局部地轨均已修复。此前标准单元 CDL 输入缺失及迁移过程问题属于历史阶段，不再作为该轮未完成项。详见[交付及 15 份关联证据快照](source-docs/144_delivery35.md)。
- P21 的 SAR 选择已定：用户针对明确候选 `SAR_4bit_2G_1p9m_hyj/SAR_ADC_5B_POST_SIM`（m=9）回答**“只替换版图实例，原理图我随后调整”**；来源已报告父版图改用该 `layout`，父原理图保持。候选内置两路采样开关，旧父图原用 Ab/Bb 外置开关，故父版图仍是待接线、待核对的草稿，**不能称顶层 LVS 通过**。这覆盖此前 wo_bs 提名及具体 cell 待定状态。
- P21 最终面积：`USB_TX_HW/back_monitor_5bit_adc_lvt_replica_line/layout_DRAFT50` 的真实物理外包络 **44.86×60.595 µm=2718.2917 µm²**，本轮由 3178.56 µm² 缩小 **14.48%**，未达到 50%。145 个实例、76 个端口，模块/端口最小边界间隔 0.15 µm；ADC 与两路采样相邻。现有子模块外框和 2598.6182 µm² 占 95.60%，额外 438 组保持采样相邻的排布未找到更小结果；这是固定子块外框下的搜索结果，不是器件级绝对面积极限，也不能与早期 3216 µm² 边界口径混算。
- P21 验证范围：报告列出的 CP 原 cell/layout、CP_COMPACT/layout_LVS、testwindow_COMPACT/layout_LVS、`delay_passive_100p_gjy/layout_LVS`、`delay_passive_ulvt_pvt/layout_LVS`、clock/window 两个正式 layout_LVS 均有 LVS 正确、几何 DRC/ERC 0 的对应报告，两条提示保留；clock/window 正式版本轮未改，沿用此前结果。**父版图未顶层布线/顶层 LVS，采样原理图待用户调整，未电气后仿**。报告只确认已审计拼接未发现四条 dummy 边界，复杂原生门内部有一条，不能扩大成“每一对 MOS 都恰好两条”的完成声明。
- **S41 clock/window 压缩已交付**：用户点名 `testwindow_switch` 与 `backmonitor_clk_sample` 学习 S40 counter，目标各减少至少 50%，提出内部交接可只留一条 poly。当前正式基线分别约 **212.54、124.85 µm²**，不是旧 COMPACT 不同电路的面积。来源保持原 schematic，QEC 按实际六个反相器展开，尝试共享 guard/连续紧凑行；没有改电路来保证减半的授权。[用户附图](attachments/164_codex-clipboard-656e8db1-c665-464e-a8d0-e60b5418bb11.png)
- S41 工艺过程：内部一条 dummy/外缘两条的试片经不同门和尺寸/阈值边界检查，两块逻辑阵列及 delay 子模块在加入接入后已报告几何 DRC 0；新长条 guard–异网 M1 最小 0.165 µm。271 个信号/控制引脚均找到双独立方孔接入，窄反相器以延长上层金属满足最小面积，避免横向挤邻网。这些阵列/接入阶段数据不代表两块顶层均已交付。
- **S41 clock 已回写复验**：`USB_TX_HW/backmonitor_clk_sample/layout_LVS` 面积约 **124.85→49.41 µm²，缩小约 60.4%**，来源报告完整 LVS、几何 DRC 0，写回后重新 DRC/LVS 通过，schematic/symbol 未改。两只原有 INV 的参考版图总宽 N/P=400/560 nm 与原图 420/540 nm 不符，按原图修正版图及随之变化的接触/邻线；用户再次明确“更换版图”。[正式回写阶段预览](attachments/166_layout.png)
- S41 window 收尾过程：约 10.5×10.0 µm 是先前候选尺寸。输入端口移入逻辑阵列高度范围，M5 水平接入减少穿越上方电容区；M6 直接对齐共用 guard，选净空足够处下接，避免占据信号通道。清除信号短路后又补齐两条 VSS 条带和一处电容辅助电源端的双孔连接，才报告完整 LVS/几何 DRC 通过。该过程不扩大为其他旧宏均满足用户间距要求。
- **S41 最终来源交付**：两者均已写回 `USB_TX_HW` 原 cell 的 **`layout_LVS`**：`testwindow_switch` **105.30 µm²、缩小 50.46%**；`backmonitor_clk_sample` **49.41 µm²、缩小 60.42%**。两者 **LVS 通过、几何 DRC 0**，各保留两条规则提示；本次模块内不符 schematic 的 INV 已修正版图，schematic 未改。共用条形 guard、可合并处共享一列 dummy、新增过孔至少双孔；旧版备份保留、没有删除文件。此结果取代 S41 早期未交付/估算面积状态，未报告性能后仿。[window 最终预览快照](attachments/169_layout.png)
- P20/P21/S41 的 clock/window、CW/BM50 迁移及 S39/S40 counter 是各自来源任务；记录中的在途修复、备份/删除和工具会话不作为知识库同步的待执行任务。

## S42：通用 Calibre 配置与三个主会话恢复

- 用户要求恢复最初提取状态，不希望以后手动改设置；来源对象为 `USB_TX_HW/testwindow_switch/calibre_LVS7`。[用户视图截图](attachments/188_codex-clipboard-370be684-779c-41f8-90cd-e7be3b3b9f3b.png)只显示视图列表，warning 诊断来自日志。**91,940 条 warning** 主要为 **LE-104223 / ELI-00103** 的版图许可状态重复告警，不是九万项几何违规。
- 来源比对备份确认 Arrayed、callbacks、m=1 等主要选项原先一致；实际配置残留是通用 runset 使用了 OTA 专用 **keep_dummy.rcx**，默认名变成 **calibre_LVS7**。恢复原 1P9M **calibre.rcx**、默认 **calibre**、器件/寄生 Arrayed，保留专用配置文件、备份及现有 schematic/layout/calibre_LVS7，不修改许可文件或 PDK。
- 同一份 PEX 经**原生导入 0 warning、0 error**；**37 个端口、22,548 个总元件及端点连接、寄生 R/C 参数一致**。这里 22,548 是该 testwindow 导入总元件数，不是 P24 SAR 的电容计数；零导入 warning 不替代 EDA 其他阶段验证。
- 最初因用户正在操作 VNC，来源询问暂停；用户改为明确要求**后台加载到当时三个 Virtuoso**。来源验证现有 Cadence 通信服务，发现普通入口会误连仿真子进程，先隔离确认主会话再加载。最终已报告**三个主会话后台加载且逐一独立回读成功**，原生导入后端和 Arrayed 生效，启动配置保存，无需该次用户再重启/手改。该状态取代中途待暂停/待加载，不作为同步进程的新 GUI 或后台操作指令。

## S43：counter 新原图局部更新与 clock guard 再压缩（已交付）

前四条保留先前过程；当前完成状态与限制见其后的最终交付记录。

- 用户要求 **`CP_idea_5b_counter` 按修改后的 schematic 局部重画并提参，不改大布局**。[用户圈定的两段延时链](attachments/210_codex-clipboard-3895844e-2ca1-41a2-b07e-be9594165a65.png)。来源核对为一条延时链删 **4 级 INVX2**、`pair_pulse` 路径增 **10 级 INVX2**，净增 **6 级**；净增量不等于某一条链只新增 6 级。来源拟利用原阵列右侧空位并只重连改动涉及的延时链，其余器件位置和布线保留核对。截至捕获，尚无本版完整 DRC/LVS/PEX 或正式交付结果。
- 用户同时要求 **`backmonitor_clk_sample` 上下 guard 收紧到 0.15–0.20 µm 并提参**。[标注的 guard 空隙](attachments/211_codex-clipboard-e21f6326-fc95-4c20-906a-5ccdd5e184a4.png)。来源测得最外侧上下 guard 到邻近信号 M1 约 **0.305 µm**；最初拟各内收 0.15 µm 得到 0.155 µm，但与注入层边界冲突，随后改为**内收 0.12 µm、目标约 0.185 µm**，同步修整接入端。内部共用环已有 **0.16–0.17 µm** 的位置保持；0.185 是该阶段目标，未作为最终独立尺寸审计值。
- 最新可见消息报告 **clock 候选 LVS 通过、几何 DRC 0，保留两项工艺全局提示，正在提取 RC**。尚未报告新 PEX/Calibre 导入完成、最终面积、正式回写或性能后仿。两块计划沿用 S42 恢复的通用 Calibre 设置；不能据此前 S40 counter 597.578 µm²、S41 clock 49.41 µm² 的交付把本轮也标为完成。
- **上次捕获阶段**对话仍 inProgress；当时只记录候选和提取进度。后续最终交付取代上述“尚无完成”状态，本知识同步不执行版图修改或提参。

- **S43 最终已回写 `USB_TX_HW`**：[详细检查记录](source-docs/212_RESULT.txt)。counter 正式视图为 **`CP_idea_5b_counter/layout` 与 `calibre`**；clock 为 **`backmonitor_clk_sample/layout_LVS` 与 `calibre`**。正式版图均绑定当前 schematic，schematic/symbol OA 哈希保持本次读取时的版本，未由来源助手改电路。
- **Counter 局部修改完成**：复用原四只反相器的位置、净新增六只 INVX2，**278 个原有物理组件的位置及原有端口位置不变**；外框 **26.325×22.700 µm、面积 597.5775 µm²**，未扩大。原生 **10 条 MPP** 通过 rodCheckMPPs。自动布线曾残留两处单孔和一处条形孔，已改双独立 cut，再补齐同网窄缝为矩形并复查；最终新增 cut 均有同阵列配对 cut，再次提取以对应交付版本。这是新增连接的审计，不等于全层次任意原生接触都必须双孔。
- **Clock guard 最终结果**：上下两条最外侧 guard 各内收 **0.12 µm**，最近异网 M1 间距实报 **0.185 µm**，内部共用 guard 保持 **0.16–0.17 µm**；**4 条原生 MPP** 通过 rodCheckMPPs。外部端口及外框保持，本次只收紧 guard，不把内部空白减少当整体面积减少。
- 两块 **LVS CORRECT、几何 DRC 0**，每块保留 `IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1`、`DIODMY_L:WARNING` 两项工艺提示。已完成 **Calibre RCC（R、对地 C、耦合 C）**；clock 导入 **0 warning/0 error**，counter 导入仍有 **20 条 FDI3034 标准单元内部层级查找提示/0 error**，没有关闭工艺规则或隐藏提示。
- **导入参数曾出错，已修正**：原生导入把 **XI241 下 12 个 40/60 nm MOS 的长度默认成 30 nm**。来源按原始提取网表修正最终 calibre 的这些长度，原图与已验证版图无需改变。最终 counter **150,072 个实例**、clock **8,974 个实例**，无缺失/额外实例；检查的器件数值参数及全部寄生 R/C 值无差异。这些是各自导入总实例数，不是物理 MOS 数，也不能把“检查的参数”扩大成未列明参数的全面证明。
- 正式 calibre 与私有验证视图的**实例属性及端点连接完全一致**；正式版图重新导出与 DRC/LVS 验证版**逐层几何 XOR 差异为零**。源报告明确**未运行瞬态后仿**。服务器历史记录位于 `/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/cp_clk_update_20261128`，改前备份 `baseline/before_targets.tar.gz` 保留，本轮未删除文件/cell/view；不是本同步的新服务器操作授权。

## S44：Back monitor 的 SFE-45 接口检查（已答复，用户重建结果未记录）

前述排查假设保留为过程记录，以下最终接口核对更新当前结论。

- 用户只提供截图并询问如何修改：[原始报错附件](attachments/213_codex-clipboard-ae0170b6-7d43-49ec-a919-2b44db42d016.png)。截图显示 Spectre 在 **hierarchy flattening** 阶段报告 **SFE-45**，`input.scs` 第 **5460** 行的 **`I79`** 调用 `back_monitor_5bit_adc_lvt_replica_line` 只有 **76 个端子**，定义需要**至少 77 个**；该运行最终 **1 error、46 warnings、0 notices**，因致命错误提前终止。这里不是 P24 的 4b SAR SFE-46 或 S43 counter 导入警告。
- **早期排查阶段**只确认端口数不一致，计划对照当前相关视图和网表定位少了哪个端口。历史 P21 父版图记录 76 个端口；**当前原图是否新增 pin、symbol/父级实例是否过时、config 是否绑定不同 view 均未确定**。不能把来源提出的排查假设升级为根因，也不能据数量差自行决定删定义端口或添加悬空端子。
- **上次捕获时**对话 inProgress，尚无缺失端口名、修复动作、网表重建或重新仿真通过的结果。S43 counter/clock 的正式版图与提参交付是不同对象，不能代替父 back monitor 接口验证；P21 父版图布线/LVS及采样原图调整的既有未完成记录保持。同步仅归档新问题和截图，不连接服务器或执行修复。

- **S44 后续接口核对完成**：来源读取当前 `back_monitor_5bit_adc_lvt_replica_line` 的 schematic、symbol 和 Spectre termOrder，三者均 **77 个端口**；相较旧版新增的是 **`COUTER_RESET`**，名称确实如此，不能擅自更名为 COUNTER_RESET。在 **`ADC_BASED_CP_WO_MSB_EARLY_16DECODER/schematic`** 中，I79 的该端口**已接 RESET**。因此缺 symbol pin/父级未连 reset 的早期假设没有成立，不需要重画当前 symbol 或手改一致的 CDF 顺序。
- 来源最终建议对父级和仿真顶层 Check and Save，再 ADE Netlist → Recreate；若旧调用仍存在，保存后重开会话刷新 symbol/CDF 缓存。旧网表/会话缓存是优先处理方向，**没有来源证据证明用户已执行或重新得到 77/77 网表**。本轮完成的是读取与指导；S45 随后的 OSSHNL-109 属另一故障，不应将两种错误混为同一原因。

## S45：TEST_BACK_monitor 网表与 Monte Carlo 启动修复（已完成有限验证）

- 用户先要求修复 **`USB_TX_HW/TEST_BACK_monitor/adexl`** 持续网表失败，再追加 **`TEST_TX_RX_ALL_TOP_lvt` 蒙特卡洛报错一起解决**。[BACK 界面截图](attachments/214_codex-clipboard-dd301871-ba2a-4332-85bf-3e4d0af8e2fe.png)、[MC 结果截图](attachments/215_codex-clipboard-756c1032-cf18-4d3f-b7cc-b4caedf816b4.png)只定位测试/现象，具体根因由来源读取实际日志确定；显示 netl err、未通过/零良率本身不定位错误。
- **BACK 根因与修复**：三个角共同 OSSHNL-109 指向 **`CP_idea_5b_counter/calibre`**。S43 修正 12 个 MOS 长度后未同步连接检查状态，`dbIsConnCurrent=nil`。来源先与 `calibre_ready1128` 逐项比对 **150,072 个实例的 master、参数、坐标和端点连接**一致，再 `dbSetConnCurrent + dbSave`，并复核状态变为 current、实例数据仍一致。此次未改 MOS 参数、寄生 R/C 或物理版图，先前 12 个长度修正保持。[状态及一致性记录](source-docs/217_repair_status.txt)
- 本次记录中 counter 的导入总实例数 **150,072、端口 40**；对照 testwindow **22,548/37**、clock **8,974/14**，后二者检查状态原已 current。这些是各子模块提取视图数据，不能与 S44 父 back monitor 的 77 端口混用。
- **MC 根因与操作范围**：`USB_TX_HW/TEST_TX_RX_ALL_TOP_lvt/schematic3` 中四组并联理想电压源形成 **rigid-branch loop**。来源遇到编辑锁后要求保存关闭，用户 `01a22625-0913-7c42-9427-4cd28ae15bef` 明确答复已保存关闭；随后备份，核对每组全部 CDF 参数与端点等效，以 **`nlAction="ignore"`** 停用重复项，图中 **180 个实例全部保留**，没有删除文件或 cell。电路网表归一化别名后仅少以下四个重复源，不是任意修改激励的通用授权。[源参数与停用记录](source-docs/218_mc_source_fix.txt)

| 节点 | 停用 | 保留 | 直流设置 |
|---|---|---|---|
| VCM1 | V19 | V173 | VDD/2 |
| CAL_N | V171 | V97 | CAL_N |
| CAL_P | V172 | V214 | CAL_P |
| VDD_PRBS | V91 | V42 | VDD |

- **BACK 验证范围**：TEST_BACK_monitor/config 的 **40tt900m、−20tt855m、105tt945m** 三个角全部重新生成网表；Spectre 模型展开、层级展开及拓扑检查每角 **0 errors、21 warnings、12 notices**。没有运行这三个角的完整瞬态。[四组验证摘要](source-docs/219_validation_summary.json)
- **MC 有限启动验证**：原失败 MonteCarlo.3 的模型/参数，**seed=12345、variations=mismatch、sampling=lds、donominal=no**，只运行 **1 个采样点**；仅在独立验证网表中把瞬态缩短为 **1 ps**，DC 初始求解及短瞬态完成，**0 errors、40 warnings、36 notices**。不代表完整 **30 ns** 波形、全部采样点、眼图/时序或良率已通过。
- **保留提示与使用限制**：BACK 仍有 DATA_PREDICT/INVX8_lvt 的 CDF 端口顺序 warning，网表器按真实端口名称排序后正常生成，未改该共享库。悬空/短接 dummy、S 参数 DC 外推及 MC 的 **CMI-2762 SOA** 等 warning 保留；报告实例 `I171.I483<0>.R1.c_soa` 为 Vc **−416.935 mV**、bv_max **86.9505 mV**，仅是本次告警证据，未被关闭、未改工艺模型或放宽检查。零 error 不代表零 warning 或电气性能签核。
- **正式对象及用户设置**：只修复 counter calibre 检查状态和上述 schematic3 的四个重复源；用户 ADE 状态、正式分析时长、采样数和统计模型未改，旧结果不会自动刷新。来源指示在原 ADE 重新 Run 使用修复对象，未记录用户完整重跑结果。两个正式对象均有改前备份，无文件/cell/view 删除。完整服务器证据路径及正式 OA SHA256 见[主报告](source-docs/216_RESULT.txt)；本地保留主报告和三份关联报告，服务器完整运行日志通过报告路径追溯。
- S43 的几何/参数交付与本次检查状态修复分开记录；S44 端口缓存指导、P21 父物理布局未完成、P22 5b DRC/锁问题不因这次启动检查变成全部解决。上述仿真、状态修复与源停用均为来源任务历史，本知识同步未执行这些动作。

## S46：Monte Carlo 失配贡献定位与标注（已答复，未执行标注）

- 用户要求从蒙卡失配贡献直接锁定具体 MOS 并标注贡献度。[用户消息 `01a2267b-fdfc-7b72-8c87-7e5abc87731a`]；[截图](attachments/220_codex-clipboard-2a66ff0f-84f8-499a-9a59-494c852cf8f6.png)为 **Sensitivity Analysis-MonteCarlo.19 → Mismatch Contribution**。此前只捕获到待核实状态，以下由本轮最终来源答复更新，不新增通用版图几何准则。
- 来源助手称已核对服务器 **IC6.1.8 帮助**，说明选中完整路径行后，右键 **Highlight on Schematic** 或 **H** 会打开相应层次原理图并高亮实例；双击贡献数值用于下钻，不是定位。[来源所引 Cadence 功能说明](https://community.cadence.com/cadence_blogs_8/b/cic/posts/mismatch-contribution-analysis-in-ade-gxl)。此处保存来源查文档后的指导，不声称本次同步独立验证过软件功能或执行过高亮。
- 图中已读出的路径/值：`/I7/I281/M206` **15%**、`/I7/I311/I801/M8` **10%**、`/I7/I282/M215` **8%**。来源解释为**所选输出指标方差的估计贡献**，不是 MOS 自身失配百分比；**R²=N.A.** 未给出拟合质量，先定位关键排名再核实估计可信度。
- 原生文档明确支持的是高亮；在器件旁显示“`M206：15%`”的临时标注，来源提出导出表再按**完整层次实例路径**映射。未报告脚本生成、执行或原生百分比标注菜单。不同实例/输出指标可有不同贡献，不能给共享子单元的 MOS 固定写一个百分比。
- 轮次 `01a2267b-f6b7-7d13-9736-6d10a4bc0b29` 已 **completed**，完成的是答复；没有原理图/版图修改、实际器件标注结果或完整 MC/良率验证。最终答复 `msg_00e14e73e070ffb1016b0be7723d5887d08008517d60a2cc72`。

## S47：ADE XL 多工艺角中的单角打印/绘图（已答复，持久默认未配置）

- 用户询问多角仿真后能否“默认只打印一个工艺角的值”，未明确限定 MOS 工作点打印还是自动弹出波形。[用户消息 `01a22691-535e-7181-9bb3-43c900104bd8`]；[截图](attachments/221_codex-clipboard-59420cd3-62a7-42f8-b74f-08d49d08b547.png)含 **40tt900m、-20tt855m、105tt945m** 三列，可见各格均为 **canceled**，仅用于说明结果表上下文，不能当作多角仿真已成功的记录。
- 来源答复以 **40tt900m** 为例：在该列的**具体结果格**右键，打印器件参数选 **Print → 对应项目**，画波形选 **Direct Plot → Main Form**，随后到原理图选器件或节点，使用所选角的数据；从 Test/Output 名称进入通常会涉及多个角。[来源所引 Cadence 操作说明](https://community.cadence.com/cadence_technology_forums/f/custom-ic-design/23862/cannot-do-direct-plot-in-ade-xl)。
- 来源称检查的 **IC6.1.8 普通 Printing/Plotting 设置未明确提供单角自动默认开关**，不能把一次选中说成以后每次都固定，也不能反推所有版本均不支持。固定角自动打印/绘图脚本仅为后续选项，未编写或配置；用户未确认选择哪种输出形式。
- 保留所有角仿真与选择一个角的数据展示是不同操作。这里没有停用其他角、改变仿真设置、建立永久默认或重新运行仿真。轮次 `01a22691-52d8-7302-b189-7121f57c8a31` **completed**，最终答复 `msg_00e14e73e070ffb1016b0bec9c59b487d0878e961029b34e9d`。

## S48：counter 新原图、独立 5b 比较器与寄生优化（已交付，未瞬态后仿）

- 用户原文称“CP_5b_couner”后仿不通过，报告 **-20tt 855m** 时 5b 数字比较器的 **A greater/Bgreater 曾同时拉高**，计数受影响；用户已再次修改原理图。该用户报告尚无本轮独立波形/时序定位结果，不能仅凭截图认定是寄生原因，也不因 S43/S45 的几何或启动检查通过而判定此次新版正确。
- 用户要求：减少[红箭头节点](attachments/222_codex-clipboard-3970ab34-744f-4be7-9115-fde89e9ec93b.png)寄生；将 5b 比较器“打回到小模块里面”，过 DRC/LVS 以便**用户单独仿真**；[两个 D 输入观察点](attachments/223_codex-clipboard-d4675bd4-4ddb-4d29-9263-604ad87120d7.png)加 label，其他紧张路径按实际情况优化。[用户消息 `01a22729-c2f1-7f31-bbda-57eca02aff51`]。同步只记录要求，不执行布局或仿真。
- 来源核对比较器是 **USB_TX_HW/5_bits_comparator**，原先仅有 schematic/symbol，**没有独立版图**；既有 counter 正式版图仍是上次版本。计划从顶层实现对应出比较器器件/走线并恢复独立层级，不将计划写成已完成 cell/view。
- 来源核对新原图时钟链新增 **INVX4→INVX8→INVX16** 段，末端两级改为 **INVX32**；发现现有 **INVX32/layout 管宽与当前 schematic 不符**，按原图修版图后再接入，不能改原图迎合旧布局。具体 W 数值未在可见消息中提供，不补造尺寸。
- 两个观察点确认为 **I31/D → A_greater 触发器**、**I28/D → B_greater 触发器**；来源已在原理图中加入 **A_GREATER_D、B_GREATER_D**，完成 Check and Save，并报告顶层新原理图可正常导出网表。这只是原理图标签/网表阶段；未证明新提取视图的内部节点可直接保存或已经产生波形。
- 旧版 PEX 基线：**pair_pulse 对地寄生约 0.48 fF、与其他网耦合约 5.73 fF**。来源据此优先缩短连线、减少长并行段，而不是单纯加宽。两个 D 输入静态负载差异较大，但 **B 侧还驱动生成 A 判决的 NOR**，本来有功能负载差异；来源计划减少额外布线差异，不靠给轻载侧补 C 凑数。这些为旧测量及当前方案，尚无新版提取改善率。
- 前次进展：把 pair_pulse 首级接收反相器靠近驱动端，比较器判决逻辑集中到两只输出触发器附近，按新脉冲缓冲链/末级尺寸更新；检查数据与 CLK/CLKB 接入。候选仍在修**局部 DRC**、恢复独立比较器层级，**正式旧版图保留，待验证后替换**。尚无新子块/顶层最终 DRC/LVS、PEX、正式交付或同时为高故障消除结果。
- **上一阶段进度（由下述最终交付更新）**：来源已在**本次器件副本**中修正 INVX32 P/N 管宽，**公共 INVX32 单元未改**；比较器原有晶体管电路保持。NOR/NAND 源极短线延伸到共用电源条，延时单元中**四个按原图应接 VDD 的控制栅**已补连。具体管宽及完整外部供电结果未提供，不能扩大为公共单元已修或所有连接已通过。
- **已报告的局部检查**：器件阵列内部 LVS 匹配，阵列局部几何 DRC 无违规、保留规则文件两条全局提示；比较器独立器件块边界检查通过。上述范围不包含最终完整上层连线、整块供电及顶层 LVS，也不是正式独立 cell 已完成提取。
- **窄引脚进度**：来源将反相器链横移 **0.13 µm**，补齐输入合法双孔接入，原批 M1 冲突消除；这只是本候选的局部位移，不是通用间距规则。上层金属/交叉走线仍在收敛，最新说明冲突已减至个位数，**完整 LVS/DRC 及 PEX 尚待完成**。
- **上一阶段尚待完成的交付与验证**：来源承诺 `5_bits_comparator` 作为独立版图由 counter 层级调用，并将两个 D 标签保留在提取后可观察节点；当前仅原理图标签/网表已证实，未见提取节点映射结果。pair_pulse 修改前后寄生对比仍待提取，不能把移近器件说成已量化降 C；正式旧版未覆盖、A/B 同时为高的后仿问题未验证消除。
- **最终交付已完成**：[交付与寄生对比](source-docs/224_交付与寄生对比.txt)记录 `USB_TX_HW/CP_idea_5b_counter/layout、calibre` 以及 `USB_TX_HW/5_bits_comparator/layout、calibre` 已写回；counter **I2570** 调用独立比较器 layout，保持总体布局，按用户本次 schematic 更新。再次导出的 CDL 与验证源一致，原版已备份、未删除旧电路/库/视图；这更新前述未覆盖/待交付状态。
- **最终物理验证**：两模块均 **LVS CORRECT、几何 DRC 0**；各保留两项 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING**。正式 GDS 与通过验证候选的逐层多边形完全一致。中间总线端口方括号命名差异在正式格式生成脚本统一，随后才完整通过；不把名称匹配问题当成新增物理连接。
- **提取及导入核对**：比较器 **18,235**、counter **146,851** 个总实例（含寄生 R/C），模型、数值参数及所有器件/寄生端点与 Calibre 提参文件一致。counter **12 个非 30 nm MOS** 导入默认长度已按文件纠正为 **40/60 nm**。比较器导入 **0 warning/0 error**；counter 导入保留 **20 条 FDI3034** 标准单元晶体管回标定位提示，没有压制。xRC 原工艺映射、弃用语法、nominal 厚度提示仍在，提取错误 0。**两个正式 calibre 生成 Spectre 网表均 0 errors/0 warnings**，该结果与导入告警阶段分别表达。
- **观察节点已落实**：I31/D = **A_GREATER_D**、I28/D = **B_GREATER_D**；独立比较器原理图、版图/提取中保留同名节点。counter 平坦 calibre 中对应 **XI2570_A_GREATER_D、XI2570_B_GREATER_D**。这是节点映射交付，未运行新波形或证明用户 ADE 已选中/保存这些节点。

| 同口径节点电容，fF | 原版 | 本版 | 降低 |
|---|---:|---:|---:|
| pair_pulse：Cg | 0.4845 | 0.07573 | — |
| pair_pulse：ΣCc | 5.7336 | 0.86420 | — |
| pair_pulse：Cg＋ΣCc | 6.2181 | 0.93993 | 84.88% |
| A_GREATER_D：Cg＋ΣCc | 2.3924 | 1.5858 | 33.72% |
| B_GREATER_D：Cg＋ΣCc | 6.2433 | 2.5752 | 58.75% |

- **同端点寄生电阻**以导纳矩阵求等效值：I2610/U7 输出 MOS 漏端→I2/MM3 栅端，**918.7–927.1 Ω → 664.4–672.7 Ω**；到 I2/MM4 栅端，**1202.1–1210.5 Ω → 947.9–956.2 Ω**。相同支路约少 **254 Ω、21%–28%**；包含 gate poly、接触、金属布线，**不含 MOS 通道 Ron**，不是纯金属 R 或把分布网络全部 R 串加。
- **电容/性能口径**：Cg＋ΣCc 是统一静态比较口径，**不是指定开关活动下的 Miller 等效电容**，不含 MOS 模型内在 C，不能把表中 C 再外挂到已有完整 PEX。结果属于 **nominal/typical 提取**，不是 -20°C/855 mV 时序验证；B 输入仍有额外 NOR 功能负载，不为数字相等补 C。**未执行瞬态后仿，A_greater/B_greater 双高是否消失仍待用户仿真**，DRC/LVS 和静态 RC 改善不作替代。
- 轮次 `01a22729-c206-7313-a465-b695df7a7717` 状态 **completed**；本次捕获轮内补读 6 页，28 条可见消息和 43 项文件变更引用完整。`cp_cmp_update_work` 脚本只留来源索引，本知识库未执行或将其作为独立验证报告。

## S49：counter 与 FIR/FFE 四路径（历史交付完成；FFE 后被 S50 要求恢复）

- 用户再次小改 counter 原理图并要求更新版图；完整目标 **4_tap_FIR_quater_rate_lvt_w_cp_bk0923** 已大致 map，要求 DRC/LVS、四路径严格对称且失配尽量小。保留 `quater` 拼写，当前未提供数值失配预算。S48 交付属于上一版，不能沿用作本轮验证。[初始用户消息 `01a22bb1-0487-7bf0-807e-6f2f0c986db8`]
- **用户补充纠正**：明确“`4_tap_FFE_FIR` 用这个模块，不要自己又另画一个，考虑他和 PRE_DRV 和 DRV 的相接过程”。来源随之采用现有核心的**层级调用**，完整父模块还包含 CP、时钟和控制外围。核对端口顺序、引出方向、负载及四路接入是当前执行计划；不能只交核心检查，或另做重复核心。[用户消息 `01a22bb8-6c2c-7882-9354-711a0f004ace`]
- **counter 原图差异已识别**：两条控制支路各新增 **4 级 INVX4（共 8 级）**，脉冲延迟链删除 **4 级 INVX2**。来源将新器件安排到紧凑阵列，计划利用两行边缘空位保持大布局/外框，局部几何检查已报告通过。下一步**保留 348 条未变化网络走线、只重接 14 条受影响网络**是布线范围计划，未见最终布线差分审计；后续原生版图 LVS/几何 DRC、寄生提取/参数连接核对和正式写回已报告，见下。
- **电容组解释已纠正**：来源初次认为当前 map 缺少新原图电容组、部分时钟连线仍旧，并计划补齐；后续确认该电容组在用户原图中设为 **nlAction=ignore**，明确保持设置、**不作为漏放器件补入**。后者取代前者的电容补放方案；不推广为任意忽略器件的许可，也不声称已删除实体电容。时钟连接仍按当前原图核对。
- **复用核心的证据与接口问题**：现有 **4_tap_FFE_FIR/layout_POWER** 对当前 schematic 的独立 LVS 已通过，核心几何 DRC 也通过、保留两条全局检查提示。随后发现部分**版图端口定义仍用旧名称，与 LVS 所依据的物理网络标签不一致**，来源计划层级调用前修正以确保四组时钟正确接入；不能把独立 LVS 通过直接当作接口定义已经正确。
- **PI 子模块修复**：`PI_8bit_ulvt/layout` 先前缺 **8 个 PMOS、8 个 NMOS 的源极供电连接及 DVDD/DVSS 端口**，另有局部工艺层包围问题。来源在原有摆放修复，后续报告**修复后 PI 和 FFE 核心均独立 LVS 通过、几何 DRC 清零**；所需 **INV、NAND、TG、QEC** 子模块也通过。最新说明四路将统一调用同一版 PI；未提供总父级通过或实际四路差异结果。
- **早期整合问题及后续进展**：首轮外围布线暴露自动引脚接入/电源过孔邻网冲突、QEC 两段 VDD 未通、TG 输入接入碰邻近输出；随后仍有一处核心与外围供电未接。来源修复后报告 FFE 原生版图 LVS 正确、几何 DRC 清零。这取代早期未通过状态，不以子块单独检查代替父级验证。
- **counter 本版正式写回已报告**：大布局保持，新增缓冲器在原空隙、独立比较器层级接回；上一阶段 0.065 µm 线端间距待退让 0.005 µm 的问题随后被原生 LVS 正确、几何 DRC 0 结果取代，仍保留两项工艺全局提示。来源报告寄生提取、导入后器件参数与连接核对通过、最新原图复核一致，正式 **USB_TX_HW/CP_idea_5b_counter/layout、calibre** 已写回，Spectre 网表生成检查通过。没有本版新的完整瞬态/故障消除结论，不沿用 S48 寄生改善数值作为本版结果。
- **FFE 四路收敛过程**：首版通过后仍发现重复级间线长差约 **0.2–0.8 µm**；统一 **14 组重复级间连接**的走线形状、层次、长度及过孔，DRC/LVS 通过。末级时钟统一接入位置后仍有明显长短支路 R 差；局部调线宽、再提取后仍不足，改为相同层次/线宽/过孔和等长接入。保留原核心与器件参数，[前一候选图](attachments/228_layout_core.png)和[等长版图](attachments/229_layout_balanced.png)分开留档。
- **FFE 等长版静态验证与正式视图**：来源报告等长版 LVS 正确、几何 DRC **0**、保留两项工艺全局提示；14 组局部线长/过孔数量一致，末级时钟线长差 **0.01 µm 内**。新生成的金属层间独立落点已检查至少双独立 cut。寄生提取完成，Calibre 视图导入 **0 warning、0 error**，在核对提取器件/连接的进度后报告原 cell 正式 **layout/calibre** 已写回；顶层保持 **4_tap_FFE_FIR/layout_POWER** 层级。后续已捕获最终答复与整套参数/端点核对报告，详细补充如下；导入零告警仍不能扩成所有阶段零告警。
- **R 改善及 C 代价**：末级四相时钟的等效寄生 R 离散约 **1.3%**，互补时钟约 **1.9%**，四个 SD 输出 R **74.2–76.6 Ω**；早期消息未给离散公式；最终报告已明确为 (max−min)/mean，并给出端点口径与各网数据，见下。等长后两组时钟的平均寄生 C 比短线候选增 **19%–20%**，SD 平均 C 略降；并非“R 更匹配便 C 更小”，也不是全部网络完全对称。未给完整链路时延、PVT 或 Monte Carlo 失配结果。
- **PRE_DRV/DRV 对接约束**：四 SD 输出位置按 PRE_DRV 输入间距排好，来源说明同方向摆放可用四段等长短线相接；这是接口安排/对接条件，不表示本次已完成整个 PRE_DRV→DRV 物理链。**DRV 端相位排列不同，必须按网络名对应，不能按上下顺序直接接**。完整链路延时留给后仿确认。
- **来源后台进程事件已解决**：新开的只读批处理 Virtuoso 因 Calibre 环境版本冲突卡在加载，首次关闭被自动审批拒绝，来源当时保留进程；后续核实该批处理未打开设计文件，重新审批通过后仅关闭该进程，交互会话未受影响。记录前后状态，不能把最初拒绝当成本同步失败或当前仍待用户处理；本任务未管理进程。
- **最终报告补齐**：轮次已 **completed**，新增最终答复及[交付与四路寄生核对](source-docs/230_交付与四路寄生核对.txt)。报告确认两个顶层正式保存几何与验证版逐层 XOR 一致；FFE **91,720 个提取实例、214,648 项数值参数**，counter **147,770 个实例、314,263 项数值参数**，参数/连接无缺失、多余或不一致。两块正式 calibre 均通过 Spectre 重新生成网表检查。FFE CalibreView 导入 0 warning/0 error，xRC formatter **16 warnings/0 errors**；counter 保留 **20 条 FDI3034**，12 个 MOS 长度默认映射已纠正并逐器件核对。两条几何 deck 提示为 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING**；未屏蔽。
- **版本与几何细节**：FFE 父级 **97 个原生层级实例、127 个标量端口**，几何外框 **(0,0)–(83.970,33.000) µm**。核心 **4_tap_FFE_FIR/layout_POWER** 只修正 OA 时钟端口元数据，合并后实际几何与之前一致。PI 最终补全到 **PI_8bit_ulvt/layout_LVS**，原 layout 保留；早期“PI/layout 修复”的过程称谓不能覆盖最终交付 view。CK3/CKB3 统一 **M4/M5、0.08 µm、每网 6 个双 cut 落点**，几何长度差最大 0.01 µm；新信号≤M5、主电源 M6 横向/M7 纵向。这些是 S49 对应版本实测，不是全局固定参数。
- **最终静态口径**：典型角 R 由驱动各漏端短接、负载各栅端短接后求电阻网络等效；外部输入为端口→短接负载，SD 为短接驱动漏端→输出端口。包括连线、过孔、端子接入，**不含 MOS Ron，不是段 R 求和或延时**。C=**Cg+ΣCc**、其他网络接地，不含本征 MOS C，也不是实际开关下有效负载。离散=(max−min)/mean，不能把末级结果扩大到前级/外部 CK。

| S49 网络组 | 等效 R（0/1/2/3，Ω） | R 离散 | C（0/1/2/3，fF） |
|---|---|---|---|
| SD | 75.87 / 76.31 / 76.64 / 74.21 | 3.20% | 2.744 / 2.818 / 2.816 / 3.013 |
| INPUT | 374.05 / 367.31 / 375.54 / 371.01 | 2.21% | 6.484 / 6.182 / 7.613 / 6.854 |
| 外部 CK | 125.23 / 103.43 / 105.33 / 167.81 | **51.32%** | 3.552 / 2.484 / 4.025 / 3.915 |
| CK3_BUFF | 280.34 / 276.71 / 278.60 / 277.73 | 1.30% | 6.570 / 6.656 / 6.608 / 6.795 |
| CKB3_BUFF | 281.10 / 278.42 / 275.94 / 276.53 | 1.85% | 6.583 / 6.406 / 6.566 / 6.053 |

- 其余 CK_BUFF/CKB_BUFF、CK1_BUFF/CKB1_BUFF、CK2_BUFF/CKB2_BUFF 的 R 离散分别 **5.33%/10.65%、11.13%/5.79%、6.40%/2.22%**，完整 R/C 数组保存在报告。相对**本次内部短线候选**，CK3/CKB3 平均 C 增 **20.3%/18.9%**，SD 平均 C 降 **3.3%**；比较基线不是用户此前正式交付版，不能称全链整体改进。未瞬态、PVT 性能、MC 或三模块链路后仿。
- **接口规划定量值**：SD 为右侧 M5，x=83.5 µm，四相 y=18.555/17.890/15.345/14.625 µm。PRE_DRV/layout_OPT_DRV 同向平移 y=37.145 µm 后对应输入 y 重合；示例 PRE x 原点=85.322 µm，四段水平桥线各 2.672 µm。**尚未创建三模块连接顶层**，DRV 的 SD/SDB 仍须按网络名映射。以上只属于旧 S49 外框/端口，S50 压紧后须重新核对，不能套用坐标。
- **后续用户纠正优先**：S50 用户否定这版 FFE 面积和冗余走线，要求恢复原布局并另存优化，来源已报告恢复。因此 S49 交付是历史证据，**不是用户认可或当前 FFE layout 的状态**；counter 的 S49 记录按其独立范围保留，不宣称也被回退。
- S49 完整 **35 条可见消息、41 项产物引用**，轮内补读 7 页；本轮为其新增 1 条最终答复和 1 份报告。备份/服务器证据路径见报告，本同步未读取服务器或执行工程命令。

## S50：原 FFE/FIR 恢复及 layout2_lvs 紧凑版（已交付，S51 继续优化）

- **用户明确纠正**：先恢复原布局，将助手生成版另建 **layout2_lvs**；批评面积太大、冗余长走线多，要求 N/P 间只留 **两条实际 dummy**、可贴合模块靠拢，敏感节点**尽量短线，实在不能短再局部加宽**。[器件空隙标注](attachments/231_codex-clipboard-f7f0fed7-1016-4e08-aa10-a7183ebb9ed7.png)、[长线/核心标注](attachments/232_codex-clipboard-0663c793-c921-4e89-8857-ac80a0b30990.png)。用户消息 **01a22c5e-e576-7322-a442-653fe8816d6f**；四路径真实对称、原参数和合法几何要求仍保持，不将局部加宽扩成全局策略。
- **版本恢复已报告**：来源称原始 **layout 已从覆盖前备份恢复，文件逐字节一致**，其生成版另存 **layout2_lvs**；后续仍说明原布局保持恢复状态。早期只确认 layout 恢复；最终明确**本次原始 PEX 已完成、已有 calibre 未覆盖**，不能把旧 S49 calibre 当作新 layout2_lvs 的配套提取视图，也不推定其与恢复后原 layout 已配套。
- **共享 guard 新范围**：用户追加“FFE FIR 里面 guard ring 能共用就共用”，消息 **01a22c61-a4ef-7e81-a7d8-2864b3fc772c**。这更新 S24 当时“不因 SST MPP 任务扩改 FFE guard”的范围；限本次 FFE/FIR，不扩大到 PRE_DRV。来源确认原核心/QEC 已有共享做法，上一版外围独立单元拉开浪费空间，改为同供电 INV/QEC 成排共用横向 guard、边缘 dummy 重叠后实际两列；TG 供电不同，保留隔离。来源重申长条 guard–异网 M1≥0.15 µm，未给完整测量结果。
- **早期候选进度**：目前约 **53×13 µm 的布线范围**，上一版约 84×33 µm；这是**待 DRC 核实的候选范围**，不是最终合法外框/面积降幅。中间长绕线区取消，QEC 与后级缓冲靠拢，观察 pin 移到实际节点附近，避免仅为标签拉支线。四路沿用相同排布。
- **早期未完成项及后续修复**：紧贴后阱/注入层边界要合并、TG 要避免上下重叠；随后上下缓冲行共用长条 guard/两列 dummy 已报告，但仍在核对拼接边界与连通。原单元边缘接入金属在贴合后挤邻单元，最新正把电源接入移至共享 guard、输入改为**窄双孔且两颗独立 cut**，不以重新拉开器件来解冲突。随后时钟误碰电源、TG 阱电源断开及接入过孔问题被逐项定位修复，最终本版结果如下；S49 检查本身不能覆盖新改动。
- **最终交付**：正式写入 **USB_TX_HW/4_tap_FIR_quater_rate_lvt_w_cp_bk0923/layout2_lvs**，原 layout 保持恢复；仍层级调用 **4_tap_FFE_FIR/layout_POWER、其几何未改**。兼容同电位 guard 合为 **18 条真实 ROD multipart path**，80 处新增 MOS 拼接均实际两列 dummy，长条 guard–无关 M1 最小 **0.155 µm**；14 组局部连接的线长/层次/过孔对齐，新金属层间落点无单 cut。外框 **56.97×12.925 µm**、面积 **736.33725 µm²**，比 S49 助手生成的 83.97×33 µm 版少 **73.427%**，取代早期“53×13 候选”估算；不是相对用户原布局的压缩百分比。[最终报告](source-docs/235_RESULT.txt)。
- **本版验证**：Calibre LVS **CORRECT**、几何 DRC **0**；仍保留 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING**。原始 R/C/CC PEX 已完成，文件路径在报告；**没有覆盖现有 calibre 视图**，不能称新后仿视图已安装。未瞬态、PVT/MC 或端到端时延/失配验证，不能用几何一致或平均寄生下降替代性能。
- **局部加宽取舍**：最后偏高一路小幅加宽后，来源报告 R 再降约 **2.3 Ω**、C 增约 **0.06 fF**，并入交付版；不是为等长新增绕线。两组末级时钟的残余 R 极差/均值最终 **8.67%/1.52%**，四路并非完全匹配。

| S50 网络组 | 平均等效互连 R：旧→新（Ω） | 平均 Cg+ΣCc：旧→新（fF） |
|---|---|---|
| INPUT | 371.98 → 269.21 | 6.783 → 4.416 |
| CK3_BUFF | 278.34 → 178.39 | 6.657 → 3.850 |
| CKB3_BUFF | 278.00 → 175.72 | 6.402 → 4.041 |
| SD | 75.76 → 67.76 | **2.848 → 2.983** |

- 表中采用同一旧版基线；R 为单网互连等效、不含 MOS Ron，C=Cg+ΣCc。CK3 四路 R 为 **174.05/189.53/175.19/174.78 Ω**，CKB3 为 **177.39/175.38/174.72/175.38 Ω**；平均 R 约降 36% 不代表离散也同幅改善。SD 平均 C **增加约 4.8%**，其他上列组平均 R/C 下降；“所有寄生都下降”不成立。
- **配套子视图限制**：**QEC_lvtx8/layout2_lvs** 是使用父级共享 guard 的配套子视图，**不能独立当成完整带 guard 的版图复用**。交付只用正式电路层级，无新增 VIA 辅助单元引用；无删除，恢复/覆盖前备份保留。核心未改的范围由 S51 新任务继续检查，不当作永远不可优化的约束。
- [过程中预览](attachments/233_compact_overview.png)与[最终预览](attachments/234_layout2_lvs.png)分别保留。来源轮次 **01a22c5e-def7-7183-b7ad-2a87a83f5379** 已 **completed**，完整 **18 条消息（2 用户、16 助手）、8 项产物引用（6 文件修改、2 图像）**，补读 3 页；本轮新增 8 条助手消息、2 图和 1 报告。独立每日审计证据保持原样，本同步未执行工程操作。

## S51：bk0923 再压缩和新三模块拼接已交付（目标差距保留）

- **用户新要求**：上下还能压缩，提出**再减少 75% 面积**，指示核对圈出的元件能否 **180° 翻转并与下排共用 DVDD**，再缩间距、仍实际两条 dummy；电源线不要超出边框过多，适当收短。[核心标注](attachments/236_codex-clipboard-f7ff73fa-eab4-428c-b032-bb6b290c8c1c.png)。这是新一轮目标，不能把 S50 已减少的 73.427% 算成此次进展，也不先保证额外 75% 可实现。
- 用户要求**拼接并新建原理图**，目标紧凑、近方形，强调**寄生一定要小，面积可以稍微舍弃一点**。[三模块示意](attachments/237_codex-clipboard-56e52e56-7c1a-48c5-9da5-ddd2ffd258a2.png)及来源解释明确为 **FFE＋PRE_DRV＋DRV 新原理图和版图**；保留四路网络名/相位映射，避免物理顺序不同而接错，不将此授权扩至无关电路或原参数变更。
- **用户纠正范围和先后**：来源询问第一张图属于 PRE_DRV、核心还是外围后，用户明确第一图与拼接无关，是**第一个任务 bk0923 的版图，先改完再拼接，先砍面积**，消息 **01a22cc9-5238-76d0-95a1-c57610b857d3**。因此先集中 **bk0923/layout2_lvs**，来源在完成该项交付后才开始拼接；问题中的选项不等于用户选择某个模块。
- **位置判断已更正**：来源先将圈出区域称为 4_tap_FFE_FIR 核心，随后实际定位为**四组 PI_8bit_ulvt**，同向排布导致电源条间留有空间；新的定位取代早期推测。先前 S50 核心几何没改仍是历史事实，但不能据此把当前圈出目标误称为核心。
- **早期候选压缩与限制**：来源先把 PI 独立上下电源环改为共用 guard，称所述 **32 个 MOS 的尺寸/连接保持**；四组 PI 已交替上下翻转、可共享中间电源条，缓冲链同步收紧。当时核定行距需同时满足**实际两条 dummy、guard–异网 M1≥0.15 µm、双独立 cut 接入**，不是只把外侧电源线裁短。
- **初期约25%估算已由后续实测取代**：早期共享电源附近阱/注入碎缝及窄双孔接入问题经过布线/修正，候选先LVS通过、再几何DRC清零。后续四路 **16组对应局部连接** 统一镜像线长/金属层/过孔；复查又发现底边观察端口延长后间距过小，以及不同模板混用造成跨网碰线，因此改成**同一路径的镜像复制**并再次验证，不沿用布线修改前的通过结论。
- **原生候选阶段**：镜像布线候选及保存后的原生版图DRC/LVS通过，两项工艺提示保留；约57.38×10.06 µm取代初期约25%的估算。137处实际两列dummy、guard–异网M1最小0.15 µm，新过孔无单cut，保留FFE、QEC、PI层次及可编辑multipart guard。[阶段预览](attachments/242_layout_preview.png)。该图是前期native2，不冒充最终native4或拼接版。
- **PEX揭示的问题及后续优化**：局部镜像R接近，但输入长线、末级时钟R上升，SD引出仍有差异。来源对 **39段长关键线** 局部加宽至 **0.07–0.12 µm**（本版本范围，非通用线宽），保持面积并重过DRC/LVS；之后SD改为**直接向右引出**，长线适度加宽，重验通过。核心 **4_tap_FFE_FIR 的81个内部及接口网络** 已报告连通，保留完整层级。
- **第一项正式交付**：**USB_TX_HW/4_tap_FIR_quater_rate_lvt_w_cp_bk0923/layout2_lvs** 与配套 **calibre2_lvs** 已写回，原 **layout** 保留。外框 **57.375×10.055 µm**、面积 **576.905625 µm²**，相对S50的736.33725 µm²减少 **21.651984%**。**21条共享ROD multipart guard、137处实际两列dummy、guard–异网M1≥0.15 µm、新金属过孔无单cut**；原生顶层97实例、核心55实例、QEC6实例，未增加VIA辅助cell。[交付简报](source-docs/243_RESULT.txt)。
- **验证边界**：LVS **CORRECT**、几何DRC **0**（两项工艺全局提醒），PEX导入 **0 warning/0 error**，公开保存版与验证原生几何 **XOR面积0**，**未运行后仿**。旧S50“已有calibre未覆盖”不再描述本次新交付的calibre2_lvs；也不宣称已覆盖另一个名为calibre的view。报告验证run为native4_pv，备份路径保留为历史记录，本同步不访问服务器。
- **静态寄生结果**：四个SD输出R与C均比S50下降，但彼此仍不同；16组局部四路连接的最大 **(max−min)/mean** 为R **5.5539%**、C **8.8101%**，不是所有端到端路径/整链失配上限。下表按报告原值四舍五入；R采用来源一致的驱动漏端/接收栅端分别合并后的集总网络口径，不是延时；C为 **Cg＋ΣCc**、其他节点固定，实际切换有效电容另受耦合活动影响。[完整报告](source-docs/244_RESULT.json)。

| 输出 | R：S50→本版（Ω） | C：S50→本版（fF） |
|---|---:|---:|
| SD<0> | 68.69→59.28 | 2.902→2.520 |
| SD<1> | 68.48→55.71 | 2.972→1.833 |
| SD<2> | 67.65→44.16 | 3.076→1.020 |
| SD<3> | 66.22→32.06 | 2.981→0.715 |

- **增加项不能省略**：INPUT与部分时钟节点R/C仍上升。下表是本库由报告各组四路数值计算的均值，不是新EDA测量；各路及全部节点原值保存在JSON，均值改善或恶化均不能代替跨路离散核对。

| 四路分组 | 平均R：S50→本版（Ω） | 平均C：S50→本版（fF） |
|---|---:|---:|
| INPUT | 269.21→298.01 | 4.416→5.562 |
| CK3_BUFF | 178.39→189.94 | 3.850→4.665 |
| CKB3_BUFF | 175.72→187.56 | 4.041→4.379 |

- **75%仍未达到**：目标对应184.0843125 µm²；报告当前叶子器件bbox并集为331.3047 µm²。该占地统计及早期“比核心小”的说明是本版保持电路条件下的可行性线索，不是全局不可突破的数学下限，不授权改器件参数。
- **第二项已开始，原图尺寸不擅自统一**：bk0923交付消息之后开始FFE＋PRE_DRV＋DRV新父级集成。接口核对发现 **PRE_DRV第1路末级INVX128、其余三路INVX64**，来源保留当前原图尺寸，分别审计新增线R/C及差分接入；不能把路由匹配说成四路电路/负载完全相同。
- **拼接布局与生成进度**：来源考虑FFE输出到PRE输入四条高速线短接、PRE紧邻DRV；现有DRV高窄，强行折叠成方形可能增加回头线，因此比较面积与互连长度，保留P+/P−右侧M9局部引出。新原理图已按原顶层连接生成并成功导出网表，电源域/总线位序已报告核对。第一版保留三个原生层级，新增 **FFE→PRE_DRV线约1.4–3.2 µm**；这只是候选连接长度，不是已提取低寄生或全链时延验证。
- **拼接早期版本差异已解决**：曾发现SST原图比layout_LVS7多 **U_PLUS/C0、U_MINUS/C0 两只cfmom_2t**。来源按当前原图 **70指、1 µm指长** 在PRE上下空白处补齐并镜像接入，未因此扩大外框；只写新依赖 **USB_TX_HW/SST_DIFF_GROUPS/layout_TX_CHAIN**，原 **layout_LVS7** 保留。补电容连线改走M4跨过反相器M5输入干线，电源跨接过孔/间距随后修正并完成全链DRC/LVS；旧的缺件/接入问题不再列为当前未解决项。
- **新单元正式交付**：**USB_TX_HW/TX_FFE_PRE_DRV_SST** 的 **schematic、symbol、layout_LVS、calibre** 均已创建/写回。依次引用 **bk0923/layout2_lvs → PRE_DRV/layout_OPT_DRV → SST_DIFF_GROUPS/layout_TX_CHAIN**，保持三个原生模块层次；SST原生598实例另加当前原图已有的2电容，无公共VIA辅助cell。原bk0923/layout、PRE_DRV/layout_OPT_DRV、SST_DIFF_GROUPS/layout_LVS7未修改；32个QEC/QECB标量端口按当前来源保留为直通/未连接并经LVS匹配，不把LVS通过推成这些端口已有功能用途。[交付简报](source-docs/247_RESULT.txt)。
- **面积及走线口径**：完整 **cell bbox=(0,-30.625)–(116.24,30.625)**，即 **116.240×61.250 µm、7119.700 µm²**，含边界/标记与M9输出伸出；JSON另列图形physical_bbox y=±30.5，不能拿61.0 µm物理图形高度配上完整cell面积。外框约 **1.90:1**，近方形目标未充分满足；FFE→PRE新增线 **1.415–3.160 µm**。新信号M4/M5、电源M6横/M7竖，P+/P−按局部例外保留右侧M9；全部新增金属层间落点≥2独立cut。[chain4阶段图](attachments/245_layout_preview.png)、[公开最终图](attachments/246_layout_preview.png)分别保留。
- **匹配调整与合法性**：最初第0/3路正负连线R差较大，来源局部加宽较长M4段，1/2路小幅调整并核对最终合法栅格。最终全链候选与公开视图重导出均通过LVS/几何DRC，公开版和提参验证版所有GDS图形层 **XOR=0**。DRC **0几何错误**、保留 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING** 两项，LVS **CORRECT**；**Calibre导入0 warning/0 error**。验证目录chain6_pv，公开复核delivery_chain_pv；这里存的是来源证据，本同步没有重新运行EDA。
- **PRE→DRV配对静态寄生**：每编号比较SD_OUT/SDB_OUT，差异定义 **|a−b|/((a+b)/2)×100%**。R差改善对比基准是本轮局部加宽前的chain4候选，不是之前所有正式版本或跨相位统计。R把驱动漏端等势、接收栅端等势，含端点接入/栅电阻，不含MOS导通R；C为其他节点固定时 **Cg＋ΣCc**，不是任意切换条件下的有效C或瞬态延时。[完整数值及方法](source-docs/248_RESULT.json)。

| 编号 | R：SD / SDB（Ω） | R成对差：加宽前→最终 | C：SD / SDB（fF） | C成对差 |
|---|---:|---:|---:|---:|
| 0 | 155.474 / 155.562 | 11.704%→0.056% | 21.631 / 24.020 | 10.467% |
| 1 | 64.140 / 63.168 | 4.969%→1.526% | 21.113 / 21.611 | 2.334% |
| 2 | 139.646 / 139.794 | 1.810%→0.106% | 23.250 / 23.249 | 0.008% |
| 3 | 117.562 / 117.477 | 14.971%→0.072% | 24.159 / 24.319 | 0.659% |

- **电路差异/尚未满足目标**：R成对最大差1.526%，不代表跨编号R相同，更不等于四路完整电路匹配。第0组C仍差 **10.467%**；PRE **phase1末级INVX128、phase0/2/3为INVX64**，FFE各路负载也不同，原参数保留。bk0923额外75%目标未达到，拼接近方形目标未充分满足；来源轮次completed仅表示本轮交付结束，不是用户所有优化指标均达成。
- **提取警告与签核边界**：xRC原流程 **45条deck/映射/密度等提示、0 error**；缺density windows而采用**名义金属厚度**。视图导入0 warning不能掩盖前级提取警告；未改系统、PDK或全局Calibre配置，未删除其他文件/旧视图。**未做瞬态后仿、PVT、Monte Carlo或fill后签核**，不从静态RC/几何通过推导时延、眼图、良率或密度相关精度。
- 轮次 **01a22cbf-c1ab-7341-bc5f-89088032655d** 已 **completed**；完整37条消息（2用户、35助手）、80项产物引用（77文件修改、3图像）、8页轮内补读。本次新增9条助手消息、20项引用、2张图和2份报告，无新用户教学或维护摘要。最终消息明确链接交付报告/预览，关联JSON由只读检查write_chain_report.py的报告输出路径追溯，源脚本不执行。

## TX 顶层和 PAD

- 顶层基准`TX_TOP_HW_wocp_bk11242026`；早期`layout_MAP`有550实际宏和50预留框，仅规划，ADC/CML参考不一致已标明，未整TX DRC/LVS。[S21]
- `USB_TX_HW/TX_PADRING_DRAFT/layout`：核心500×400µm，外框780×740µm，IO深度110µm，40µm单排pitch；上/下各14、左/右各13，共54PAD。[P15–P19]
- 54PAD = 11电源 + 7地 + 36信号；36信号含4根SPI/复位（SCLK/MOSI/MISO/RSTB）和32其他信号；对应44个独立网络，无备用PAD。
- `F_13_1`、`F_14_0`已获准由filler换成ESD钳位。历史LVS通过、ERC0、120个ESD宽度标记清除；仍有10个M3–M7密度梯度标记和2项工艺提示，核心集成/fill后重跑，不能称PAD DRC全通过。
- 在相同单排pitch及转角条件下，820×740估计56PAD（多2），820×780估计58PAD（多4）。是容量估算，没有据此实际扩大版图或重新验证。

## P37 / S52：维护提醒的助手确认

- 2026-12-01两来源各新增一个completed轮次：[P37全文](archive/pad-ota-digital.md#p37--01a22f1e-9266-77a0-b188-968490c8a34c)、[S52全文](archive/sst-predrv-ffe.md#s52--01a22f1e-12c4-7721-8bc8-aafa9b6b04ea)。各只有1条可见助手消息，触发元数据为codex_app.send_message_to_thread，没有新的可见用户教学消息；工具输出正文/内部推理不归档。
- P确认下次版图操作前重读三份准则、局部例外不推广、历史验证不替代当前验证；S确认重读并明确提醒不触发重画/重复验证。仅作为维护回执，不提升为人类用户的新教学/纠正/工程操作授权，也不表示现在已重新执行EDA验证。
- P36的FVF、S51的bk0923及新链交付事实/不足保持原记录；本轮无新规则、报告、附件或产物引用。小时同步只归档两条回执，不回发提醒、不启动GitHub导入/发布、不改变外部贡献来源层级。

## P38：FVF整体包围框75%目标与压缩版历史交付（已被P39布局纠正取代）

- 用户要求布局紧密，guard不必矩形，可按[阶梯轮廓](attachments/250_codex-clipboard-a2061734-916a-4de8-8b0d-207ec4cb5f21.png)收边，下方器件对称；[当时版图](attachments/249_codex-clipboard-fb1fe5cb-fa21-4a16-b17b-28c01e24418c.png)。随后明确**整个包围框面积至少减少75%**，包括器件一起压紧，不能再解释为仅外围空白。截图背景维护提醒不是这三条人工要求的来源。
- 对象 **SAR_4bit_2G_1p9m_hyj/FVF_BUFFER**，P36基线34.30×13.25 µm=454.475 µm²，目标≤113.61875 µm²。来源估算当前PCell输入/调节有源区87 µm²＋两电容48.21 µm²=135.21 µm²已超目标，尚未含其他器件/隔离/走线；这是该实现的可行性线索，不能泛化为所有重构的数学下限或修改有效参数的许可。
- 初期[fvf31](attachments/251_fvf31_layout.png)采用竖向阵列/电容偏置嵌中间，下方负载恒流管沿中轴，三个偏置管移中轴。DRC发现栅方向限制后改上下镜像，恢复合法方向与M6横/M7竖。先LVS匹配但仍有金属/过孔问题，后收敛偏置区4处，再修中心过孔包围/间距；这些阶段不等于当时已签核。
- 最终来源报告已写回 **FVF_BUFFER/layout_LVS**：[fvf40历史终版](attachments/254_fvf40_layout.png)，图示17.75×16.60 µm=**294.65 µm²**，较原始少**35.17%**。成对器件及四对关键走线镜像，阶梯整体ROD MPP；独立源体阱、有效W/L与电容值保持，MOS交界两实际dummy、金属转层至少双孔，guard–异网M1最小**0.175 µm**。**LVS正确、几何DRC0、ERC0**，两工艺全局提示保留，原图和备份保留，**明确未PEX/后仿，75%未达**。
- **被取代关系**：P39用户否定将两路输入管分到上下两侧、离得太远；随后正式view已更新为427.775 µm²的左右相邻版。294.65、35.17%和guard0.175只属于P38历史版；不能称其为当前FVF，也不能以几何通过证明输入失配性能。
- 轮次 **01a22fea-0c0d-7160-b37e-614ecbe40bf7** completed，16消息（3用户、13助手）、7项引用（5文件、2图像）、2页轮内补读；本次补1张终版图。最终答复msg_0accd721467924a2016b0e5cae44d487d0a792d3e50d20c5a4。

## P39：恢复相邻输入对管与同步dummy（当前FVF交付版）

- 用户明确不要大改原版图，两输入对管不要离太远，按[用户图](attachments/255_codex-clipboard-4e2fcd45-4fbc-4039-9351-c73679daa4e3.png)大致摆放以减轻mismatch，并授权dummy自行加入原理图。该纠正优先于P38激进上下分离排布；不是用户放弃工艺隔离或允许改功能参数。
- 来源承认P38上下分离不符要求，重新读取原始layout：输入左右并排、电容在上、小管围绕中轴；两输入体接不同输出，保持各自独立N-well，中心间距受合法隔离限制。新图恢复左右同排，电容在上，下方小MOS镜像；输入、调零、输出、反馈**四组信号金属形状及过孔位置**逐组镜像核对。[fvf52阶段图](attachments/256_fvf52_layout.png)。
- 原理图新增 **MD_P/MD_N** dummy，来源核对原有功能器件参数和连接未变。初轮局部短接、via落点、dummy边界及接地连接已修，guard沿器件轮廓阶梯收紧。**schematic确有获准dummy改动**，不能继续用P36/P38“原图未变”描述本版全部内容。
- 最终已更新 **SAR_4bit_2G_1p9m_hyj/FVF_BUFFER/layout_LVS**，[fvf55最终图](attachments/257_fvf55_layout.png)标示 **35.50×12.05 µm=427.775 µm²**；来源报告较最初454.475小**5.9%**，75%目标未达。LVS通过、ERC0、几何DRC0，两条工艺提示保留。未提供本轮PEX/后仿或失配结果；P38的0.175 µm间距也不能自动转为本版实测值。
- 轮次 **01a2301c-1dba-7152-bfbf-e219cb980909** completed，8消息（1用户、7助手）、8引用（6文件、2图像）、1页补读；本次用户图＋2候选/终版图已存。最终答复msg_0accd721467924a2016b0e620e2e2c87d0b817b010fdaf6817。

## P40：只清理FVF本次两份中间版（来源已完成）

- 用户“删除中间态，只保留最后一个”，上下文限定FVF本次优化。来源核对 **layout_compact31、layout_pair51** 与保留备份内容一致，最终layout_LVS未改变，再删除这两个中间view。
- 优化版只留最终 **layout_LVS**；原 **layout、schematic、symbol、备份** 均保留，清理前后核对未变，其他模块未动。这里的未变相对P39清理前状态，不撤销已加入dummy。只记录来源行为，本同步没有执行工程清理，也未删除历史附件/记录。
- 轮次 **01a23030-b804-7d02-b4ee-e561437745ca** completed，4消息（1用户、3助手）、2文件引用，无轮内补读/新图。最终答复msg_0accd721467924a2016b0e6396fbbc87d0be1b0e37130e1188。

## P41：两个SST模块main的L1/L4引出及正式calibre更新（已交付，未性能后仿）

- 用户要求 **SST_DIFF_GROUPS、SST_DRV_POST_SIM** 内部L1打pin引出，原理图/版图同步、重新提取并清理旧calibre；后补 **L4，即两个FFE的main一路**。来源按真实网名 **L<1>/L<4>** 完成，作为输出观察端口，不改变main原电路连接。
- **接口实际对应**：U_PLUS的 **I497/Y→L<1>**，U_MINUS的 **I486/Y→L<4>**，分别保持INVX192_ulvt驱动main22个slicer。四个子单元 **SST_GROUP、SST_GROUPB、SST_DRV_POST_SIM_GRP_M、SST_DRV_POST_SIM_GRP_P** 的schematic/symbol同步；两个顶层标量端口 **141→143**，schematic/symbol总线列项 **11→13**。两个顶层各289个原实例的master、位置、方向、属性和原连接保持，只增两个pin实例；子单元原实例全部属性/端点比较一致。
- **物理pin在原有已连接M5上**，每个 **0.30×0.08 µm**，完全落在相应main金属内，无额外长引线、无新增层间跳转。DIFF中心 **(-12,+14.7)/(-12,-14.7) µm**；POST中心 **(-5.5,+14.495)/(-5.5,-14.495) µm**。这是本版坐标/尺寸，不是其他cell的固定pin规则。
- **正式view及电容范围**：`USB_TX_HW/SST_DIFF_GROUPS/schematic、symbol、layout_LVS7、calibre_LVS7`已更新，`layout_TX_CHAIN`也新增两物理pin。旧layout_LVS7缺原图已有两只C0，本次复用完整TX_CHAIN补齐；两电容保持 **w/s=50 nm、nr=70、lr=1 µm、M1–M7、m=1**。`SST_DRV_POST_SIM/schematic、symbol、layout、calibre`已更新，该原图没有两只C0，**没有加入**，不可把DIFF电容修复复制过去。
- **独立验证与警告分层记录**：六个schematic Check and Save均0 error/0 warning；两块独立重导GDS/CDL，**LVS CORRECT、143/143 ports、ERC0、几何DRC0**。各保留 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING**。两块xRC RCC提取使用LVS正确版本；**PDB各45 warnings/0 errors，FMT各16 warnings/0 errors**，包含规则兼容、缺density window使用nominal thickness及参考地命名提示。foundry deck未改，未隐藏警告、未声称fill后签核。
- **提取与真实Spectre网表核对**：CalibreView导入各0 warning/0 error，临时及正式视图独立createNetlist均0 error/0 warning。DIFF **83,684 R /42,381 C /1,842物理器件**；POST **78,456 R /41,196 C /1,840物理器件**。提取文件与实际网表全部R/C端点和值一致，物理器件模型/端点/尺寸一致；两块均 **136条电阻物理条带，逐条multi=1、m=1**，DIFF W/L=**0.4/0.72 µm**、POST=**0.475/0.63 µm**。`lpe`属于提取/回标元数据，PDK Spectre不输出，记录为审计省略项，不能直接当功能参数丢失。
- **保存后有效性与精确清理**：已验证临时提取复制到原正式名称，逐实例属性/端点一致。回读发现连接检查状态过期，已刷新并独立进程确认有效、重生成正式网表；不能仅以临时版网表通过代替正式版。旧Calibre内容被替换，本次两块的 **calibre_L1L4_check** 临时view已删；DIFF仅保留calibre_LVS7，POST仅calibre，其他cell的Calibre及其他layout未清理。
- 服务器备份 **before01.tar.gz、children03.tar.gz** 与before01/children03.json原始哈希留存，替换前旧Calibre未偏离备份；完整路径在[交付报告](source-docs/258_RESULT.txt)。本同步只存该报告，不读取/复制服务器归档、不执行任何清理。**未运行瞬态/AC/PVT/Monte Carlo，不宣称波形/性能改善**；旧端口缓存的ADE/config须刷新symbol/绑定并Recreate网表，未记录用户后续仿真结果。
- 轮次 **01a2303f-97d4-77d3-a3a5-735fef0349d7** completed，13消息（2用户、11助手）、22文件引用、1页轮内补读。本次新增8助手消息、19引用和1报告，无新人工规则。最终答复msg_0accd721467924a2016b0e6f55d9f887d085cf68b2f2fb8568。S53已发现并发修改，需在其候选合入后独立验证，不自动继承本轮通过。

## P42：L1/L4慢边沿优化请求的中断轮次

- 用户先写正在拼接任务使用原版，并提出L1/L4边沿过慢、负载过大，以节点RC常数小为目标；正文止于“然后把INV192_ulvt”，没有完整替换指令或助手执行记录。随后P43继续并明确256尺寸及后来收窄范围。
- 轮次 **01a23083-a614-7cf3-9f93-b9c88b9748be** 为 **interrupted**，仅1用户消息 **01a23083-a6cd-72c2-9687-49ee6b0bfd00**，无产物/补读。原文已完整按可见内容保存，这属于用户中断输入，不是工具读取截断；不补写未说完的内容或标记工程完成。

## P43：独立SST_DRV_POST_SIM_inv256已交付（CC及最差响应仍有未达项）

- 初始用户要求正在进行的拼接继续用原版、两聊天不冲突；本任务将 **INV192_ulvt等比换256 ULVT**，降低L1/L4及反相器内部节点RC，原先要替换SST_DIFF_GROUPS与SST_DRV_POST_SIM。来源实际定位 **INVX192_ulvt/layout_SST_LVS2**、`L<1>/L<4>`各驱动22个main单元；先提出对输出汇流、过孔与长负载支线比较降R和新增C。
- **用户后续明确收窄对象**：只新建 **SST_DRV_POST_SIM_inv256** 原理图并优化POST_SIM。来源确认原 **SST_DRV_POST_SIM、SST_DIFF_GROUPS** 保持当前版供另一聊天拼接；256驱动和受影响子原理图独立保存，避免共享子单元修改影响原版。早期“两原cell直接覆盖”的要求已被此纠正取代。来源曾报告通知拼接聊天固定原依赖，仅记历史，不由同步再次发送。
- **慢边沿证据和口径**：[用户波形](attachments/259_codex-clipboard-cef54769-1ca2-406d-aafe-4a0e56e6fed9.png)红色输入/紫色L<4>，可见L4缓慢充电与拖尾；用户称50 ps码元周期下上升接近30 ps，来源据此算约60%。这是用户测量描述，未给10–90%阈值/具体corner/新仿真结果，不能改写成我们测得的精确延时或定量mismatch。
- **原版提取基线**：来源报告L4布线附加电容约 **58.21 fF**，完整电阻网络的驱动漏端→负载栅端等效互连电阻约 **28.1 Ω**；不含MOS本征电容与驱动导通电阻，所以不能将约30 ps全归因互连，也不能直接用两个汇总数乘积冒充边沿模型。L1未给对应数值。来源计划同时增驱动、缩短内部汇流、降低main干线阻抗，权衡前级新增负载。
- **早期候选状态**：独立原理图已建立，main驱动N/P总宽均 **4/3**，沟道长度和P/N比保持；新反相器由 **8排×12指→4排×32指**，内部纵向汇流更短。来源已核对反相器器件连接一致、独立几何DRC通过；未明确独立LVS最终结论。放入顶层后较宽结构与旧控制线转层冲突，正修两处控制线/新驱动落点及少量金属小台阶，原电源干线位置保持。
- 来源报告main长支线按可用间距局部加宽，跨层汇流增加过孔，原两SST未改；重提RC与旧版同口径比较是下一步。该阶段尚无新顶层签核/交付；随后本轮已独立完成验证及正式calibre，见下，仍不能沿用P41/S53或宣称性能边沿改善。
- **新增直接教学**：用户指出反相器缺DVSS，要求横向M6补齐，同时教“信号线可走宽、但不要太近，主要降CC”；随后明确仅信号对信号增距，不套用电源线。来源已写全局user-rules，本同步合并保留并补准确消息出处；原版L4的58.21 fF拆出CC55.75 fF/Cg2.46 fF，不能把总附加C当纯CC。
- **正式结构及几何范围**：`USB_TX_HW/SST_DRV_POST_SIM_inv256/schematic、symbol、layout、calibre`已交付；专用依赖 **INVX256_ulvt/layout_LVS** 和两份 **GRP inv256** 子原图，原两SST与原INV192哈希保持。N/P总宽 **26.88/34.56 µm，L=30 nm**，每极性128指、4×32排布。[INV图](attachments/261_inv256_15.png)。新增 **4条0.32 µm宽横向M6 VSS**，两顶层实例接DVSS，低层多孔与原生MPP保持。main M4 **0.13→0.16 µm**；与data2长间隙 **0.085→0.125 µm**，另一侧仍0.085；内部Y M2 **0.10→0.13 µm**，与A的M1错开0.135 µm。早期双侧0.135间隙试验未过连接/间距，不能把该计划值当最终双侧间距。
- **本轮typical RCC对比**（原192→最终256，单位Ω/fF；[完整报告](source-docs/262_RESULT.txt)）：

| 节点 | 等效互连R | Cg | 电源耦合 | 信号耦合 | 全异网CC | Cg+CC |
|---|---|---|---|---|---|---|
| L<1> | 28.1114→25.5444 | 2.3549→2.1561 | 13.5694→16.9973 | 42.2326→43.1348 | 55.8021→60.1322 | 58.1570→62.2883 |
| L<4> | 28.1091→25.5421 | 2.4583→2.1373 | 13.5429→16.8000 | 42.2102→43.0416 | 55.7531→59.8416 | 58.2114→61.9789 |

- R均降低 **9.13%**，CC分别增加 **7.76%/7.33%**。与同尺寸256初版相比总C **62.8509→62.2883 /62.4476→61.9789 fF**，说明布线优化有局部收益，但仍高于原192，降CC目标未达。仅布线一阶响应矩L1均值 **1.0426→0.9578 ps**、最大 **1.9564→2.0604 ps**；L4均值 **1.0478→0.9561 ps**、最大 **1.9447→2.0170 ps**。平均改善但最差变差，不能称全部节点RC都改善。
- **测量定义与限制**：等效R以全部同极性驱动漏等电位、**176个负载栅端等分1A**求电阻网络响应，非分段R求和；互连C不含MOS模型本征C，布线矩令耦合对端静止，不能预测真实10–90%边沿。输入端附加C也增加，报告未列具体值；未运行瞬态/眼图/PVT/MC，约30 ps慢边沿未被证明修好。
- **验证/交付**：独立INV src15_inv_inv与最终TOP src17_top_top均LVS正确、ERC0、几何DRC0，143端口及器件/参数/端点/全部R/C核对通过，**80585 R、41496 C、1968物理器件**。CalibreView与Spectre生成各0 warning/0 error；xRC PDB45/FMT16 warnings、均0 error，含规则/参考地/缺密度窗口用名义厚度及-pdb下-corner可能被忽略等提示。未改PDK，不宣称密度/EM或性能签核。只为新cell建一个正式calibre，不删其他view，原始哈希和备份保留。
- 用户两条“模型升级/用当前AI模型ULTRA、1.5倍速”已原样归档；来源澄清是客户端模型设置，不是器件模型/PDK更新，不作为版图规则或同步任务的模型配置指令。
- 轮次 **01a23085-1168-73b0-8a85-e9a6d4ca89c5** completed，28消息（7用户、21助手）、31引用（30文件、1图像）、4页补读；本次补INV图及最终报告。最终msg_0accd721467924a2016b0e9231b70087d080b469bbfff55600。后续P44再优化不继承此版签核。

## P44：中心汇流试验无净收益，已拒绝候选20并恢复17版（已结束）

- 用户问能否再降低，并要求做不到时说明“改了会让什么恶化”；范围承接P43独立 **SST_DRV_POST_SIM_inv256**，保持256尺寸/N:P比例、M6 DVSS和原SST/INV192不动。前期先查slice栅端TST_MIDDLE，进一步分区发现L4相对192多约 **3.77 fF总附加C**，约 **3.75 fF来自256内部**，负载侧基本未变；3.77不是CC增4.09的同一口径。
- **实测失败试验**：INV输出Y由侧边移至中央，重排双cut整段via stack，绕开TOP控制线接回原pin；18/19为连接/间距修复过程，**20已通过独立INV与TOP LVS/几何DRC/ERC，再全耦合PEX**。通过几何/连接并未带来寄生收益；[候选20图](attachments/266_inv256_20.png)是被弃用的试验，不是当前正式版。
- [完整试验与恢复报告](source-docs/267_FURTHER_RC_RESULT.txt)给出17→20静态互连结果，R以P漏极等电位、负载栅端等分电流定义；与P43相同互连口径，不含MOS本征电容/导通R：

| 节点 | 总CC（fF） | 电源CC / 信号CC（fF） | Cg+CC（fF） | 等效R（Ω） | 平均 / 最大布线矩（ps） |
|---|---|---|---|---|---|
| L1 | 60.132156→60.173272 | 16.997314→17.008041 / 43.134841→43.165231 | 62.288274→62.353116 | 25.544412→29.278371（+14.618%） | 0.957782→1.098755 / 2.060353→2.203972 |
| L4 | 59.841597→59.882427 | 16.799962→16.798906 / 43.041635→43.083521 | 61.978876→62.043366 | 25.542138→29.276097（+14.619%） | 0.956083→1.095983 / 2.017007→2.137074 |

- 两节点总CC均 **+0.068%**、总附加C均 **+0.104%**；最大布线矩L1/L4 **+6.971%/+5.953%**，平均矩 **+14.719%/+14.633%**。主要代价是避控制线的公共串联路径，候选20的 **rL<4>_3176≈2.8664 Ω** 承载主网总电流，解释约77%的新增等效R；不能通过只看某一电源CC微降掩盖总CC/R恶化。前一级附加布线C本轮也略增。
- **已拒绝20、恢复原交付17**：正式USB_TX_HW/SST_DRV_POST_SIM_inv256/layout和INVX256_ulvt/layout_LVS的器件、端口、全层金属/过孔几何及连接属性与17精确一致；只试验状态元数据经历保存。恢复INV/TOP重新LVS CORRECT、几何DRC0、ERC0，保留 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING**，MPP/cut复核通过。正式calibre从未被20覆盖，和schematic/symbol/专用子组OA均与本轮前哈希一致，匹配恢复17几何，故没有重复导入同一17 PEX。保留试验PEX/备份，无删除cell/view/file。
- **恢复并没有消除原256取舍**：17较最初192的L4 R约28.11→25.54 Ω、CC约55.75→59.84 fF；报告补充前级输入附加布线C **+10.28%–11.55%**。这是P43已有版本的代价，不是本次新改善。不证明现有256所有可能布局均无解；只说明本轮中心汇流没有净收益。耦合对端静止计算布线矩，**未瞬态/眼图/PVT，不等于10–90%边沿或传播延迟**。
- 轮次 **01a230eb-ce04-70e3-83fe-1ed74192f83e** completed，14消息（2用户12助手）、7引用（6文件1图像）、2页补读；本次新增8助手消息、1图和1报告。最终msg_0accd721467924a2016b0e98bae90887d0aa73d1beded341eb；已结束表示试验及恢复已完成，不表示CC优化目标已实现。

## S53：私有候选完成但未写回，后被S54要求先降寄生

- 用户要求当前子模块至少再少25%、拼接至少再少50%，[箭头](attachments/252_codex-clipboard-757d95c6-fd9c-4e80-a694-4ddea2f2f26d.png)与跨模块交界都应实际两dummy。来源对象为bk0923及 **TX_FFE_PRE_DRV_SST**；基线S51的576.905625/7119.700 µm²，对应比例目标 **≤432.67921875/≤3559.850 µm²**。不把S51额外75%或此前21.65%降幅当此轮成果。
- 来源核对当时原图器件/连接与上次交付一致，收时钟行上下余量、FFE核心低利用率中间行；拼接拟利用DRV左上/左下空白，避免横排空白和敏感线绕远。连接服务器/备份只作历史记录，同步没有这些操作。
- **历史摆放阶段**：PI控制双孔从上下延伸改横向，初排约429 µm²，后折叠30.15×14.30 µm≈431.15 µm²/少25.27%。条形via改两独立方孔后修M2小台阶/线端间距，接入改连续矩形，不改有效尺寸/连接、单孔或放宽DRC。当前工艺DVDD/VDD_CLK异电位阱0.8 µm间距不可强行共用，此数值限该工程。
- 阶段几何DRC0＋两全局提示，来源量到 **149个拼接处实际两dummy、guard–非相连M1最小0.15 µm**。末级时钟链转相邻下排省横跨连接，随后一次LVS匹配；四路可复用局部线统一镜像模板，处理共享电源边界重复via阵列。控制接入局部冲突最后收敛到一条使能线，以两组独立双孔局部换层再验。
- **新增原生验证/提参结果**：来源报告原生子模块约426 µm²/少约26%，149界面两dummy复核；原生LVS匹配、几何DRC只两工艺提示后，又发现层级边界把几颗via切成两片，改为完整独立方孔复验。最新明确面积 **减少26.19%**、**LVS正确、几何DRC0、3962组金属落点均至少双孔、PEX导入0 warning/0 error**。此子块验证数值达到本轮25%目标，但未给最终精确bbox、新静态RC比较/延时、正式写回或交付名称；不能推断全部xRC阶段无警告，也不能用旧S51指标填补。
- **早期拼接私有候选阶段**：转向折叠摆放，PRE输入/输出靠近FFE/DRV对应接口，来源称四路电路参数保持。PRE初次布线完成，正修via接入及阱/注入层边界；DRV两电容对称竖放以腾通道仍是候选。当时无新拼接50%面积结果或整链验证；后续面积与PRE独立验证进展见下，旧子块通过仍不覆盖父级。
- **PRE局部通过不等于整链通过**：来源发现原有TG内单孔接入，补双孔并检查连通；TG与后级INV压到两dummy时，新增栅极接入碰相邻输出金属，遂将接入移回器件内部，保留实际两dummy。折叠PRE候选随后 **LVS通过、几何DRC0**，两工艺全局提示保留，才继续与FFE/DRV拼接及同电位guard合并。
- **接口位置服从真实短路径**：把PRE全置下方会拉长反相输出→DRV，来源改为两组末级输出分别靠近DRV正/负输入、FFE嵌中间。该排布意图减少绕线与外框，尚无新的整链R/C或延时测量，不预报电气改善。
- **并发基线差异已实际发现**：写回前发现SST_DIFF_GROUPS的schematic、symbol、layout_TX_CHAIN已有新修改，来源表示先核对差异、合入拼接，避免覆盖另一处更新；候选继续私有验证。P41现已独立交付两main端口，但S53尚未报告完成合入/新顶层端口验证，不能替其认定两任务版本一致。
- **首次拼接导出阶段：面积到目标，当时仍不合格交付**：完整外框 **54.84×61.25 µm**，乘积 **3358.95 µm²**（由来源尺寸计算），相对S51的7119.70 µm²减少 **52.82%**，达到本轮50%面积目标。整体验证仍发现**边界过孔重叠、跨模块走线冲突**，来源明确暂不能当DRC/LVS通过交付；当时仍无整链PEX/正式写回；后续验证/提参进展见下，prepare_drv_rebase.py等仅为产物索引，不执行。
- **原DRV依赖固定，避免混入新256电路**：来源后续明确保持原版DRV器件参数，拼接引用固定原版依赖，与另一聊天的inv256方案分开；P43用户已将新方案限定独立POST_SIM变体。此处不是将256并入当前链的授权，也没有新的父级端口数量记录，P41的143仅属原SST单块。
- **整链验证进展**：两处跨模块短接定位到转层落点，调整位置并修M5凹口，保留两dummy、异供电域及MOM附近必要间距；随后整链 **LVS通过、几何DRC0**、两项工艺全局提示，外框仍 **54.84×61.25 µm/少52.82%**。此后进行PEX、双孔审计与局部降阻；降阻后整链又通过LVS/几何DRC复验。**该阶段曾说提取正在回写配套calibre，但本轮最终答复明确正式库未覆盖；以下最终状态优先**，文件名prepare_delivery/make_review_report不能代替完成证据。
- **RC改善并不一致**：来源称PRE_DRV→DRV输出网C整体低于旧版，但部分正反路径等效R差仍大，因此调整较高R的短竖线，保持面积/紧凑布局，避免绕线补匹配；后续明确 **FFE→PRE等效R仍高于旧版**。未给本轮具体R/C数值、偏差百分比、提取角或最终报告，不挪用S51旧数据，也不声称全部寄生/时延同步改善；仍无性能后仿结果。
- **实际几何审计范围**：bk0923 **149处**、PRE_DRV **22处** 拼接实际两dummy；拼接长条guard到非相连M1最小 **0.155 µm**。金属过孔审计覆盖到 **M9**，每个独立落点至少两颗方孔；不是把旧3962子块组数当成整链组数，也不把M9电源/既有输出审计扩为所有信号可上M9的新规则。[tight_chain9当前预览](attachments/260_layout_preview.png)显示上/下PRE、左中FFE和右侧SST，尺寸54.84×61.25 µm；仅图像快照，无独立签核效力。
- **最终澄清：正式写回没有执行**。来源报告自动审批拒绝公共layout/calibre/schematic覆盖及绑定调整，要求具体批准；随后给出私有候选和[写回清单](source-docs/264_交付与写回清单.txt)，最终答复明确正式库原状。来源请求覆盖9个view、新增14个view、I659绑定 **TX_CHAIN_SST_ORIG**，不是这些改动已完成。S54用户继而明确“不准写回”，因此不再把旧清单/计划当授权；这不是本小时同步失败，也不在此重复向用户索要批准。
- **精确面积/几何与提取证据**：bk **30.105×14.145=425.835225 µm²（−26.186%）**，链 **54.840×61.250=3358.95 µm²（−52.822%）**；149/22处两dummy，同电位兼容guard真实MPP，跨模块上下共享CVSS。bk guard最小0.150 µm、PRE/拼接0.155 µm。M1→M9 **41458颗方孔、10759独立上下金属落点，单孔/非方孔均0**；独立bk/整链LVS正确、DRC/ERC0、各两工艺提示，两份RCC及CalibreView导入0告警/错误，xRC密度/工艺提示保留，无性能后仿。[tight_chain12图](attachments/263_layout_preview.png)是验证候选，不是已安装版本。
- **typical PRE→DRV结果**，R按驱动漏集合到负载栅集合等效网络求值、不含MOS导通R；C=Cg+ΣCc，其他节点交流静止：

| 路径 | SD/SDB R（Ω） | 成对R差/均值 | SD/SDB C（fF） | 成对C差/均值 |
|---|---|---|---|---|
| 0 | 147.395/147.429 | 0.023% | 19.148/19.272 | 0.646% |
| 1 | 64.609/64.947 | 0.521% | 19.736/19.581 | 0.791% |
| 2 | 115.939/116.311 | 0.320% | 20.646/20.204 | 2.162% |
| 3 | 112.177/112.546 | 0.329% | 21.466/21.603 | 0.637% |

- **必须保留的FFE→PRE取舍**：四条SD等效R依次 **150.872→206.591（+36.9%）、147.660→208.459（+41.2%）、123.550→199.686（+61.6%）、118.875→241.509 Ω（+103.2%）**；C依次 **4.060→3.476、3.439→3.615、2.468→3.855、2.088→4.177 fF**。面积达标/部分匹配改善不等于整链寄生下降；第1路INVX128与其余部分INVX64等固有相位差仍在，不能称四路完整延时相同。
- **待写回范围/依赖**：四个TX_CHAIN_*_ORIG为冻结原192/SST功能电路快照，不是VIA辅助cell；layout_TX_CHAIN依赖父级guard，不能抽作独立完整带环模块。计划保留父级 **258标量端口**，不要混用P41的143。原SST_DIFF_GROUPS、POST_SIM、GROUP/GROUPB和INV192不在覆盖清单；不删任何cell/view、不绕锁。现存候选在 **USB_CP_DENSE_PRIVATE**：bk/native_fold3、bk/calibre_tight1201_final、TX_FFE_PRE_DRV_SST/tight_chain12、同cell/calibre_tight1201_final12。before_install.tar.gz仅计划写回备份，未执行；既有baseline/before.tar.gz保留。完整23项清单及路径见报告。
- [dense1预览](attachments/253_layout_preview.png)仅为早期摆放快照，两imageView同路径按哈希只存一份，不能声称恢复不同时刻历史图。本次补tight_chain12预览及最终写回清单；完整 **130项引用（126文件修改、4图像）** 保留，源工程脚本不执行。
- 轮次 **01a22fde-dde9-79b1-82e1-694b630c5872** completed，34消息（1用户、33助手）、10页轮内补读。本次新增3助手消息及1图像引用，轮次completed表示私有候选答复结束，不表示正式写回。最终msg_00e14e73e070ffb1016b0e8605b6b887d09c96baa3038d4ac1。

## S54：寄生优先的私有候选已完成，原版未覆盖（后续另存见S55）

- 用户明确 **不准写回，寄生必须降下来，PRE→DRV可以更近，信号加宽但相邻信号不要太近，面积甚至可以大一点**；这是对S53面积达标但R恶化的较新纠正。保持原功能器件/固定原版DRV，在私有候选中优化，不授权覆盖正式库。
- 来源提取分析称FFE→PRE的CC约占总互连C八成；找到多段 **0.05 µm窄线**、先到模块边界再折返和多次转层，拟从实际器件端口短接，分别定位器件接入/子模块内部/跨模块电阻。CC区分电源参考与高速信号耦合，优先减少后者长并行；八成是该版分析，不是所有节点的通用比例。
- PRE先右移靠DRV约 **2.4 µm**；拥挤的DRV第1/2路保留已验证M4→M5接入，主体候选宽 **0.18 µm**、信号间隔约 **0.16 µm**，端口附近仅必要短窄接入。12条关键连接完成初布，PRE→DRV约 **5.1–9.5 µm**、FFE→PRE **12.7–14.4 µm**；这些几何长度/候选尺寸不能当R下降比例或通用线宽要求。[lowrc_route12阶段图](attachments/265_layout_preview.png)。
- 新私有版检查发现电容避让/宽度过渡问题，具体短接来自PRE整体右移后 **3条内部控制线进入DRV MOM区域**；来源拟减少整体移动量，继续短连/减少转层/局部加宽并增距，主干与端口接入分开处理。**这时尚未通过完整验证，后续修复和提参见下**；S53通过不覆盖这轮移动/重布。
- **MOM短接已消除，首轮私有候选验证与提参**：减整体移动量后先几何候选LVS通过；原生保存再修金属台阶、重复via及两处间距，随后明确LVS通过、几何DRC0，保留两项原工艺提示；PRE **22处实际两dummy、guard最小0.155 µm**。[lowrc_native5_fix2图](attachments/268_layout_preview.png)仅为该阶段，不能冒充后续直接接入版。首轮提参相对 **S53上一紧凑候选**，FFE→PRE等效R降约 **23%–35%**、**信号间CC** 降约 **14%–20%**；PRE→DRV R也降但第1组正反仍差约 **11 Ω**。这里没有给出对原公开版完整绝对值，信号CC也不等于总CC/总C，不宣称所有指标已优于公开版。
- **减少不必要的升降层，匹配继续复验**：部分器件接入先升M5又在跨模块降回低层，产生via电阻；第1组改直接接入后阶段R差约 **2.1 Ω**。四路FFE→PRE也尝试同法，通过LVS后修局部DRC；最新消息明确 **LVS通过、几何DRC0、两工艺提示保留**，正在重新提取RCC核对补via和直接接入实际结果。11 Ω/2.1 Ω/23%–35%/14%–20%属于不同进度，**不能合并成最新版已完整提参或匹配达标**；未有最终R/C/CC表、最新ERC结论、CalibreView正式交付或性能后仿。
- **该阶段仍在私有候选，不写回正式库**；本轮最终状态见下，后续S55才取得指定另存视图的新授权。两条AI模型升级/ULTRA/1.5倍速消息属运行偏好，未改变PDK或工程授权。上次阶段捕获23消息/42引用，末条是直接接入版LVS/DRC通过后等待RCC；本次补齐最终阶段，以下数据优先。

- **S54最终低R候选已完成**：USB_CP_DENSE_PRIVATE/TX_FFE_PRE_DRV_SST/**lowrc_native6**，配冻结 **schematic_tight** 和 **calibre_lowrc1201_review**。PRE最终整体向DRV靠近 **0.8 µm**（非失败初试2.4），减少多余升降层和接入折返；17段可展开信号由0.05局部加宽至 **0.15 µm**，同层异网仍≥0.15 µm，拥挤端口保留必要短窄段。面积 **54.84×61.25=3358.95 µm²**、较最初7119.70少52.822%，本轮不继续挤面积。[直接接入阶段](attachments/271_layout_preview.png)、[最终加宽版图](attachments/272_layout_preview.png)、[完整双基线报告](source-docs/273_RESULT.txt)。
- **最终FFE→PRE的SD数据**（R驱动漏集合→接收栅集合网络等效，含接入及栅分布，不含MOS导通/原图poly电阻；Ctotal=Cg+全部互耦，静止邻网口径，不是纯CC/动态Miller）：

| SD路 | R Ω | 总C / Cg / 电源CC / 信号CC fF | R相对最初 / 上一紧凑版 | 总C相对最初 | 信号CC相对最初 / 上一紧凑版 |
|---|---|---|---|---|---|
| 0 | 132.815 | 2.831320 / 0.375519 / 0.831317 / 1.624485 | −11.97% / −35.71% | −30.26% | −37.62% / −27.05% |
| 1 | 137.970 | 3.012600 / 0.332020 / 1.021502 / 1.659082 | −6.56% / −33.81% | −12.39% | −8.12% / −27.26% |
| 2 | 133.431 | 2.916326 / 0.310496 / 1.009274 / 1.596557 | +8.00% / −33.18% | +18.16% | +17.85% / −28.19% |
| 3 | 139.513 | 3.417222 / 0.266422 / 1.450473 / 1.700329 | +17.36% / −42.23% | +63.68% | +55.68% / −29.32% |

- **最终PRE→DRV** SD/SDB R分别 **126.902/125.768、45.310/45.372、91.916/91.684、90.205/90.368 Ω**，成对差/均值 **0.898%/0.137%/0.253%/0.180%**；C分别 **19.100710/19.165110、19.656310/19.499910、20.497439/20.134095、21.475487/21.656363 fF**，C差 **0.337%/0.799%/1.788%/0.839%**。8条R相对原版降18%–34%，但SDB_OUT3较上一紧凑版总C **+0.247%**、信号CC **+0.595%**，换得R−19.706%；不是所有寄生均降。原图INVX128/64及负载差异保留，不以四路绝对R相同当目标。
- **本轮最终验证**：LVS CORRECT/几何DRC0/ERC0，原两工艺全局提示；**41312方孔、10682独立落点、无单孔/非方孔**，PRE22处两dummy，guard最小0.155 µm。xRC PDB45/FMT18 warnings、0 error，提示含名义厚度/密度窗口、规则映射、多位置电源端口，未改PDK/通用设置；CalibreView0 warning/0 error。冻结原图29列总线/标量展开 **258端口** 与提取一致，**170267R、79732C、5570其他器件** 数量核对。未性能后仿/PVT/MC/fill签核；SD2/3对最初版仍差，不宣称全链目标达成。
- 轮次 **01a230bc-691f-7491-a283-9ce8a74350e5** completed，29消息（3用户26助手）、51引用（47文件4图像）、5页补读；本次增加6助手消息、2图/1报告。最终msg_00e14e73e070ffb1016b0ea76fe8f887d082bcd6887ab02a15。本轮未写回原版；后续查看版授权见S55。

## S55：明确另存layout_lvs2供查看，当前公共原图LVS未通过

- 用户明确 **“写回为layout_lvs2我看看”**，这是相对S54“不准写回”的较新、限定对象授权。来源检查目标不存在后新增 **USB_TX_HW/TX_FFE_PRE_DRV_SST/layout_lvs2**，保留既有视图/原理图。候选私有库未加载到常用工程，必要子版图迁入独立view，确保常用配置能解析完整层级；没有报告可沿用的全部依赖view精确名单，不猜名字。
- 写入前检查发现当前公共原理图相对冻结版本已有变化，重新LVS **未通过**。用户要求的是保存该候选供查看，来源照办并保持已验证候选几何/连接；不更改原图，也不把冻结原图的通过移作当前公共原图签核。保存后几何/标签完全一致，原视图/原理图哈希保持。未报告此新view对应新公共calibre，S54私有calibre仍属于冻结版本。
- completed轮 **01a2313e-af1a-70b0-946d-b234fddc633c**，6消息（1用户5助手）、8文件引用，无轮内补页；最终msg_00e14e73e070ffb1016b0eaa76710487d08d1c8d43056c44b9。不能把该有限另存授权扩展到S53旧9覆盖/14新增清单、旧schematic绑定或全库覆盖。

## S56：layout_lvs2局部收紧已交付，原图差异已核清（冻结电路验证）

- 用户要求 **“这几个地方还能缩小，就在这里改，然后告诉我原理图改哪里了”**，后补 **“guardring缩小点别冒出去那么多”**。本轮对象承接S55的layout_lvs2；[第一图](attachments/274_codex-clipboard-4685e52f-24cc-473f-ac5f-39ad5025daa1.png)标出PRE内部两条窄缝及PRE/DRV间纵向通道，[第二图](attachments/275_codex-clipboard-de2d093d-d766-4c10-b1ad-ad8030f488e7.png)圈出长条guard左侧空伸段。缩空隙不同时挤小信号间距，保持既有真实MPP、供电连接与异网M1≥0.15 µm。
- 来源初步对照发现差异不止观察端口：**SST两个组各多一个35 Ω电阻、两电容nr从70到80**，还有一处新增INV接法待核对。这是当时来源差异分析，未有完整差异清单、归属/修改人或用户同意调整功能电路的证据，不能把这些当本任务新改动或已修复。
- 两窄缝两侧INV用 **VDD_CLK**，中间TG用 **DVDD**，不能直接合并阱/guard；先检查布线余量。PRE无器件长guard可收段及冗余供电落点已定位，准备调整/复验；**此为早期定位阶段，最终交付和验证见下**。S54最终图在本轮再查看，按同路径同哈希复用[原快照](attachments/272_layout_preview.png)，不是新改后图。
- 初始捕获6消息/3引用及2张用户图；本次完整补齐后为completed，最终进展如下。

- **实际仅写入三个指定view**：USB_TX_HW/TX_FFE_PRE_DRV_SST/**layout_lvs2**、PRE_DRV/**layout_lvs2_TXCHAIN**、SST_DIFF_GROUPS/**layout_lvs2_TXCHAIN**，保存前备份，其他81个受保护OA路径集合/哈希不变；原schematic、symbol、原版layout/calibre、共享原SST/INV192未改。查看布局不自动绑定不一致的公共XL/config source。[本版完整报告](source-docs/277_refine1201_bundle/refine1201_publish/RESULT.md)；5份直接关联审计/RC资料随同保存，保留相对链接和原始字节。
- **收guard需同时处理独立叠层**：PRE12条长MPP中10条收端，总中心线少 **91.68 µm**，其下独立M1横条同端裁短；移除多余 **24组低层电源via塔**及相关金属，配套阱边界调整。保留实际供电接入、M6横向/M7主干。真实ROD MPP保存重开通过；14条受审guard到非连接M1最小 **0.155 µm**，PRE22处实际两dummy，**40836cut/10563落点，无单cut/条形cut**。
- DRV靠PRE **1 µm**，接口SD_OUT2/SDB_OUT2短M5避MOM、不增转层，两个原C0模型/参数/原生几何保持，接入上下镜像。只将 **SD_OUT2 M4竖线0.15→0.245 µm、SDB_OUT1 M4横线0.15→0.19 µm** 向空余一侧扩宽，未挤最近异网间距。外框 **54.84×61.25→53.84×61.25 µm，3358.95→3297.70 µm²（−1.82%）**，不是再实现25%/50%目标。[阶段/最终共用本地预览](attachments/276_layout_preview.png)两次imageView同路径按同哈希存一份，不伪造两个时刻不同图。
- 圈出的BK两处INV/TG窄缝保持：VDD_CLK与DVDD不同电位N-well现距 **0.82 µm**，该工艺 **NW.S.2≥0.8 µm**，仅0.02余量；不能合阱/共享guard。工艺数值仅属于该工程，不变成别的PDK通用间距。
- **最终静态R/C取舍**：基线为本轮前发布layout_lvs2/lowrc_widen2，同提取配置对比refine1201b7_pv。R为驱动drain集合与接收gate集合**分别等势合并**后的纯布线网络值，非段R相加/不含MOS导通或功能poly电阻；总C=Cg+全部耦合（其他网静止），不含有意C0/MOS本征C。不能混用其他任务的等权端点电流定义。

| 路径 | SD R Ω | SDB R Ω | 本版成对R差/均值 | 总附加C变化SD / SDB |
|---|---|---|---|---|
| 0 | 126.902→124.917 | 125.768→123.782 | 0.912% | −0.627% / −0.667% |
| 1 | 45.310→41.994 | 45.372→42.006 | 0.028% | −2.738% / −2.002% |
| 2 | 91.916→89.608 | 91.684→89.745 | 0.153% | +0.527% / −0.561% |
| 3 | 90.205→88.219 | 90.368→88.382 | 0.184% | −0.449% / −0.556% |

- 八条R全降 **1.6%–7.4%**，第1/2组成对差改善，0/3组绝对差基本不变，不能说四组匹配全更好。**SD_OUT2信号CC约+1.29%**；FFE→PRE R不变、C变化≤约0.02%。main L1/L4集合R保持约24.926/24.920 Ω、总C略降，但 **C0接入端布线一阶矩约+1.2%–1.3%**；全SST平移与C0接入变化未独立隔离，不能把某项变化唯一归因于C0改线。未瞬态/眼图/PVT/性能后仿，不把静态矩当传播延迟。
- **最终refine1201b7_pv** 几何DRC0/ERC0、对冻结源LVS CORRECT，两原IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1/DIODMY_L:WARNING保留；RCC0error/PDB45/FMT18warning，不改公共PDK/通用设置。公开保存后全展开polygon和label逐项一致，[几何核对](source-docs/277_refine1201_bundle/refine1201_publish/geometry_verification.json)。**原calibre没有覆盖，没有声明此查看版的新公共CalibreView交付**；本轮冻结LVS通过不解决当前公共原图差异。
- **原图只读审计结论**：[逐实例差异](source-docs/277_refine1201_bundle/current_schematic_delta/RESULT.md)确认最初拼接CDL和冻结源只需映射四个私有功能cell名即端口/器件/连接/参数全同。本轮没有改原图、不凭修改时间归责。当前公共源仅SST_GROUP、SST_GROUPB、SST_DIFF_GROUPS定义变，父顶层调用仍旧：
  1. 两C0 cfmom_2t的nr **70→80**，lr1 µm、w/s50 nm、stm1/spm7/m1保持。
  2. 两组各加 **理想R0=35 Ω**：GROUP为I486输出net26→main net011，GROUPB为I497输出net44→L1。
  3. 仅GROUP新增 **I0=INVX16_lvt，A/Y同接net011**，VDD_PREDRV/DVSS；展开N/P各m8，w210/270 nm、L30 nm。是否有意作负载未获确认，未删/补另一侧。
  4. GROUP原main L4改名net011，22个原main slicer（I487〈0:19〉及I485〈0:1〉）连net011；新增对外L4没有接块内器件。22个改网名不是22个新增器件。
  5. SST_DIFF_GROUPS增L1/L4到143口，父I659仍141节点；位置解释例：L1接到P+、L4接P−、P+接SDB_OUT0、P−接SDB_OUT1，末两Z_PULL−缺失，属于实质接口错位。
- 新源比旧源各多8N/8P由I0解释，规约后多2MOS加2R，1003/1003→1003/1007。**poly电阻初数136/68在旧正确LVS就存在，双方规约65相同**，不得为该初数差误改功能电阻。当前两C0 nr70/80也明确不符，补I659端口不能单独让LVS通过。理想35Ω是否仿真等效、I0意图、C0是否确认80和L4/父接口修复都未在本轮实施；提出冻结原图独立view只是建议，非已获准/已执行。
- completed轮 **01a23152-ae0b-77a2-9aa3-dd48a8b054db**，16消息（2用户14助手）、13引用（10文件3图像）、2补页；本次增10助手消息、1预览及主报告/5直接关联证据。最终msg_00e14e73e070ffb1016b0ebc3752c487d0b8f067cae8bb7371。

## P45：CLK_2G_BUF和ADC1_CODE_DIGITAL时钟/触发器寄生优化已交付

- 用户用[双模块截图](attachments/269_codex-clipboard-6bf7f6d0-0e31-44e2-8c97-d27b95f7657f.png)报告联合后仿时序异常，尤其右边ADC；随后明确先不查具体故障，仅优化寄生、尤其时钟线及触发器。来源未跑时序后仿/改TB，保持原理图/symbol、器件尺寸位置、逻辑连接、顶层端口和外框。
- 正式 **USB_TX_HW/CLK_2G_BUF/layout_LVS_RVIA（05）**、**ADC1_CODE_DIGITAL/layout_LVS（07）** 及各自 **calibre** 已更新；ADC07全层几何与已提取05精确相同，另跑07原生PV。[完整结果](source-docs/270_RESULT.txt)。
- CLK内部 **ck_2gb** 从M3→M4→M5→M4→M3绕路改局部M3直连，省4组转层；输出/CLK10G加宽试验收益小而CC增约13%，最终撤回。ADC net96长窄M3主干改M5减少转层，net95增宽并远离邻信号；Q3/Q4长M5平行间距 **0.09→0.29 µm**，保持端点pin/双孔。
- 四个FF内部net6各一段U形拉直，宽0.08 µm、缩约0.24 µm、不移器件不增转层。来源先因局部RC代价计划撤回，05/06隔离对比发现撤回不能消除代价，拉直版四节点R/C更低、FF内部最坏布线矩 **0.267827 ps vs 回退版0.284664 ps**，最终保留。这个较新结论覆盖临时“会撤回”，不代表相对最初基线所有FF节点改善。
- **静态互连测量**（R为P漏极集合等电位、接收端等权电流；C分Cg、电源CC、信号CC及未映射导体CC，未映射不默认为地）：

| 节点 | 信号CC fF | 电源CC fF | 总附加C fF | R Ω | 最大wire第一矩 ps |
|---|---|---|---|---|---|
| clk/ck_2gb | 0.592267→0.520332（−12.146%） | 0.306641→0.293116 | 1.13688→1.04308（−8.251%） | 164.651→160.393（−2.587%） | 0.171969→0.137985 |
| adc/net95 | 4.30283→4.28157 | 1.58251→1.5345 | 7.14979→7.10388 | 155.847→144.243（−7.446%） | 0.808382→0.737044 |
| adc/net96 | 4.47614→4.24875 | 1.90313→2.16652（+13.840%） | 7.1754→7.2519（+1.066%） | 181.504→162.516（−10.462%） | 0.880933→0.785622 |
| adc/DOUT_delay2 | 3.86439→3.94653 | 0.760916→0.751071 | 5.34683→5.39335（+0.870%） | 202.359→202.712 | 0.700575→0.721323（+2.962%） |

- Q3/Q4互耦 **0.676044→0.406129 fF（−39.926%）**；DOUT1/3/4总C分别−2.149%/−2.274%/−3.113%，但DOUT1/3电源CC增加。clk内部ck_2g及部分FF内部最大布线矩仍增，不能把ck_2gb改善覆盖所有节点。静止耦合端/理想驱动条件的wire矩不含MOS本征C/Ron，非边沿、传播延迟或后仿时序故障修复证明；未fill后签核。
- **验证/网表**：两块LVS CORRECT/ERC0/几何DRC0，原 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING** 保留，xRC工艺提示保留。CalibreView导入及正式Spectre端口/器件/全部RC端点和值核对通过。CLK6口、130物理器件/3852R/1787C（5769提取实例），7540共享数值参数核对；ADC49口、2662物理器件/61446R/29236C（93344实例），154396参数核对。CLK321落点/723独立cut，ADC3630/8388，金属落点全双cut，PO→M1为例外；真实ROD MPP3/28个，guard/电源保持。
- 用户消息 **01a23157-8935-7a01-9bea-322522da2ac9** 精确批准后，来源仅删除 **CLK_2G_BUF/calibre_acp_05、ADC1_CODE_DIGITAL/calibre_acp_05、calibre_acp_06**，全部备份保留，清理前后正式文件哈希保持。历史授权和执行只归档，本同步不执行任何删除/EDA。
- completed轮 **01a2312e-5932-7c30-a790-6064c348db22**，23消息（4用户19助手）、23文件引用、3页补读；1用户图/1报告。最终msg_0accd721467924a2016b0eae653c4887d0b12b948431545cb8。后仿前需重新网表，未证明联合时序异常已消除。

## P46：按新原图完成CLK/ADC及4b比较器版图、正式calibre（历史清理状态，后续见P54）

- 用户说明两模块原图又改了一点，要求补版图、重点处理4b数字比较器时序相关寄生并提calibre。实际比较器是 **four_bits_comparator**；检查内部判决逻辑→输出FF、CLK/D/Q/耦合，不只顶层时钟。旧P45数据是旧原图基线，不能作为本轮完成。
- 来源核对：**CLK_2G_BUF输出新增两级INVX8_lvt**；**ADC1_CODE_DIGITAL比较器时钟四只INVX2→INVX4**，比较器内部逻辑未变且初始子块LVS正确。需要先在同一最新版原图下比较不同布局，区分驱动增大与走线优化；此为初期状态，最终同原图数值见下。
- 发现现有 **USB_TX_HW/INVX4/layout、layout_LVS** 尺寸与当前原图不符。用户较新纠正：若是自己的USB_TX_HW，**直接换掉不符版图，布局不变**。来源先备份两view，两指单指N **200→210 nm**、P **280→270 nm**，保持原点/方向/排布；尺寸变动造成10 nm阱缺口/局部间距，配套栅接入及PMOS位置 **10 nm** 微调，原护环/外框保持。后明确 **layout_LVS的LVS/ERC/几何DRC通过**，两原工艺提示保留；不把此结果自动推广为所有INV实例/另一view的独立检查。
- **早期进度（已由下述最终交付更新）**：新CLK输出驱动已接入，ADC用修好的INVX4补四驱动；比较器两判决线调整层次避长耦合，顶层额外时钟避让。最新消息明确 **两顶层及独立four_bits_comparator对新原图LVS通过，局部DRC问题修完**。输出FF两处折返短接仍在复验与提参，**没有最新整体DRC/ERC最终报告、R/C/CC数值、正式calibre写回或性能后仿结论**，不能称时序异常已解决。
- 上次活跃尾部捕获13消息/5引用；本次补齐最终10条助手消息及9文件引用，未新增用户授权。


- **最终正式对象和版本**：USB_TX_HW/CLK_2G_BUF/**layout_LVS_RVIA+calibre stage10**、ADC1_CODE_DIGITAL/**layout_LVS+calibre stage15**、four_bits_comparator/**layout_LVS+calibre stage15**；INVX4/**layout及layout_LVS stage06**直接修正。[完整报告](source-docs/283_RESULT.txt)。旧P45仍属旧原图，不能混用其R/C或器件数。
- CLK新增I0/I1完整层级调用 **USB_TX_HW/INVX8_lvt/layout_LVS**，按原图net06→CK_2GB、net05→CK_2G；原59MOS保留，仅重命名QEC输出网。ADC I2670–I2673调用 **USB_TX_HW/INVX4/layout**，其余752MOS保持，第二级局部x调整 **0.13 µm** 保证实际两条共用dummy。INVX4两指N210/P270 nm、L30 nm、m1，PMOS及栅连接10 nm补偿和dummy桥补齐，原外框/宏观排布保持。比较器原图逻辑、器件和端口未变。
- **最终只保留两FF局部短接**：独立比较器及ADC相应区域I31/I28 net6各 **3段M4→2段**；相对已按新原图更新的基线，器件、pin、guard、电源、全部via保持。net015/net03改M5曾降低信号CC，却增电源C及整体RC，**两项层变换全部撤回**，不能把过程试验计入交付。
- 门极长路径约 **2046.6 Ω**，本次只少约 **0.088 Ω**。固定位置下新增短poly接触与A_greater、RESET、电源接入和0.15 µm间距冲突，双cut空间也受限；没有为降R强插孔、改PCell。收益有限不是已解决时序。

| ADC同原图/设置/端点、typical RCC | 总外部C fF | 信号CC fF |
|---|---|---|
| I31/net6 | 1.368109→1.356595（−0.84%） | 1.053299→1.040933（−1.17%） |
| I28/net6 | 1.348673→1.309976（−2.87%） | 1.018542→0.977552（−4.02%） |

- 顶层net95/net96最大互连一阶矩降 **0.52%/0.13%**；CK_2G/CK_2GB/net97/net98仅在**本轮两FF改线前后**不变，不表示相对P45旧原图不变。
- 代价保留：ADC **I31/net6矩+0.40%（+0.000957 ps）**、**net03矩+1.20%（+0.001009 ps）**，独立比较器 **CLK矩+3.32%（+0.011970 ps）**；ADC net96信号CC **+0.082%**/总C **+0.0096%**，I28/net6电源CC **+1.81%**。完整Cg/电源CC/信号CC/unknownCC及端点在来源history_review/candidate15_acceptance.md；不能把单一信号CC改善当全网改善。互连矩不含MOS本征C/Ron，不是传播延迟、上升时间或setup/hold，**未性能瞬态**。
- **验证范围**：CLK10、ADC/CMP15、INVX4/layout_LVS06均 **LVS CORRECT/ERC0/几何DRC0**，仍有 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING**，不称全部DRC结果为0。INVX4/layout是在ADC顶层上下文验证，未为其另建独立guard检查。金属独立落点至少双cut，仅PO→M1可单；新信号≤M5、新电源M6横/M7竖接本地guard。
- 三个正式calibre均当前版图重提/导入并原生Spectre出网表，核对全部端口、R/C端点和值、物理MOS引脚/模型/共享数值参数和全局0映射；CalibreView0error/0warning，提取器原PDK/工具提示仍在、CMP/ADC相对各自基线无新增。

| 正式calibre | 标量端口 | R | C | 物理MOS |
|---|---|---|---|---|
| CLK_2G_BUF | 6 | 4249 | 1952 | 146 |
| ADC1_CODE_DIGITAL | 49 | 61538 | 29274 | 2670 |
| four_bits_comparator | 20 | 9302 | 5082 | 334 |

- **33个保护OA哈希不变**，包括当前schematic/symbol及未获准依赖，无PDK/PCell源码或其他模块改动。INVX4**旧独立calibre没有重提**；本次顶层calibre完整展开核对现INVX4，不依赖旧子提取。服务器adcclk_cmp_update_20261201的before01、INVX4_before04、validated_before_publish10/15备份保留。
- **P46当时5个临时view仍保留，P54后续只清理其中CLK/ADC三项，CMP两项没有新增清理回执**：USB_TX_HW/CLK_2G_BUF/calibre_acm_10；ADC1_CODE_DIGITAL/calibre_acm_14、calibre_acm_15；four_bits_comparator/calibre_acm_14、calibre_acm_15。来源问题 **call_ceb7c25afab34e8fabca4d51e6bc9819** 尚无用户答复；P45对3个acp的旧许可不涵盖这5个acm。completed表示工程正式交付，不表示清理已获准/完成；本同步不转发问题或代删。
- completed轮 **01a23163-01b2-75f2-bff1-553a74ef16ab**，23消息（2用户21助手）、14文件引用、4补页，新增1报告；最终 **msg_0accd721467924a2016b0ec380741487d0b5952a8042b06bac**。

## S57：OTA原理图尺寸按layout_OPT_RVIA同步（明确限定的新方向）

- 用户 **01a2319b-98af-7e80-97f0-fad4820c550f** 明确要求把原理图的管子、电阻、电容尺寸改成优化版图尺寸；两张Library Manager截图标识 **USB_TX_HW/OTA_NOISE_CC/layout_OPT_RVIA** 和schematic。[图1](attachments/284_codex-clipboard-db97dcef-22d7-461b-baa4-320d345de257.png)、[图2](attachments/285_codex-clipboard-fd3bdb48-623b-4e40-b085-3440fdde80a6.png)。方向为 **layout_OPT_RVIA→schematic**，只覆盖本次OTA，不影响P46按原图修INV的方向或其他模块原参数保护。
- 已完整备份，读取实际PCell尺寸、新导出GDS及当前原图；**不用可能陈旧的尺寸显示字符串**。只有5MOS不同，17个其他MOS已一致；使用PDK CDF回调重新计算受影响派生参数。[交付报告](source-docs/286_RESULT.md)。

| 器件 | 原schematic | 已同步schematic（按实际版图） |
|---|---|---|
| M9 | 单指W0.6 µm、总W7.8 µm、L60 nm、13指 | 单指W1.4 µm、总W18.2 µm、L150 nm、13指 |
| M11 | 单指W0.6 µm、总W16.8 µm、L60 nm、28指 | 单指W1.4 µm、总W36.4 µm、L150 nm、26指 |
| M30、M35 | L160 nm | L170 nm，总W8 µm/8指保持 |
| M34 | L160 nm | L150 nm，总W8 µm/8指保持 |

- R/C实际几何及并联倍数本来一致，未重复折算：**C1 cfmom_2t32指、lr1 µm、w/s50 nm、M1–M7、m6**（6版图单体）；**R0 rupolym_m W400 nm/L990 nm/m2**；**R1同W/L、m8**（8个AVSS dummy单体）。MOS fingers与nf分别遵循此PDK语义，单指宽/总宽不可混淆。
- Check & Save **0错误0警告**；33实例连接、端口、位置、方向、master及非目标参数不变。**只有schematic/sch.oa哈希改变**，layout_OPT_RVIA、layout、schematic_POSTSIM、symbol、calibre保持。
- 当前原图新 **auCdl** 对当前优化版图新 **GDS**：**Calibre LVS CORRECT，ERC35项检查结果0**。LVS仍有“Ambiguity points were found and resolved arbitrarily”，ERC有layer-map runtime warnings，不称全部零告警；没有改PDK或原unused-device过滤设置。
- **未新跑DRC、PEX、性能仿真，未更新calibre**；本次尺寸对齐/LVS不能当作优化版图重新全签核或性能改善证明。未删文件或创建额外OA版本，来源完整备份 **ota_sync_20261201/apply/before.tar.gz** 保留。
- completed轮 **01a2319b-9808-7c73-81c6-c31aff97836a**，5消息（1用户4助手）、3文件引用、无补页；新增2用户图/1报告。最终 **msg_00e14e73e070ffb1016b0ec1db4b6c87d0870556f4005a44cf**。


## S58：两套SAR的7个物理视图跨库暂存（位置已变，未重新签核）

- 用户 **01a231d4-cd1c-7f60-ae2c-5a00e54efd12** 要求图中两个cell的layout/calibre先移走到 **USB_TX_HW**，允许自由命名两个cell；[图中名称部分被箭头遮挡](attachments/287_codex-clipboard-5a752e08-f0fa-44af-b73d-13e64d9f90ab.png)，来源通过库列表核对完整对象，没有凭截图猜名。原后台SSH失效期间未移动，恢复连接后完成。仅归档此过程，不把历史连接当同步任务操作授权。

| SAR_4bit_2G_1p9m_hyj原cell | USB_TX_HW暂存cell | 实际转移view |
|---|---|---|
| SAR_ADC4b_ch1_5b_400M | ADC5B_PHYS_HOLD | layout、calibre |
| SAR_ADC4b_ch1_v2 | ADC4B_PHYS_HOLD | layout、layout_LVS、layout_sym273、layout_work247、calibre |

- [转移结果](source-docs/288_RESULT.md)明确原两个cell目前只剩 **schematic、symbol**，原cell的data.dm和全部非物理view文件哈希保持；不再按P27/P28等历史交付路径查找原父cell的物理view。其他子模块仍引用原库，没有创建冗余子模块或修改真实电路。
- **7view保真复制/移出，不是重新生成**：源/目标技术库一致，使用Virtuoso原生 **dbCopyCellView**；5版图逐项核对图形、标签、via、实例属性/连接/端口/子master，两calibre核对 **67,390/126,051实例、56/48端口** 及全部参数、连接和网络。view附属metadata、master.tag、缩略图和cell元数据完整保留。实例数包括提取视图内容，不称为MOS数量。
- 先完整备份两cell，目标内容验证后将 **7个源view完整目录重命名移入任务归档**，**没有删除原文件**。每个源view移出前均无编辑锁；新Virtuoso进程重新打开全部7个目标view成功，并确认原cell物理view已移出。复制保真/可打开不证明依赖全部可解析或新版DRC/LVS/PEX。
- **已有缺失master保持原样**：4b旧 **SAR_ADC4b_ch1_v2/layout** 引用不存在的 **high_speed_pipeline_sar_guixp/INV_CLK_6X/layout_V2SP**；对应暂存副本仍保留，不宣称该旧view依赖完整或规则通过，也没有顺手修电路。此问题限定旧layout，不能推断全部5个版图都缺失。
- **5b旧config绑定尚未调整**：SAR_4bit_2G_1p9m_hyj/**test_SAR_5b/config** 仍含 **SAR_ADC4b_ch1_5b_400M binding :calibre**，移出后不能从旧位置解析提取view。需要后仿时应重新指向新暂存对象/配置；若前仿则选择schematic。来源没有修改测试平台，不能说复制自动修好绑定。**test_SAR_buffer_w_FVF_buffer_bk1017/config** 对SAR_ADC4b_ch1_v2仍绑定 **schematic**，本次保持。
- **无新DRC、LVS、PEX或性能仿真**。转移不会产生新的签核，历史结果只针对当时版本；本同步不代做绑定修改、恢复或再移动。
- 服务器历史任务目录 **/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/adc_view_hold_20261201**：before.tar.gz保留完整原cell，moved_originals/SAR_4bit_2G_1p9m_hyj保留7源view原目录；before.json、destination_before_move.json、copy_resume_audit.txt、moved.json及reopen.txt记录哈希/迁移/重开。知识库仅保存报告和截图，不复制OA、整个备份包。
- completed轮 **01a231d4-cbe9-79e0-b42b-8230a3afebef**，7消息（1用户6助手）、6文件引用、无补页；1用户图/1报告。最终 **msg_00e14e73e070ffb1016b0ed0ceaf7c87d094a01b9609b28ee0**。报告由本轮fileChange **exec-e921e18b-bf1f-49b6-9bc7-e6ec773b3cb5** 明确引用，非从无关目录批量搜集。


## P47–P48：OTA_NOISE_CC_lvt_2全LVT及R/C外部m1正式交付（旧calibre不适配）

- P47用户指定新 **USB_TX_HW/OTA_NOISE_CC_lvt_2/schematic**，MOS与dummy全部换LVT，尺寸先不变，排布/原图连线保持；较新追加R/C改m1但有效值不变，同时改版图、检查对称。[用户截图](attachments/289_codex-clipboard-ced322b6-f6fa-4d3d-9823-6b5d836aff3b.png)标题明确lvt_2，不能与S57原OTA_NOISE_CC的尺寸同步混为同一版本。
- 来源报告连接服务器、备份/读取，并核对LVT符号引脚与R/C倍数语义，防止替换后断线；准备脚本索引4项保留在原始产物档案，知识库不运行脚本或复制工程数据。
- 当前读回 **22MOS**；C1原 **21.2454 fF×6**，目标m1单体 **127.4724 fF**；两电阻m1目标 **799.245 Ω、199.81125 Ω**。这些是来源核算的本cell等效目标，不是用户新增通用数值，也不是已经实现的提取结果。
- **P47早期状态（P48已重新核实释放，见下）**：原图被用户Virtuoso编辑锁占用；来源问题 **call_e197b201b8654c11970aa87128348041** 请求保存关闭，本截点未见对应确认。最后进度仍说保存修改前需释放窗口。P48一句“继续工作”不能证明编辑锁消失或授权删锁/杀进程；本同步只归档，不再次催问或操作GUI。
- 来源发现 **R1约199.8 Ω低于现有电阻单段合法范围**，直接m1会被PDK回调改大，正在核查同一PCell内部并联分段；**尚未给合法几何、回调结果、等效验证或实施完成**。不能只改显示数字、关掉规则、把研究中的内部并联当已认可方案；m1目标是外部倍数/有效值要求，不代表所有内部实现已确定。
- **P47及P48最初捕获时尚无正式写回、尺寸变换完成、对称性结果、DRC/LVS/PEX或性能验证证据**；P48后续已推进，见下。原OTA S57的LVS和旧m6/m2/m8不覆盖lvt_2；新指令也不追改S57历史事实。
- P47 **01a23213-a4cd-7281-8c38-75139d674a0d** API状态failed，8消息（2用户6助手）、4文件引用、无补页；末条msg_0accd721467924a2016b0ee13a9d1887d0ae724ecf31a03938。failed是来源轮运行状态，不等同某项DRC/LVS失败，失败原因未从可见正文断言。
- P48 **01a23525-b5bf-7fe0-b7c9-185872b89234**，用户 **01a23525-bc7a-7c73-bb19-421387398d54** 说“继续工作”；最初捕获inProgress、仅1用户消息/0产物；本次补齐仍为inProgress，新增进度如下。


- **P48恢复后的事实**：重新检查编辑锁已释放，原图/版图文件无新增改动；LVT引脚位置匹配，可保留原图连线/MOS排布。试验副本 **22个原图MOS、61个版图MOS含dummy** 换LVT，Check & Save **0错误0警告**，layout引脚与器件bbox保持；不是新改MOS尺寸的许可。
- 电阻最终来源称使用 **单个PCell内部并联分段**，外部m1保持原等效R；单个米勒C放中轴、调零R居中、dummyR左右分列，原长电容汇流改短接入。MOS原位保留，无源区局部重排；为等效阻值和合法间距，**下边界暂增约1 µm**，没有最终bbox/面积定值，不虚称面积全降。
- C m1找到合法长宽组合，但标称值相对原目标偏差 **约0.0028%**，来源归因PCell尺寸网格；保留这一偏差，**不能说严格数值完全不变或用户已明确接受该容差**。R等效保持与内部并联实现是工程报告，不提升为所有模块的参数约定。
- 初轮暴露顶层旧 **ULVT标记残留**、新电容引线碰原地线，以及via网格/guard拐角；后来LVS先通过 **8端口及功能连接一致、ERC0**，余DRC为dummy接地小台阶和guard接触交汇。后续来源明确候选 **LVS/ERC/几何DRC通过，仅两通用工艺提示**；不把早期问题当现有未修，也不把零几何违规写成全部零warning。
- **中间进度（后续已复核完成，见下）**：msg_0accd721467924a2016b0fb128311c87d0a49eef4b8ff10e50报告正式 **schematic、layout_OPT_RVIA已写回**，正在重开正式文件并复核正式DRC/LVS。**正式重开/结果复核尚无完成回执，P48仍inProgress**；没有PEX/calibre更新/性能后仿结论，截图不证明这些项目通过。
- 本轮新增3个imageView快照：[work04原两侧多电容阶段](attachments/291_work04_layout.png)、[work11单C居中阶段](attachments/292_work11_layout.png)、[work14局部修正阶段](attachments/293_work14_layout.png)。三者为各文件可读取阶段图，不能当正式数据库验证报告。
- 上轮P48捕获11消息/9引用仍活跃；本次补齐最终2条助手消息及4引用，规则范围保持P47原要求。


- **最终正式复核与交付完成**：[正式报告](source-docs/294_RESULT_20261202.txt)确认只写 **schematic/sch.oa、layout_OPT_RVIA/layout.oa**。native独立进程重开，实例、图形、连接、几何与已验证候选一致；正式PV **/home/hyjiang/compact_digital_20261125/pv/olvt15_ota**，LVS CORRECT/ERC0/几何DRC0，IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1与DIODMY_L:WARNING各1条；Check & Save(0 0)。
- MOS仍22原图/61物理含dummy全LVT；**MOS的m不改1**，其尺寸/m/位置/方向/端口/连线与物理器件bbox/terminal位置保持。外部m1限定R/C，不从用户“电阻也是”扩大到MOS倍数。

| 元件 | 原始等效值 | 正式m1实现/结果 |
|---|---|---|
| C1 | 21.2454 fF×6＝127.4724 fF | 单PCell92指、lr2.12 µm，原M1–M7，native CDF127.476 fF |
| R0 | 1598.49 Ω/2＝799.245 Ω | 外部m1、内部两个原尺寸段并联，等效799.245 Ω |
| R1 | 1598.49 Ω/8＝199.81125 Ω | 外部m1、内部八个原尺寸段并联；CDF199.811 Ω为显示舍入 |

- R段原 **W400 nm/L990 nm** 保持，物理R1八段左右各四。C网格造成 **+0.0036 fF/+0.00282414%**，不是数学相等，也没有新增用户认可的容差；已披露偏差，不扩大为无约束改值。
- C1/R0几何中心均 **x37.115 µm**，四对dummyR按中轴镜像；中央 **net083 M5** 与 **net034对称侧接入** 替代原长侧边电容汇流。保留 **5个真实ROD MPP**，中央通道M6电源桥和多孔接入。对称核验只覆盖新R/C布置与接入，**不称全OTA所有走线镜像**。
- 底边扩大 **1.025 µm**；drawing bbox由 **(25.925,-26.585)–(44.95,-7.305)** 到 **(25.925,-27.61)–(44.975,-7.305) µm**，面积 **约366.802→386.81025 µm²（+5.45%）**。是保MOS map/数值/合法间距的代价，本次不是面积缩减。
- **484个顶层金属via对象、6676个实际cut、每独立对象最少2cut**。审计范围限定顶层metal via，不代表所有foundry PCell内部接触逐个重新审查。
- **未PEX、未更新calibre、未GBW/PM或其他性能后仿**。原calibre属于旧版、不能作为新版提取；没有新版RC/GBW/PM改善数值。目标旧 **layout、symbol、schematic_POSTSIM、calibre** 和 **不带_lvt_2的OTA_NOISE_CC** 哈希保持；没有删除view/cell/备份/中间文件。
- 历史服务器任务目录 **/home/hyjiang/compact_digital_20261125/sar4b2g_work/ota_lvt2_20261201** 的before01.tar.gz及prepublish15.tar.gz保留；audit14_final/audit16_published/published16为来源报告列出的审计。新增报告正文已归档，未批量复制工程或备份。
- 最终图仍为已有[work14](attachments/293_work14_layout.png)，来源确认其几何与正式一致；再次imageView文件SHA相同，只增加引用不重复快照。
- P48最终 **completed，13消息（1用户12助手）、13引用（9文件4图像）、1补页**。最终msg_0accd721467924a2016b0fb1d1147c87d09c17518902d94316；新增2助手消息/1正式报告，没有新增用户准则。

## S59–S60：BACKMON_CP_ADC独立模块交付（S61继续压缩）

- 用户要求对 **USB_TX_HW/back_monitor_5bit_adc_lvt_replica_line** 图中下方电荷泵与ADC建立独立原图并做版图，**高对称、极紧凑、复用已有原图/版图、DRC/LVS都要过**。[指定范围图](attachments/290_codex-clipboard-6ad9dc28-3125-427d-87ac-19a663f1a106.png)。不是重做整个BACK MONITOR；没有用户给定数值面积或失配预算。
- 来源按真实连接定位 **CP MOS/电容、延时及INV链、4个传输门、两组外置采样CDAC、SAR_ADC4b_ch1_5b_400M_wo_bs**。复用前需区分有/无内置采样开关版本和端口，不可直接替换带内部开关的另一ADC。
- 当前原图有 **ignore的MOS**，采样开关还有不同阈值器件版本；来源正在按实际生成网表确定有效器件，不能仅看原图图形便把停用MOS恢复。保留原电路参数是来源实施计划，与高对称紧凑要求分别核对。
- 最后可见进度：找到紧凑ADC候选，**移除其内置采样开关后网表与wo_bs版本一致**；此为来源网表核对报告，**不是新模块LVS通过**。外置采样开关旧版存在器件不符与缺失引用，计划单独修正，尚无完成结果。
- **S59及S60最初捕获时未见新模块最终cell/view交付、完整几何、实际面积、对称审计、DRC/LVS通过、PEX或性能结果**；S60子块后续通过及顶层未完状态见下。既有ADC暂存/历史签核不可移用到这次新CP/采样/ADC集成；S58搬移物理view仍仅说明当时位置/内容保真。
- S59 **01a2320f-9240-7d63-bf4e-bcbe27a13a31** API状态failed，5消息（1用户4助手）、5文件引用、无补页；最后msg_00e14e73e070ffb1016b0ee0d644c887d099850bf0ff611423。failed为来源运行状态，不猜测工具/几何失败原因。
- S60 **01a23525-e2a5-7fa3-b1d4-9f6a206b19ef**，用户 **01a23525-e937-76b0-a6ec-b3f421768483** 要求“继续工作”；最初捕获inProgress、仅1用户消息/无产物及补页；后续进度如下，同步不向来源发送消息、不代做工程。

- **S60已建立独立原理图与symbol**，来源先处理网表“需要重新Check and Save”状态并验证ADC/采样开关副本；原BACK MONITOR保持不动。当时可见正文未给完整cell名；后续route01预览标为USB_TX_HW/BACKMON_CP_ADC/layout_LVS，作为阶段对象名记录，不冒充交付完成。
- 采样开关副本已修正 **LVS正确、几何DRC无违规、两工艺提示保留**；采样MOS按当前原图保持 **SVT、W3 µm/L30 nm**，接缝实际两列dummy。不能因总体名称含lvt把这些SVT全部换LVT。
- ADC核心先通过本次LVS再修DRC；两采样器放回ADC腾出的左右空位，CP居中分配信号。来源按实际图形避开中央电路/异网电源条，**位置互镜像、计划到ADC输入接点两路各1.665 µm**。此值是计划连接长度，不是最终实际布线/via/RC匹配统计。
- 电荷泵 **20颗电容围绕中央MOS紧凑布置**，总C和MOS尺寸保持；CP本次LVS通过后收子块DRC。最新 **msg_00e14e73e070ffb1016b0fb03580bc87d0a02dc64d2571b7cc** 明确 **ADC核心、采样开关、CP三个子块本次LVS和几何DRC均通过，各保留两工艺提示**，这是子块范围，不能推定新顶层通过。
- **上轮阶段进度（后续顶层LVS已通过，见下）**：顶层信号和电源连接仍在继续，待核对左右实际走线、过孔、间距及完整DRC/LVS；尚无最终顶层面积、对称审计、提取或性能结果。原用户“紧凑、高对称、DRC/LVS都过”的验收目标仍未全部达到。
- 上轮S60捕获8消息/14文件引用；本次新增9助手消息、33文件引用及1阶段图，仍inProgress。

- **顶层候选已形成**：[route01阶段预览](attachments/295_route01.png)标题为 **USB_TX_HW/BACKMON_CP_ADC/layout_LVS**，图注 **39.745×37.400 µm、1486.46 µm²** 且明确集成DRC/LVS进行中。此为阶段图标注，不是最终面积验收、完整数据库审计或新性能结果。
- 两关键采样连接来源称按镜像安排，**长度/层次/via数量一致**，后续仍报各 **1.665 µm**；CP接地出口曾有局部spacing已调整。没有PEX或端到端延时/失配结论，镜像安排不能自动当电气匹配证明。
- **顶层首轮24个端口数量一致仍未通过**：存在供电开路和复用NOR器件/参数不符；新接入小台阶、via、电源spacing也有DRC。只数端口不能证明连接/参数正确。
- **NOR名含LVT却实际SVT且尺寸不符**：来源在**本任务独立副本**按当前原图修尺寸/器件类型并补电源pin，之后副本LVS和几何DRC通过；不把此过程当改共享原NOR授权。宽电源线接入改 **四cut阵列**，这是此处几何方案，不修改用户“金属独立落点至少双cut”的通用最低要求。
- 顶层复核又定位 **3处DVDD接入缺口**；已补供电缺口、修信号局部spacing/同网小缺口，再验顶层。来源明确CP/ADC参数保持，主体布局和两路镜像结构保持。
- **14:47捕获的阶段进度，已被下述最终结果更新**：顶层LVS已通过，器件/参数/连接与新原图一致。仍有 **旧子模块pin与新线接缝的小折角、局部金属宽度、电源汇流spacing** 等DRC在逐处修；最后msg_00e14e73e070ffb1016b0fbe7ed05c87d09fea31967248e412。**不可称顶层DRC完成/正式交付，不继承子块几何DRC通过作为顶层通过**；尚无最终ERC报告/PEX/性能数据。
- 14:47阶段捕获S60为17消息/48引用仍活跃；15:51补齐最后3条助手消息及5引用，最终状态completed。历史阶段问题和被修正过程保留。


- **S60最终交付完成**：**USB_TX_HW/BACKMON_CP_ADC/schematic、symbol、layout_LVS**；[正式报告](source-docs/298_RESULT.txt)与[终版图](attachments/297_final.png)。真实drawing外框 **39.650×37.400 µm＝1482.910 µm²**，不含标签；此前route01的1486.46 µm²只是阶段尺寸。patch06图仍标验证中，[保留作历史阶段图](attachments/296_patch06.png)，不能仅凭图注判断最终签核。
- 新独立原理图含 **20原功能实例、13个noConn、24标量端口**；原 **M38/nlAction=ignore** 保持。来源报告任务结束复读所选原实例master、参数及pin连接和起始快照一致；原父级未替换新symbol。**原图的画法在S61被用户明确纠正**，S60连接验证通过不等于已满足直接截取原图连线的较新要求。
- 顶层 **17个物理层级实例**，CP居中、两采样器嵌入ADC左右空位、TG成对镜像；输入左/数据右，电源M6横向/M7纵向，顶层信号M5及以下。真实子电路副本均在USB_TX_HW：**BACKMON_ADC5B_CORE** 对应wo_bs且去旧内置采样器、保持m12 CDAC；**BACKMON_SAMPLE_SVT** 保持3 µm/30 nm SVT主采样管并复用完整booster；**BACKMON_CP_CORE** 保留N/P泵管和20C、真实ROD MPP；**BACKMON_NOR4_LVT** 按原图LVT尺寸纠正共享NOR的错误但不覆盖原共享单元；**BACKMON_DFCND4_PHYS** 为4个DFF私有物理副本、仅局部接入调整。未建VIA辅助cell。
- **对称核验范围**：采样器→ADC **net081/net220** 新增金属逐层镜像，每侧各1处M2→M3、1处M3→M4双cut，位置/参数镜像；规划中心线仍各1.665 µm，端角补齐对称。前置模拟 **net070/net010** 新增M1–M4金属逐层镜像，每侧6处双cut；不是所有控制/时钟网络完全等长的证明，更不替代PEX的R/C/CC、延时或失配。
- **346个新建顶层标准via：280双cut＋66四cut，无单cut落点**。统计仅对应本次新增顶层via，不能说复用标准单元内部已全部重新设计/审计。
- 最终 **pv/top06_lvs.report：LVS CORRECT，24/24端口；ERC35项0结果；几何DRC0**。保留IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1与DIODMY_L:WARNING两项工艺提示，LVS另有并联合并MOS和对称匹配歧义提示，不能说所有报告零warning。最终5个新原理图Check & Save(0 0)；保存后几何SHA256 **77834066d010459a83ffb69d7cc6e2ecb38b7c5bb53b080eb19cf2ecc97a9123** 与top06通过版一致。
- 来源验证路径 **/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/bm_cp_adc_20261201/pv/top06**；**未PEX、未建calibre、未性能后仿、未删中间态或其他cell**，原PDK/通用Calibre设置和其他电路不动。本同步仅保存可读报告/图和引用，没有执行这些工程动作。
- S60最终 **20消息（1用户19助手）、53引用（51文件2图像）、4补页**；最终msg_00e14e73e070ffb1016b0fc1322a5887d0a6e2ef787168052c。此轮结果是S61后续比较基线，不覆盖新压缩版本。

## S61：BACKMON_CP_ADC压缩版写回，减25.15%但50%目标未达，清理待确认

- 用户 **01a2358e-1956-7460-b6c2-6f3c9867c3d8** 在[图中](attachments/299_codex-clipboard-514fd146-74b0-48aa-8747-6c73f1a76058.png)标出中央CP/电容、两侧TG及周边空隙，要求整体面积压缩50%、中间两个dummy，原图直接截取其原连线；**01a2358e-89d0-7e42-b2a3-a2686bccc457** 再次强调50%并要求删除中间态。这是本轮明确纠正，不能继续以任意重绘原图满足需求。
- 来源以S60 **1482.91 µm²** 为基线，计算目标 **≤741.455 µm²（约741.46）**；属于目标而非实测成果。现ADC核心外框约 **804 µm²** 已大于整个目标，单移上方CP/TG不够；来源拟检查任务ADC副本的空隙/重复边界，尚不能据此断言最终必达或绝对不可达，更无改功能器件尺寸/参数的用户许可。
- 原图计划保留原器件位置/方向/连接形状，仅截取边界补接口。15:51已捕获来源msg_00e14e73e070ffb1016b0fcbafde9087d09a1ef7cd706b09de报告 **20功能实例的位置、方向、参数及逐端口连接均与原图一致，原连线保留，Check & Save0错误0警告**。这是来源的本版原图核对进展，不是同步任务独立验证，也不等于新版版图已通过LVS。
- **15:51阶段记录（后续ADC子块已验证，见下）**：版图先将4个TG安排到ADC/采样间空隙，核对实际dummy共用、保持采样左右镜像；当时称 **TG对按两列共享dummy收紧，拼接间距/连接仍在检查、布线待补齐**。尚无新版最终bbox、达成50%的面积、完整对称统计、DRC/LVS/PEX或性能结果；S60 top06不能沿用为压缩后签核。
- 用户要求最终清理本任务中间态；早期来源安排新版本验证后列具体清单，仅限本任务。**当时未列具体清单；17:49已补齐7个待确认对象（见下），仍无用户确认/已执行清理回执**，不删除历史归档/原模块，也不把来源任务当同步待办。
- 15:51捕获S61为8消息（2用户6助手）、4文件引用/1补页；本次16:47补齐4条助手进展和2个图像引用，仍inProgress，用户要求未改变。


- **16:47新增局部修正与ADC子块验证**：TG拼接处已经按实际两列共享dummy处理，重新生成共用地环接触孔；来源称本处接触孔及注入层DRC已消除。继续压ADC上方空隙、保持左右支路镜像，重新连接移动后的比较器/缓冲器；随后ADC独立LVS通过，最新msg_00e14e73e070ffb1016b0fd916624487d0badf6a73b4a0b070进一步报告 **ADC子模块新布局LVS通过、几何DRC0、ERC0，仍有两条工艺规则包提示**。这些是本次ADC子模块的结果，不是最终集成顶层签核。
- [placed5阶段图](attachments/300_placed5.png)标 **USB_TX_HW/BACKMON_CP_ADC/layout_LVS，36.320×27.495 µm、998.62 µm²**，明确“Integrated DRC / LVS verification in progress”。来源把它称为 **约999 µm²的器件布局外框，尚未计入完整顶层布线**；没有达到≤741.455 µm²目标。此尺寸不能写成最终含信号/电源布线的面积，不能以与S60不同完整度的外框计算正式验收降幅。
- **16:47阶段记录，后续顶层已通过（见下）**：来源称整体布线已生成，正在检查拼接后的结果，最终面积要计入布线和电源；原图20实例参数/方向/端口及原连线再次确认保持。尚无新版顶层完整DRC/LVS通过、最终面积、PEX或性能结果。中间态拟在正式版验证后清理并保留原始备份/实际被引用子块，**没有本轮清理完成回执**。
- 两次imageView **exec-1160fcc2-41a0-4a5c-b2b3-f9a6615a7b4d、exec-4d33f3ba-4830-41bc-a7fe-95e6ead4620e** 引用同一路径placed5.png，本次只保存当前可读取的一个哈希快照；不能称两次历史图像内容逐像素一致或恢复了被覆盖文件。
- 16:47捕获S61为12消息/6引用/3补页，最后fd916624仍在检查顶层；本次补齐最终5条助手消息（含清理确认问题）与1张终版图，历史阶段记录保留。


- **17:49来源轮已结束并报告正式压缩版写回**：**USB_TX_HW/BACKMON_CP_ADC/layout_LVS**；[最终图](attachments/301_final.png)标 **37.820×29.350 µm＝1110.02 µm²**。与S60完整1482.91 µm²相比 **减少25.15%**，**用户要求整体减50%/≤741.455 µm²仍未达成**。原998.62 µm²是未计完整顶层布线的放置阶段，不能充当最终较小面积。
- 顶层集成曾查出 **一处电源阱连接开路及via落点间距/金属小缺口**，器件数量和参数已匹配但不能据此判连接通过；之后LVS/ ERC通过，DRC收敛到 **1个M2 via落点的8个小折角标记**，补齐重验后，最终msg_00e14e73e070ffb1016b0fe8596e7c87d0bdf7548955ebc65c明确 **LVS正确、几何DRC0、ERC0，仍保留两条工艺提示**。这次是新版顶层结果，不借用S60 top06或ADC子块结果。
- 原图按用户原图直接截取，**20功能实例参数和连接核对无差异**；前期已核位置/方向/线形及Check & Save0/0。TG拼接处共用两列dummy；来源称两组关键模拟新增连线逐层镜像，新增金属via均双孔或四孔，**本轮最终可见消息没有新的via总数、PEX R/C/CC、延时/失配或性能结论**。S60的346个via统计不能直接移作此新版数值。
- 来源报告压缩后的ADC核心约 **711 µm²**，整个含布线模块仍1110.02 µm²；进一步达741 µm²附近需要深入重排核心，不能只缩模块间距。这是来源分析，**不证明工艺下绝对不可达，也不是用户允许改器件参数或放弃50%目标**。本轮没有新增calibre提取/PEX/性能证据。
- **7个中间view尚未删除**。来源助手问题 **call_6381ce72fed949cb8ec48d5fcc12d660** 请求仅删除下表对象，选项为删除该清单或先保留；当前未读到用户回应，问题不能当作已获准，过去泛化“删除中间态”也不扩大到原始备份和功能子块。本同步仅归档，没有代答、再次询问用户或执行清理。

| 库/cell | 来源列出的待确认临时view |
|---|---|
| USB_TX_HW/BACKMON_CP_ADC | schematic_crop、schematic_crop2、schematic_crop5、schematic_crop6、layout_compact |
| USB_TX_HW/BACKMON_ADC5B_CORE | layout_compact |
| USB_TX_HW/BACKMON_CP_CORE | layout_seed |

- 来源明确保留正式schematic、symbol、layout_LVS、原始备份及实际被引用的功能子模块；这份清单只记录当时对象范围，不能作为将来对其他cell/view的删除授权。
- S61最终API状态 **completed**、来源idle；**17消息（2用户15助手）、7引用（4文件3图像）、4补页**。新增5条助手消息含清理问题、1张终版图，没有新用户消息/规则或明确引用的文本报告。**轮次结束与正式版写回不等于全部用户目标完成：50%仍未达、7临时view仍待确认/执行**。P48未变，仍只查元数据。


## S62：MOS工作点ron后缀问答（不改变版图准则）

- 用户 **01a23680-8d41-78f0-b295-ba60e11f46f8** 询问[截图](attachments/302_codex-clipboard-c4525091-32fc-4642-ab80-d395a6f076d4.png)中ron旁字母代表多大；这是参数读数问题，没有新增版图教学、参数修改、操作或清理许可。
- 图中右侧 **M0/pch_uhvt_mac** 显示 **ron=9.423Y、vgs=479.4m**；左侧 **M1/nch_uhvt_mac** 显示 **ron=403.2K、vgs=480m**。仅按截图可见标注记录，未据此自行认定属于哪一个历史cell、哪个仿真角或哪个新版版图。
- 来源助手解释大写 **Y为yotta＝10²⁴**，因此9.423Y Ω＝9.423×10²⁴ Ω；另一个403.2K为403.2 kΩ。来源引用[国际计量局SI前缀表](https://www.bipm.org/en/measurement-units/si-prefixes/)；本次同步仅保留原答复链接，没有抓取网页或另做仿真。
- 来源把右PMOS巨大ron结合 **VGS=+479.4 mV** 解释为该工作点近似关断，并明确不是正常导通时的电阻。作为**该工作点的助手解释**归档，不提升为用户认可的设计Ron指标，也不能用作开关其他偏置/时刻的导通电阻、PEX串联R或LVS/DRC结果。
- S62 **01a23680-8c6a-7e41-931f-7a8267d3c963** completed，**3消息（1用户2助手）、0文件/图像工具引用、无补页、1用户附件**；最终msg_00e14e73e070ffb1016b10005be9d887d0bfe66829a2ebffd5。S61边界完整复读未变：仍1110.02 µm²、−25.15%而非50%，7view没有新增确认/清理回执；本同步没有承接其工程任务。


## P49：原版SST_DRV_POST_SIM的L&lt;1&gt;与第三路CC只读诊断（已完成）

- 用户 **01a236c9-4307-7950-8b1c-2eb2e3482b51** 问“SST DRV POSTSIM里面L<1>的寄生CC最大，但是SD<3>还是比较小的，他们的差距在哪里”。本轮是针对点名对象的原因分析；来源明确选 **SST_DRV_POST_SIM原版**，不混用 **SST_DRV_POST_SIM_inv256** 的P43/P44独立优化数据。不是新修改布局/驱动参数或清理临时view的指令。
- **20:54阶段，后续完整报告见下**：来源计划按耦合对象、走线层和位置拆分，分别核 **信号CC、对电源耦合、对地C**。目前可见消息没有列出全部分项表、具体提取版本路径或最终报告；本同步只归档当前读到的分析进展，不补造完整归因。

| 来源阶段量 | L&lt;1&gt;/main | SD&lt;3&gt;/第三数据路 |
|---|---|---|
| 当前原版提取CC | 约55.80 fF | 约17.12 fF |
| 被驱动slice数 | 22 | 4 |
| 每slice内部节点耦合 | 约1.25 fF | 约1.25 fF |
| 反相器侧CC | 约18.00 fF，含大反相器输出汇流相关贡献 | 未提供对应分项数值 |
| M4主干相对长度 | 未提供具体长度 | 来源称第三路反而更长 |

- 来源报CC差额约 **38.69 fF**；显示值55.80−17.12为38.68，均是阶段近似数，**未提供底层精度/完整分解，不将显示值当精确闭合表**。1.25 fF限定每slice内部节点耦合，不是把整个网络总CC直接按slice数均分；18.00 fF是L<1>侧分项，也不是两网该分项差值，不能简单把各数字相加当作全部差额。
- **20:54阶段**：msg_0accd721467924a2016b1015140d7887d089c9943560830cde称单元水平接近，差异主要来自**扇出数量、内部反相器及邻线环境**，而不只是主干长短。此为来源目前分析结论，**未见最终答复/完整报告、改版图、新DRC/LVS/PEX执行或性能验证结果**；历史P41/P43/P44结果不能移作本轮新验证。
- 20:54捕获P49 **01a236c9-3bf7-7ed0-972b-dede5a04dccd** 为inProgress，5消息/3文件引用；本次补齐最终1助手消息、1文件引用和正式诊断报告，completed。代码仅保存路径及变更类型：sst_l1sd3_analyze.py、sst_l1sd3_remote01.py、sst_l1sd3_details.py，不复制/运行分析脚本或访问服务器。P48边界1补页复读未变，S62元数据未变跳过历史。


- **P49最终报告**：[SST原192只读诊断](source-docs/303_RESULT.txt)。实际提取网无独立SD<3>，第三路为 **SD_OUT<3>、SDB_OUT<3>**；用户TB若映射别的层级须重新对应，不能把简称直接当提取名。来源核对当前schematic/layout/calibre/symbol OA哈希与当次正式交付一致，服务器PEX文件与本地分析输入哈希一致；这是来源读取一致性核对，不是本同步新做EDA验证。
- 口径：同一逻辑网按**电阻连通分组**累计全部外部提取电容，CC含对电源耦合、不含gnd!；Cg另计；仅 **native mr_pp外部寄生**，不含MOS模型本征栅/结电容，也不等于动态有效负载或瞬态边沿。原192与独立inv256分开。

| 网络 | 信号CC/fF | 电源CC/fF | 总CC/fF | Cg/fF | Cg＋CC/fF |
|---|---:|---:|---:|---:|---:|
| L&lt;1&gt; | 42.232644 | 13.569441 | 55.802085 | 2.354903 | 58.156988 |
| SD_OUT&lt;3&gt; | 14.260983 | 2.855611 | 17.116594 | 0.709106 | 17.825700 |
| SDB_OUT&lt;3&gt; | 14.288478 | 2.861885 | 17.150363 | 0.695084 | 17.845447 |

- L1/SD_OUT3比 **3.2601**，差 **38.685491 fF**；补齐了此前55.80/17.12显示值的精度，约38.69来自此完整差值。

| 耦合对象类别 | L1/fF | SD3/fF | 差额/fF | 占差额 |
|---|---:|---:|---:|---:|
| 全部slice内部TST节点 | 27.613801 | 8.046327 | 19.567474 | 50.58% |
| 电源 | 13.569441 | 2.855611 | 10.713830 | 27.69% |
| 数据/main网络 | 10.168433 | 3.117262 | 7.051171 | 18.23% |
| 其他信号/浮置网 | 4.450410 | 3.097394 | 1.353016 | 3.50% |

- **自身被驱动slice与所有TST类别不同**：L1为XI498<19:0>＋XI495<1:0>，22slice/176MOS栅指，**自身**TST27.524867 fF、每slice1.251130；SD_OUT3为XI535<2:0>＋XI534，4slice/32指，自身TST4.972998、每slice1.243250；互补侧XI533<2:0>＋XI532自身4.973384、每slice1.243346。每slice4P＋4N指，重复接入数5.5倍。不能混用 **27.613801 vs27.524867** 或 **8.046327 vs4.972998**，也不能把全网CC直接除slice数当局部耦合。
- **电路边界**：L1是内部 **INVX192_ulvt** 输出，含192个驱动漏极指、输出汇流和接入；SD_OUT3是cell输入，其外部前级输出布线不在本cell。用L1观测pin作电阻割点，驱动侧 **17.996943 fF**、负载侧 **37.805141 fF**；驱动侧含部分M5连接，不是纯器件电容。驱动侧对电源11.717165、对数据/main4.838358 fF。
- **几何定位而非逐电容坐标**：两main M4竖干各19.030 µm、宽0.130 µm、x=±3.720；第三路各26.230 µm、同宽、x=±4.180。上半右main夹在SDB_OUT0/2间，两边长矩形段间隙0.100 µm；第三路在总线外侧，内邻data2也有0.100间隙。该值不代表所有via接入规则。L1对data0/2为 **2.449949/2.642824 fF**（合5.092773），对INV输入SDB_OUT1 **4.595109 fF**；第三路最大数据邻网SD_OUT2为2.351795。
- INV **U_PLUS|I497** bbox **(-8.63,6.555)–(-6.25,22.475) µm**；main重复接入在x约±3.7、y4.535..23.565。CalibreView导出**没有逐电容几何坐标/层归属**；对象分组和电阻割点分组是电气统计，不能宣称fF精确分摊到单根M4/M5线。
- 报告附独立inv256的L1/SD_OUT3 CC **60.132156/17.400358 fF**，仅作另一版本补充，主表仍原192。减少22slice会改变FFE权重，不作为纯版图优化；本轮**只读现有PEX，没有改版图、新提取、DRC/LVS重跑或瞬态仿真**，也未证明30ps边沿全部原因。
- P49最终 **6消息（1用户5助手）、4文件变更引用、无补页**；最终msg_0accd721467924a2016b10158ff4c887d0b72dcbf5dcc69e16。新报告同时被P51/P52引用，只存同哈希一份。

## P50–P53：原192降CC的方法、面积与供电取舍（只讨论，用户尚未采纳）

- **P50明确先不改**：用户01a236ff-34b5-7fe1-afa5-c1dcb137544f要求先说明方法及损失再决定是否采纳。助手候选及代价如下，均未实施/新PEX，不能提升为通用规则。

| 来源候选 | 希望减少的寄生 | 代价/边界 |
|---|---|---|
| 收短各slice M2/M3栅接入、减少TST并行/重叠 | 重复22次的局部耦合 | 换成更细更长M2会增栅接入R；保留双cut，不以长poly或减孔换收益 |
| main与邻数据线从约0.10 µm评估拉到0.15–0.20 | 邻线耦合 | 移动data0/2可能拉长支线、把CC转移至其他SD/控制线；所有间距保持需更多面积，候选间距不是用户/PDK通用准则 |
| 局部重排INV输出Y汇流 | 对输入A及上下电源的平行/重叠 | 公共串联R、路径长、转层可能增，影响全部main负载 |
| M5及以下局部换层/减少长同层并行 | 信号间CC | 增via/R、占通道，靠近M6又可增电源C；需同时比较总附加C |

- 邻线data0/2合 **5.09 fF、全CC约9.1%**，不是全部可消除量，单拉开两线不能承诺几十fF。P50引用已有独立inv256中心汇流失败报告[267](source-docs/267_FURTHER_RC_RESULT.txt)：L1等效R约+14.618%、CC未降，已撤回；这不证明原192所有候选无效，也不能把它说成原192本轮试验。
- **P51条件讨论面积/电源**：用户01a23702-3407-7aa0-a74c-fba5481e9abb问接受面积增加或电源布线没那么好能否改。来源区分电源不整齐/局部绕行与实际供电阻抗恶化，建议先用面积换通道、信号间距和局部电源避让，保主要电源宽度/多cut、M6横/M7纵、信号M5以下并对称考虑L1/L4。直接缩电源/减支路可能增IR、地弹、电流密度并拖慢边沿；用户没有给这些量的允许上限，**仍是讨论、正式版未改**。来源的Synopsys链接保留在原始答复，未由本同步另行抓取网页。
- P51重述L1电源CC13.57、其中驱动侧11.72 fF；其中包括器件附近耦合，不能全算作移动电源干线可消除。源助手的具体推荐不是用户已采纳的布局。
- **P52位置分布追问**：用户01a23704-48f6-7401-9697-d0f5cf60dca1问原192的50余fF在哪里。来源按总CC组成给TST **27.61/49.5%**、电源 **13.57/24.3%**、数据 **10.17/18.2%**、其他 **4.45/8.0%**；这些是占L1总量，与P49表的“占两网差额”不是同分母。负载侧37.81、驱动侧18.00；TST_MIDDLE单类14.74 fF、Y→输入SDB_OUT1约4.60 fF。Cg2.35和模型本征C未包含。
- **P53粗估不是测得收益**：用户01a23705-96f5-7873-8896-3ff14fa6e1a8问允许面积增加大约可降多少。助手在**保留192尺寸/22slice的估计前提**下建议第一轮争取 **5–10 fF**，约从55.80到 **46–51 fF（9%–18%）**，明确实际可能更低；栅接入1–3、电源2–4、数据2–3 fF是**分配的优化目标**，不是已算出的可削减值。助手建议先约10%、守信号等效R/供电能力，不承诺30%/50%，也不能面积+20%便推CC−20%。这些数值没有用户认可/候选PEX支持，不是新的强制验收指标。
- 四轮均completed，仅方案问答结束；**没有采纳决定、候选改版、实测收益或新的EDA签核**。P50 **01a236ff-33be-7c71-9f08-42158b4860ab** 3消息；P51 **01a23702-335b-79c3-bae8-59f30c353f5d** 3；P52 **01a23704-47d7-7150-acbe-68bac734ea27** 2；P53 **01a23705-9657-7623-9cee-79667950486b** 2；各1用户，其余助手，无工具产物引用/轮内补页。既有报告新增引用保留，未复制代码/网表/PDK或执行源任务。

## P54：CLK与ADC数字正式calibre保留、三份临时提取清理完成

- 用户01a2370e-056d-7090-86b2-f7e9f1903878要求核对 **CLK_2G_BUF、ADC1_CODE_DIGITAL** 最新calibre并只保留该版；随后01a23710-caee-7fa0-8fbe-665a66d2b502要求直接命名，来源采用标准 **calibre**。两张用户Library Manager截图见[ADC](attachments/304_codex-clipboard-e069673c-62dd-4313-b568-68f81b5185f0.png)、[CLK](attachments/305_codex-clipboard-3b03c9ec-968c-48e8-9295-9c2c1b7dcb2b.png)。
- 来源确认正式CLK对应P46第10版、ADC对应第15版。最终msg_0accd721467924a2016b1025a352cc87d08cb5a82b11227133报告已删除 **USB_TX_HW/CLK_2G_BUF/calibre_acm_10** 与 **USB_TX_HW/ADC1_CODE_DIGITAL/calibre_acm_14、calibre_acm_15**，备份保留，两个cell各只留正式calibre；schematic、物理layout与保留提取内容保持且核对通过。
- 本次清理不包含 **four_bits_comparator/calibre_acm_14、calibre_acm_15**；P46当时“五个待清理”状态只被本轮三项完成部分取代。没有新DRC/LVS/PEX或性能仿真；清理完成不能证明P55随后报告的时序问题已修复。
- P54 completed，6消息（2用户4助手），2文件变更记录（3个脚本路径）、0补页，2用户图；脚本只保存路径/变更类型，不复制或执行。

## P55：4b数字比较器双高只读诊断完成，尚未修复

此标题描述P55当时版本；P59已按用户新原图实现时钟延时，P60后续已检查保存的三角0–10 ns波形、未见旧整拍双高，但不是完整性能验证。

- 用户01a23724-824f-7d80-80aa-739c5fb5c48e明确“先不用改”，最初报告SS A/B双高；01a23730-9004-7a23-a683-1dfddc89aaaf补充TT/FF在应干净区也有孤立A_greater。来源核对 **USB_TX_HW/TEST_ADC_CP_POSTSIM** 的config使用 **ADC1_CODE_DIGITAL/calibre、CLK_2G_BUF/calibre**，诊断层次 **I2676/I2613/four_bits_comparator**，不能与S48 5_bits_comparator混用。[初始图](attachments/306_codex-clipboard-8d9fb4de-156b-4433-8c9e-719e3ab927b8.png)、[补充图](attachments/307_codex-clipboard-c361fb41-29bc-460b-8206-fdf44c220007.png)。
- 已存[完整诊断报告](source-docs/309_诊断报告.md)及[三角内部波形](attachments/308_three_corner_capture.png)。来源读取既有 **Interactive.336**，1=SS/−20°C/0.855 V、2=TT/40°C/0.900 V、3=FF/105°C/0.945 V；含完整RC，两模块子电路器件/连接/RC与当前正式calibre规范化一致。原运行0 errors、49 warnings，不能把所有warning都当根因。**没有重新运行性能仿真、修改OA或ADE设置**；来源报告15个相关OA文件前后SHA一致，本同步没有独立访问服务器/验证网表。
- 原因链为低位比较 **I6<0>→I20→I21→I22→I23→I24→I26→I25** 生成B路 **net02**；**I27/NORX4** 计算 **net03=NOT(net02 OR eql)**，两路径到达不齐使A路net03产生毛刺，进入 **I31/DFF_svtX4**。主锁存 **net5/名为SLAVE的反相节点** 尚未恢复就闭合，错误被锁成一拍A_greater；I28的B_greater仍为高。SLAVE是网名，实际连接属于D侧主锁存，不能只按名字认定输出从锁存器。

| Corner | A_greater错误高电平/ns | 宽度/ps | D回低至本地CLK上升/ps | 当时TB DVDD/V |
|---|---|---:|---:|---:|
| SS −20°C | 6.4842–6.9779 | 493.6 | 6.0 | 0.8156 |
| SS −20°C | 7.4881–7.9783 | 490.2 | 9.5 | 0.8050 |
| TT 40°C | 7.9452–8.4385 | 493.2 | 5.3 | 0.8517 |
| FF 105°C | 7.9346–8.4179 | 483.3 | 20.6 | 0.8966 |

- 测量由保存波形按 **1 ps** 间隔导出并线性插值，阈值为各角 **标称VDD/2**；宽度按未舍入数据计，不能用四位小数显示的端点反推所有末位。D→CLK的间隔不是已表征的setup margin。TT：vd0于7.7752 ns回低，稳定输入A=0/B=1；eql 7.8346 ns回低、net02 7.8794 ns回高，net03 **7.8471–7.9091 ns约62 ps**脉冲，I31 CLK约7.9145 ns上升时D约 **0.319 V**、net5仍 **0.672 V**、内部SLAVE约 **0.039 V**，随后锁错。FF提前20.6 ps回低也未恢复，不能只看D的50%交点。
- 两输出DFF同相CLK及同相CLKB对应50%交点差 **<0.1 ps**，所以单纯让A/B时钟等长不是有证据的修复方向；这不排除CLK/CLKB自身边沿、互补相位和相对数据窗口的问题。输出错误约0.49 ns接近2 GHz一周期，不能当成输出线上短尖峰。
- TB V53主动施加 **DVDD=VDD+50 mV×sin(2π×100 MHz×t)**，异常接近低谷。**这50 mV不是版图IR drop测量**；未做去扰动隔离实验，不能断言单独根因。旧纯schematic **Interactive.331** 输出干净、内部net03仍有短瞬态，但其 **I2670/I2671/I2672/I2673为INVX2，当前为INVX4**；前后不是严格同版对照，不能把全部差异归给RC或布局效应。
- 来源建议检查判决链/I27→net03/I31输入TG及net5的有效RC、数据相对采样相位；必要时再评估平衡逻辑树/寄存位置。均未执行，也未分离RC、器件布局效应和时钟尺寸的各自贡献；修复需要同版和隔离验证。
- P55 completed，12消息（2用户10助手），22引用（21文件1图像），1轮内补页、2用户附件。最终msg_0accd721467924a2016b10303b109087d0bf7f0def4d1aae07只确认定位，不宣称问题已修复。报告中verify20.json/波形数组/网表等为原工程证据路径，本次没有递归复制大网表、原始波形或执行代码。

## P56–P58：历史时钟延时/换相方案问答（P59随后按用户新原图实施版图）

- P56用户01a2373c-e695-7220-987e-a82aef366d23要求“直接告诉我在哪里补延时”；来源建议 **ADC1_CODE_DIGITAL/I2670/Y(net96)→新增两级反相器→I2613/CLK**，以及 **I2673/Y(net95)→新增两级反相器→I2613/CLKB**。两路匹配、偶数级保极性，先试 **额外实际30–50 ps**；只延后比较器，不同时推迟 **I72<1:4>** 数据采样、不在net03/D上补。这是助手起始试验范围，无新增电路/PEX/多角验证，不能用它保证故障消失。
- P57用户01a2373e-08da-7e03-8df9-c2f21e2b699c用[箭头图](attachments/310_codex-clipboard-7ec603a3-252a-42d5-902d-9435bf3da6e6.png)确认位置；来源重复“第二级反相器之后、比较器之前”的两支路。**截图符号文字为four_bits_comparator_clock_control，而P55诊断网表对象为four_bits_comparator**；同实例号不证明master/接口/电路未变，实际后续实施前需重读当前原图，不能把旧诊断直接当新cell验证。此为同步阅读图像发现的上下文差别，不推断谁改了电路或证明功能差异。
- P58用户01a2373e-6a05-7c11-a07b-79570c238dce问能否交换采样时钟；来源以“若指比较器CLK/CLKB对调”为条件，说明移动为 **半周期量级**，不是小延时，可能使比较器与I72数据采样同相，导致DOUT_delay更新/比较竞争与跨拍对应改变。来源建议先保留相位试小延时；若交换须成对并检查输入码/判决周期、hold及下一拍，不能只看双高消失。尚未执行或用户采纳，亦非禁止全部相位调整的永久规则。
- P56、P57、P58均completed，各2消息（1用户1助手）、0工具产物引用/补页；只P57有1用户图。三轮当时只是问答，未产生修复结果；后续P59用户已自己加延时并明确要求版图/提取，取代对应范围的先不改状态，性能修复仍未验证。

## S63：LVT传输门210/270尺寸、SST绑定与模拟EN邻接布局（交付完成，验证按视图区分）

最新交付见文末“S63最终交付”；以下早期执行快照保留供追溯，不代表当前状态。

- 用户01a23736-a5ba-72f0-98f5-79296606f362提出三项：核对库内所有LVT TG N/P **210n∶270n**，原图/版图不一致都修；绑定 **SST_DRV_POST_SIM** 的器件版图；绘制 **slicer_en** 并明确它是模拟电压使能线，EN要贴着SST、考虑实际引脚位置。[用户I657/slicer_en图](attachments/311_codex-clipboard-c4fb4306-6429-4d14-b90d-3bee6c929eb1.png)显示4组32位输出，来源据原图确认128个控制引脚，不能仅按总线序号猜实际模拟网络对应。
- 来源先按 **USB_TX_HW** 检查，区分单指W、指数量、m和总W，避免把TGX32等整体缩小。阶段报告：**TGX16/32/64原图单指N210/P270 nm而版图仍N200/P280 nm；TGX128连指数量也不一致；TGX4/8主要view已正确**。这不是所有视图/所有库全审计结论；来源还在检查旧view、复用副本及噪声专用TG的器件数量。
- slicer_en由TG在模拟偏置与关断电位之间切换；来源计划保留连接、按SST的128控制引脚顺序安排输出。**尚未提供布局、面积、接口/对称审计或最终DRC/LVS/PEX结果**，邻接布置是用户准则，不是完成证明。
- 最后捕获msg_00e14e73e070ffb1016b103204245887d0b8deaa1fff8d07db报告 **SST_DRV_POST_SIM的Layout XL源引用仍指向SST_DIFF_GROUPS/schematic**，拟改回自身原图并逐器件核对，几何保持；TG第一批尺寸已修并在按当前原图重做DRC/LVS，TGX128/噪声TG仍处理中。**绑定修复和全族尺寸修正尚无最终回执，不能标为已完成或通过验证**。
- 本次截至2026-12-02 **23:00（Asia/Shanghai）**读取快照，S63仍inProgress/来源active；5消息（1用户4助手）、6文件变更记录（8路径）、0补页、1用户图。下一次按同轮消息ID/正文哈希继续复读尾部；本同步仅学习，不接手源任务、不代执行EDA/清理或向来源聊天发送消息。

### S63历史阶段：SST自身绑定完成，TG与EN当时仍未完成

- 在先前23:00五消息快照后，本次新增5条助手进展、16个文件变更引用，无新用户教学、图片或明确报告链接。完整S63当前 **10消息（1用户9助手）、22文件引用、2轮内补页**，仍inProgress；不得把本轮新增进展重新提炼成用户命令。
- 来源首轮发现旧尺寸周边有手工栅接触、阱边界、金属连接，直接改210/270参数会留缺口或间距问题，正在连同周边结构修复。随后明确 **TG16、TG32、TG64新版本轮LVS通过**，局部poly/metal/well问题已处理；没有提供所有view全族DRC/PEX/性能通过结论，不能由局部修完或三个LVS推广全库签核。
- **SST_DRV_POST_SIM的598个版图实例已重新绑定到自身schematic**，来源msg_00e14e73e070ffb1016b1036c9dd8087d0a85297cdd6811ac4报告绑定前后几何及网络记录一致。此状态取代早期“拟修正XL源”的进度；不等于对SST几何改版、重新提取/性能验证，也不涉及独立inv256。
- EN按SST**实际编号和引脚顺序**排，不简单按0–31顺序；模拟输出朝SST、数字EN/ENB在外侧，正负两侧镜像，层级复用TG并将同排边缘dummy重叠为实际两列。这是来源实现方案，用户明确准则仍是模拟EN贴近SST/考虑实际引脚，不能把所有细化放置选择变成全工程规则。
- 来源报告 **布线计划异网重叠检查已清零**，接下来写入版图并跑Calibre；特别明确这一步不替代正式DRC/LVS，故EN仍为待验证初稿。没有已写回/全部电源落孔与模拟-数字连接合法的最终证据。
- 最后msg_00e14e73e070ffb1016b103eb4871087d0821c54e1a8c27c6b说明 **TG128原物理只含小尺寸TG的管子；noise TG原图4MOS而版图仅2MOS**，需按各自原图连接补齐，单指N/P210/270、原有指数量级保持。不是只改宽度即可，也没有完成结构重建/最终LVS回执。
- 综上：绑定完成报告、三个TG的LVS进展与全族/EN未完成分开记录；本同步只保存当前证据，不接手源工程或新增测试。


## P59：按用户已加延时的新原图更新ADC版图与calibre（正式交付及清理完成，时序未复验）

- 用户 **01a23746-5f51-7e30-aa4b-4c411ce9a6d8** 明确已修改原图/加完延时，要求重画版图、提取calibre并优化可优化寄生。本轮新指令取代P55–P58本对象“只讨论不改”的历史范围，但不把助手30–50 ps试验建议提升为用户参数或已实现延时。
- 来源核对仅 **USB_TX_HW/ADC1_CODE_DIGITAL** 原图改变，两相比较器时钟**各增加3个常导通TG与2个INVX4**；CLK_2G_BUF与比较器子单元原图未变。现有TGX4/INVX4参数匹配，可直接层级复用；按实际链路在原缓冲区附近布两条相邻对应支路，压短级间连线、拉开长并行信号以控CC。新增TG控制接相应电源、金属via按≥2独立cut；这是来源报告，不是本同步复验全部层次。
- 阶段先LVS通过，尚有via包围/间距/金属凹口；后续当前版及反相时钟主干M5候选均报告 **LVS、ERC、几何DRC通过**，各保留原有两条工艺提示，随后用相同设置提参比较。不能把早期LVS通过当所有规则通过。
- **M5方案相对本轮另一候选**：两路比较器时钟总外部寄生C约 **−0.9%、−1.0%**；反相时钟最坏布线R **+约1.6 Ω（+0.18%）**，信号间耦合基本不变。来源保留小幅低C方案。这里是本轮候选换层比较，不是P46旧原图到新增TG/INV后全电路净收益；总外部C也不是纯信号CC、模型本征C或实测延时，不能称所有寄生都改善。
- 来源msg_0accd721467924a2016b103e88682887d0a963693d2905d364报告Calibre导入 **0 errors/0 warnings**，**49端口、器件参数及全部R/C与提取网表核对通过**，随后清理询问明确正式 **layout_LVS、calibre已更新并验证**、备份保留。新增延时链接入，主体布局保持，数据库bbox面积 **+约2.64%**；未提供本次可见完整精度bbox表，不从图片估计正式面积。导入0/0不抹去两项工艺提示，也没有额外报告全部xRC warning计数。
- 已归档5图：[原缓冲局部](attachments/312_clock2.png)、[原整体](attachments/313_whole2.png)、[06阶段](attachments/314_clock_06.png)、[09局部](attachments/315_clock_09.png)、[09整体](attachments/316_whole_09.png)。图像可定位两排新增链路及外框伸展，不能单凭图证明所有连通/双cut或30–50 ps延时达成。本次仅复制可见imageView引用；没有可见消息明确链接的新增文本交付报告，不从脚本文件名推测/递归复制其他工程材料。
- **12:49历史阶段：清理授权已明确，执行未确认；后续完成见下**：来源问题call_4377e974c0424d9da3af82ebeb10b84b列 **ADC1_CODE_DIGITAL/layout_adl_work、calibre_adl_09** 两view，用户 **01a23a3a-e13a-7ea3-b18b-7a43d634efe6** 答“删除这两个临时视图，保留备份”。最后可见助手msg_0accd721467924a2016b10f4885e9c87d09bb4e1ebd3a7a56c答复只清理这两项并核对备份/正式view，随后仅有adl_prepare_cleanup.py文件变更引用。**没有捕获实际删除完成记录，不标为已删，也不再称等待用户批准**；本同步不执行删除/转发问题。
- 来源同时明确新版calibre可供后仿，**没有重跑SS/TT/FF瞬态，A/B双高是否消除仍待复验**；新增链路实际延时、setup/hold/PVT窗口均不能从DRC/LVS/PEX导入通过推断。
- 本次实际读取于 **2026-12-03约12:49（Asia/Shanghai）**，调度触发记录为2026-12-02T15:55:18.323Z，二者区分保存。当时P59 **01a23746-5ea8-7cb1-a4a4-f97b743e71f4** 仍inProgress，13消息（2用户11助手）、17引用（12文件5图像）、2轮内补页；来源之后的清理/最终答复留待下次增量，不追踪源任务执行。

### P59最终报告及清理回执（本次补齐）

- 最终 **msg_0accd721467924a2016b10f5e190b887d095563df72c860bcd** 与[完整交付报告](source-docs/317_RESULT_20261203.txt)确认 **USB_TX_HW/ADC1_CODE_DIGITAL/layout_LVS、calibre** 正式交付，**layout_adl_work、calibre_adl_09已删除**且备份保留。清理前逐个OA核对与归档一致，清理后正式文件哈希保持、正式view可重开；只这两项，不包括其他cell、旧CMP临时view或知识库文件。早期“获准未执行”状态被本回执取代。
- 本轮真实新原图 **4个INVX4＋6个TGX4**，链路为 **原第一INV→TG→原第二INV→TG→新INV→TG→新INV→比较器CLK/CLKB**；TG常导通 **EN接DVDD_NOISE、ENB接DVSS**，未自行交换采样时钟。原 **756实例中754** 的master/位置/方向/属性保持，只移动 **I2670/I2673**，新增 **I0–I9**。schematic/symbol/TB/器件尺寸未由来源改变；CLK_2G_BUF和four_bits_comparator正式物理/提取亦未覆盖，不能把此次ADC更新说成三模块重新交付。
- 复用INVX4/TGX4原生layout并核当前N/P类型、尺寸、连接；两排对应紧凑布局、接口两实际共享dummy，**3条原guard延伸为原生ROD MPP**，补M6横电源/M1–M6四cut，原M7主供电保持。信号M5以下；本轮 **114新增/变更顶层via＝84双cut＋30四cut**，相关复用INV/TG内部金属via也至少双cut，poly→M1单孔例外保持。只审计本轮及相关复用单元，不宣称全芯片重审。
- 数据库bbox **(-0.815,-24.505)–(26.565,0.480) µm**，**27.380×24.985＝684.0893 µm²**，原 **666.474875 µm²**，增 **2.6429%**；这是数据库外框口径，不用截图估计代替。
- **adl09_adc LVS CORRECT、ERC0、几何DRC0**，两提示 **IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING**保留。xRC **typical/RCC** 完成，error nets0、xRC errors0；formatter仍 **16条设置/映射warning**，包括无效GND名称gnd!、弃用映射、未使用层。未改公共PDK/deck，不能把导入零warning当整个流程零warning。
- CalibreView导入 **0 warning/0 error、49标量口**；正式重开原生createNetlist核对 **2710物理MOS、62804寄生R、29962寄生C** 的端点/数值逐项匹配，gnd!在Spectre对应0。正式layout重开几何/对象与已验证候选一致，发布前原三cell OA和INV/TG当前原图未变，发布后受保护源view哈希保持。均为来源工程报告，本同步仅读取/归档。
- **07→09比较均为同一个新增延时原理图**：07保留M3反相时钟长干，09改M5但保留局部M3负载接入；外部C含参考地/供电/异网，不含MOS本征。不能把下表称为用户改延时前后的电路性能差。

| 网络 | C_ext/fF：07→09 | 信号CC/fF：07→09 | 电源CC/fF：07→09 |
|---|---|---|---|
| net012 | 7.572287→7.506007（−0.8753%） | 4.232527→4.207476 | 2.442687→2.392581 |
| net013 | 7.398470→7.323132（−1.0183%） | 4.252175→4.255354 | 1.750238→1.838683 |
| CK_2G | 7.614469→7.691986（+1.0180%） | 4.855755→4.792827 | 1.576488→1.649355 |
| CK_2GB | 6.837026→6.873330（+0.5310%） | 4.204512→4.264580 | 1.402901→1.416210 |

- 由 **PMOS驱动扩散汇流到各栅/端口** 的最坏静态R：net012 **935.569724→935.569724 Ω**，布线一阶矩 **0.819836→0.815591 ps**；net013 **934.363499→935.997645 Ω**，一阶矩 **0.770536→0.772884 ps**。因此net013最坏R约+1.63Ω/0.18%、一阶矩也增加；输入CK_2G/CK_2GB C各约+0.078/+0.036fF。保留09是比较器末端总C小降的取舍，不代表全网RC/CC改善。
- 上述静态网络测量不含有源驱动R/本征C、实际开关方向、PVT及供电扰动，**一阶矩不能当真实延时/边沿或setup/hold余量**。本轮未跑SS/TT/FF瞬态，双高须在原TB绑定新calibre、重建网表再验证；不声称P55故障消除或实现了旧建议30–50 ps。
- P59现 **completed**，15消息（2用户13助手）、18引用（13文件5图像）、2补页。本次新增2助手消息、1文件引用、1报告，无新用户教学；现有5图无需重复复制。

### S63历史首轮LVS：512MOS对应，当时连通与规则仍待修

- 新消息 **msg_00e14e73e070ffb1016b10f5762a8487d0aa21210b00776876** 报EN首轮LVS核对 **全部512MOS数量及参数与原图一致**，仍剩 **三列电源之间的连通**，以及拼接阱层、金属落点规则问题。当前有实际版图/首轮检查进展，取代“仅计划、尚待写版图”的阶段状态；**不能据数量/参数一致写成LVS CORRECT或DRC通过**。
- 来源在当前草稿收敛问题，SST原版电路/几何保持；没有TG128/noise最终完成、新EN面积/PEX/性能或正式交付回执。SST598绑定完成与TG16/32/64阶段LVS记录保持，不外推全族。
- S63仍 **inProgress**，11消息（1用户10助手）、23文件引用、2补页；新增1助手消息/1文件变更，无新用户、图或文本报告。本同步不接手其修复。



## P60：eql短脉冲抑制与ADC采样码不同的两种原因（只读诊断完成）

- 用户01a23a5c-573f-78c2-9494-b610e64c850a要求分析SS eql拉不高及另一处前后仿不一致。[原截图](attachments/318_codex-clipboard-4961652a-45c6-4ecc-9277-94540f225086.png)、[完整报告](source-docs/321_RESULT_20261203.txt)、[短脉冲逐级波形](attachments/320_ss_eql_pulse.png)、[采样码波形](attachments/319_ss_sampling_code.png)。来源completed，10消息（1用户9助手）、14工具产物引用、1补页；本同步只归档可见消息/文件引用与报告图，不归档内部推理或执行日志。
- 核对USB_TX_HW/TEST_ADC_CP_POSTSIM：前仿Interactive.341、后仿Interactive.340均含每相3TG＋2INV新增链，后仿ADC/CLK规范化网表与正式calibre一致。SS −20°C/0.855V、TT 40°C/0.900V、FF 105°C/0.945V，保存0–10 ns。TB激励/供电相同不保证经过不同采样时钟后的数字输入码相同；自动唯一化的顶层I11名字虽不同，INVX4_lvt内容一致。
- eql为组合路径：I72/Q→I0<3:0>/XNORX4→高两位I2/NANDX4＋I7/INVX4、低两位I3/NANDX4＋I8/INVX4→I4/NANDX4/net3→I9/INVX4/eql，不经过比较器输出触发器。输出端加延时不能恢复前面已被抑制的脉冲，单加大I9还会增加net3负载。每拍当前码A与延迟码B的短暂相等是否必须变成完整高电平，须结合下游用途，不能只看图形不同就判功能错。
- SS约6.3 ns相等窗口69→39 ps，net4/net5重叠56.76→15.20 ps，net3有效低55.42→11.25 ps，eql峰值0.877742→0.180969 V。B1=DOUT_delay<2>对应I72<3>，相对CK_2G的Q到达25.5→61.0 ps，含输出路径/阈值，不是独立C→Q表征；该路XNOR传播20.0→41.6 ps。约7.3 ns net3低16.60 ps、eql峰0.507649 V、超过半VDD约7.9 ps，不等于可靠稳定高电平。TT/FF对应短脉冲能拉高。
- 波形导出1 ps采样、交叉时刻线性插值；逻辑测量用各角名义VDD/2，未表征VIH/VIL或setup/hold。最终eql外部C=0.790410 fF（信号CC0.378998 fF）；Eql<0:3>外部C依次1.557912/1.667196/2.266109/2.341759 fF，不含MOS本征，不能据此分摊全部时延成因。TB主动50 mV/100 MHz供电正弦在SS异常附近接近谷值，不是版图IR证据；没有去扰动因果对照或RC/LDE贡献分离。
- 提前持续高来自I1477/ideal_adc_4b_res的CK_2G采样越过码边界：vip=DVDD、vin=net0119=名义VDD，模型在vclk上升过固定0.5 V时量化，vref=0.05 V、TD=570 ps，当前码1/0差分边界−43.750 mV。SS前采样6.668470815 ns，差分−43.329592 mV→码1；后采样6.698491352 ns，−43.792519 mV→码0，晚30.021 ps。按模型重算的已检查码均与保存raw vD一致，经DOUTC/vd/DOUT_delay传到比较器；不是I72任意误变零或I9逻辑错误。
- 约7.9 ns前仿A=0/B=1、后仿A=B=0，因此后仿eql从7.85465 ns开始持续高、前仿从8.24866 ns起高。若验证比较器，应固定理想ADC采样参考或回放相同数字数据/采样时序；若系统本来用提取CK采样模拟量，边界码变化属于系统相位影响，不可强行把eql对齐前仿。当前TB未改。
- P59新增I2670/I2673后的延时进入比较器输出DFF net012/013，既不在eql组合树中，也不延后理想ADC的CK_2G。此保存0–10 ns三角结果未再见P55旧整拍A/B双高，只说明本组结果，不能推广为全PVT/输入签核或eql问题已修。
- 来源建议先核I72<2>/<3>的Q接入/I0负载与树支路匹配，再看I4/I9；若改尺寸/逻辑应另定方案。16个OA/config哈希保持，无设计/ADE/raw结果修改，无新仿真；首次波形导出超时后只补导缺失派生文本，不破坏原结果。

## P61：eql延时应落在比较器专用A/AB分支（当时建议未实施）

P62继续量级问答；P63用户又改一版后要求局部新版版图/提取，实际差异见较新记录，不能以P61阶段状态否定新要求。

- 用户01a23a76-0cfa-7f41-9377-50adb96fd54a问“应该在哪里调延时，帮我姜属下”，原文保留；来源completed、4消息（1用户3助手），无新增工程产物。助手最终msg_0accd721467924a2016b110449e0bc87d08874bada816f63cd给出未验证方案。
- 在ADC1_CODE_DIGITAL内部，只对vd3～vd0→I2613/A_IN<3:0>和vd3b～vd0b→I2613/AB_IN<3:0>专用分支增加配套非反相延时，四位匹配、保持互补；I72/Q→B_IN以及共享vd通往译码器、I73→I74→I72/D的分支保留。不是把公共vd整体延后。
- 理想时移A晚30 ps可把本次39 ps相等窗口估算成69 ps；建议扫描额外0/20/40/60 ps再选单元/级数，全部是助手建议、未仿真或实现，不是用户固定时延准则。大小判断A_greater/B_greater也变晚，会压缩输出触发器setup余量，必须与误采样风险一起检查。
- P59的I2670/I2673后CLK/CLKB延时调的是输出DFF采样时刻，不能继续靠它恢复组合eql脉冲；A分支延时也不消除约7.85 ns上游ADC采到不同码的根因。无新增修改授权或完成验证。

## S63最终交付：TG核查修正、SST绑定及独立模拟EN完成

- 依据最终msg_00e14e73e070ffb1016b11009ec73487d08c74134bc1712570及[完整报告](source-docs/323_RESULT_20261203.txt)，此前“TG128/noise/EN待修”状态已被交付取代。来源completed，19消息（1用户18助手）、43产物引用（41文件/2imageView）、3补页；本次补8助手消息/20引用。两imageView指向同一摆放图路径，仅保存当前可读文件快照及SHA，不能恢复该路径曾被覆盖的历史图字节。
- N/P单指宽210/270 nm，保持原图nf/m和连接。TGX4/8/16/32/64/128_lvt每管各2/4/8/16/32/64指；TGX128旧物理仅4指，现用两个TGX64层级拼接到64指。noise TG保留四管及两个中间节点，前级N/P各6指、后级各2指，原物理仅两管已补齐，layout/layout_LVS/layout_hyc1三view原生复制一致。BACKMON_TG32_DENSE每管16指；RPL2_TGX4_lvt_720f90原本正确保持。
- 实际schematic仅改TGX4_for_noise_lvt的240/240→210/270 nm和BACKMON_TG32_DENSE的200/280→210/270 nm；其余已核TG原图本已符合。TG16/32/64及TGX4/layout_hyc1的旧物理尺寸、接入、掩膜边界联动修正，避免只改PCell宽度留下手工接触/阱边缺口。
- 完整独立视图LVS CORRECT、几何DRC0、保留两工艺提示：TGX4/layout_LVS(t4full)、TGX8/layout_LVS(t8full)、TGX16/layout_LVS(tg16c)、TGX32/layout_LVS(tg32c)、TGX64/layout_LVS和layout(tg64c/t64base)、TGX128/layout(tg128c)、TGX4_for_noise/layout_LVS(noiseb，其余两view由此复制)。cell均为上述_lvt命名，不把此清单推广为每个历史view通过。
- 裸核心保留父级共用guard：TGX16_lvt/layout、layout_lvs2_TXCHAIN；TGX32_lvt/layout；TGX4_lvt/layout_hyc1；BACKMON_TG32_DENSE/layout_LVS。不另加外围环，也不宣称独立签核：TG16/32单独仍LUP.6；TG4/layout_hyc1单独仍NW.A/WEL.A/LUP.6上下文检查。受TG32修改影响的BACKMON_CP_ADC/layout_LVS仅补两拼接处8个PP/NP/VTL_N边界，父级器件/metal/via/port/连接未变，backparent4 LVS正确、几何DRC0/ERC0；未重验其他所有父电路。
- SST_DRV_POST_SIM/layout的错误SST_DIFF_GROUPS源绑定改为自身schematic/physConfig，重开598/598实例、143/143端口绑定；31567条几何/网络记录不变，schematic/symbol哈希不变。未改SST_DIFF_GROUPS、inv256或共享INVX192_ulvt。
- slicer_en/layout正式交付，原schematic/symbol不改；256层级TG/512功能MOS、198标量口均绑定，复用TGX4_lvt/layout_EN真实物理子view供父级共享体接触，无VIA辅助cell。drawing外框17.52×64.00=1121.28 µm²，不用文字外伸cellView bbox计算。三列交错、正负镜像、相邻MOS实际两列共享dummy；AZ模拟选择、DVDD/CVSS钳位与EN/ENB关系保持。
- EN信号M1–M5，M6横/M7竖电源，行内真实ROD guard。顶层3474金属via对象/7216cut、每落点≥2独立cut。enc LVS CORRECT/几何DRC0/ERC0；随后只调绑定/删6个无pin空父bus term，几何与已验版一致。两提示IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING仍保留。
- [相邻摆放参考图](attachments/322_en_sst_placement.png)：EN/SST实例原点同(0,0)，128 Z_PULL/Z_DOWN正负输出对齐SST实际Y，EN输出x=−12.6 µm、SST中心约−9.1 µm，拟接段约3.5 µm；这是本版工程数据，不是用户通用距离规则。虚线是父级待接连线，S63未新建组合原图/版图，也未写跨模块连线；S64是后续新任务，须重新集成验证。
- 无PEX/calibre更新/性能后仿、无用户文件/cell/view删除；baseline_cells.tar.gz及backmon_parent_baseline.tar.gz等备份路径见完整报告。旧calibre不能当作尺寸改后新版提取；绑定通过、单元验证和父级验证分别记录。

## S64：压缩EN并新建SST＋slicer_en组合（已交付）

以下13:55阶段快照保留；后续正式交付与验证见文末“S64最终交付”，不再是当前进行中状态。

- 用户01a23a6b-d540-73b3-bc94-3da610cbef99要求先压面积、TG电源不必那么密集，再新建组合原理图；异步澄清01a23a6c-5b0e-7a62-b5db-b53eecc52fbc明确“就是SST和slicer_en”。只指SST_DRV_POST_SIM与slicer_en，不是第三模块，不替换成inv256或加入FFE/PRE。
- 来源计划独立组合cell，收紧EN布线通道、适当减疏TG电源、保留两共享dummy/短模拟线/电源域隔离；真实128模拟接口仍需逐位连接。两块总线标注方向相反，必须按实际slicer编号/端口核对，不能按显示顺序直接接。
- 截至13:55读取，主要EN空白被定位为控制母线和过孔通道，仅减电源不保证面积显著变小。来源预计候选面积约少20%、行电源横线少约60%，**不是用户目标数值、不是已测交付**；新组合原图正在生成，没有最终面积/父级DRC/LVS/PEX回执。
- 6可见消息（2用户4助手，含已获回答的澄清问题）、3文件变更引用，来源inProgress。这里只归档，不转发问题、不中断来源，也不代做拼接。S63的17.52×64及验证只能作历史基线。


## P62：现有CLK链延时量与A路建议（量级问答完成，未修改）

- 用户01a23a7d-b489-7541-9c11-cb7aca5a1955问“大概调多大，按照我的CLK调够不够”。来源完成3条消息（1用户2助手）、1文件引用eql13_clock_delay.py，无新报告/图像链接，不因引用脚本就批量拷贝源工程。
- 来源在异常附近的SS后仿波形中量得：I2670/I2673输出到比较器CLK/CLKB后半段约50–57 ps；从CK_2G/CK_2GB算整链约82–89 ps。这是该位置/角/边沿/负载的历史测量，不是所有角或A/AB分支的延时保证。
- 助手建议先试A路额外40 ps，再扫30/40/50/60 ps，以SS后仿到I2613 A/AB入口的实际延时为准；可参考CLK后半段结构，输入边沿/负载不同不能同级数直接等同延时，整条82–89 ps不宜未经验证照搬。维持B路时序时加40–60 ps估计相等窗口39→79–99 ps，不能保证eql满幅。
- 四位A/AB专用分支配套、原CLK链在本问答建议中先保持；选能可靠拉高eql且不破坏A/B输出采样的最小延时，越大越压缩setup。均为助手待验证方案，无本轮电路修改；P63随后用户新版本已改变真实电路，不能拿本建议“CLK链先保持”覆盖用户新改动。

## P63：ADC新版A/AB延时局部版图与提取（本轮中断，P64续作完成）

以下为14:51历史阶段；P63后来被误发CML暂停消息打断，P64明确撤回并续作完成，P65清理完成。最新结果见下，不再是当前待修状态。

- 用户01a23a85-31bd-7d20-b873-db369c850d7e称又改一版，要求重画/提calibre只留最新，保留原布局、密度高、面积小、寄生小；01a23a87-83fe-72a1-8243-c48ae9c97389要求快速处理、小改动。来源重新核对仅ADC1_CODE_DIGITAL改变，A/AB四位共8分支各新增INV→TG→INV、总24小单元，两相旧时钟链各去掉一个TG；比较器与CLK_2G_BUF不变。不是同步任务自行改源设计，也不把P62助手40 ps建议当用户参数。
- 来源核对已有INV/TG原图/物理尺寸一致后复用；24单元可塞入旧外框右下空白，主体位置不改，两排紧凑、共用/延伸原guard，删除旧比较器直连支线以免多余负载；M5以下信号、新增metal转层至少双cut。候选面积约684.09 µm²与旧框一致，尚非最终交付。重用[旧09整体图](attachments/316_whole_09.png)是基线观察，不是本轮新版完成图。
- 曾遇新增实例名与旧展开器件冲突，未因此覆盖正式原图/版图；后新增器件已放入、两旧TG按新原图移除。首轮有新旧电源via重叠，合并落点；紧拼新增输入引线相碰、guard落孔靠旧时钟线，局部调整落点/接入而非移动主体。原信号源端点正确，部分新guard改接附近既有地环via，避免重复造孔/短接。
- 最新msg_0accd721467924a2016b11115eb22087d0853c650fb32486f6只报告最后短接位于新增延时单元via落点、已找到仅移动落点的修法，仍在金属台阶检查；此前端口/器件数量匹配、井/注入/via检查通过不等于完整LVS/DRC通过。**无最终新版LVS/DRC、Calibre导入/正式写回或临时view清理完成证据；未性能后仿**。
- 截至14:51来源inProgress，16消息（2用户14助手）、13产物引用（12文件1旧图）、3补页；本同步不继续该局部修复，不将旧P59验证当新版签核。来源后续要清理时仍按具体清单/备份/并发引用核对，旧删除许可不扩展。

## S64最终交付：SST_POSTSIM_WITH_EN及压缩EN已通过对应验证

- 最终msg_00e14e73e070ffb1016b110b3b4f1487d087fa1bdd9d0eef54和[完整交付记录](source-docs/325_RESULT_20261203.md)确认仅组合SST_DRV_POST_SIM＋slicer_en。正式USB_TX_HW/SST_POSTSIM_WITH_EN具schematic/symbol/layout/physConfig，slicer_en/layout也已压缩写回并绑定；[正式预览](attachments/324_parent_final.png)现为实际父级互连，取代S63图中仅待接虚线阶段。
- EN drawing从17.52×64=1121.28 µm²到13.92×64=890.88 µm²，少20.55%；三列间距5.6→4.4 µm，256TG层级、器件参数/原连接/实际两共享dummy保持。M6行间横带128→48，少62.5%，另有两条跨列供电；**这是横带数量降幅，不是全部电源金属面积或功耗/压降降幅**，早期20%/60%估算保留为历史。
- 组合drawing37.61×64=2407.04 µm²，标签外伸不计实体面积。两现成子模块层级复用，EN在SST左侧，128模拟使能按引脚Y/真实编号k→k接入，中心线水平接口段3.5 µm；SD/SDB从左侧，P+/P−右侧引出。正负对应新增连接镜像，不宣称所有完整路径寄生完全相同。
- 新组合U_EN/U_SST两实例，128个Z逐位接入、不按相反显示方向倒接。重新读取TX_TOP_HW_wocp_bk11242026确认U_SST/DVSS和U_EN/CVSS在父级接CVSS；DVDD/VDDQ/VDD_PREDRV保持独立。此共地关系来自当前真实上级，不推广为其他模块随意合并电源域的规则。
- 原slicer_en与SST_DRV_POST_SIM的schematic/symbol、TGX4核心及SST物理版图未改；25个保护文件哈希与本轮起点一致、SST展开实体几何保持。重开绑定：EN256实例/198标量口，组合2实例/84标量口，父级引用正式layout。

| 对象 | 本轮证据 | 结果与边界 |
|---|---|---|
| 压缩EN | pv_result/enc2_* | LVS CORRECT、几何DRC0、ERC0 |
| 正式组合layout | pv_result/parent5_* | LVS CORRECT、几何DRC0、ERC0；2724条DRC/35条ERC |
| 原SST基线 | pv_result/sst0_* | LVS CORRECT、几何DRC0、ERC0 |

- 三对象各保留IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1和DIODMY_L:WARNING两工艺提示，不是零提示。先前有标签未落导体、接口新旧via近距、局部M5间距/短边，均在组合层修正后复验；128路逐位核对与原图CheckSave、symbol更新后的网表状态也补齐。
- 中途17条阱供电提示来自运行未识别VDDQ/VDD_PREDRV；只在本次运行副本POWER_NAME/GROUND_NAME补实际VDDQ/VDD_PREDRV/CVSS，未关闭检查、改公共PDK/用户通用Calibre或添加假端口。两行配置与规则主体哈希记录在报告给出的deck_audit.json，不把漏电源识别修正表述为修改工艺规则。
- 新组合顶层261metal via对象＝258双cut＋3四cut；10处接口复用SST既有双VIA3避免重叠；EN顶层3234对象＝3180双cut＋54四cut。限定本轮顶层，不代表改造或重新审计所有旧PCell内部接触。
- **未PEX、未生成组合calibre、未后仿/EM/IR**，不保证寄生/电源压降改善。没有删除任何cell/view；slicer_en/layout_compact_work仍是本轮中间view，正式组合不依赖它，不擅自将其标成已清理。远端证据/基线备份位置保存在报告，本同步未访问服务器。
- S64现completed，15消息（2用户13助手）、6引用（4文件2同路径图）、2补页；本次新增9助手消息/3引用，复制1图1报告。此前“新组合仍在做、无最终验证”被本回执取代，仅属于对应版本。

## S65：CLK_BUFFER紧凑对称层级版图（已交付，对称性限制见最终报告）

以下早期阶段保留；较新用户指定CMLBUFFER2替换及正式交付见文末。

- 用户01a23a97-c5c6-72e0-a73a-f75ce68b97cc明确已有模块直接调用、高密度小面积且一定对称；[对象截图](attachments/326_codex-clipboard-df8ee549-b3ad-46dd-8eae-7e8dc637204b.png)指USB_TX_HW/CLK_BUFFER/schematic。来源重读为CMLBUFFER＋QEC＋四INV的差分链，先核现有view匹配，再层级紧凑放置、两侧器件/时钟关键线/via一起对称。
- 发现两种同名INVX8_lvt实际尺寸不同，不能凭名字互换；按真实库/master/器件参数核对。CML旧版有长外围引线，需保留对应器件/已有核心，在本次专用版图内缩短连接；当前工艺不能导出的M10过孔必须处理，不直接将旧view当可交付版本，不扩成全库禁止M10的规则。
- QEC本轮LVS匹配、DRC仅两项工艺提示；修正CML核心LVS通过、原图器件参数保持。最新msg_00e14e73e070ffb1016b111099a01087d0bf6526cb39cfec25仍在收短输出引线、贴近QEC/输出级、处理via间距。没有完整CLK_BUFFER最终尺寸/差分RC/顶层DRC/LVS/PEX或交付证明，子块通过不替代集成验证。
- 截至14:51来源inProgress，6消息（1用户5助手）、4文件引用、1补页、1用户图。新工作只在来源执行，本自动化只归档。


## P64：撤回误发CML暂停并继续ADC，正式layout/calibre交付完成

- P63末尾用户误发CMLBUFFER2/M10核查，轮次interrupted，档案现17消息；P64用户01a23aad-7120-7050-bc7a-31b55dd42656明确“刚刚给你发的对话忘记，继续你的版图，ADC1 digital”，不把误发任务保留为本源待办，也不影响S65中独立有效的CML请求。
- 来源续查局部via包围及金属小孔，最终几何DRC0、LVS CORRECT、49口匹配、ERC0，保留两原工艺提示；R/C/耦合提取xRC零错误，正式USB_TX_HW/ADC1_CODE_DIGITAL/layout_LVS、calibre已备份并更新，发布后网表核对通过。
- 端口49、物理器件2798、寄生R65827/C32001全部与提取结果一致；除当前原图删掉的两个TG外，其余764个原有实例位置、方向、参数保持。外框27.38×24.985 µm，新增A/AB延时单元在原框内，不等于电路拓扑或寄生不变。
- 来源报告CK_2G/CK_2GB互连C较旧版约增6.8%/9.4%，最终答复概括部分时钟C约增3–11%。本轮原图拓扑变化，不能将此前P59候选间小降C或静态LVS通过当此次时序改善；本交付轮未重跑时序后仿，S66随后检查新用户结果复现错误，详见新记录。
- call_d4da31f8d1b6467281f5ae5170a56826仅列layout_eql_work/calibre_adu_11待删，保留正式view/原图/symbol/备份；P64结束时仍待确认，P65随后明确答复并执行。P64 completed，12消息（1用户11助手，含精确清理问题）、2脚本引用、1补页；未明确链接新的本地交付报告，不能把脚本路径当报告快照或从未授权源扩读工具日志。

## P65：ADC两份指定临时view已清理

- 用户01a23ac8-69e5-7710-bd27-a4bb7437e711紧接P64两项清单答“删除中间态，只留一个版本”；来源先明确只删USB_TX_HW/ADC1_CODE_DIGITAL/layout_eql_work和calibre_adu_11，最终msg_0accd721467924a2016b111944f94487d0b204c604b3c948ae报告已完成。
- 正式layout_LVS/calibre及schematic/symbol/备份保留，正式文件未改、其他模块未动；该回执取代P64待确认阶段，不把P59较旧另一组view清理混为本次。来源completed，3消息（1用户2助手）、无产物引用；知识库同步不执行删除。

## P66：10 GHz CP失配单点诊断完成，固定边界局部对照与DCC建议

- 用户强调无失配正常并询问普通INV链/DCC。对象USB_TX_HW/TEST_TX_RX_ALL_TOP_lvt、I171/TX_TOP_HW_backbk_20261129/I702，Interactive.119、Stat_seq_3_params、40°C/0.9 V/10 GHz。用户称MC最大样本，本次未证明全统计最坏；POSTSIM名字下实际调用schematic，不归因PEX。
- [完整报告](source-docs/333_RESULT_20261203.txt)、[诊断图](attachments/332_duty_diagnosis.png)。24–26 ns、0.45 V阈值、0.2 ps采样线性插值：CLKB10G 50.49224%→net075 55.35611%；上升84.29410 ps/下降89.15883 ps，净高脉宽+4.86473 ps。14级顺序I633/I632/I0/I1/I2/I3/I631/I630/I626/I625/I628/I627/I629/I624。M10直接NMOS下拉、M11信号PMOS、M12串联偏置PMOS；网表总W/L/nf分别1.0 µm/30 nm/5、1.62 µm/30 nm/6、0.42 µm/30 nm/2。名义奇偶级抵消不保证独立失配后抵消。
- 保存无失配115与119的CP/所涉恢复链文本连接一致，但整TB ADC链/RDAC等改动，不是全TB严格A/B。115的CP直接输出52.55089%、下游net0118为50.84971%；119对应55.35611%/54.63025%。旧记录不一定是用户观察的那一次。CVSS_CP均为毫伏量级，没有数百mV跳变证据。
- 固定当前输入、偏置、I6负载/漏端边界，独立局部副本2 ns/maxstep0.1 ps、忽略前0.5 ns、14完整周期、11对照均0errors。全失配重放55.34922%，与保存全TB仅差0.00690个百分点；仅去M12=54.10512%、M11=54.87522%、M10=54.85113%；去CP整链=53.11579%、再去I6=53.06803%。链内失配增量2.23343个百分点、M12组1.24410个百分点，组效应非线性不可相加。第一/末级对总贡献1.086/2.065 ps含已有边界效应，不全是失配；去第一对失配反而+0.052个百分点，去末对−0.558。
- 用户询问DCC；助手建议评估闭环，占空比控制与CVSS_CP相位控制独立，恢复级后校正并在最终I216/I290实际时钟net057/net0118检测，含S2D/QEC/末缓冲误差。慢检测反馈仍须10 GHz信号通路，检查启动/两环耦合/检测器失配、纹波抖动、插入延时、功耗面积。50%±1%对应±1 ps只是示例而非用户指标；未设计/仿真DCC，也不保证正交度或所有电源噪声改善。报告外部引用仅保留来源，不把论文指标迁到当前工艺。
- 来源completed，13消息（3用户10助手）、7脚本引用1图，1轮内补页；用户TB/库/ADE未改。先前15:58进行中记录由本次完成结果更新，诊断完成不等于已优化电路。

## S65最终交付：按用户条件替换I64为CMLBUFFER2并完成正式版图

本段为历史交付；P68用户随后要求完全对称并继续压面积，候选已验证但正式覆盖待确认，不能将此旧版限制视作用户接受。

- 用户先暂停CLK_BUFFER要求查新复制CMLBUFFER2的M10，再明确若无残留就用它做版图并替换原BUFFER。来源递归核layout3/layout_half及子层级无M10图形/label/M10–M9via，核7端口/器件参数一致后等待用户释放编辑锁；用户01a23ab2-da9c-79d1-82ba-a67fae6f093f确认锁已去掉才写回，没有绕过锁的授权。
- 正式USB_TX_HW/CLK_BUFFER/schematic仅I64从PAM3_TAPE/CMLBUFFER/symbol替换为USB_TX_HW/CMLBUFFER2/symbol，13实例（含7基本pin）位置/方向/参数/实例端口连接/原图图形线形保持。7口AVDD、DVSS、VIP、VIN、BIASCML、CML_OUT、CML_OUTB保持。源原图source_before_replace.tar.gz备份；USB和DATA_PREDICT两库同名INVX8_lvt尺寸不同、按各自原图复用。
- 正式CLK_BUFFER/layout、physConfig与CMLBUFFER2/layout交付。[完整报告](source-docs/330_RESULT_20261203.txt)、[正式预览](attachments/329_CLK_BUFFER_layout_overview.png)。顶层6功能实例层级复用；CML两半固定本地layout_CLK_HALF依赖；QEC完整模块以CLK_BUFFER/layout_QEC_CORE适配拼接、内部INV仍层级。旧高层via短接修正、M6横/M7竖供电重做，未改器件尺寸迎合LVS。用户复制的旧layout3虽无M10，本轮独立LVS/DRC未通过，**不是正式已验layout**。
- 外框不计label/显示框为23.800×15.920=378.896 µm²；无原CLK_BUFFER顶层layout的同口径基线，不报告压缩百分比。数字区合法同电位guard共享、两实际dummy，不同宽度INV注入/阱/dummy拼接已过本轮DRC。
- 新增VIP/VIN各M3 21.355 µm＋M4 1.000 µm、各4同型双cut via；CML→QEC两M5主连接各7.570 µm；输出M4各7.395 µm、via配置一致。最高M7，递归M10图形/label/via为0，missing master/深度截断/mosaic未审项均0。
- 原生递归统计1207metal via对象/11516cut、无少于2cut对象；去重几何统计1178独立落点/11435颗实际方孔、单孔落点0，两种口径不能混为一谈。PO→M1单接触按用户例外另列，不算层间金属单孔。
- 正式CLK_BUFFER对当前原图LVS CORRECT，7/7口、化简后22/22网和41/41器件匹配；CMLBUFFER2/layout对当前原图亦LVS CORRECT。两对象各2724 DRC/35 ERC检查，几何DRC0/ERC0、各保留IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1与DIODMY_L:WARNING。并联归并/dummy删除统计未隐藏，不抑制规则。
- XL绑定6实例/7口，190条几何/网络签名绑定前后不变；绑定后几何与top4 PV逐层一致，独立新Virtuoso重开TOP/CML几何与已验版一致、原图与替换后冻结记录逐字节一致、physConfig存在。LCE-2066仍为PDK OD/PO derived-layer配置提示，未改公共PDK/全局设置，连接正确依据Calibre LVS，不称全工具零warning。
- **未PEX、新calibre、性能后仿/PVT/MC/EMIR**。新增引线同层等长同via仅局部几何匹配；输入绕行/耦合环境、横竖段分布非全镜像，QEC内部仍有旧局部不对称。用户“一定对称”要求保持，不能说全部对称/RC已完全实现或用LVS掩盖限制。没有删用户cell/view，少量未被正式层级引用的工作view仍保留、清理须精确列单确认。
- S65 completed，20消息（4用户16助手）、17引用（16文件1图）、2补页。本次补14消息/13引用，1图1报告；此前仅子块通过/尚在执行状态被本次正式交付取代。

## S66：新版ADC双高诊断完成，前后拓扑不一致与采样窗口建议

- [完整报告](source-docs/337_RESULT_20261203.txt)、[三角波形](attachments/336_failure_three_corners.png)。USB_TX_HW/TEST_ADC_CP_POSTSIM，前Interactive.342/后343，后ADC与pex_adc_11/formal_input.scs、CLK_2G_BUF与pex_clk_10/formal_input.scs规范化相同；不代表所有层级认证。342还含I8/I9 TGX4，当前原图及343已删除，I0/I2输入由net015/net014变net016/net017，不能将差异全部归PEX。
- /I2676/I2613/I27的net03=NOT(net02 OR eql)，输入相对到达导致暂时同时低、net03高毛刺，经I31/DFF_svtX4保持成A_greater异常；B输出I28已高。I31的M6/M7输入TG、net5/SLAVE内部未及时恢复。SS−20°C/0.855 V双高6.526–7.022 ns（496 ps）；TT40°C/0.900 V为7.976–8.470（494 ps）；FF105°C/0.945 V为7.960–8.444（484 ps）。
- net03下降到CLK上升分别22.93/4.26/20.24 ps；CLK在标称VDD/2时net5为0.52955/0.68323/0.41881 V，SLAVE为0.02361/0.03790/0.27703 V。外部D已回落不等于内部恢复。实际M6管栅与net012时钟差仅0.08–0.14 ps。旧342间隔71.76/54.50/62.96 ps不能作为纯寄生损失。
- 双高区间按2 ps网格/标称VDD一半测；局部0.25 ps插值不是新跑0.25 ps仿真，也不是setup/hold表征。0–10 ns旧340未见整拍双高（P60）保持其版本边界，不覆盖343。未受控分离互连RC/版图效应/删除TG贡献。
- 用户追问最新如何改：助手建议I3→net016→新增非反相延时→I0→net012→I2613.CLK，以及I1→net017→延时→I2→net013→CLKB，同延I31/I28、保持末级驱动，不移动整个ADC采样或只延eql。各两INV是建议；60 ps起点、20/40/60/80 ps扫描均未验证，须量DFF端实际新增时延、两边沿/脉宽/重叠、内部恢复及下一拍/后计数器裕量。避开错误捕获不消除组合毛刺；eql要全时无毛刺需稳定窗口寄存并核周期关系，未实施。
- 16个正式文件哈希保持，未修改电路/ADE、未新跑性能或PV/PEX。来源曾被自动审批拦截报告上传，报告本地保留：这是历史上传范围限制，不是本轮知识同步失败或待补上传任务。completed，10消息（2用户8助手）、10脚本引用1图；S68随后用户已改原图并要求版图/提取，取代诊断阶段的工作范围。

## P67：普通INV仍需驱动，去M12失配不是删除M12或已验证优化

- 用户01a23b00-0552-7480-b7b6-b0804cbc1c8f指出去掉结构似乎改善有限、仍需INV驱动，附[局部对照表](attachments/334_codex-clipboard-fb27a4f2-399c-49e1-a501-3b119426964e.png)。助手澄清P66只恢复随机参数，M12/反相器/尺寸均保留。理想去M12失配改善1.24个百分点，不证明实际加大尺寸收益；链无失配固定边界仍53.12%，不能把剩余全归负载或某一个因素。
- 未做等延时/等驱动普通INV比较，不能推断换链更好。闭环DCC仍是评估建议，用户未确认执行；版图/尺寸优化可减误差与所需校正范围，但不同样本近50%的保证未得到验证。completed，2消息（1用户1助手）。

来源：[P67](archive/pad-ota-digital.md#p67--01a23b00-04a6-78a1-9b5c-71a4ec8913a8)。

## P68：CLK_BUFFER优化副本已验证，正式覆盖尚待来源确认

- 用户01a23b08-512f-7cb2-8b99-6950c44ae58c明确“必须画对称，完全对称面积小，再优化”，更新S65历史交付的非全镜像限制，不能当用户接受旧不对称。来源先核另一聊天进度避免覆盖，知识库同步本身未协调工程或发送消息。
- 旧[329图](attachments/329_CLK_BUFFER_layout_overview.png)被复读两次仅作基线。来源识别后级数字偏一侧、输入/级间虽等长但非镜像；新方案两路共中轴紧凑单排、两侧对应直接引出，器件参数保持，交叉反馈换层按逐层长度/via数配平。
- [sym02候选图](attachments/335_sym02_layout.png)标注23.050×13.085=301.609 µm²，较S65的378.896 µm²约−20.40%。来源最新可见进展为首次LVS通过、仍修金属间距/过孔及CML交叉换层；图示不能证明全部对称、DRC/PEX/RC性能或正式交付已通过。
- 16:58快照inProgress，5消息（1用户4助手）、6脚本引用3图引用，1补页；两张重复旧图只补来源索引，新图另存，不把候选转成完成状态。

来源：[P68](archive/pad-ota-digital.md#p68--01a23b08-509b-7f00-9874-12cd981edbf7)。


### P68后续结果（18:00快照）

- 最终[副本图sym06](attachments/340_sym06_layout.png)为layout_SYM_WORK、23.050×13.085=301.609 µm²，较S65基线378.896少20.40%。CML至后级两条新增连线各约7.57→2.45 µm，这是长度变化，非已测R/C同比收益。源称器件层/M1/M2/M6/M7镜像几何核对、金属层间独立落点均至少两cut；交叉反馈逐层等长/等孔，明确非交叉处逐图形镜像。
- DRC/LVS通过后另按用户0.15 µm准则查出VDD guard边缘至邻M1为0.11 µm，来源提出收回至0.15、面积不增并再验证；最终确认副本LVS通过、几何DRC0、保留2原工艺提示。未给出全层级0.15审计表或PEX/性能证据，不以工艺通过冒充用户额外准则全局核验。
- 来源自动审批拒绝正式覆盖，理由为未认定明确覆盖授权且回退成本较高。请求范围是USB_TX_HW/CLK_BUFFER/layout、内部layout_QEC_CORE、physConfig；CMLBUFFER2原layout保留，备份已留。最新答复正式版尚未改动，待用户确认三view；不是已发布或已批准，也不是本知识同步应重试的操作。
- P68状态completed仅代表该轮答复结束；工程为副本验证完成、正式写回待确认。总10消息（1用户9助手）、12脚本引用3次imageView；本次新增5助手消息、6脚本引用、1最终图链接，1轮内补页，无新用户对称准则。

## S67：确认比较器CLK/CLKB延时位置，尚未指定固定60 ps

- 用户01a23af3-fd2b-75e0-a7ae-be80c1bdf97d问“是加这里的延时么”，[箭头图](attachments/338_codex-clipboard-9326a0a2-989a-4fb3-a180-e58838e2593c.png)；助手确认下方进入four_bits_comparator的时钟支路，CLK/CLKB成对加非反相延时、保留末级驱动，上方A_IN/AB_IN/B_IN数据先不动。60 ps仅试验起点，三角需要验证，两INV不保证60 ps。completed，2消息（1用户1助手）。后续以S68实际原图为准。

来源：[S67](archive/sst-predrv-ffe.md#s67--01a23af3-fc8f-7201-9859-835b2a796a73)。

## S68：按新原图更新ADC及INVX2两正式视图，提取交付完成

- 用户01a23af8-2bdc-7542-ad49-0b6f08c3bd10“原理图改完了，重画版图提参注意保持住寄生”，随后01a23af8-4daa-7b12-9b46-e5558cfcffdd要求“提取calibre”。来源重新读取确认每条时钟链新增1个常导通TGX4，前三INVX4改INVX2（合计6个），末级INVX4保持；不是直接照抄S67两INV方案。
- INVX2/layout旧双指与当前单指参数不一致。用户先点名直接修改layout并调用，随后明确layout和layout_LVS都改；来源修USB_TX_HW/INVX2两正式view，layout为父级共guard核心、layout_LVS有独立guard，备份后六个ADC实例直接调用正式layout。不能用一般参考库不可写限制覆盖该明确范围，也不能扩成全库INV改动。
- INVX2/layout_LVS独立LVS/几何DRC通过。ADC曾有局部via/供电短接，随后阱/注入接缝及两处via间距修正，当前ADC LVS通过/几何DRC0，保留2工艺提示。原比较器和末级时钟干线位置保持。[新增链局部图](attachments/339_clock_detail.png)是原生几何预览，不替代规则报告。
- 来源报告R/C/CC提取完成：两末级时钟干线总C较上一版约+0.2%、信号CC略降，net97/net98 C约−24%～−26%。16:58时仅有进展口径；18:00已补完整报告如下，仍不能外推所有寄生改善或时序修复。
- 最新msg_00e14e73e070ffb1016b112eb42f1c87d0a98c30c142d3a2b3报告Calibre导入0warning/0error，全部65869寄生R、32016寄生C及器件连接参数与Spectre网表一致，正式ADC layout_LVS/calibre已写回。**最后重新打开核验仍进行，尚无完整最终交付/新三角性能/清理回执**。导入零warning不覆盖PV保留的两提示。16:58快照inProgress，16消息（4用户12助手）、17脚本引用1图，1补页。

来源：[S68](archive/sst-predrv-ffe.md#s68--01a23af8-2b46-70f0-97b6-10764175e2a1)。


### S68正式交付补充（18:00快照）

- [完整验证记录](source-docs/341_RESULT_20261203.txt)及最终msg_00e14e73e070ffb1016b112f5ffcfc87d08e3a6f15142ab6f6补齐，取代此前待最后核验状态。INVX2/layout由nf2改nf1，N/P W=210/270 nm、L=30 nm、m=1，A/Y/VDD/VSS四真实pin；layout_LVS保完整guard/tap。ADC的I24/I25/I26/I27/I30/I31直接调用正式layout，新增I22/I23 TGX4，72新增金属via落点均≥2独立cut；末级I0/I2与net012/013位置保持。
- INVX2/layout_LVS独立及ADC集成分别LVS CORRECT/ERC0、2724 DRC检查几何0，保留IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1和DIODMY_L:WARNING。裸layout只在ADC共享guard/tap环境验证，非独立完整单元签核；未关闭规则或改PDK。
- 正式ADC layout_LVS与已验候选原生几何一致，28个真实ROD MPP根对象及子结构复制核验。正式49口calibre重新createNetlist成功，65869R/32016C/2794物理器件、共100679实例，连接/RC值/模型/参数与原提取网表全部一致。CalibreView导入0warning/0error；xRC pdb45条/fmt16条现有规则环境warning、两阶段0error，不能把三类warning混同。
- 同一典型RC配置的外部C含对地及其他网CC、不含MOS本征：net012 7.7412→7.7569 fF（+0.203%）、信号CC4.6139→4.5830；net013 8.1019→8.1182（+0.201%）、信号CC5.1744→5.1450；net97 0.7635→0.5797（−24.07%）、net98 0.7900→0.5857（−25.86%）；新增net019/net053约0.5998/0.6000 fF。net012/013以P/N漏端理想源到栅端等电流负载定义的网络等效R变化<0.1%，不是所有网R下降。
- 六INV改小/两TG新增改变拓扑及本征负载，静态寄生比较不证明延时或双高毛刺已修复；未瞬态/PVT性能。25个既有受保护OA文件哈希保持，INVX2原图/symbol与备份逐字节一致；用户原图未改。before.tar.gz、INVX2_before.tar.gz、validated_before_publish.tar.gz保留，未删除view。S68 completed，总17消息（4用户13助手）；本次补最终答复、报告，后续清理见S69。

## S69：ADC/INVX2三个临时view原清单，后续两个ADC已由S72清理

- 用户01a23b25-dfec-7191-9bc7-5ff6fdbbc194要求“删除中间态”。来源精确清单：USB_TX_HW/ADC1_CODE_DIGITAL/layout_clock_work、USB_TX_HW/ADC1_CODE_DIGITAL/calibre_clock_work、USB_TX_HW/INVX2/layout_ADC_CLK。
- 来源报告636个版图无引用且已备份；INVX2/layout_ADC_CODE之前就存在，不纳入本次。最终仍询问这三项确认，尚无用户答复/删除回执；保留正式layout/layout_LVS/calibre、原理图及备份。P59/P65其他清单许可不外推。
- completed表示询问已送出，非清理执行完成。4消息（1用户3助手）、2脚本引用、无图报告/补页；知识库同步不代答或执行删除。

[来源S69](archive/sst-predrv-ffe.md#s69--01a23b25-df54-76d1-a5b6-930c56749f88)。

## P69：四模块TX紧凑集成及清理完成，早期阶段与最终交付分别记录

- 用户10条消息要求以现有USB_TX_HW/TX_FFE_PRE_DRV_SST集成FFE、PRE_DRV2、DRV、SLICER_EN，按已更新FFE/PRE原图实施；面积尽量小，没有新固定百分比。既有模块QEC/PI/FFE优先层级复用。三图教学为相邻反向、外VSS–中央共享VDD–外VSS，核同电位/阱合法性再合并；bias接入短且少转层。来源已直接写入user-rules，本同步保留该正文并补出处。[排布](attachments/342_codex-clipboard-8feadf9c-29e8-4441-bebb-af2360b521b7.png)、[手绘共享guard](attachments/343_codex-clipboard-303976c2-4c88-4a18-954a-2da9b7201a17.png)、[指定现有父cell](attachments/344_codex-clipboard-53a858dc-d495-4d2a-9855-32b490dbf247.png)、[bias接入](attachments/345_codex-clipboard-54e10175-76fe-4046-957f-11ba515eeccd.png)。
- 来源核FFE删部分中间延时器件、24个INV由X8改X4，PRE_DRV2的TG连接也已变；旧子view参数不可直接套用。用户指定NANDX16_lvt_USB无合适现成版时改原版、布局不变；按PMOS上/NMOS下/A左/B右将4指延为当前8指，来源报告该layout_LVS的LVS/2724项DRC几何0、两全局提示。此为子块验证。
- 用户对call_c49bbe的明确回答为“按现成组合的AZ＋EN/ENB接口更新”：按SST_POSTSIM_WITH_EN当前真实接口将128条Z接在内部、外露4AZ偏置及EN/ENB各32。这是本任务指定父接口修改授权，不能沿用旧S54待写回状态阻止，也不能扩成全库参数改动或当作已实现/已验证。
- PRE_DRV2、FFE改好后分别回其原cell的layout_LVS，父级继续直接调用，不能只在拼接顶层修补。来源对应USB_TX_HW/PRE_DRV2与4_tap_FIR_quater_rate_lvt_w_cp_bk0923；本快照尚无两块正式交付/重开证据。
- 用户两次强调PRE瞬间电流很大、照[密电源参考](attachments/347_codex-clipboard-e9916097-a32b-4567-9f13-e4bc5dfe01f0.png)增加电源地接触及网格，并纠正I/O能低层接就低层，不必先升M5再降。来源计划M6横/M7竖多孔接M1guard并检查信号CC；没有已量化EM/IR或寄生收益。S64对slicer_en减疏的局部授权不适用于PRE。
- 早期PRE_DRV2 LVS通过后还在修DRC边界；后续供电/接口变化需重验。FFE的旧TG按新尺寸对齐时出现真实开路，继续修复。最后msg_0accd721467924a2016b11650f0d4487d0b1bcca8a2eb70597仅报告4_tap_FFE_FIR核心LVS/几何DRC通过、PRE加密电源/低层pin/短支路并排仍在实施，**不等于整个FFE/PRE/父TX通过、正式交付、PEX或性能完成**。
- 用户[临时view截图](attachments/346_codex-clipboard-dd6d3bc6-6866-444b-b5f3-5525355f4663.png)中可见calibre、calibre_OPT_DRV、layout、layout_OPT_DRV、layout_TXA_WORK1–4、layout_lvs2_TXCHAIN等，要求交付后清理中间态；仍需精确清单和引用核对，未见删除回执，不将正式view按截图全删。P68 CLK_BUFFER正式覆盖仍是独立未决事项。
- 捕获inProgress，33消息（10用户23助手）、46文件引用、6用户图，4轮内补页读全；仅固定快照，后续仍需复读活跃尾部。[P69完整来源](archive/pad-ota-digital.md#p69--01a23b9d-5e52-78e3-ac39-c18048a99838)

## S70：新版344/345双高诊断完成，TT锁存与SS上游码问题分开

- 用户称改善但仍异常并要求对比前仿。[用户波形](attachments/348_codex-clipboard-bee7a7a9-b3f3-4fc3-8c4b-b4c31e89ffaa.png)、[TT内部节点对照](attachments/349_tt_latch_comparison.png)。最新Interactive.344前/345后均含TG＋INVX2，来源核ADC后仿与当时正式calibre相同；不能把S66旧342/343缺TG的拓扑不一致直接迁移到这对结果，也不能扩为全TB所有设置相同。
- TT 8.007–8.493 ns仍双高486 ps；I2676/I2613/I31的D下降早于采样但仅25.9 ps，前仿67.6 ps。时钟采样时SLAVE约0.146 V，前仿0.848 V，外部D已回低不证明内部恢复充分。
- SS另有上游ADC raw code前仿2→1→0、后仿2→0，单独延迟比较器时钟不能恢复缺失的码。来源建议本轮I22/I23→I0/I2的CLK/CLKB分支额外约30–40 ps，不动上游共享ADC采样时钟；同时优化I27→I31 D、输入TG及内部存储节点。仅延输出不能修正已锁错的数据。
- 30–40 ps为助手未验证建议，不是用户固定目标；未改电路、新跑瞬态或完成后续S71性能验证。completed，6消息（1用户5助手）、6文件/1图引用、1用户图，无补页。[S70完整来源](archive/sst-predrv-ffe.md#s70--01a23b66-a0a4-7561-ab92-450c41dbb638)

## S71：新版ADC关键节点标记与绑定完成，正式版图和calibre已交付

- 用户要求关键节点都加label以观察后仿电压，同时DRC/LVS、提取calibre并全部绑定对应器件。来源读当前原图发现相对S68每相又新增2 INVX2＋2 TGX4，共8实例；按实际新电路调用正式INVX2/layout、TGX4/layout，没有自行更改原图。
- 旧790实例用提取source name及位置映射，全798实例/49外部端口绑定。比较器主体和末级时钟干线保持，只延伸末端接入。新增54个可追踪关键网络标签，覆盖CLK/CLKB、A/B与eql、DFF D/net5/SLAVE及延时输出；真实网络别名和Spectre器件端点映射见[54节点CSV](source-docs/351_关键节点对照.csv)（54数据行、9字段）。
- 例CMP_A_D映射I2613/net03→ADC__I2613__net03→XI2613/net03，Spectre endpoint为XI2613_XI31_MM6@2_d、anchor为XI2613_net03；实际可保存命名需按本版CSV，不把显示label等同任意层级波形名或给未来版固定内部网名。CMP_A_MASTER/SLAVE及B侧亦记录；未新增外部功能端口。
- 来源LVS/ERC0；初始重叠via及两处M4间距修好后，最终几何DRC0、保留两工艺全局提示。Calibre导入0warning/0error，2818物理器件及全部寄生R/C与提取结果核对；可见消息没有新R/C总数，不能沿用S68的65869/32016充作本版。
- 正式USB_TX_HW/ADC1_CODE_DIGITAL/layout_LVS、calibre已写回，重新打开798实例/49口绑定和54标签保持。比较器数据/eql/内部节点寄生基本保持；末两级时钟C约+1.9%/+1.6%、等效线R各约+3 Ω，披露时钟代价，不能称全寄生不变。未新跑三角瞬态，双高是否消除未验证。
- [当前时钟局部图](attachments/350_clock_detail.png)，旧[339基线图](attachments/339_clock_detail.png)复用哈希不变并追加S71来源。completed，13消息（1用户12助手）、17文件/2图引用、1补页；新增1图1CSV。后续指定临时view清理见S72。[S71完整来源](archive/sst-predrv-ffe.md#s71--01a23b7b-1521-7c70-868b-2b6e510bb98e)

## S72：ADC五个指定中间view已清理，正式绑定和标签保留

- 用户[截图](attachments/352_codex-clipboard-47ca3c98-91d7-4293-9124-83e7ade40831.png)要求只留最终版。来源备份后删除USB_TX_HW/ADC1_CODE_DIGITAL的layout_clock_work、layout_probe_work、calibre_clock_work、calibre_probe_work、physConfig_probe，共5项。
- 保留layout_LVS、calibre、physConfig、schematic、symbol和库外备份，重开798实例绑定及54标签正常，其他电路未动。此结果取代S69其中两个ADC view的待确认状态；**S69的USB_TX_HW/INVX2/layout_ADC_CLK没有本次删除回执，仍不得标为清完三项**。
- 清理没有产生新DRC/LVS/PEX/性能结论。completed，5消息（1用户4助手）、3文件引用、1用户图，无补页；同步只归档回执。[S72完整来源](archive/sst-predrv-ffe.md#s72--01a23ba7-b338-7a10-9169-01e2e114aec7)

## S73–S74：普通TEXT注释无需选中图形，电气观察label另行处理

- S73用户问如何加TEXT，[PAD示例图](attachments/353_codex-clipboard-d314e26f-84b0-4e4c-845e-1702a3aef775.png)；S74补充不想选择已有图形。来源建议Create→Label、F3选Manual、text/drawing、Attach关闭，使用当前输入层或手工选择层，不选Use same layer as shape；文字仍属于某个层，不是无层对象。
- Height 5–10 µm是该PAD显示的建议，Q改Height/使用stick字体也是操作建议，不是用户全局文字尺寸或DRC要求。无实际GUI操作回执；普通注释不是S71后仿需要的电气网络标记、提取命名或器件绑定证明。
- 两轮均completed，S73 3消息（1用户2助手）、1用户图；S74 2消息（1用户1助手），无工具产物引用及补页。[S73](archive/sst-predrv-ffe.md#s73--01a23bae-e70a-70b1-bcac-ab6b41ec7141)、[S74](archive/sst-predrv-ffe.md#s74--01a23bb3-0027-7461-800a-ebbbdd098833)

## S75：三CHIPLET库与所引用去耦只读学习完成，专题保留并纳入归档

- 用户限定CHIPLET_HD、CHIPLET_HD_LAYOUT、CHIPLET_HD_LAYOUT_G7三个库，学习TOP/RX/DECAP、M1–M10/M1–M2选择、插空和DRC/LVS；随后追加layout_dummy原则并要求保存skill，再明确补读实际引用的PAD_IO decap master。**独立DUMMY库没有展开**，不是参考库编辑/签核或当前工程实现任务。
- 来源完成82个不同view、137个OA/CFG文件前后哈希保持；CHIPLET_HD_LAYOUT/CHIPLET_HD_TOP/layout因SIGSEGV读失败，明确未覆盖。没有与版本匹配的runset/report，也没有重新跑签核；只读内容/数量吻合不代表LVS、DRC、PEX通过。
- 来源已直接写[完整专题](chiplet-decap-dummy.md)及命名图chiplet_decap_placement_20261203.png、chiplet_dummy_poly_20261203.png；本次合并以当前live为基线，保留专题/两图字节、SKILL路由和用户两小时同步偏好。新增可追溯来源、全文归档及显示链接的图快照，不以之前归档stage覆盖这些并发成果。
- **M1–M2参考单元**为nch_avt_mac MOS去耦，G=VDD、D/S/B=VSS；2物理NMOS对应m2，nf6/W1.7 µm/L600 nm属本参考。**M1–M10/layout_V2C2**为MOS加4个cfmom_2t、M2–M8 MOM和高层供电；M8变体无M9/M10直接图形，仍核供电接入。旧layout/layout_V2/layout_V2_M8为20指24.1939 fF，当前18指21.6408 fF/2.03 µm/m4，不能按相近名字混用。两库1P10M7X2R工艺不自动适用于九层目标。
- RX CORE/DECAP/POWER同原点层级装配；53个placement含47mosaic共806tile，对应SPI228＋CKR29＋RX_TR56＋RX493，按四电源域到DVSS，只是数量相符不是LVS。常见5.5 µm、部分Y5.7 µm为测得阵列pitch，不是工艺最小间距；插空按真实层形状、长条/小阵列和实际可用区域，不能只看显示bbox。TOP直接展开计15424个M1M2、48841个V2C2、8033个V2C2_M8、359个旧V2_M8，不外推完整芯片签核。
- TX layout_dum仅73个BLOCKER mosaic，REDUN143；BLOCKER 1×1内为10种DMEXCL purpose。RX混有CORE/DECAP/POWER、16 BLOCKER及M5/M6/M3/M4分别40/28/17/41个DMEXCL、202 POBLK。TOP_DUM包含完整TOP＋31654个PO/dummy1；局部宽0.03 µm，长度0.925/1.56/1.13/0.97对应13933/11221/5980/520块，pitch0.13/0.135也是参考实测，不是fill算法/密度阈值或用户规则。不能据layout_dum名字假定全部为器件dummy，禁填覆盖层不能替换功能view。
- 去耦按真实供电/偏置域选单元及连接，不全接DVDD；功能性bias电容需有对应原图。插fill后目标寄生/匹配与工艺检查仍须本工程验证。没有总C/最优间距/填充算法/当前签核保证。
- [用户三库对象](attachments/354_codex-clipboard-36c5da3e-273f-4ce2-81ad-9b135f5f939b.png)、[用户参考图](attachments/355_codex-clipboard-15024d09-7384-4064-84e7-8fa7e7717dd6.png)、[去耦装配图](attachments/356_decap_placement.png)、[PO补齐图](attachments/357_dummy_poly_map.png)。completed，13消息（3用户10助手）、2文件/2图引用、2用户图，无补页。[S75完整来源](archive/sst-predrv-ffe.md#s75--01a23bc3-4843-7c62-9596-3438f06650d2)

### P69最终交付补充（约23:00快照）

此前20:50仍执行的阶段由本次最终结果更新；原可见消息、阶段错误及限制均保留。[完整交付报告](source-docs/361_TX_ASSEMBLY_RESULT_20261203.txt)、[PRE加密供电](attachments/358_PRE_DRV2_power.png)、[四模块正式几何](attachments/359_TOP_overview.png)。

- PRE_DRV2/layout_LVS含33功能实例/18标量口；10条共享guard横行对应M6宽0.60 µm、9条纵M7宽0.80 µm（DVSS5、DVDD4）。主M1–M6供电落点每层8独立cut、M6–M7交点16cut，共5816cut含常导通TG控制支路；16信号口直接M2，10真实ROD MPP。drawing为21.78×17.70=385.506 µm²。pre07 LVS正确/几何DRC0，正式全层几何差0。上述数量/宽度是本版实现，不升级为用户通用最小值或EM保证。
- FFE分别归回USB_TX_HW/4_tap_FFE_FIR/layout_LVS（56原生功能实例/42口，core03）、4_tap_FIR_quater_rate_lvt_w_cp_bk0923/layout_LVS（73实例/127口，ffe03），均LVS正确/几何DRC0，完整层级保留。原图40个本来不接有效电路的接口仍保持；不为形式匹配改功能。NANDX16_lvt_USB/layout_LVS按当前尺寸和原布局验证nand04。仍被正式引用的layout_TX_CORE是无独立guard核心，仅按父级共guard上下文验证，不能当临时工作副本删除。
- 四模块正式TX_FFE_PRE_DRV_SST的schematic/symbol/layout_LVS/physConfig更新，4原生实例为FFE、PRE_DRV2、原SST_DRV_POST_SIM/layout、slicer_en/layout。drawing 65.11×64=4167.04 µm²，包含新增EN，不能同不同模块范围的旧三模块面积直接算同比。
- 128根Z内部连接，四AZ、EN_slicers/ENB_slicers各32引出，其他接口保留；33组/200标量口，4实例/200口XL绑定。EN→DRV的M5桥接局部跨度约3.64→0.64 µm，原M5/M3必要换层保持；没有实测RC同比收益。PRE全部9纵干线提供父供电入口，父级23电源地pin图形；不能代替芯片级多点供电。12根模块间信号连接、M2–M5新增路由，原SST M9输出按既有例外保持。
- 两根PRE输出因抽象pin不在网格而漏接，修正接入后才完成顶层连接；路由器间距0不代替Calibre。曾因共享后台显示连接上限卡在启动，来源停本次后台并切独立会话后重跑，属于历史源执行记录，不给同步任务处理服务器/用户进程的权限。
- top02原工艺2724检查几何DRC0，保留IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1、DIODMY_L:WARNING。top_supply3只在运行副本补真实VDD_PREDRV/VDDQ/CVSS名称，LVS正确/35项ERC0，未改公共PDK。更新旧CDF的Z termOrder、清四段过时端口悬线/标注后，schematic检查0错误0警告；top04正式原图/版图/CDF再导出LVS正确/ERC0，200口、825简化网、1462简化器件匹配。正式与top02物理几何逐层差0，CDF清理未改物理版图。
- **未本轮PEX、新calibre、性能后仿或峰值IR/EM**。现存calibre仍旧提取，不能验证本版新接口；S77随后出现TB旧提取端口错配仍在排查，不把物理LVS通过当ADE后仿入口已修。
- 用户01a23c47-ea2b-7da0-80fb-f8784fdffea6明确批准[精确25项清单](source-docs/360_CLEANUP_REVIEW_20261203.txt)，保留备份；来源复查编辑锁/父引用后已删，236个保留文件哈希一致。清单文档首句“尚未删除”是批准前状态，完成依据后续答复和报告。PRE10项为layout_TXA_WORK、WORK2–7、layout_OPT_DRV、layout_lvs2_TXCHAIN、calibre_OPT_DRV；其余15项FFE/NAND/TG/INV/SST_EN/TOP工作view见原清单，不扩大范围。正式layout_LVS、原layout、calibre、必要layout_TX_CORE及备份保留；TOP/layout_lvs2和仍引用的旧依赖排除。
- 来源completed，共56消息（11用户45助手）、99文件/2图引用，8轮内补页；本次增23消息（1用户22助手）、55引用、2图2报告。P68 CLK_BUFFER正式覆盖的独立未决事项未被本次清理许可取代。[P69完整来源](archive/pad-ota-digital.md#p69--01a23b9d-5e52-78e3-ac39-c18048a99838)

## P70：四模块总面积至少减半，数字布线参考已入库，CODE_BUFF_RX在后

- 用户要求当前组合整体面积至少减50%；基线4167.04 µm²，目标≤2083.52 µm²，保留PRE密电源/低层I/O、当前电路和层级复用。来源判断仅移动四大块不足以减半，主要瓶颈为SLICER_EN三列长阵列与DRV长条，仍在查内部空隙；没有新候选面积/DRC/LVS/PEX或正式压缩交付。
- 用户[横平竖直参考图](attachments/362_codex-clipboard-24380447-89d4-4d19-aa9c-277f77cd4ffd.png)明确CHIPLET_HD/TX_ALL_TOP_REDUN/layout，要求查数字横/竖用层并写skill。来源从OA的net/LPP核验而非颜色猜：水平主干M4/M6、垂直M5、局部接入M1–M3；控制总线有M4/M6交替。M4水平12043.985/局部竖3.640 µm、M5竖5302.165、M6横5866.255仅是已标注信号可识别线段统计，非全部网络长度或RC。
- [数字方向专题](digital-routing-directions.md)已由来源直接写入并格式验证，报告参考库未改；本同步保留专题字节与原索引/规则入口，再补归档出处。当前信号≤M5未被用户明确撤销，适配默认M4横/M5竖，电源仍M6横/M7竖；参考含M6信号不自动成为本工程许可。局部短接可反方向，低层能直接接入时不强制升层；测得0.200 µm线宽、31.215/223.555 µm示例跨度不是固定工艺要求。
- 用户又要求学习CODE_BUFF_RX并按自己的TX TOP当前原理图生成版图，随后明确“先做压缩面积，再做code buFF”。该次优先顺序覆盖并行起做后者的理解；CODE_BUFF_RX/TX TOP仍是后续待做，准确目标原图/接口须届时核实，不能凭简写选择另一个cell，也不能标成已学完/已生成。
- 来源inProgress，11消息（4用户7助手）、8文件引用、1用户图，1补页；同步未代执行压缩或新TOP任务。[P70完整来源](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0)

## S76：最新MC重放时序失衡诊断完成，控制码变化不能算纯失配

- 用户要求看USB_TX_HW/TEST_TX_RX_ALL_TOP_lvt最新仿真是否失配很大，并称选了MC最大点。[用户TB图](attachments/363_codex-clipboard-7bf503c8-92b2-4ab7-a83b-587d9489de4e.png)、[完整诊断](source-docs/364_最新蒙卡诊断.txt)。来源问按CTLE时间差、四相占空比还是眼宽排序，未收到该问答确认；后续以实际已有MC数据核范围，不能把选项当用户指定指标。
- Interactive.122起初约15/30 ns，后完成。与121同重放Stat_seq_3_params；固定0.45 V、24–26 ns各9完整周期、约200 ps周期，理想高50 ps。122 CK0–3高宽39.2/58.8/39.5/60.4 ps，极差21.2 ps不是随机抖动sigma；相邻上升间隔39.527/59.641/40.226/60.605 ps，单槽偏离50 ps约±10.6 ps，即20 Gb/s下约21% UI。
- 同保存表达式L<1>眼宽43.537→38.971 ps；ctle_out2从10 ns/0 V阈值32.071→23.801 ps，少25.8%、余0.476UI；独立10–29.9 ns零交叉按50 ps折叠得32.187→23.947 ps。有限记录水平眼开口，不代表BER/高置信度抖动外推。
- 121→122除时间戳只改bit3驱动DCC_EN高→低（源V365→V371），DCC_ENB3一直低（V361）；EN/ENB由1/0→0/0，PI_8bit_ulvt*2该支路保P上拉、关N下拉，总体4上拉/3下拉使能。若独立调P/N做DCC，0/0不能仅凭互补命名判连错；实测此方向更差。net0119高电平55.494→59.188 ps；QEC后net0118/net057约39.34%/60.85%，按报告具体节点及测量口径记录，不与四相25%理想占空比混同。
- MonteCarlo.0完成50点，第3点是L<1>/ctle_out2当批最小眼宽；MonteCarlo.1只完成11/50点、其余取消，第3仍是L<1>最小/占空比极端，但ctle_out2最小为第11。不同批次/控制配置不直接合并，单一点不能给整体良率/几sigma。须同版同控制码nominal/sample3才量纯失配增量。
- ADE 15 ns auto阈值的21.170/30.429/21.644/31.162%不同于固定阈值稳态高宽/周期，不能混数。ctle_out3、eq_out3和部分I142节点不存在的旧表达式剔除；70条仿真warning未逐项审计。没有改控制码/原图/ADE、未启动新仿真；调整方案只是建议，无优化或新后仿签核。
- completed，9消息（1用户8助手）、2文件引用、1用户图/1报告，无补页。[S76完整来源](archive/sst-predrv-ffe.md#s76--01a23c11-bf03-7d91-b27f-a22e60659995)

## S77：TX后仿旧提取端口错配已修复，保留初始排查及后续结果

- 用户要求修复[报错图](attachments/365_codex-clipboard-2371c11b-a8b9-4b22-9675-e253b3b52afb.png)，[TB标题](attachments/366_codex-clipboard-f547f39a-994e-41b1-93f4-802996e7de80.png)为USB_TX_HW/TEST_FFE_PREDRV_DRV_POSTSIM。截图SFE-46：I83实例传194端，所调用TX_FFE_PRE_DRV_SST定义最多130；上方重复scalefactor的SFE-1131是warning，不能当此fatal的根因。
- 来源最新msg_00e14e73e070ffb1016b11832ddfb887d0ab4d9311d1101be9只确认部分根因：TB绑定calibre仍是12月1日旧提取，当前原图新增slicer使能接口。正在核缺失端口和新版提取，不能只删多余端口掩盖错配；尚无重提/改绑定/重建网表/加载成功或性能运行的完成证据。
- P69本轮正式物理原图报告200标量口，而报错实例194/定义130来自该失败网表，两者是不同对象/时点口径；不能猜6端差因由或写成当前接口已全对齐。P69明确未重提calibre的限制仍有效，S77后续修复需要独立证据。
- inProgress，4消息（1用户3助手）、2文件引用、2用户图，无补页；同步只记录，不操作TB、PDK或版图。[S77完整来源](archive/sst-predrv-ffe.md#s77--01a23c64-244d-7902-9b78-981de7230829)

### P70后续候选进度（2026-12-04约01:02快照）

- 无新增用户要求，仍执行四模块整体4167.04→≤2083.52 µm²目标，PRE密电源保持，CODE_BUFF_RX/TX TOP后置。来源反复明确**整体尚未减半**；局部面积和通过状态不能替代完整父级。
- PRE_DRV2改为五排的候选约28.5×10.1 µm、较原PRE少约25%，最初LVS通过而DRC待修，后续报告LVS/ERC/几何DRC通过、保留两提示。仅是候选子模块，不是整个TOP减少25%或正式写回完成。
- SLICER_EN以256 TG层级复用、行交替翻转共享guard。198口几何图连通/无短后，原生LVS/ERC通过但仍有重复via相碰、小金属台阶及电源带间距；后来发现两处生成端口金属碰bias pin并修，才报告该紧凑候选LVS/几何DRC通过。更后面的三列融合23条整体MPP试排仍有拥挤布线待验，不能将前一候选检查外推到这一新版本。
- FFE核心更窄的折叠候选报告LVS通过/几何DRC0、两提示；不等于完整带外围FFE已验，最后仍称FFE/DRV有局部连接/间距待修。最后msg_0accd721467924a2016b11a0909f7c87d0a9fb7fbc5673c208确认PRE/EN有已验候选、整个目标未达成。
- DRV的原192器件/过孔阵列保持。较早候选对称收回P+/P−两条M9在via外约2.8 µm多余引线，来源报告该候选验证完成且LVS/ERC/几何DRC通过、局部DRV面积约少13%；M9最小面积要求使引出改为较短较宽，非随意裁细。此不是整块减半或寄生优化证明。后续输出进一步内收的另一候选会缩窄两处局部VDDQ通道，供电代价仍待评估、未用于正式版，不当作用户允许削弱供电或IR/EM已过。
- [实例占用分析图](attachments/367_instance_map.png)分别显示PRE/FFE/EN/DRV实例bbox，不能证明当前五排/23MPP候选实际连通或签核。同一本地路径被三次imageView引用，只复制本次可读文件/哈希为一份快照，不声称恢复三次历史字节。
- 仍inProgress，27消息（4用户23助手）、54文件/3图引用；本次新增16助手消息/49引用、1图，5补页读全。未正式压缩父级交付/新总外框达标/压缩候选PEX/性能/IR/EM，也未开始CODE_BUFF成果。[P70完整来源](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0)

### S77最终修复（2026-12-04约01:02快照）

- [完整修复报告](source-docs/368_修复结果.txt)和最终答复取代此前待排查状态。对象USB_TX_HW/TEST_FFE_PREDRV_DRV_POSTSIM/adexl，config底层schematic2，I83调用TX_FFE_PRE_DRV_SST/calibre；旧12月1日提取与当前slicer_en使能总线、AZ、L<1>/L<4>等接口混用生成194/130错误。当前原理图/symbol/正式layout接口核为200标量口，TB原接线已在。
- 从当前正式layout_LVS和schematic重导、LVS CORRECT、PEX；私有库导入不注册主cds.lib，CalibreView 0WARNING/0ERROR。备份后更新正式calibre为**200标量口、305603实例**；这是提取view总实例数，不能当物理MOS数量，报告未给R/C分项总数不自行填补。
- 未改原图接线、symbol、几何、器件参数、顶层CDF、config或全局cds.lib，受保护文件SHA256一致；未动ADE工艺角/模型/历史结果，未删电路或view。本轮**没有重新运行DRC**，不把P69历史几何通过冒充S77新DRC。
- 使用原TB/config重新生成网表0错误/0网表告警；I83实参和子电路声明均200端，逐序对应。此后续证据解决P69正式200口与初始失败194/130的版本错配，不能靠删实参或删功能端口凑数。
- 按原Interactive.167模型/参数/温度，SS −20°C/0.855 V、TT40°C/0.900 V、FF105°C/0.945 V分别做**1 ps启动验证**，各退出0/Spectre0errors，覆盖模型读取、层次展开、DC初始化和短瞬态。不是完整10 ns/眼图/时序/性能或MC签核，也不覆盖P70仍在变化的压缩候选。
- 每角仍27非致命warning，包括scalefactor、未用支路、S参数文件DC外推/连续性、器件SOA提示，未屏蔽/改设置。Calibre导入0/0、网表0/0不等于所有运行零warning。
- 来源告知后续ADE选择Netlist and Run产生新运行，不复用旧失败网表；历史Interactive.167错误记录保留。此为来源交付使用说明，不是本同步代启动完整仿真的任务。
- S77 completed，9消息（1用户8助手）、7文件引用；本次补5助手消息/5引用、1报告，1补页。无新增用户规则或工程操作授权。[S77完整来源](archive/sst-predrv-ffe.md#s77--01a23c64-244d-7902-9b78-981de7230829)

### P70后续：真实独立cut补齐后的候选检查，完整TOP仍未完成（2026-12-04约03:05快照）

- 本次新增21条助手过程消息，没有新增用户教学或目标变更。四模块整个bbox仍以4167.04→≤2083.52 µm²为目标，PRE密电源保留；CODE_BUFF_RX/TX TOP继续后置。来源仍inProgress，**没有最终总面积、至少减半达标或正式压缩父级交付回执**。
- 版本顺序：较早FFE、DRV、三列EN候选均曾报告LVS/几何DRC通过，但拼接仍达不到减半；随后进一步把EN改为更窄两列、FFE/PRE继续紧排。这些变化不继承旧三列EN或旧FFE的全部验证结论。
- FFE核心曾试排12.66×20.4 µm并通过LVS；PRE的33单元改排10行且密供电保持。数字只描述这次来源候选，不替换既有正式版面积，也不是固定行数或全工程设计准则。PRE先有阱间距/拼接边缘DRC，FFE/PRE后续一版报告LVS/几何DRC0、保留两工艺提示；仍须记录后来的补孔和外围改版。
- 窄FFE发现SD<0>误连DVDD，来源暂停采用该候选；问题定位为顶层端口引出重叠子单元已有金属/孔，以及时钟连接间隙。另有时钟M5过孔落点碰到子单元内部另一M5，来源调整落点并把一处条孔改双独立cut后重验。不能因先前“核心通过”忽略父级pin、跨层落点和下层实例的实际异网几何。
- DRV输出内收候选先通过LVS，仍待电源落点间距和冗余孔核查；其两处VDDQ通道变窄的供电代价继续保留。后续只把左侧Z控制/数据输入的多余引出收回现有走线上，不移动器件/电源，来源报告LVS正确/ERC0/几何DRC通过、bbox宽再小约0.62 µm。该局部宽度不是整体面积降幅，亦无PEX/IR/EM收益证据。
- 实际孔形复查发现路由器在部分金属落点用了长条孔，**DRC/LVS通过仍不满足用户既有“两颗独立cut”要求**。来源因此调整路由配置及连线，再核真实孔形；这重申原规则，没有用户放宽孔数例外。
- 来源找到FFE核心现成的LATCH_3STATE_lvt8/layout_REDUNDANT，报告器件位置/端口与当前版本一致后复用，并补DRV少量单孔。它是本轮限定对象的复用证据，不把该master登记为所有FFE默认替换，也不外推全库验证。
- 最新已验范围：PRE、DRV、FFE核心的多孔检查达到双独立cut、连接正确，补孔引起的局部端头/间距随后修复并报告几何DRC/LVS通过。两列EN则先经拥堵短路修正后LVS通过，最后来源报告多孔核查也满足要求，**仍有金属间距待修**；FFE外层布线仍在收尾。原有两工艺提示未见取消，不称全零告警。
- msg_0accd721467924a2016b11bc0b5e9087d0b3300d6413c4f5a2报告PRE/DRV/FFE核心补孔后的局部通过；最后msg_0accd721467924a2016b11bcb9a83087d0bce4934666caaa16进一步报告使能阵列LVS通过、全层级无单孔/条孔，但局部间距待修，FFE整层重布仍拥塞、局部换孔方案仍在检查。不能写成当前完整FFE、EN几何DRC、TOP或性能已通过。未见压缩候选新PEX/calibre、完整性能或IR/EM，S77正式旧几何的200口提取仍不覆盖这些新候选。
- 当前P70共48消息（4用户44助手）、126文件/3图引用；本次21助手/72文件引用，11轮内补页读全，无新增可复制图/报告。既有图367仍是历史实例分析快照，不用其证明最新排布。SST元数据与上次一致、S77已completed，本次不重复读正文、不改变其检查点。[P70完整来源](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0)

### P70放置达到约50.1%，完整信号与正式交付仍待验证（2026-12-04约05:09快照）

- 本次新增24条助手进展，无新增用户要求。既有4167.04→≤2083.52 µm²、先面积后CODE_BUFF的顺序保持。来源给出**33.99×61.16 µm＝约2078.83 µm²，放置面积减少约50.1%**，并强调余量很小；这取代之前“尚无符合目标的放置尺寸”，但**不代表完整布线后面积、LVS/DRC及正式交付完成**。
- 子模块阶段：PRE、DRV、FFE核心、使能阵列先报告LVS/几何DRC/全层级双孔通过，FFE外层随后也LVS正确/几何DRC0；“五个子模块”包含拆分的验证对象，源同时确认父级仍调用四个原模块，不把五个独立检查对象误记为顶层实例变成五个。后面修改的EN版本需要按新范围重验。
- 顶层器件放置加供电一版报告几何DRC通过、四电源域各自连通、无层间单孔/条孔；拼接早期的电源边界间距和冗余孔曾需要补修。PRE原宽干线及密M6/M7保留。这个通过范围不包含尚未完成的全部顶层信号，也不证明IR/EM。
- [新增图369](attachments/369_TOP_overview.png)标题明确是“Placement + power trial”，并标记“signals pending”；左上PRE_DRV2、左下FFE、中间EN、右侧SST_DRV。图的33.99×61.16外框是该放置/供电快照，不能拿截图证明最终连通、正式版或后续移位的全部几何。
- 顶层首次布线由于子模块接入点过窄而绕远，来源纳入实际连通的现有金属接入；随后EN→DRV低层落点仍碰模块内部异网，128条Z控制线未全过。把接入全限制到最高信号层未解决拥堵，重新开放现有M3/M4；试M3竖、M4横、M5竖以补竖向通道，保持信号≤M5。这是限定候选试验，不替代用户既有方向准则或授权M6信号。
- EN局部供电占用M4横通道，来源改接M3以让出朝DRV的bias接入。该固定器件/供电部分报告无物理短接、几何DRC0；6704颗金属层间cut的检查无单孔落点/条形孔。数字只计这个固定EN范围，不当作完整TOP孔数，更不继承到还在重布的信号部分。
- 路由器会自动放大内部I/O金属并挤占TG引脚附近空间，来源改变布线输入、沿现有金属接入，明确正式版保留全部端口及原图连接。不能把内部路由端口处理误写为用户允许删电气接口。
- 后续进一步在保持总框和左右模块位置下，把EN上下两组器件对称移近DRV对应引脚；平均纵向错位从约1.80降到0.54 µm仅是接入口几何估计，**非实际线长、R/C或时序改善结果**。这版EN器件、guard和局部供电几何DRC通过；集成同电位金属窄缝补齐并加孔后，最新报告四电源域各自连通、互不短接，框仍33.99×61.16。
- 最后msg_0accd721467924a2016b11da627a2487d0aae5b4246c262ec4说明EN控制线和长AZ bias仍有冲突，正先整理AZ主干/接入再布余下控制线。**没有完整新EN/完整TOP LVS/DRC最终通过、正式压缩版写回、新PEX/calibre、性能或IR/EM回执**，CODE_BUFF未完成。旧子块通过及S77旧正式几何提取均不覆盖新候选。
- 来源说最新原图与压缩基准一致，父级仍四模块层级复用；FFE/PRE_DRV2随顶层更新属于拟交付安排，DRV/EN旧版本还被其他组合引用，应保留这些依赖。此非已经写回，也不是本知识同步执行覆盖/替换的授权。
- P70仍inProgress，共72消息（4用户68助手）、193文件/4图引用。本次新增24助手、67文件引用及1图引用，17轮内补页读全，新增1图快照。SST元数据完全未变，S77已完成，跳过正文且检查点保持。[P70完整来源](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0)

### P70完整布线候选达到50.11%，原生同步与正式保存待完成（2026-12-04约07:05快照）

- 本次28条新增助手进展，没有新增用户教学。来源由“仅放置/供电达到面积目标”推进为**完整布线候选33.99×61.16 µm、2078.83 µm²，较4167.04 µm²减少50.11%**。最后仍inProgress，原生同步后的复验及正式保存待完成；CODE_BUFF_RX/TX TOP仍后置，无新PEX/calibre、性能或IR/EM结果。
- EN/ENB共64根控制线需贯通上下半，狭窄EN列拥塞；来源尝试DRV区域上方空闲信号金属通道并避开高速线，保持器件/供电/整体框。布线冲突先收敛到5组，工具报告17项；这些不同统计口径不当作同一次DRC数。EN实际198端口全连无短后才进入原生检查，LVS通过/ERC0；局部DRC从14→5→1处M3多余线端，最后该EN版本LVS/ERC/几何DRC通过，**保留两工艺提示**。
- 拼回四模块新增4处供电落孔靠近EN信号。来源保持四电源域、PRE密供电，把过宽M5落孔金属处理为分开的双孔落点并保连通；宽M6压原有落孔会触发更严格孔数/间距，改为微移顶层电源横线、保线宽/多孔。供电边界最后两处M6间距修后，器件加电源几何无违规，才推进全部信号。
- 一次拼接候选全层级检查报告**52242颗cut、15502落点，无单孔**。计数绑定该中间版，不能当最后本轮所有修补后的精确总数；最新末条仅再报告全层级检查通过、无单孔金属连接，没有更新最终cut总数。
- 顶层接入口仅开放边界附近、已核实同网的现有金属；尝试把EN→DRV转层落点移出密集接口。127根找到无碰撞短路径仍缺1根时不能当128根完成；随后128根和高速数据线合并，实际图连接检查无短接/漏接/断开端口，完整布线外框保持原候选尺寸。
- 完整TOP随后报告LVS通过/ERC0，而几何DRC仍两百多→约60处。后续只修接口小转角、线端和via包围，保持器件/已验子块/密供电；纯缩线可能破坏via包围，源选择局部落点加宽、复查双孔，未把整条信号加宽，也未声称测得CC下降。拥挤M4局部尝试更短低层连接，DRC先降至三个接入位置共10处。
- 最后msg_0accd721467924a2016b11f57bb36487d0878bf9f343a9dd54报告**完整布线几何DRC0、全层级无单孔、面积2078.83 µm²/−50.11%**，随后计划“把验证过的连接同步到原生版图，再复核LVS/DRC，随后保存正式版”。完整TOP的LVS/ERC0是先前候选结果；不能把它直接说成最后原生同步后LVS也已通过、正式版保存/重开已经完成。无完整后仿和供电可靠性证据，旧S77提取仍不覆盖新候选。
- 图370为较早“Placement + power trial / signals pending”拼接快照，虽EN布线更多，仍不是最终完整信号图；图371–373为局部M3/M4/M5线端/落点的诊断绘图，不能由颜色/外观推导具体PDK规则阈值或最终签核。[图370](attachments/370_TOP_overview.png)、[neck12](attachments/371_neck12.png)、[neck34](attachments/372_neck34.png)、[neck2](attachments/373_neck2.png)。
- P70共100消息（4用户96助手）、247文件/8图引用。本次新增28助手/54文件及4图引用，23轮内补页读全，4图已存哈希快照。SST元数据不变且尾轮S77完成，直接跳过、检查点保持；来源任务仍只归档，不代做原生保存/EDA/清理。[P70完整来源](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0)

### P70正式压缩版与新calibre已交付；CODE_BUFF范围待答复（2026-12-04约09:05快照）

- [完整正式报告](source-docs/376_RESULT_20261204.txt)补齐上次“原生同步/正式保存待完成”的回执。USB_TX_HW/TX_FFE_PRE_DRV_SST/layout_LVS与calibre均已更新，**完整连接后原生框33.99×61.16=2078.8284 µm²，相对65.11×64=4167.04减少50.1126%**，不是放置或空白面积。P70轮状态completed、聊天idle，只表示本轮答复已结束；面积交付完成，CODE_BUFF后续未完成。
- 子单元4_tap_FFE_FIR、4_tap_FIR_quater_rate_lvt_w_cp_bk0923、PRE_DRV2、slicer_en、SST_DRV_POST_SIM均归回各自layout_LVS，父级仍四个直接实例层级调用。五个归回cell包含FFE层级，不等于父级五个直接实例。当前原图、器件参数、原INV192保持，PRE密供电及四电源域隔离保留。
- 原生检查通过后，正式脚本曾因括号错误停在加载阶段；随后修复完成。另发现父配置误绑非直属子单元、Calibre引用服务器旧路径，均在最终交付前纠正。4个顶层实例/200标量口重新绑定，绑定前后3223项父几何一致；正式topformal01 LVS CORRECT/ERC0/几何DRC0、两原工艺提示。与提取来源topnative02的245502个展开多边形及标签指纹相同，不能把过程异常误记为最终仍失败。
- 最终完整层级**52840独立cut、15801落点，无单cut金属落点/非方形cut**，取代上一中间候选52242/15502统计。原生完整图374和正式完整图375各存来源快照；通过结论依正式报告，非仅靠截图。[原生图](attachments/374_TOP_overview.png)、[正式图](attachments/375_TOP_overview.png)。
- 全新PEX导入正式calibre：**6340物理器件＋210229寄生R＋113348寄生C＝329917总实例**，R/C合计323577；不是把329917当MOS数量。136个已展开物理电阻误继承multi=2，在提取视图纠正为1，物理版图/原图未改；逐项端点、模型、尺寸、倍乘及全部R/C连接和值核对通过。此是特定导入错误修正，不是允许把所有原图m=2改1。
- 原TEST_FFE_PREDRV_DRV_POSTSIM/config重新网表，I83和定义均200端且顺序与原接线映射一致，网表0错误/0警告；正式TB实际DUT再次全RC/物理参数核对PASS。CalibreView导入0/0，但xRC pdb45warning/0error、formatter22warning/0error；原ADE-5014旧CoWoS_v3选择项、TB编辑锁提示及LCE-2066环境消息仍保留，未删锁/改公共PDK。**本轮未报告新三角1 ps启动或完整瞬态，不能沿用S77旧版启动结果作为新版验证**。
- 静态coupled RC同原图对照：四AZ bias互连总C降约18.1%–20.5%，L<1>/L<4>总C约降1.5%；但FFE→PRE的SD<0:3>总C由4.53–5.50 fF增到8.17–10.11 fF（+48.7%–123.1%），等端点电流诊断R增7.1%–38.6%。SD_OUT四路总C增5.4%–16.1%、诊断R增46.3%–90.2%；SDB_OUT前三路C/R降，第3路C+4.0%、R+25.6%。降面积不能称全面寄生/时序改善。
- R是显式互连网络等端点电流等效值，非驱动Ron或实测边沿；CC含对电源与其他导体耦合，总C不含MOS模型内部C。未完整性能瞬态/峰值IR/EM。报告所列详细原始JSON路径保留为来源引用，未据此批量复制设计/提取数据库。
- 本轮未删除任何中间view或其他电路，publish02/before.tar.gz、publish_bind03/before_config.tar.gz、calibre_publish/calibre_before.tar.gz备份保持；不得沿用P69旧25项删除许可清本轮新视图。
- CODE_BUFF实际参考为**DATA_PREDICT/CODE_BUFFER_RX**，按接收模块分组的两级INV缓冲，共13子模块。来源认定当前较新USB_TX_HW/TX_TOP_HW_backbk_20261129/schematic仍是**30位EN_slicers**，不能把刚交付组合的32位接口直接套上。都是当次读取结果，未来实施仍重读原图/接口。
- 来源询问“单独控制缓冲阵列，还是完整TX TOP版图”，尚无用户选项答复；参考分组方式是源助手拟采用方案，不是新增用户准则或已画好。当前同步不代答、不发消息、不执行CODE_BUFF。[P70完整来源](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0)
- P70本次补14助手消息/23文件及2图引用，累计114消息（4用户110助手）、270文件/10图引用，25补页；新增2图及报告376。

### P71 / S78维护提醒回执，不形成新教学

- P71、S78各仅有1条可见助手回执，均completed，承诺下次重读最新skill且提醒不触发修改/重复验证；P71另明确等待CODE_BUFF范围确认。来源条目带send_message_to_thread维护事件，本次只归档可见回执，不保存工具日志/内部推理，也不将其当成人类新增准则/操作授权。
- S77上次完整尾部复读1补页，原9消息未改，无新工程结果。两来源本次共新增16助手消息、0用户消息、2维护回执轮次；累计149轮/2233可见消息。[P71](archive/pad-ota-digital.md#p71--01a23e92-0448-7c03-b158-800080767ad2)、[S78](archive/sst-predrv-ffe.md#s78--01a23e91-b785-7062-9887-c9703b0538d1)。

## S79历史13:14快照：当前ADE仍生成194端调用；后续修复完成见下

- 用户01a23f67-edb8-7852-81a8-4df2db83b74e附新错误图并说“还有问题”。这是一项针对既有TB问题的继续修复请求，没有新的通用版图准则；当前知识同步只记录，不操作会话或服务器。
- [原始错误截图](attachments/377_codex-clipboard-63632afa-37bb-4a31-a023-ed241cc3edda.png)对应TEST_FFE_PREDRV_DRV_POSTSIM/adexl的Interactive.168；Spectre层次展开SFE-45提示TX_FFE_PRE_DRV_SST至少需200端、I83只有194端，截图显示1error/7warnings及提前终止。它不同于S77最初的194/130旧提取错配：本次200端定义已经生效，不能重复把原因只归于旧130端calibre或scalefactor提示。
- 来源初步核查当前ADE生成的I83调用缺少4个AZ与L<1>/L<4>共6端，使能总线端口顺序也仍旧。端口数量相同仍需检查顺序，不能通过删定义端口或随便补6个实参凑数。
- 来源明确上次独立进程验证通过没有覆盖这个已打开ADE会话的状态，计划直接核对/刷新当前会话，再从它生成网表验证。**截至2026-12-04约13:14尚无刷新成功、当前会话网表通过或Spectre启动修复回执**，S79为inProgress。不把拟执行步骤写成已经完成，也不重跑EDA。
- P70正式物理/PEX交付和独立TB核验的历史证据保留；此新故障限定当前打开的ADE会话，不据此撤销其面积/几何验证，也不能继续宣称当前会话已无端口问题。CODE_BUFF范围仍待原聊天答复。
- S79共3可见消息（1用户2助手）、1文件引用，1用户截图已存；无轮内游标或截断。PAD元数据更新时间有变，但复读P71最新完成尾轮后内容逐条相同，无新消息；仅记录本次观察时间水位，不重复学习维护回执。[S79完整来源](archive/sst-predrv-ffe.md#s79--01a23f67-ed3c-7143-899c-b8cd9bd591a3)

## P72/P73：VCDL原位修尺寸及无guard核心交付

- 用户要求按当前原图修 `USB_TX_HW/VCDL_ONLY_P_lvt4_bk1201/layout_LVS`、不要改布局。来源重读M10/M11/M12尺寸为1/1.62/0.42 µm，按实际单指/总宽及指数量修正；这些值不是全局尺寸标准。原版几何DRC通过而LVS尺寸失配，证明旧几何通过不能代替当前原图核验。
- 更新保持坐标、方向、相对排布及包围框；13指MOS/6网络/5端口匹配，补PMET局部衔接后，正式layout_LVS的LVS CORRECT、ERC0、几何DRC0，保留两条工艺提示。5个金属落点双cut；备份保留。**本轮未重提calibre，已有calibre仍旧版**。[P72](archive/pad-ota-digital.md#p72--01a23f89-d2aa-7813-8709-18ce8a60656c)、[用户图](attachments/378_codex-clipboard-1d9d2548-6abb-48b2-84b3-7a7590c1c382.png)。
- P73明确“layout也改掉，去了guardring，方便调用”。来源发现旧layout本为无guard旧核心且电源引出不全，更新器件/信号并补齐VDD/VSS的M1引脚，5个M1口完整；器件摆放/信号线保持。正式layout保存，带guard的layout_LVS及备份保留。
- 裸核心在**带上层外部guard的验证上下文**通过LVS/几何DRC/ERC0；调用时父级提供阱/衬底接触。不称无guard核心独立签核或整个父芯片已验；没有新PEX/性能。[P73](archive/pad-ota-digital.md#p73--01a23fac-7c22-79c0-aba8-4e009e457372)。P72为8消息（1用户7助手），P73为5消息（1用户4助手），均completed，无轮内补页。

## P74/P75：固定14级CP时钟链完成，正式提取及指定中间态清理

- P74用户明确固定MOS摆放、压低时钟与VIBIAS寄生C/R，参考PAM3_TAPE_LAYOUT/CK_TR_BRANCH_RX/layout，过DRC/LVS后提calibre。来源核目标USB_TX_HW/CP_CLK_LINE_POSTSIM/layout；14级VCDL竖排未连级间线/顶层口，原图公共VBIAS对应顶层**CVSS_CP**，与CVSS独立。拼写映射来自源读取/交付报告，不据相似名字擅合网。[请求](archive/pad-ota-digital.md#p74--01a23fe5-b872-7303-83cf-b3eb7c26abb8)、[参考库图](attachments/380_codex-clipboard-aa888883-2477-4aad-b6ea-35ae71def455.png)。
- 工作副本偏置接入口短距左移以避开子单元net012；只变接线、必要实例命名/绑定，14实例坐标/方向/master保持，未改共享子单元或原图。参考M5竖/M4横不能机械套单列串联，比较两种完整布线候选后选择**M3相邻级直连**，CVSS_CP用独立M5干线，供电M6横/M7竖。
- 2724项完整工艺DRC几何违规0、保留IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1与DIODMY_L:WARNING；LVS CORRECT，5口32网、182指合并42MOS匹配，ERC35项/0。全层次756独立方cut、350落点，单孔/非方孔0；poly→M1仍按原PCell，不把182物理器件与42合并MOS或14子实例混计。
- 典型角xRC0error/formatter16提示，CalibreView导入0warning/0error。正式calibre **182物理＋4508R＋1741C＝6431实例**，独立Spectre逐项核类型/端序/参数/全部RC边和值PASS。正式layout已写回并绑定14实例5口，绑定前后663条几何/连接记录一致，原图/子单元基线哈希保持。
- 正式layout曾被活动会话447153锁定，来源自动审批拒绝会话注入后停下该操作，用户答复已关闭窗口、直接改后才核锁释放及写回；本知识同步不触碰会话、不把该历史答复当新操作授权。
- **RC比较只在两个已连接且过DRC/LVS的M3/M5候选之间**。13个级间网外部C负载合计M3=20.905608 fF、M5=21.148555 fF；互容可能两端重复计，不是全电路唯一C。M3偏置CVSS_CP的Cg6.790793＋电源耦合0.730333＋信号CC1.170769＝8.691894 fF；M5时钟方案偏置信号CC2.112716 fF。M5级间最坏点对点R比M3多16 Ω，R含栅poly接入、不含MOS沟道Ron。原版未连线，**无完整原始RC基线**，不能称相对原版降多少。
- P75用户“删除中间态”，在列明两个精确view、扫描542个USB_TX_HW版图无父引用且备份核验后，用户 `01a24018-95d5-71a2-b313-ac89eb5ef1a3` 确认只删layout_CPCLK_work/layout_CPCLK_M5。来源报告原生删除完成，仅留layout/calibre/schematic/symbol，15个保护文件哈希不变，原版和中间态备份完整；没有删除其他view/电路许可。[P75](archive/pad-ota-digital.md#p75--01a24013-6b28-78f0-bd60-cbb7595b7b5a)。
- [交付及清理报告382](source-docs/382_RESULT_20261204.txt)为本轮读取时文件快照，含P75完成清理补充；[route01局部图381](attachments/381_route01_detail.png)是中间过程图，不作正式签核证据。未时钟瞬态、占空比、抖动或PVT性能验证。P74共16消息（2用户14助手）、11文件/1图引用，1补页；P75共7消息（2用户5助手）、5文件引用，均completed。

## S79：用户亲自重建缓存后当前ADE端口错误已消除

- 后续确认当前会话schematic/CDF本已200端，194调用留在增量网表缓存。源曾询问能否突破home写入范围，仅备份重建/data/SIM/jianghaoyuan/USB_TX_HW/TEST_FFE_PREDRV_DRV_POSTSIM缓存；用户 `01a23f80-5c16-7ac2-8da9-0afaf52d6f5f` 回答“**我自己重新生成，已经完成了**”。这说明用户自己操作，**不是允许助手写/data的肯定答复**，不更改既有服务器边界。
- 来源随后读取实际ADE **Interactive.169**：三个角均200/200，逐个连接/端序正确；均进入瞬态，读取时约0.8 ns/10 ns、未发现ERROR。最后消息 `msg_00e14e73e070ffb1016b1250423f0c87d0b32ed65cf351b855` 明确端口故障消除，完整性能尚未检查。不能把8%进度写作完成10 ns或全面电气签核，也不把“计划启动检查”当另一独立启动仿真已经跑完。
- S79现completed、8消息（2用户6助手）、4文件引用；相对旧快照增加1用户4助手/3文件引用，没有新报告或截图。[S79完整来源](archive/sst-predrv-ffe.md#s79--01a23f67-ed3c-7143-899c-b8cd9bd591a3)。前13:14历史状态保留，P70几何/PEX交付不撤销。

## S80：高速寄生优先及20 Gb/s边沿优化，私有候选未完成

以下是19:26历史快照；后续完整物理/PEX及有限TT结果见下一节，未达目标和正式版未覆盖的边界仍保留。

- 用户先要求优化DRV前慢边沿寄生并解释哪里出现瓶颈，供其判断是否加驱动；再明确**20 Gb/s、上升/下降沿均≤12 ps**。随后按草图要求FFE左/PRE_DRV中/DRV右、长条guard到图示边缘0.15–0.20 µm，可增面积、对称后排；最后明确高速寄生首要、低于1G再优先对称、INV8这种小驱动电容必须小。4条真实用户消息逐条归档；来源多次助手“写入skill”回执不作为新增教学。
- 这些规则早已直接写入user-rules/INDEX/high-speed，本轮先核3个并发文件并以当前字节作基线，仅补原消息出处/当前状态；high-speed.md保持原直接写入内容。用户阈值按实际信号速率及边沿解释，**10%–90%本地供电/DRV实际接收栅端**是源助手本次测量定义，不提升为全局用户测量口径。驱动尺寸/原图保持，是否加驱动仍待依据与用户决定。[用户草图](attachments/386_codex-clipboard-dbe7874a-df5b-494c-9069-24a56cbfd9bc.png)、[guard间隙图](attachments/385_codex-clipboard-a365d4e8-fc76-4534-a853-5118a89ee7bc.png)。
- 旧提取诊断SD_OUT<3>/SDB_OUT<3>互连R约412/204 Ω，不含MOS导通R。TT 2–4 ns内SD_OUT<1>源端约9 ps而DRV栅端约33–38 ps，SD_OUT<3>约8–10→34–36 ps；SS最慢接收栅端约38 ps而源端9–10 ps，另有源端本身13–15 ps。不能将所有慢边沿直接归因小驱动。旧FFE→PRE输入边沿约25–42 ps；图384显示绕到顶边后折返及长50 nm低层线，数字属于各自测量位置/版本。
- PRE最初统一压行距1.90→1.45 µm试验遇TG/INV边缘余量不同，后按实际非相连M1与阱/注入层调整，33子实例保持，某候选高度19.6→约17.15 µm。物理连接图无短不等于Calibre LVS通过：整TOP首轮仍发现Z_DOWN-<18>/Z_PULL+<2>短接及单孔/条孔，后改近处同网金属接入并补供电/双方cut。
- 不统一加宽：FFE的SD<1:3>末级小INV、SD<0>经TG，不可当同驱动能力；FFE→PRE控制C/CC，PRE→DRV兼顾R/C。一次中间版本15731金属落点全双独立方cut，后续版本只有通过回执、没有新的精确总数，不沿用旧数填充最新统计。
- 前几版完整TOP LVS/ERC/几何DRC通过，两工艺提示；面积约3208 µm²是当时横向候选，非最新最终面积。第一轮SD互连C降61%–76%，但SDB_OUT多路R/C上升，原因是绕到全块底部再折回的U形线；图387对应这个已发现问题的中间候选。不能仅报告正相/SD下降而遗漏反相恶化，也不能把私有候选当已交付正式版。
- 改为靠近中部的同网真实导体接入、窄入口合法双孔、长段按异网间距局部加宽，反复修直角台阶/线端/包围。第二轮SD互连C约降61%–77%，四SD_OUT的R/C均降，**SDB_OUT<0>/<2>仍比原版差**；继续修长50 nm细线和同网冗余回路。高层加宽可能迫使绕远，按实际R/C及栅端波形比较，不以“层更高/线更宽”推断改善。
- 前一候选TT后仿无仿真器错误，SD_OUT<1>栅端约33–38→22–24 ps，**仍不达12 ps**；SD<1>/SD<3>在FFE输出本身仍16–17 ps。这些是特定前版/TT观察，不可宣称所有路径、SS/FF、最新修版或目标已验。
- 最新候选将8个PRE末级移近DRV对应输入，保留FFE→PRE已缩短的输入接口，未改原图功能/尺寸。PRE子块LVS/ERC/几何DRC通过；整层级双cut/方cut检查通过，完整TOP **LVS/ERC已通过，DRC仍修新线/过孔接合处短台阶和局部间距**。截至冻结快照最新消息 `msg_00e14e73e070ffb1016b12a1bf27bc87d095c7630d0c547e6b`，新TOP DRC、此版本新PEX/边沿复测、正式写回未完成，正式版和原图保持。[最新私有候选图388](attachments/388_relocated_preview.png)。
- S80仍inProgress，共63消息（4用户59助手）、107文件/4图引用，12轮内补页读全。新增6个独立图像快照；重复imageView引用同一candidate_SDB_OUT路径只复制读取时哈希相同的一份，不据此声称保存了过去每一图像版本。所有源工程进展是归档证据，本同步没有执行任何电路/服务器任务。[完整S80](archive/sst-predrv-ffe.md#s80--01a23fae-dedd-7570-ab5d-004077fdab62)。

## S80私有候选物理与有限TT验证完成，12 ps及部分guard目标未达

- 本次补12条助手进展，**无新用户消息/规则**；来源轮completed仅表示该轮已结束，不等于所有优化目标实现。最终对象为`USB_TX_HW/TX_FFE_PRE_DRV_SST/layout_slew_close`和`PRE_DRV2/layout_slew_close`，FFE/原SST/EN继续复用，原图、器件尺寸及正式layout_LVS/calibre未覆盖。[完整来源](archive/sst-predrv-ffe.md#s80--01a23fae-dedd-7570-ab5d-004077fdab62)、[结果报告391](source-docs/391_RESULT_20261204.txt)。
- 上次TOP局部DRC修整已收尾：本轮完整TOP LVS CORRECT、35项ERC零错误、2724项DRC几何零违规，两原工艺提示保留。完整层级**54656方cut、15925独立落点，无单cut落点**，此数取代19:26旧候选15731落点等历史计数，不把不同版本孔数相加。
- xRC零错误、formatter21项warning；CalibreView导入0warning/0error。私有提取生成Spectre后**6340物理器件、211844R、112823C、200端口**逐项连接/值/参数核对通过。提取体完整不等于正式view已覆盖，0导入告警不等于全流程无告警。
- 当前候选框50.955×62.960 µm、面积3208.1268 µm²，原正式版2078.8284 µm²；此为用户已允许的面积取舍，P70原减半成果仍只属于旧正式版。PRE核心长条guard至异网M1为0.170–0.175 µm，但新末级行仍0.295–0.320 µm，**不是全部满足0.15–0.20 µm用户目标**。工艺DRC通过不能代替用户间距要求，未见用户豁免。
- 同提取设置/原正式基线下，SD<0:3>显式互连C分别降61.10%、73.73%、76.96%、67.53%；对应诊断R降37.51%、52.52%、52.39%、50.55%。八条SD_OUT/SDB_OUT互连R/C现在全部降低，R降5.08%–70.02%、C降1.55%–26.71%。R定义为驱动端与所有接收端等分电流的线性网络诊断值；C含对地及含电源的耦合，不含MOS本征C，R不含沟道Ron，不能当实际瞬态等效R。
- 代价不能遗漏：PRE内部net0100/net090/net095/net098互连C**相对上一私有候选**增加2.170/1.515/1.188/1.094 fF，比较基线不同于上述原正式版。SST L<1>/L<4>互连C较原正式版增加约1.17%/1.02%，AZ约0.5%以内；不是所有节点均降低。
- 瓶颈向前定位至FFE `net0117→I786(INV8)`与`net0125→I244(INV8)`，各由4个TGX4汇流，显式互连C约5.623/5.171 fF，支路R约215–270/182–255 Ω（不含TG Ron）；多段50 nm窄长线。前一已测候选INV8输入已有34–44 ps慢边沿，输出16–17 ps；不能把前版波形写作最新节点复测，也不能以增加INV8尺寸保证修复。**当前仅只读诊断这两处，未重排FFE内部**。[汇流线诊断图390](attachments/390_mux_wiring.png)。
- TT验证使用原TB相同刺激/模型/200端序，只替换DUT私有提取体，瞬态0–4 ns、测量2–4 ns、采样0.2 ps，按10%–90%本地供电归一化，TG的SD<0>用标称供电。此是当前执行口径，不新增用户全局测量规则。Spectre **0error/42warnings/22notices**；全部所选输出/接收端50%过渡均有完整10–90%过渡，未通过丢弃不完整边沿美化结果。
- 同本地供电归一化口径，SD_OUT<1>原32.365/37.176 ps→**17.003/17.970 ps**；SD_OUT<3>原34.239/35.175→**13.303/14.744 ps**。这比此前口述33/38、35/36更精确，但仍超12 ps。SDB_OUT<1>接收端仍21.618/22.661 ps，其末级输出本身13.59/12.91 ps，输入负载和分布互连都需分别考虑。
- **R/C均下降不保证每路边沿改善**：SDB_OUT<0>原10.617/11.718→11.072/12.097 ps，SDB_OUT<2>原12.760/13.779→12.841/13.833 ps，均略恶化；不能以八条RC下降称全部时序改善。报告列出12个网络的选定接收端结果，SD<2>10.42/11.66 ps仅是其中一条通过，不代表所有路径达标。
- 仅当前TT短窗口和选定接收端诊断，**不是全PVT、全数据码型或全部接收栅签核**；本轮12 ps目标未通过。保留已通过物理检查的私有候选，未正式交付覆盖。[候选物理图389](attachments/389_verified_native.png)标题仍写electrical timing pending，属于图生成时状态；有限TT完成的较新证据以报告391及最终可见消息为准，不能据旧图标题否认后续复测，也不据复测消除未达标限制。
- S80累计75消息（4用户71助手）、121文件/6图引用，14轮内补页读全。新增12助手/14文件/2图引用，新增2图及1报告；旧消息逐条保持。PAD时间戳未变、此前尾轮completed，未重读全文，检查点保持；notLoaded是本轮运行时状态，不证明源内容变动。频率仍4小时，手动同步/历史频率/外部贡献/接收记录保留，本同步未操作源工程。

## P76 / S81：2026-12-05维护提醒回执，无新增用户教学

- 两条来源均为send_message_to_thread维护事件后的可见助手答复，各1条、completed；未出现新的可见用户教学。仅归档助手正文，不保存工具输出、内部推理或contextCompaction内容，不把维护提醒转为工程待办/写入授权。
- P76承诺下次操作前重读最新layout、执行高速寄生优先且不为等长增负载，说明当前清理已完成、本提醒不触发额外修改；这里的清理仍指P75已记录的两个CP时钟临时view，不是新清理行动或全工程已清理。[P76](archive/pad-ota-digital.md#p76--01a243bd-4ffb-7cb3-b5dc-1cc2e10c6917)。
- S81重述高速寄生优先、INV8严控C/CC、低于1G再优先对称。这是对S80既有用户规则的维护确认，不是新的用户认可或12 ps/guard目标达成证明。[S81](archive/sst-predrv-ffe.md#s81--01a243bd-191e-7980-be62-eea7bd8b6280)。
- P75和S80边界轮重新读取，S80补14轮内页；正文、已有产物引用和历史结果均无新增变化。本轮仅增2助手消息，0用户、0产物引用、0附件。累计157轮/2354消息，历史未达标限制和正式版未覆盖状态保持，不重跑EDA、不操作服务器或其他聊天。

## P77：CP时钟各间隔缩2.5 µm，M3宽0.25 µm；冻结时正式写回仍在进行

- 新指令针对USB_TX_HW/CP_CLK_LINE_POSTSIM/layout/calibre，只改相邻级纵向距离及级间M3宽度，其余保持。来源核服务器当前版与P74交付相同并备份；按14级、13间隔、固定最高级平移其余级，预计总高减32.5 µm，局部连接随移动、干线缩短，原图/尺寸/方向/master保持。[P77](archive/pad-ota-digital.md#p77--01a24516-689e-7951-91a5-9d50b938c7ab)、[范围图392](attachments/392_codex-clipboard-40239c84-ff6b-4229-9c32-f7deeaddb064.png)。
- 来源已报告13间隔均减2.5 µm，M3已0.25 µm；LVS/ERC通过、2724项DRC几何零违规、保留两原工艺提示。新寄生提取完成，CalibreView导入0warning/0error，器件及全部R/C数值和连接核对通过；当前可见消息未给新R/C数量，不能沿用P74的4508R/1741C。
- 冻结末消息msg_0accd721467924a2016b13bf76946487d085a8cfbf5b6f3219称无正式编辑锁，**正在写回原layout/calibre**；并无最终保存/复读完成答复、精确新bbox或新性能结果。P75两临时view已清理仍仅是旧版历史，不成为此次新临时view删除授权。
- 本轮6消息（1用户5助手）与3个compact05.py文件变更引用已归档，用户图单独快照。同步只保存来源进展；下一次复读活跃尾部，不能把后续源任务进行视为本同步应执行工作。

## S82：第二版DRV较新范围覆盖PRE与V2拼接，保主布局及对称；N—P—R候选DRC待完成

- 起初用户要求先不覆盖现有版本，按新版器件比例做DRV、少器件PRE并拼V2，寄生尽量小、复用已有模块，边沿目标12 ps、SS最差15 ps。[初始DRV图393](attachments/393_codex-clipboard-a2c902f4-4cb3-4781-b5b0-7eb1c7cd6f28.png)、[PRE图394](attachments/394_codex-clipboard-8b9ea575-5cb3-47c5-b4a7-0ad3aa9d2fb7.png)、[拼接图395](attachments/395_codex-clipboard-aece26a8-2ce4-4220-b4c1-bfc0720b4dba.png)。当前来源读取TX_FFE_PRE_DRV_SST_V2实际引用SST_DIFF_GROUPS_V2与PRE_DRV3，库里没读到用户口述SST_DRV_POSTSIM2；这些是来源核对记录，不给其他同名/近名对象操作许可。
- 来源核每slicer数据栅N/P总W为1.2/1.3 µm、控制管4.8/5.2 µm，原有版图尺寸旧；PRE从33个功能实例减至28、部分末级INV64改INV32，是用户新原图的变化而非助手获准任意改尺寸。用户澄清PRE采用“最开始的排布版本”，来源对应PRE_DRV/layout横向四路，不能沿用后来的紧凑打散排布。
- PRE曾遇6项尺寸不一致：TGX8_lvt/layout_TX_CORE单指N/P仍200/280 nm，而当前原图210/270 nm；找到正确TGX8_lvt/layout后直接复用，无需改公共子单元。数据管N/P靠近的早期slicer候选经过LVS/几何DRC；[过程图396](attachments/396_slice03_preview.png)属于早期单元，不能作为最新整DRV交付图。之后PRE_DRV3及完整DRV的旧私有候选也曾报告LVS/几何DRC通过，V2当前原图197展开端已核对，整体连接/PEX/边沿尚未完成。
- **同轮较新用户改变方向**：明确停止正在做的PRE与整体拼接，只画第二版SST_DRV；保第二张图的长条主布局，只把N/P挪近，按N—P—电阻，并再次要求对称。不是继续旧多列阵列方案，不能因旧候选已验证而忽略新版方向。[N—P—R草图397](attachments/397_codex-clipboard-1f2b6062-8a02-400f-9aa6-ad8f8a90e8ce.png)、[必须保留的大布局398](attachments/398_codex-clipboard-a884d62e-1049-449d-b92e-453557107862.png)。
- 用户随后要求拼接处实际两条共享dummy，N区整体一圈guard、P区独立一圈，dummy管和电阻由助手安排但不能过量占面积。来源按原slicer对应/行序/行距及上下镜像保留，主要调横向N/P/电阻位置，电阻仍两列交错移右；这些具体实现来自来源核查，不能另升格为所有DRV固定排布。
- 最后可见进展：当前重排版有效MOS/电阻参数未改、dummy数量未增加；新版**LVS已通过**，DRC仍有dummy栅端、guard边缘、信号转角等重复问题。早期大尺寸dummy直接贴入产生poly/注入违规，必须保尺寸而调整接入；主排布保持。较早完整DRV/PRE通过属于另一个候选，不覆盖此次N—P—R几何。[局部M1图399](attachments/399_M1_end.png)、[N边缘图400](attachments/400_N_edge.png)仅是排错证据。
- 冻结时S82仍inProgress，**新DRC未完成、无当前候选PEX/12 ps或SS15 ps结果、无正式覆盖完成**。“先不覆盖”未撤销，原S80有限TT/200端/物理计数不可转给新版197端V2；PRE/V2已经停止，不能追作未授权后续任务。当前仅DRV的范围不等于取消历史链路性能目标，但不能据此自动重启拼接。
- SSH来源曾询问并获本轮读取旧“锁相环”登录信息的授权，只保存该问答文字，不保存凭据、不读取该聊天、不借其授权连接服务器。38可见消息（7用户31助手）、32文件/3图引用，5张用户图/3过程图；5轮内补页已完整读到本次冻结上限，旧S81保持。

## P77正式交付补齐：CP时钟压缩与M3加宽完成

- 前轮“正在写回”已由最终回执更新：USB_TX_HW/CP_CLK_LINE_POSTSIM正式layout/calibre均完成，13间隔各少2.5 µm，总高少32.5 µm；级间M3宽0.25 µm，其他仅连接随平移调整。LVS/ERC及几何DRC通过、两工艺提示，端口与全部R/C核验完成，备份保留。
- 级间寄生C合计下降6.46%，信号CC反而小增0.53%，不能称所有寄生都减；未性能后仿，新R/C数量未在此可见回执给出。仅追加1助手终答，原6消息保持。[P77](archive/pad-ota-digital.md#p77--01a24516-689e-7951-91a5-9d50b938c7ab)

## P78/P79：PRE_DRV3正式横向布局及供电、局部RC优化

- P78在PAD来源明确重画PRE_DRV3为最初横向参考，重新授权此前S82停止的PRE部分；28功能实例、18标量口、16个M2信号口，四主通路及两外侧短分支靠对应末级，7真实可编辑ROD MPP共享guard。框32.155×12=385.86 µm²，guard到非连M1最小0.170 µm，供电M6横0.600/M7竖0.800 µm，信号≤M5；这些均为该版实际参数，不是所有PRE默认尺寸。[P78](archive/pad-ota-digital.md#p78--01a2452d-ab3d-7920-9cc3-7396ad7efdfa)、[报告404](source-docs/404_RESULT_20261205.txt)、[正式图403](attachments/403_PRE_DRV3_horizontal.png)。
- P78发现复用TGX16_lvt中10个单孔，在PRE父级局部补双、共享子单元未改。4398个VIA1–VIA6独立cut未见单落点，LVS18端42网/1096展开器件（合并64）匹配、35项ERC0/2724项DRC几何0两提示；写回GDS逐层布尔差0，28实例/18口绑定和7MPP保留，原11保护文件哈希保持。P78没有PEX/calibre或性能。
- P79用户纠正TG固定使能端的低层窄供电绕行，起初还要求四路尽量等延时；后来明确不强求延时差、各路驱动与上升沿够快、寄生第一。实际6TG的12个EN/ENB供电接入改就近M6/M7，移除166个父级旧供电路由及相关落点图形，保主网并增M6 0.25/M7 0.40 µm支线；短低层接入仍保留。未见父级M2–M5长>0.8 µm且宽<0.15 µm的供电窄线，此是报告审计口径不是用户普遍阈值。[P79](archive/pad-ota-digital.md#p79--01a2454d-27cc-7420-b9b1-aeb3a74afb5c)、[报告408](source-docs/408_RESULT_20261205.txt)、[供电图407](attachments/407_PRE_DRV3_power.png)。
- 28实例坐标/方向/master/参数、385.86 µm²外框、7MPP保持；新供电支线曾靠近TG使部分边沿慢约0.1 ps，后移开并撤回net089不划算的加宽。net011 R61.2693→58.7711Ω/C2.9025→2.8656fF，net012 R61.2255→58.7711/C2.8222→2.8125，net0109 R52.9802→51.7951/C2.8322→2.8185。C含提取Cg+CC不含MOS本征，R为直接节点端点均衡线性布线值，不是Ron。
- P79正式layout_LVS/calibre已保存并核几何一致、绑定28实例18口，1096MOS/21042R/6469C端点和值逐项通过；LVS/ERC/几何DRC通过、两工艺提示，xRC0error但deck/映射/地参考运行提醒保留。10保护文件和18基线备份文件校验不变；旧工作view保留。
- 独立TT **27°C/0.9 V、输入2 ps、周期100 ps、各输出额外10 fF、完整耦合RC**，八输出上升5.9452–9.9926 ps，整体边沿变化−0.0234至+0.1176 ps；SDB_OUT1下降8.5973→8.7149 ps是最坏小幅变慢。局部RC改善而整体边沿基本保持，不算明显提速，也不代表实际DRV负载、其他PVT或S88整链13/16 ps已验；不为追平延时加绕线。未EM/IR、fill或用户父级TB签核。
- 保存核验慢是逐项扫描约2.9万提取元件；来源自动审批拒绝终止可能尚在写入的Virtuoso进程，最终等待并完成，未实际强杀。这是源任务历史事件，不是本同步失败。

## P80：Amp_buffer2_hyj补校准管且保持原34实例

- 用户明确大布局不变，只补新增校准对。实际USB_TX_HW/Amp_buffer2_hyj新增M103/M104，pch_mac，W0.6/L0.3 µm，nf=m=1；M103 D=net22/G=CALN/S=net010/B=VDD，M104 D=net18/G=CALP/S=net010/B=VDD。置既有PMOS阱内左侧空位，原34实例坐标/朝向/尺寸/PCell/实例属性/引脚几何保持，原理图、symbol、layout_bk未改。[P80](archive/pad-ota-digital.md#p80--01a245a2-cd43-7c32-bfaa-cd0146a01952)、[报告412](source-docs/412_RESULT_20261205.txt)。
- 最初旧V−标记与新VOUT反馈/VOUT_PAD看似不符，物理提取确认原反馈及输出电阻连接已经正确，主要数据库旧标记未同步，不需重绕原反馈。新增CALP/CALN接入M1–M5、每落点至少双cut，原6整体ROD guard保留。
- 修原M8/M9过孔阵列违规为局部M6横/M7竖供电，VOUT_PAD用M5；几何DRC/LVS通过后又发现外围两隔离衬底未接地，补tap才令ERC0。最终8端LVS CORRECT/ERC0/2724项DRC几何0、两提示；正式GDS与候选逐层异或0。
- 正式layout和原类型的schematic calibre均交付，63物理器件=40PMOS+20NMOS+3电阻单元、5440R/1194C与实际Spectre网表逐项核连接/参数，原dummy保留；未增加正式中间view、未删旧view或备份。未AC或瞬态，不称性能改善。[图411](attachments/411_r05_core.png)是过程r05图，后续r07/r09验收以报告为准。

## S82/S83：N—P—R候选结束，后获准正式layout_LVS/calibre

- S82后续完成USB_TX_HW/SST_DIFF_GROUPS_V2/layout_lowrc_work，沿旧POST_SIM 32行、0.9 µm行距/编号及上下镜像，横向N—P—两列交错电阻，P+/P−右侧M9。保272dummy MOS实例、4dummy电阻，无新增大片dummy；MOS同区交接实际两共享poly，N区DVSS/P区VDDQ各一完整ROD MPP，共2环、无额外总地环。[S82](archive/sst-predrv-ffe.md#s82--01a244b0-b31e-7753-9fe3-f2b99c4562ed)、[报告415](source-docs/415_RESULT_NPR.txt)、[总图413](attachments/413_NPR_overview.png)、[拼接图414](attachments/414_NPR_junction.png)。
- 当前N/P单指300/325 nm，数据4指、控制16指；电阻400×635 nm两并联，有效538.875Ω，不是旧450Ω。LVS/ERC/几何DRC通过两提示，主要金属M1–M7镜像；278顶实例/140端、group32/32、slice5/5绑定与几何签名保持、13保护OA不变。名义25°C PEX 2992物理/63838R/32722C，pdb/fmt均0error但44/16warnings保留；该轮只RC网表、未正式calibre或边沿。
- S82对应SD/SDB显式互连C差0.089%–1.221%，四相负载本来2/22/4/4组，不强行等负载。对应R相同只是同测点线性诊断，逐栅R含poly、不含MOS Ron；原始12/SS15 ps未验。S82当时停止PRE/拼接随后由P78与S88新授权更新。
- S83用户要求电阻向内、供电加密后，再明确最终名layout_LVS并提参，覆盖该对象S82先不覆盖的阶段限制。电阻两列内移0.30 µm，保本工艺RPO列间0.32 µm，输出M5移两列中间；M6横供电0.24→0.32 µm、增M7，每排分布式源极落点由一处增至三处。输出升M9前的M5→M6/M6→M7由2×2扩4×4独立孔。[S83](archive/sst-predrv-ffe.md#s83--01a24538-6ddc-7c13-9fff-ffad8a79030c)、[报告417](source-docs/417_RESULT_LAYOUT_LVS.txt)、[图416](attachments/416_NPR_overview_compact.png)。
- 含M9外框25.76×62.5=1610→24.21×62.5=1513.125 µm²，−6.02%。当前几何LVS/DRC0两提示；正式layout_LVS/calibre及physConfig、下属group/slice视图绑定重开通过，140口逐名一致；2992物理69310R34717C共107019实例，calibre导入0/0，正式几何与验收哈希一致，原图尺寸/13保护文件保持。
- 同名义25°C、源/输出物理端点均流定义，VDDQ R1.512597→0.899190Ω(−40.55%)、DVSS1.547803→0.924953(−40.24%)，P±8.872029→5.994858Ω(−32.43%)；不含MOS Ron或设计poly电阻体，真实开启组合不同会改变数值。
- 输出Cg+全部CC（不含器件固有C）P+15.90265→15.95360fF(+0.320%)、P−15.94969→15.94754(−0.013%)，CC约降5%；输入总C最大+1.111%、R变化≤+0.054%，正负C最大差1.716%，不能称所有RC下降或完全匹配。未20Gbps边沿/PVT/fill回标，12/15 ps当时仍未验；S88后来目标变13/16 ps仅限新拼接。

## S84：TEST_DRV_POSTSIM配置Stop修复，用户活动ADE刷新未代做

- 用户要求修I80未定义subcircuit的SFE-23错误。原因是TEST_DRV_POSTSIM/config给SST_DIFF_GROUPS_V2设了cell-level Stop同时绑定calibre，阻止提取体展开；用户确认已关闭Hierarchy Editor后，只取消该Stop并保calibre绑定，config revision6→7。原schematic2、ADE状态、原图/symbol/layout_LVS/calibre哈希保持。[S84](archive/sst-predrv-ffe.md#s84--01a24558-da8c-7a92-a8f4-6ca07cab32f5)、[错误图418](attachments/418_codex-clipboard-438e35d6-1001-4766-af3c-232fa22ca7d4.png)、[报告420](source-docs/420_RESULT.txt)。
- home下独立新网表0error/0warning，I80实际/声明140口，1428N+1428P+136poly=2992物理、69310R/34717C完整。使用Interactive.231模型参数做Spectre读入/展开0error、**11warning**（scalefactor、S参数不连续、未运行analysis等），未瞬态。
- 来源只读/data缓存，没有代做用户已开ADE的Recreate；最后要求用户按提示重载配置及Netlist→Recreate，尚无后续确认。不能把独立网表通过当活动ADE已刷新，也不能说全流程零warning。

## S85/S86：输入栅RC与输出阻抗补偿分开，减180Ω只是保守试验

- S85最初要求slicer到group新建减阻版本，后明确停止、先比较未改信号管尺寸的旧DRV main SD1寄生；该轮无继续改电路。旧POST_SIM实际SD_OUT1→INV192→L4→22slicer，比较的是接到slicer栅的段。早期SST_DIFF_GROUPS R28.33–28.43Ω/Cg3.68fF/CC96.52/总100.20；旧POST_SIM R28.44–28.54/Cg2.46/CC55.75/总58.21；当前DIFF_GROUPS_V2 R20.48/Cg3.48/CC38.07/总41.55。[S85](archive/sst-predrv-ffe.md#s85--01a2456f-1357-72f3-84ac-2b2fe32463a6)
- 旧N/P500/550 nm×4，新300/325 nm×4且取消内部INV192，不能把差异全归布线；旧数据来自12月1保留独立提取。R按接收栅均流折算、C只显式互连不含MOS本征，**该输入栅R不能抵扣输出poly180Ω**。
- S86单独核供电→两级导通MOS间互连→poly接入→公共P±输出通路，比较同尺寸无布线原图。固定MOS Ron/名义PEX估算，22支路寄生折到每slicer约上拉284/下拉302Ω，25支路305/323，32支路350/368；每支减180后总阻抗仍分别多4.7/5.5、5.0/5.7、5.3/5.9Ω。[S86](archive/sst-predrv-ffe.md#s86--01a24584-d511-7140-8d2e-20229f7f53c7)
- 因此180约补一半至六成，仅保守试验，未恢复原阻抗；未含信号管尺寸变化后的Ron差别、非动态/PVT证明。该估算不是用户批准进一步减284–368Ω，真正实施按S87明确的约180Ω。

## S87：独立SST_DRV_POSTSIM_V2减阻版交付，R下降但输出C增加

- 用户随后明确先做约减180Ω版图及提参，大布局完全不变、尽量压电阻和面积寄生，恢复对应新版本实施。正式USB_TX_HW/SST_DRV_POSTSIM_V2具有schematic/symbol/layout_LVS/calibre/physConfig，独立子层级SLICE、GRP_M、GRP_P；原DIFF_GROUPS_V2及其slicer/group未覆盖。[S87](archive/sst-predrv-ffe.md#s87--01a2458d-7623-7a82-9008-394e6481af37)、[报告419](source-docs/419_RESULT.txt)。
- 有效poly R538.875→359.088Ω，实际−179.787Ω；保两支rupolym_m并联，每支W590/L625 nm，工艺回调最小L620 nm。PEX展开每只m/prl/segments=1，避免并联重复折算；4已有末端dummy电阻同步尺寸、数量不增。降阻需更宽，不能同时缩电阻本体面积；MOS/guard/左输入布线/上下镜像及外框24.21×62.50=1513.125 µm²保持，不宣称整框压缩。
- LVS/2724项DRC几何0、两工艺提示；xRC RCC完成、calibre导入及生成Spectre均0error/0warning，**107769总元件/140端口**，源未给本报告R/C分项不沿用S83数。sliceA/B各5、group各32、top278绑定重读，2MPP完整、正式导出与验收几何相同；未瞬态/PVT、未改用户TB或全局Calibre。
- typical25°C SD1诊断R20.475Ω不变，互连C+CC41.55385→41.54950fF基本不变；P+15.95360→17.99961(+2.04601)fF，P−15.94754→18.03669(+2.08915)fF。输出布线等效R约−6.8%至−7.9%，基于22/32开启组合、同MOS Ron=300Ω/slicer假设；不等于MOS通道电阻或边沿改善。用户减阻试验接受实施不等于已认可所有性能代价或全PVT通过。

## S88：重新拼接TX V2，TT上升13 ps/SS16 ps；当前两处DRC待修

- 最新明确使用现成FFE、PRE_DRV3和SST_DRV_POSTSIM_V2拼TX V2，总寄生最小，TT上升≤13 ps、SS≤16 ps。原图DRV仍引用旧DIFF_GROUPS_V2时按指定新master替换，来源称端口连接一致、只替换DRV，保FFE/PRE/其他器件参数及已有slicer_en。四模块197展开端口，不能继承旧TX200口接口。[S88](archive/sst-predrv-ffe.md#s88--01a245b3-8179-72a1-af51-0a8201fd2494)
- 优先PRE靠DRV实际数据入口，M4/M5高速主干适度宽且有异网间距，M6横/M7竖供电；宽度收益待新PEX确认。现有TB角落TT40°C0.9V、SS−20°C0.855V，计划看实际DRV接收栅端。前仿参考最慢上升约TT8.2/SS8.7ps，**不是新布局后仿**，P79独立27°C/10fF测试也不能替代实际DRV负载。
- 路由器间距过关后独立连通检查曾发现DVDD/CVSS短接，已修；随后条形孔和单孔检查逐个修正。来源用官方过孔选择约束消除bar cut，整层级已报告无单孔/条形孔且独立双方孔；修改私有技术LEF/宏可接层的两个方案被自动审批拒绝、未执行，保原技术/宏定义，不把拒绝理由升级为全工程新规则。
- Z_DOWN-<26>碰地一段看似冗余，实际删除会开路；来源保真实接入重新连接，独立检查197端零开/短。之后写入V2 layout_LVS、4子模块和197端已绑定；处理原理图未Check and Save导致网表阻塞，来源说明核对前后连接表而未改电路连接。
- 当前TOP LVS已通过，DRC最初28几何问题，主要父级新增via靠子层via及线端/面积；截至冻结末消息msg_00e14e73e070ffb1016b13f723e27887d084f8739eb69310ab，**只剩2处过孔金属包围量仍待补，新的完整RCC及TT/SS后仿尚未完成**。布局已经写入不等于完整交付；保留两工艺提示，不能用前仿/子块/此前候选通过称13/16 ps达标。
- 本轮归档107新增消息（13用户94助手）及119产物引用，完整轮内补17页；新增13图和7审阅报告，旧2398消息逐条保持。仅S88仍活跃，下一次复读；本同步未执行任何来源工程/服务器/发布/消息操作。

## S88后续：完整拼接物理及后仿进展，供电优先级更新；dummy和减30 Ω随后暂停

- 上轮两处过孔包围修完，完整V2 LVS CORRECT/2724项DRC几何0、两工艺提示；正式导出与验收候选逐层一致，完整RCC/calibre及端口/器件/R/C核验完成。四子块层级保持，原图只按指定换DRV为SST_DRV_POSTSIM_V2。初版main两线显式C约50.6/49.9 fF，不含MOS本征；图421/422分别是来源阶段图，不据图名当最终验收。[S88](archive/sst-predrv-ffe.md#s88--01a245b3-8179-72a1-af51-0a8201fd2494)、[初版图421](attachments/421_overview.png)、[改供电图422](attachments/422_overview27.png)。
- 源保存576个实际MOS接收栅端及驱动端，TT40°C/0.9V、SS−20°C/0.855V，完整10ns激励、最大时间步长0.25ps，阈值按角落供电10%–90%，短脉冲达不到90%另记。这与S80“本地电源归一化”的历史口径不同，不能混用数值。无寄生FFE SD0 TT约12.88ps已接近13ps，PRE→DRV约4.0–8.3ps；此前S88前仿TT8.2/SS8.7是DRV输入参考，不等于FFE SD0。
- 初全寄生有效段FFE→PRE SD0接收上升约35ps，DRV也超限。理想供电/保信号寄生的隔离实验主路仍19–23ps，只用于定位、不能当交付波形。提取当前DVDD注入点到PRE等效R约55–55.5Ω，按源端宽度分配电流的线性网络诊断，不是实际压降直接测量。
- 第一供电增强约降到28Ω仍高，源定位**提取网表实际DVDD注入点在FFE时钟供电端**，到PRE需绕内部窄电源；从实际入口补接低R主干后，DRC/LVS/无单孔复核通过、等效R约55.5→5.45Ω。PRE末级输出窄M2与转层互连也补强，主路正/反R约57/56Ω、C小增，不是只增粗外围主线。
- 对应中间版本Calibre导入及生成网表0error/0warning，**6956物理器件、200935R、111891C**逐项值/参数/连接核验。该计数仅属于这版，后续密电源候选还未重验/提取，不能复制为新候选最终计数。原生网表及保完整RC短窗复核避免只以加速仿真判定。
- 一次10ns结果主路栅端上升约TT26–29/SS27–30ps，源端本身19–23ps、再到远栅恶化6–7ps；后续源明确“上一版完整TT/SS最坏约33/43ps”，仍未达13/16。各阶段/测点/最坏集合不能拼成同版单一统计，也不能以已改善宣称达标。
- FFE SD0实际为INVX8后串常开TGX8，前级汇流/TG也拖慢边沿；保原连接，没有获准或实施统一加一级驱动。另一地回路补线候选LVS/DRC通过，PRE CVSS等效R5.47→3.54Ω、关键C基本不变，但后续新供电要求重排，不能据候选通过推断正式版已有这处补线。
- 用户先明确允许本轮V2/calibre更新，再明确允许本轮layout_LVS与配套calibre地补线；旧“不准写回”因此按相应新范围被更新。这些源问答是当次授权记录，本同步不触发工程操作。后一回复要求电源地不要向外引长条而放对应guard上，图423指出底部横条；再以图424学习PAM3_TAPE/DATA_TX_WO_CCP/layout_LVS_power密供电，明确电源自身CC不重要、R越小越好。图示约4µm竖干线/连续多级via是参考方法，不是工艺全局阈值。
- 密电源pg31候选FFE/DRV约4µm竖干线、横条沿guard并成组落孔，外伸底条移除；[图425](attachments/425_overview.png)属于候选。尚在连接/宽线/via检查时用户切换任务，后续S90仍确认该密电源候选未正式写回。
- 用户曾要求停电源优化，V2 MOS dummy改300/325nm、串联poly在359.088基础再减30Ω至约329.1、四电阻dummy也跟改，先DRV再拼整体覆盖。源只核dummy仍500/550nm并计算参数，随后用户再次暂停问finger；终答明确dummy/减30Ω尚未写回，不能称正式V2电阻已329Ω。
- finger讨论是助手解释/估计，不是用户教学：减单指宽而nf不变会改总W；总W固定时改nf影响接入/扩散/边缘，多个slicer并联也有负载叠加，不能断言“finger越小C越低”。实际试验以S89较新总W/dummy授权为准。S88轮completed只表明暂停/答复结束，不代表时序达标或上述器件变更完成。

## S89：保持功能管总W的POSTSIM V3单指试验，C收益不足抵消R和面积代价

- 用户要求先生成独立V3、map不变并提参；确认每只功能管总W不变。源最初把信号/控制角色说反并提4个单指并联，随后按VIN与Z_DOWN/Z_PULL真实连接明确纠正，旧说法保留在原始对话但不作为规则。[S89](archive/sst-predrv-ffe.md#s89--01a246a0-adc6-7e10-a77c-ad9314d8bcff)、[报告427](source-docs/427_RESULT.txt)、[V3图426](attachments/426_overview.png)。
- 正确参数：M3信号N0.300×4→1.2×1µm，总W1.2；M2信号P0.325×4→1.3×1，总W1.3；M0控制N0.300×16→1.2×4，总W4.8；M1控制P0.325×16→1.3×4，总W5.2。功能L30nm/ULVT/m1保持，原图和两slice view逐个核对；不额外增加并联支数。
- dummy先有“全部管总W不变”歧义，用户后来明确272MOS dummy统一N1.2/P1.3µm、nf1，可改变dummy原总W；4电阻dummy保留，当前有效poly359.088Ω、两支590×625nm并联保持，**不混入暂停的另减30Ω**。136物理电阻提取后m/prl=1，避免重复并联。
- 独立USB_TX_HW/SST_DRV_POSTSIM_V3及_SLICE/_GRP_M/_GRP_P，schematic/symbol/layout_LVS/calibre/physConfig齐全；V2四原单元57文件哈希保持，TX父级未换成V3。保N—P—R列序、64slicer编号、上下镜像、N/P各自ROD MPP和同区两共享dummy；单指变高行距0.9→2.0µm，框24.21×62.5→24.21×133.7µm，面积1513.125→3236.877µm²（+113.9%）。所以map保持不等于原外框/绝对间距不变。
- 初版栅接入短路/间距修整后，几何DRC清零时仍有8处输入引出口与控制线重合导致LVS问题，修引出口高度后才LVS正确；最终2724项DRC几何0、两工艺提示，12种金属via master每落点≥2cut、上下镜像通过。calibre RCC导入/重新生成Spectre均0error/0warning、**69868总实例/140端**；slice各5实例6端/group各32实例71端/top278实例140端重开绑定通过，正式几何与验收签名一致。
- typical25°C显式互连C+CC（不含MOS模型本征C）main SD1 41.54950→35.69375fF，约−14.1%；对应输入到栅端均流功耗等效R20.475→65.016Ω。直接栅端末端贡献1.91549→30.64784Ω、其他互连18.55990→34.36843Ω：单指加宽/并联栅端减少使该提取末端贡献约16倍，行距也增加布线负担；仅本版提取图诊断，非所有工艺恒定规律或MOS输出Ron。
- 其他三相也有代价：SD0 R100.682→572.512Ω，C7.32104→9.20302fF；SD2 R58.507→297.535，C10.59926→11.93310；SD3 R58.814→299.443，C11.34108→12.93124，SDB对应R相同，C分别见报告。P+ C17.99961→18.88294fF(+4.91%)、P−18.03669→18.84514(+4.48%)。不能只报告main C下降而称整体更好。
- 互连C为其他耦合节点固定的统计口径，动态有效负载与切换有关；R不是输出串联poly或MOS Ron，不能直接作13/16ps判据。未瞬态/PVT；报告沿用12/15ps文字也同样写未验证，并不推翻S88最新13/16ps整链上升目标。来源未以V3替代V2，S90明确要求V3留着不动。

## S90早期快照：恢复V2电源地优化，候选当时待复验；后续已交付见下

- 用户给SDB_OUT1波形表示降不到VSS，明确继续V2电源问题并看边沿、短连线、相近模块靠近，V3不要动。当前正式V2仍暂停前版本；此前pg31增强候选未写回，V2 dummy和另减30Ω也未因本次恢复供电而自动执行。[S90](archive/sst-predrv-ffe.md#s90--01a246c9-9611-7c72-899b-2f756ba55d20)、[波形428](attachments/428_codex-clipboard-86f86577-a7fe-4e6b-8a76-c44ddb380bb0.png)。
- 来源核最新仿真稳定低电平区间：TT输出约51.0mV、本地NMOS源约50.8mV；SS输出46.2mV、源46.5mV，支持低电平主要跟随本地地抬升。此为源数据诊断，比仅凭截图归因更具体；不是电源优化已生效，也不能据此否定所有放电/信号负载问题。
- 优先PRE末级地回流加宽/多落孔，电源连guard，检查PRE到DRV实际路径并缩短；暂未以加大驱动处理这个低电平偏移。最后可见消息msg_00e14e73e070ffb1016b142fdb9d4c87d087a55af4f4d2c26f称**新电源网LVS已通过，过孔规则仍收尾**，计划同TB重提并复测低电平/边沿。无最终DRC/新PEX/TTSS改善结果、无新正式写回完成回执，不能标成修复。
- 此轮SST新增75消息（13用户62助手）、71产物引用，S88补10页、S89/S90各1页；7图1报告完整快照。重复overview.png引用只按本轮读取到的字节保一份，不声称恢复过去已覆盖图像版本。PAD元数据和已完成P80未变，不重读历史且检查点保持；同步本身未操作电路/服务器或其他聊天。

## S90后续：正式V2供电地修复完成，稳定低电平改善但边沿仍未全达标

- 本轮新增尾部11条助手消息，源轮completed；以[报告431](source-docs/431_V2_power_ground_results.txt)为完成证据，更新此前“过孔/提取/写回待完成”状态，不抹去历史过程。正式USB_TX_HW/TX_FFE_PRE_DRV_SST_V2/layout_LVS及calibre已更新；只改父级DVDD/CVSS/VDDQ金属、via、引脚位置，继续层级调用四子块，原图/MOS尺寸/poly值/V3保持，48个保护OA文件哈希保持。[S90](archive/sst-predrv-ffe.md#s90--01a246c9-9611-7c72-899b-2f756ba55d20)、[pg36图429](attachments/429_overview.png)、[低电平对照430](attachments/430_V2_ground_before_after.png)。
- M6横/M7竖，供电框收回模块/guard范围，新增225处guard接入栈，每层至少两独立cut；未平移模块或改变高速信号路由。真实FFE/PRE间隙约0.31µm、PRE/DRV约1.345µm，后者已有信号及via，不能视为空白直接平移或据外框距离推断连接已最短。
- 同Interactive.180 TB、完整10ns TT40°C/0.9V、SS−20°C/0.855V，最大步长0.25ps、611端口/漏端/接收栅端，标称供电10–90%且2–10ns取完整边沿。两器件角共用nominal25°C RCC，不是金属RC corners或全部码型签核。
- 稳定低电平按2.02–7.5ns、0.25ps重采样，输出及±10ps低于100mV、变化小于4mV，取中位数：TT输出51.002→6.933mV、本地NMOS源50.822→5.834mV；SS46.227→6.054、源46.470→5.302mV。地回流抬升有波形证据，适用于本TB的V2供电端口，不含尚未拼接的上层PAD引线。早期2–4ns中途47→6.5/42→5.7mV使用另一窗口，不混为同统计。
- 等效供电R按MOS源端W分配测试电流、解完整PEX网络，只作同口径诊断：DVDD/FFE5.998→3.959Ω、PRE5.452→1.340Ω、EN19.336→19.252Ω；CVSS/FFE5.288→2.822、PRE5.473→1.044、DRV5.245→2.375、EN6.274→3.633；VDDQ/DRV0.899→0.448Ω。不是MOS Ron、实际工作电流或任意模式IR/EM合格证明。
- SDB_OUT<1>端口TT rise/fall28.62/36.11→21.52/22.87ps，SS29.97/34.38→24.61/23.60ps；新版末级漏端TT15.66/17.19、SS17.03/18.13ps，最慢接收栅端TT21.80/23.34、SS25.05/24.00ps，仍未全达TT上升13/SS16ps。各节点独立取最坏事件，不能相减当同一事件传播延时；剩余末级负载与栅分配均需区分。
- 信号R基本未变；SD_OUT1/SDB_OUT1均流互连诊断R仍约57.032/56.483Ω，Cwire分别51.126→51.556、50.989→51.101fF。新增密供电使SD1/SD2的Cwire分别约+0.94/+0.93fF，SS SD0端口最坏rise29.89→33.22ps，因此不是全部边沿改善。Cwire=Cg+CC，不含MOS本征，不含Miller放大；不能把电源自身CC放宽理解为忽略小驱动信号耦合。
- 新版pg36几何DRC0、LVS正确、ERC0，两项IO/DIODMY全局提示仍在。TT/SS零errors、36/31warnings，包括S参数DC外推、scalefactor及部分FFE约0.99V限值提示，不是可靠性签核。正式native与验收GDS42层用途几何一致，calibre327711总实例及197端口逐项核验、父级4实例197端绑定通过；不将总实例数当物理MOS数。
- 来源曾尝试停止后台校核以提速被自动审批拒绝，随后等其自然完成并完成发布；只是来源当次进程操作事件，不是本同步失败/待批准项。用户ADE需重生成才应用新提取，来源未写/data/SIM，不推断用户当前缓存已刷新。

## S91：原排布供电与PRE接口对齐两套独立版本已交付，仍有慢沿和回流代价

- 用户先要求电源再优化、PRE排布与FFE/DRV相应接口靠近直接连，再明确两版不能覆盖、PRE也必须各有一版。源按真实引脚发现FFE四输出集中中间，而DRV的SD/SDB接收分布下/上部；B版保靠近FFE的输入级并展开PRE输出支路，非简单拉齐外框。原P79横排约束对A版继续保持，B为此次明确允许的独立重排。[S91](archive/sst-predrv-ffe.md#s91--01a24716-36f5-7a02-a29e-9db26934b31c)、[完整比较434](source-docs/434_两版对比结果.txt)、[布局432](attachments/432_layout_comparison.png)、[边沿433](attachments/433_edge_comparison.png)。
- USB_TX_HW/PRE_DRV3与TX_FFE_PRE_DRV_SST_V2各自有A `layout_PWR2`/`physConfig_PWR2`、B `layout-LVS2`/`physConfig_LVS2`；整体提取分别`calibre_PWR2`、`calibre_LVS2`。精确保留B版连字符命名；原`layout_LVS/calibre`及V3不覆盖，原图/器件尺寸不改，66保护文件哈希保持。PRE复用原28完整原子模块、18端；父级4实例197标量端并分别绑定当前原图。没有修改用户ADE绑定/网表缓存，使用时须在目标配置选择对应提取view。
- A保持原PRE排布，仅加父级guard上的分布式供电及并联via。相对S90 pg36，DVDD/FFE3.959→3.870Ω、PRE1.340→1.320Ω，增益很小；低电平6.933/6.054→6.914/6.048mV，不把早先约50mV降幅归给本次加密。
- B重布父级数据及PRE内部连接、PRE外框32.165×12→32.165×36.2µm，用父级空闲区展开支路；本轮不以面积缩小为目标。新改高速金属via均至少两独立cut，PRE guard到异网M1最小0.165µm；这是本版检查结果，不改写工艺/用户全局间距准则。
- A/B均完整LVS/ERC、几何DRC0，保IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE/DIODMY_L两全局warning；B的PRE另独立LVS/几何DRC通过。CalibreView导入0warning/0error，公开重新导出TOP42/PRE27层几何一致，native网表全部提取R/C及MOS W/L一致；绑定完成不等于指标通过，未density/fill/EM签核。
- 相同Interactive.180码型、两角10ns、最大步长0.25ps，611观察点，2–10ns按标称供电10–90%统计实际接收栅端最慢完整边沿；完整摆幅计数与50%交叉不同另列。角落有效数据开始不同，不能只看某中途短窗；同nominal金属RC、未金属RC角/MC/全码型。
- 受检12网络两角上升沿均比A快，但结合完整计数只TT4/12、SS5/12达上升目标；SS SD1和SD3各16节点存在不完整事件，不以已观测完整沿数值判全部通过。TT SD_OUT1 rise/fall19.275/21.093→17.604/19.621ps、SD_OUT3 15.197/16.828→11.028/12.238ps、SDB_OUT1 21.802/23.331→21.252/23.216ps；SS对应SD_OUT1 19.841/22.173→18.232/20.239、SDB_OUT1 24.904/24.001→23.330/23.883ps。仍非全TT13/SS16版，也不把下降沿附同一用户硬指标。
- main均流损耗等效互连R：SD_OUT1 57.032→45.155Ω（约−20.8%），SDB_OUT1 56.483→42.929Ω（约−24.0%）；Cwire51.578→50.371、51.116→49.807fF。SD1/SD2 C虽降5.493→4.617、5.280→4.880fF，R192.910→237.861、195.002→235.501Ω（约+23.3%/+20.8%）；SD3 R151.105→186.448且C2.949→3.251，SDB_OUT0 R144.604→165.341Ω。不能只报main收益。
- PRE内部XI577/net092的C为3.352→7.905fF，net033为3.203→7.613，net032为3.595→7.306，net088为12.355→14.408：缩短外部互连可加长内部支路，需合并评价。R不含MOS沟道Ron，C不含本征C；不把这组互连R作为输出串联poly或动态Ron。
- A→B全块供电诊断DVDD/PRE1.320→1.118Ω、CVSS/PRE1.036→0.978Ω，但同窗口本地NMOS源TT5.802→9.974mV、SS5.273→9.100mV，输出TT6.914→11.422、SS6.048→10.312mV，最重分支回流反而更差。供电入口随B移到对应guard且坐标不同，DVDD/EN19.233→29.452Ω亦恶化，不能只凭全块平均R下降宣布局部IR改善。
- 两角10ns均0errors；A各31warnings，B TT36/SS31。B TT约0.201ns时FFE `I83.XI7_XI340_MM5`及分指有CMI-2754，Vgd越过990mV模型上限，已打印到995.807mV，后续同类warning抑制；该打印值不是全程峰值。未关模型检查、未完成该过冲/可靠性排查，不能将可比较版本当全部合格替代版。源最终保留两版、原版不替换。
- 本次仅知识同步，新增49可见消息/48产物引用、4图2报告完整快照，S90/S91均已完结；PAD内容未变，notLoaded仅运行状态，检查点与归档原样。无来源任务续跑、无工程或服务器写入、无代答授权问题。

## P81与S92：日常版图约束维护确认，不新增人类教学或工程任务

- 两轮都由`codex_app.send_message_to_thread`工具输出触发，未出现新的可见用户教学消息。P81仅1条助手终答，承诺下次重读最新准则、按当前明确指令，本次不启动额外修改/验证；S92仅1条助手终答，补充两种供电/排布及对应PRE_DRV3分开保留、V3不动。仅归档维护确认，不把转发提醒当新的人类授权，不复制外部知识到用户规则，不向来源再发通知形成循环。[P81](archive/pad-ota-digital.md#p81--01a248dd-c6b0-7aa0-94bb-3a467a0c5896)、[S92](archive/sst-predrv-ffe.md#s92--01a248dd-81af-78b2-8353-3f900454c9d6)。
- 两轮completed表示提醒答复结束，不更新Amp_buffer、TX、V3等工程验证状态。本同步没有代做维护提醒中的任何工程操作。

## S93：用户认可接口对齐版边沿收益，未批准替换原版

- 用户`01a24939-f6e6-75c0-b2fb-a33d743e7a85`明确“接口对齐版本的边沿快”。源引用S91既有SD_OUT1 TT19.28→17.60ps、SS19.84→18.23ps，建议以其继续优化本地VSS，低电平约10–11mV仍在。[S93](archive/sst-predrv-ffe.md#s93--01a24939-f5f2-7593-976e-75ed296adc60)、[既有比较434](source-docs/434_两版对比结果.txt)。
- 这是用户对特定边沿收益的认可，未新增仿真/提取，不代表放弃双版本分开保留或接受所有寄生、低电平和可靠性代价；源的后续优化建议本身不是用户新教学。S94后来另有明确再优化指令。

## S94早期快照：接口对齐版15 ps目标启动；后续交付与TG诊断见下

- 用户`01a2495d-7f75-7b93-8c3d-7d8557a9c79f`要求“来再优化一下，边沿降到15ps以内，寄生要小”。按S93上下文继续接口对齐版，更新本轮目标；TT/SS具体统计方法是源的实施口径，并非此次用户另给的完整规范。原排布电源版和V3保持，基线已备份，源先保持器件尺寸/原图连接/模块位置；并非获准自动增驱动或恢复暂停的V2 dummy/另减30Ω。[S94](archive/sst-predrv-ffe.md#s94--01a2495d-7ec0-7a10-86a9-74af07f13124)。
- 源诊断既有主路PRE末级漏端约12.6–14.7ps，DRV栅端约17.6–19.6ps；反相main在PRE末级已较慢，FFE→PRE部分节点超过25ps，PRE内部分叉C增加。分别处理源端驱动负载、跨模块互连与栅分配，不能把全部慢沿归给单一外部长线或把不同测点最坏值直接相减为传播延时。
- 在临时网表仅去掉互连寄生、保尺寸/激励后，源报告TT/SS所测接收边沿都低于12ps。该理想化诊断帮助辨认互连负担，不包含实际金属/孔/分叉的可实现限制，不保证真实版图15ps，也不能替代新耦合提取及同TB全寄生验证。[内部路径图435](attachments/435_internal_paths.png)。
- FFE SD0最后一级为常开TGX8_lvt，再到PRE NAND输入；其他三路由INVX8驱动。已有S88“INVX8后再串TGX8”连接记录不冲突，本轮只描述末级；不要误解为删除前级INV或新加TG。该节点负载敏感，源分开核R/C后再定缩短与加宽，避免长线一律增宽而加C。[关键路径图436](attachments/436_critical.png)。
- 最后可见消息`msg_00e14e73e070ffb1016b14d9ad307087d0a8d3f73eef96c5d8`定位PRE INVX128输出M2汇流线长距离叠在输入栅极M1之上，可能增输入输出耦合；拟移到漏端侧并加上层并联。此时仍是诊断/准备修改，脚本文件引用不证明真实候选保存或验证通过。未见本轮新DRC/LVS/PEX/真实TTSS或写回完成回执，不能沿用S91的物理验证证明新汇流方案已合法或边沿达标。
- 冻结时S94inProgress、SST来源active，下轮复读完整活跃尾部；P81idle/completed。本轮新增12可见消息（2用户/10助手）、11产物引用、2诊断图，无报告新增；完整复读P80/S91边界且旧消息哈希保持。只更新知识，未操作源工程、服务器、GitHub或来源聊天。

## P82：Bootstrap按横向数量翻倍补OD/PO，正式84个版本已交付

- 用户指出正式Bootstrap未补dummy；源查到之前候选曾因视图打开未写回，说明候选存在不等于正式具备。最初“距离倍增”被助手理解为横纵节距翻倍，用户明确纠正为横向调用数量翻倍；又明确允许下方越过当前右框。只以纠正后的要求执行，不把被否定选项写成规则。[P82](archive/pad-ota-digital.md#p82--01a249ca-cc8f-7223-8ddf-287ce7d03a94)、[用户图437](attachments/437_codex-clipboard-6d6bd5c6-ec37-42e1-92dc-92d676345219.png)、[图438](attachments/438_codex-clipboard-cf55ef0f-2367-4156-a6d2-959ca05a9389.png)、[图439](attachments/439_codex-clipboard-dae63d2f-ff73-440b-8d67-ee3cfd05fc0f.png)。
- SAR_4bit_2G_1p9m_hyj/Bootstrap_SS_CI2_hyj/layout_LVS补dummy_OD_PO：电容区9→18列×2行=36，下方右侧12→24列×2行=48，总84。沿旧尺寸/节距，下方允许右扩，功能器件/走线/guard保持。先LVS通过后仍有dummy PO与既有图形间距问题，仅调dummy位置后完成；实际OD/PO出流已核。
- 来源最终已备份并写回指定layout_LVS，LVS正确、ERC0、几何DRC0，两原工艺提示保留；未重PEX。[交付图440](attachments/440_dummy_fill_preview.png)。此84是当轮基线，随后用户自行删30个，当前状态见P83，不自动重补。

## P83：指定TB CVSS三并联bondwire完成，用户删至54 dummy的现版复验通过

- 第一项用户指定当前TB CVSS加三条，源核USB_TX_HW/TEST_TX_RX_ALL_TOP_lvt_BW_CAP_POSTSIM/schematic3已有PAD_IO/bonding_2nH，每条2nH+0.2Ω。副本中新建三并联支路于芯片侧CVSS和原接地点间，原V1芯片侧直连改经模型，确认没有原地线旁路；其他原器件参数/连接逐项保持。原理图检查0错误、Spectre网表0错误0警告，已写回schematic3，其余view未改；没有新瞬态/性能结果。[P83](archive/pad-ota-digital.md#p83--01a24a15-8983-79a3-9a74-a61540824b56)、[TB截图441](attachments/441_codex-clipboard-fe3544ae-c66e-487e-b54d-e78024296312.png)。
- 用户随后要求完成后查自行删dummy的Bootstrap，源按顺序执行，只导出当前已保存layout_LVS/当前schematic并跑foundry deck，未恢复删减或修改版图。当前dummy_OD_PO由84→54：电容区18×2=36保留，下方18×1=18；删除下方第二整行24和第一行右端6。其他顶层实例master/坐标/方向、形状、via和端口与上一版一致。[用户删减图442](attachments/442_codex-clipboard-0fbaf3fc-97ec-44dc-9cfd-f20b83bc4566.png)、[检查报告443](source-docs/443_RESULT_20261206.txt)。
- 当前模块LVS CORRECT/ERC0，2724项DRC几何0，仅原有IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1和DIODMY_L:WARNING。未加waiver、未关规则，cell及booster/dummy依赖前后SHA保持。只限本模块IP-level deck，未全芯片density/PEX/性能仿真；不能把用户此处删30个扩为通用dummy删除准则。

## S94后续：接口对齐版走线优化已写回，15 ps仍未全达，S2D翻倍仅独立试验

- 第一汇流调整通过几何DRC/LVS，但移动INVX128输出M2后输入C收益很小，源未将约3fF耦合诊断直接当改后收益。继续缩SD1/SD2父级向上折返为更直接M3–M5；SDB_OUT3约8µm/50nm M2单段26.6Ω迁移可用M4并少转层，main加直连绕过原M2引出；后又就近接DRV同网汇流、去掉约10µm上绕。新增金属落点双独立cut及包围已检查。[S94](archive/sst-predrv-ffe.md#s94--01a2495d-7ec0-7a10-86a9-74af07f13124)、[边界诊断444](attachments/444_border.png)。
- PRE内部四长分支选择性加宽，源报互连R约降17–28%、C增4–9%，须用后仿判断。SDB_OUT3中间候选R约101→77Ω/C15.0→14.0fF是候选间对照，不能混同最终对S91基线的124.968→76.823Ω/14.76985→14.04119fF。
- 源后续LVS正确、几何DRC0，两原全局warning；两角真实后仿仍不全15ps。原正式写回最初被来源自动审批拒绝，用户随后明确允许具体清单，来源已完成PRE_DRV3/layout-LVS2、TX_FFE_PRE_DRV_SST_V2/layout-LVS2、calibre_LVS2和绑定，并新建专用INVX128_lvt/layout_TX_LVS2，保原排布版/V3/原图/功能尺寸。写回后几何与仿真候选、器件和RC网表一致。拒绝及后续允许是当次过程，不是本同步失败或待代答的权限问题。
- DRV实际栅端10–90%取rise/fall较慢者：main SD_OUT1 TT19.6209→17.3725ps/SS20.2390→17.9999，SDB_OUT1 TT23.2161→19.9830/SS23.8828→20.7601，SDB_OUT3 TT17.2599→15.3065/SS18.7442→16.5267。最终main正/反互连R45.155→31.802Ω和42.929→27.165Ω，Cwire50.371→50.813fF和49.807→50.409fF（小增）。不是所有网络同时R/C/边沿变好。[逐路CSV446](source-docs/446_edge_and_rc_comparison.csv)、[栅端图445](attachments/445_receiving_edges.png)。
- 真实全寄生FFE→PRE仍有25–32ps慢沿，SS SD1/SD3各16节点count_mismatch；CSV的missing_transitions=0不代表没有不完整翻转。按该CSV complete_15ps_pass，TT5/12、SS4/12通过双沿及完整性，不能借旧S91的TT4/SS5上升沿阈值计数宣称同口径收益。未报告S91低电平/Vgd提示已解决，不自动注销此前可靠性限制。
- 源定位main反相末级I420/INVX128的SS输入边沿28–32ps，前级为常导通I565/TGX32；不能只加宽末级→DRV。用户问S2D TG翻倍后，源独立以同尺寸MOS再并联一份、保持L/N:P，将N总W3.36→6.72µm、P4.32→8.64µm，含新增MOS本征C但沿用现有提取线RC。正式原图/版图尺寸没有翻倍。
- 同2–10ns完整窗口的TT/SS对照，反相main rise/fall TT18.437/19.983→17.517/19.328ps，SS19.786/20.760→18.621/20.023ps；TG后的末级INV输入约好3–4.6ps，但最终DRV栅端仅约0.7–1.2ps收益。共享前驱的正相main最坏TT17.373→17.420、SS18.000→18.075ps略差。不能由“翻倍”推边沿减半，单独这处也未达15ps；若真改物理尺寸需重新布局提参才有最终证据。[S2D CSV447](source-docs/447_s2d_double_comparison.csv)。

## S95早期快照：新layout_LVS3长条FFE与内部时钟评估；最终交付见后文

- 用户先问SD0:3到PRE输入慢、提出FFE长条，随后明确生成layout_LVS3评估，再强调内部时钟也慢、重点FFE内部及与PRE拼接。保现layout-LVS2；新view的3不等于独立SST_DRV_POSTSIM_V3，未恢复该DRV分指实验或正式改TG尺寸。[S95](archive/sst-predrv-ffe.md#s95--01a249fe-736b-71a1-89ae-33b054a05515)、[用户波形448](attachments/448_codex-clipboard-b2cd91c1-2d6c-4e16-a6e1-8e811fd9a9c2.png)。
- 旧TT SD0在FFE输出端最坏约27.4ps、到PRE约28.4ps，慢沿已在源端。四路末级INVX8，SD0再串TGX8；展开末级及其前选通支路靠PRE，同时减少内部负载，不能只拉输出pin。当前FFE出口集中一排而PRE输入已分散，按真实网络分组使四个短链靠各接入口。
- 第一数据核心自动布线有TG引脚短接，修后物理连通通过仍需Calibre；后核心LVS通过但锁存器电源、引脚线端/电源via有重复DRC。来源随后报核心几何DRC0、两工艺提示，完整FFE LVS/几何DRC亦通过；新时钟pin接入冲突已改。图449/450只是较早违规定位，不能以名称或图片当最终通过证据。[核心诊断449](attachments/449_core_drc.png)、[阶段图450](attachments/450_core06_drc.png)。
- 用户新增时钟重点后，源选304观测点，包括缓冲漏端、锁存器实际时钟栅及分支端，在当前提取基线补TT/SS。2–4ns最坏时钟栅rise/fall TT26.7/27.9ps、SS29.1/29.2ps，部分缓冲输出已24–27ps，因此源端负载和后级分配都需查。此为旧基线有限窗口，非新长条版10ns全码型表现。
- CKB2_BUFF<2>当前提取Cwire约11.0fF，其中CC约10.35fF，互连诊断R约259Ω，不含MOS Ron。源拟查长平行、折返和接收分叉；不能仅靠减R或外部四线短了声称内部时钟变快。
- 最后可见消息`msg_00e14e73e070ffb1016b1513246c8087d0abf38ede93f1e6df`仍说检查FFE与PRE拼接，后续同条件新提参复测。虽四条数据连线报约2–3µm、完整FFE物理已过，拼接级仍收尾；没有新完整链路PEX/TTSS收益、正式layout_LVS3/calibre交付完成证据。S95保持inProgress，下次复读，不沿用子块通过为父级签核。
- 本同步冻结2026-12-06约15:46，新增78可见消息/97产物引用、11图3报告CSV，11轮内补页，旧正文无修改、无缺失附件；仅归档与规则维护，无源工程执行或跨聊天通知。

## P84：FVF_BUFFER2继承原布局，合法共环与隔离、供电和calibre初版完成

- [P84](archive/pad-ota-digital.md#p84--01a24a6f-db2d-7a61-8584-c318874e18b6)对象SAR_4bit_2G_1p9m_hyj/FVF_BUFFER2，当前原图与FVF_BUFFER类型/尺寸不同且删去两电容。保持左右相邻输入对、上load/bias、下N及阶梯外CVSS guard；合法同电位load/bias共环，中间实际2dummy；主输入body为VOUTP/VOUTN必须分立阱。5处拼接（load/topbias/bottomN/maininput/calibration）核到实际两dummy；4个真实可编辑ROD MPP重新打开核验，非图形伪环。[初版报告454](source-docs/454_RESULT_20261206.txt)、[最终图453](attachments/453_overview10.png)。
- 镜像器件、VINP/N、VOSP/N、VOUTP/N及net35/D顶层矩形线和via参数。信号≤M5，M6横向/M7纵向电源。637金属via落点/1970独立cut/0金属单cut；312个poly→M1单cut为已许可例外。先修镜像gate collector连通、tap间距和供电冲突后通过。
- 18.90×14.25=269.325µm²，相较原FVF427.775少37.0405%，包括原图参数变化及两电容删除，不能归为纯版图压缩。LVS/ERC0、几何DRC0，IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1及DIODMY_L:WARNING保留。典型RCC提取Calibre导入0警告0错误；158物理器件=104pch_lvt+10pch_ulvt+42nch_lvt+2rupoly，8499R/2161C、9端口、9052共同数值参数核对，正式layout_LVS/calibre写回及原生一致性核对。此轮未动schematic/symbol/layout及参考FVF_BUFFER；P85之后明确改schematic，不能沿初版“不改原图”描述较新版。无性能/EMIR/fullchip验证。

## P85：FVF_BUFFER2左右dummy与电阻对称，最新M7/M8 L150nm正式更新

- [P85](archive/pad-ota-digital.md#p85--01a24af6-d9fd-70f3-a39d-0b3518d584ae)用户明确两侧dummy及原图编辑，源加22MOSdummy和2电阻dummy；各阵列左右同型同L/单指W的dummy端点接自身body，避免悬空，是本例实现。功能电阻保持两串联段、居中对称且两侧dummy；解决电阻交叉短接、dummy间距与边缘poly违规后通过。[补dummy阶段图456](attachments/456_overview06.png)不作为最新L参数的独立证据。
- 用户又改原图，源重新读取M7/M8由120→150nm，其他功能连接/参数保持，对应dummy同步L150nm并作必要load环外移，大布局与主器件位置保持。关键输入、校准、输出、反馈镜像，金属落点双独立cut。最新正式schematic/layout_LVS/calibre已覆盖并保备份，LVS正确、几何DRC0/两提示、Calibre0警告0错误，182物理器件与全部提取R/C、9口核对通过。该版R/C总数未在可见最终消息给出，不借P84的8499/2161填充；无性能仿真结论。

## P86早期快照：FVF_BUFFER2压guard候选检查通过；正式完成见后文

- [P86](archive/pad-ota-digital.md#p86--01a24b20-444d-76a3-ab10-af777bb417fb)用户图指上bias两侧及中缝。来源保留器件参数、dummy相对位置、动态体隔离，先考虑上区下移0.55µm，后来当前规则校核改为0.20µm；0.55是早期方案不是最终执行量。上区VDD Nwell与输入VOUTP/N Nwell异电位，当前工艺约束≥0.8µm，不能直接拼井。
- 候选将环至器件间空隙缩小，两侧各收0.60–0.75µm，上区整体下移0.20µm，中间Nwell实际约0.81µm，整体高度减0.45µm。源称LVS/几何DRC通过、新calibre的182器件及全部R/C一致。[候选图458](attachments/458_overview02.png)。最后消息`msg_0accd721467924a2016b154b46e61487d0b7c81431fa9bcbcc`仍“正在写回正式版”，因此无最终正式重开/一致性完成回执，P86保持inProgress。原图未改；不把候选通过当正式交付完成。

## S95最终：初始长条FFE top05的layout_LVS3及calibre_LVS3交付

- [S95](archive/sst-predrv-ffe.md#s95--01a249fe-736b-71a1-89ae-33b054a05515)后续完整拼接LVS正确、几何DRC0/两工艺提示、PEX完成。功能CDL相同，6956物理器件、203009R/109800C。公开calibre_LVS3重生原生Spectre的492141有效行与验证版一致，写回递归几何相同；绑定元数据曾使文件哈希变化，但功能CDL保持，层级绑定修复后核验。[报告461](source-docs/461_layout_LVS3_evaluation.html)、[几何471](source-docs/471_geometry_identity.json)、[功能472](source-docs/472_functional_identity.json)、[网表473](source-docs/473_netlist_identity.json)。
- 交付USB_TX_HW/TX_FFE_PRE_DRV_SST_V2/layout_LVS3与calibre_LVS3、4_tap_FIR_quater_rate_lvt_w_cp_bk0923/layout_LVS3、4_tap_FFE_FIR/layout_LVS3及配套physConfig_LVS3。本阶段PRE仍layout-LVS2；原LVS2/DRV V3保留。INV→TG局部边界2dummy，但完整latch/邻接INV、相邻triplet仍保各自边缘dummy，不能称所有边界已两列。
- 初始候选曾跑10ns，最终top05只跑4ns并测2–4ns；实际TB Interactive.180/20Gb/s，TT40°C0.900V、SS−20°C0.855V，同typicalRC、maxstep0.25ps、Spectre HPA、标称10–90%。304物理时钟探针覆盖驱动漏端/接收栅；直接可比24网，过程说32随后明确纠正为24。时钟Cwire统计和最终200.44→136.09fF（不是中途134.7），CKB2_BUFF2 C10.984→5.272fF/R259.47→122.78Ω。21时钟R下降，CK2_BUFF3/CK3_BUFF3/CKB3_BUFF3 R分别+11.9/+18.5/+9.1%，同时C下降，不能全称R改善。[RC470](source-docs/470_clock_rc_comparison.csv)。
- 实际时钟栅最坏rise/fall TT26.70/27.93→21.18/21.09ps，SS29.11/29.23→22.44/23.35ps；仍有单网回退。[时钟468](source-docs/468_clock_edge_comparison.csv)。PRE输入SD0/1/2/3的较慢边沿TT28.00/22.35/15.47/21.17→23.48/15.51/10.94/15.50ps，SS30.09/25.88/15.49/29.00→25.11/15.60/10.71/16.60ps。[逐节点467](source-docs/467_top05_edge_comparison.csv)。
- SD0..3互连C3.200/4.120/4.597/3.257→1.699/1.652/1.673/1.612fF，R193.83/192.02/194.65/186.45→155.03/142.56/142.42/140.55Ω；C为Cg+CC不含本征，R为同端点等流损耗诊断不含Ron；跨网C求和会重复共享耦合，仅同口径比较。[信号469](source-docs/469_top05_signal_rc.csv)。
- 宽度较旧LVS2+10.3%，供电port旧位置保持作比较，距离增长有代价：FFE DVDD2.76→5.76Ω、CVSS1.99→2.29，PRE1.12→1.09/0.98→0.97。按每块1A以MOS源宽分配的损耗等效R，不是实际IR/EM。仍未全15ps、未全PVT/RC角/长码型签核；较新S96在此top05之上再优化，不混基线。

## S96：LVS3加密供电、收紧横距并完成交付；主路1仍未达15ps

- [S96](archive/sst-predrv-ffe.md#s96--01a24a91-0291-7ef0-8243-c686490e53ff)用户要求多铺电源、缩图示间距/走线，完工测SD_OUT0:3，未达标给电路方向。PRE输入组向输出靠4µm，FFE clock/data间候选缩1.1µm，输出组与DRV主要排布保持；移动PRE后修复父供电落点错位。最终报告PRE104/FFE144处guard→M6，过程169为中间统计；M6横/M7纵宽支路和双独立cut阵列，不把图形相交当有效电连接。[最终报告465](source-docs/465_layout_LVS3_refined_evaluation.html)、[图466](attachments/466_compact13_layout.png)。
- 最初紧密时钟候选耦合增大被改进，低C修正版CK2_BUFF3约减19%是相对该紧密中间版，不是相对旧正式LVS2。强驱动局部线0.10–0.20µm，小INV8仍以C负载控制为主。PRE I429→I565 TG32约14µm/50nm的M4长支路分段加宽，net088 R42.43→34.43Ω、C14.959→15.016fF。功能MOS参数/拓扑未变。
- 较S95top05宽119.815→115.805µm，−4.01µm/−3.35%，不是无条件面积下降3.35%。FFE DVDD R5.764→4.994Ω(−13.4%)、CVSS2.294→2.119(−7.7%)；PRE DVDD1.087→1.068、CVSS0.966→0.917；DRV CVSS1.983→1.886，EN DVDD29.437→29.337/CVSS3.159→3.060，DRV VDDQ0.448不变。仍为按MOS源宽每模块1A的等效诊断R，不是实测IR。[供电476](source-docs/476_compact13_power_compare.csv)。
- 全576相关接收栅已保存核存在；同TT40°C0.900V/SS−20°C0.855V、typicalRC、HPA/maxstep0.25ps，4ns运行/2–4ns窗口/标称10–90%。实际DRV栅端SD_OUT0 TT11.87/11.97、SS12.42/12.80；SD_OUT1 TT15.38/17.21、SS16.19/17.84；SD_OUT2 TT13.38/13.95、SS14.16/14.76；SD_OUT3 TT10.81/11.94、SS11.50/12.39ps。只有0/2/3同时两角双沿≤15，1未达。SDB1 TT18.22/19.39、SS19.38/20.50；SDB3 SS14.98/15.74也未全达；PRE SD0 TT20.56/23.30、SS22.56/24.96仍慢。[完整逐节点474](source-docs/474_compact13_edge_compare.csv)。
- 时钟接收最坏TT20.33/20.84、SS21.63/22.78ps，过程20.86不替代最终20.84；不完整跳变节点TT36→36、SS26→10，不能只取完整边沿认为时钟达标。主SD_OUT1 R31.80→31.79Ω/C50.573→50.899fF，SDB1 R27.17基本不变/C50.113→50.281；供电改进不等于所有信号C或边沿改善。[信号475](source-docs/475_compact13_rc_compare.csv)。
- 内部探针rise/fall：FFE I257 INV8输入TT23.38/25.32、SS25.59/27.15，输出16.04/16.67、17.33/17.54；I1 TG8输出19.30/22.37、20.30/22.97。PRE I565 TG32输入14.90/16.84、14.87/16.55，输出23.33/27.85、25.46/30.15；I420 INV128栅24.89/28.85、27.25/31.36ps。要分清TG输入与输出，不用早期33.6ps或阶段20–21→16–17替换最终端点读数。
- 来源自动审批最初拒绝公共写回，用户随后明确允许本版PRE_DRV3、FFE wrapper、TOP layout_LVS3/TOP calibre_LVS3及三块physConfig_LVS3。其后原图保存致hashguard暂停，OSSHNL-109需要用户Check and Save；用户完成后功能CDL相同，沿已有授权恢复，未覆盖用户schematic。写回后修层级绑定路径并核几何、提取、当前功能网表/端口/实例一致，正式交付完成。原LVS2/供电版/DRV V3保持，两工艺提示保留。该历史权限/技术阻塞已解除，不是本同步应代问/代执行事项。
- 后续建议仅讨论：联合FFE INV8→TG8做1/1.5/2倍强度扫描；PRE TG32→INV128级间比例与末级/DRV栅扇出；FFE时钟分支缓冲靠接收端并核互补相位/重叠/占空比。未执行上述电路修改，不能当获用户认可的尺寸规则或保证15ps。没有完整最差角/RC角/长码型或可靠性签核。

## P86完成与P87核查：FVF_BUFFER2压环已写回，体偏置可靠性未验

[P86](archive/pad-ota-digital.md#p86--01a24b20-444d-76a3-ab10-af777bb417fb)新增最终回执已确认正式layout_LVS/calibre覆盖，原理图/参数保持；两侧收0.60–0.75µm，上区下移0.20µm、总高−0.45µm，异电位NW0.81µm；LVS正确、几何DRC0/两工艺提示，之前182器件与全RC核对仍属此版。[P87](archive/pad-ota-digital.md#p87--01a24bba-19f7-7260-9c22-ce0f5480e202)用户询问最短阱距离及源体短接ERC，源查当前低压NW.S.2为**NW边缘≥0.80µm**，不是金属guard距。M16/M20 S=B=VOUTP，M17/M21 S=B=VOUTN，两边独立Nwell且与VDD隔离；35ERC0结果、无关闭检查/waiver。npvss49检查N-tap误接地、浮阱看电源路径，不存在只因S=B就报错的统一规则。PMOS源体电压约0仍须检查大摆幅/启动漏高于体的结正偏、阱低于衬底；未做这些结电压/电流瞬态。本次只归档说明，不将ERC0当动态体安全。原DRC/ERC日志在产物清单以源路径+行号+哈希追溯，[用户图477](attachments/477_codex-clipboard-ceac2709-edb9-416f-9b45-83b1b72f48dc.png)。

## S97–S98：眼图负交叉点目测被真实波形纠正

[S97](archive/sst-predrv-ffe.md#s97--01a24b36-708b-74c1-ae7b-e24d5ef92f05)从截图猜下降较快/上升较慢或晚；[S98](archive/sst-predrv-ffe.md#s98--01a24b3c-0d98-7a60-b920-6101f2ab20a3)按用户要求读TEST_FFE_PREDRV_DRV_POSTSIM/Interactive.185，三角共同2–7ns、PRBS7且带封装/信道，276712器件及寄生定义匹配最新calibre_LVS3，P±器件类型/尺寸/数量一致。明确撤回“下降更快”：TT/SS/FF的差分rise/fall中位分别12.36/12.94、13.00/13.18、12.10/12.24ps，上升过零比下降晚2.61/3.47/1.34ps。CSV最坏rise/fall分别17.65/19.36、20.34/26.15、15.68/15.79ps，**中位数不可当15ps签核**。[数据482](source-docs/482_eye_measurements.csv)。

TT/SS交叉约−105/−109mV；TT采样+423/−489mV、中点−33mV。PRE SD1相位偏斜TT2.72/SS4.17ps，到DRV栅约1.95/3.43ps；SDB1比互补SD1晚2.2–3.6ps。源定位FFE I311/net0117四TG汇合→I786，TT边沿31/35ps、SS34/39ps，I786上升传播延时又比下降多1.6/2.9ps；布线诊断R170–229Ω/C4.09fF耦合为主。PRE I565 TG→net095→I420的输出网C约8.65fF，I420栅TT24.8/28.6、SS27.1/31.1ps。波形证据指向上游时序与电平共同影响，码型/反射贡献尚未单变量分离；源建议先MUX/clock再S2D，而非盲目改DRV N/P或TG翻倍。[逐级480](attachments/480_chain_waveforms.png)、[FFE481](attachments/481_ffe_waveforms.png)。本轮debug未修改工程或重新给出TOP签核。

## S99：独立SST_DRV_POSTSIM_V2_DMY减30Ω及dummy精简交付

[S99](archive/sst-predrv-ffe.md#s99--01a24b59-a9ed-7fb0-b821-b09b2433fd8e)用户先问旧减30Ω是否只在V3，源确认两版当时都未做；用户随后明确恢复。本次原TOP直接依赖旧V2/layout_LVS，故建立独立V2_DMY及SLICE/GRP_M/GRP_P，交付schematic/symbol/layout_LVS/calibre/physConfig，不替换TOP；旧V2的35文件SHA不变、V3未动。[报告484](source-docs/484_RESULT.txt)、[完整数据521](source-docs/521_result.json)。
每slicer有效poly359.088→329.027Ω（−30.061），2支W=L780nm并联；132物理poly提取参数m/prl/segments均1避免重复并联。MOSdummy Wfg N300/P325nm、272→264（去端部8）；电阻dummy仍4端位置、每处2并联→1，8→4。功能MOS总W/L/分指与N—P—R/编号保持，两半镜像、N/P各真实ROD环，6类拼接两dummy、12类via均双独立cut。M9输出缩2µm，含引出外框24.21×62.50→22.21×62.50，面积1513.125→1388.125µm²（−8.26%），电阻本体因减阻增宽，不能说本体更小。
LVS正确、2724DRC几何0/两工艺提示；typicalRCC、calibre104566实例140口、导入/原生网表均0警告0错误；slice5/5、group32/32、DRV270/270绑定，发布几何同PV/PEX。[一致性524](source-docs/524_publication_audit.json)。
SD0..3输入C7.321→7.224、41.550→40.498、10.599→10.410、11.341→11.167fF；R基本不变。P+ C17.99961→20.83490、P−18.03669→20.84362fF；输出通路布线等效R降4.47–5.10%，使用固定MOS Ron300Ω/slicer及32路/主路22路开的诊断，不是真实偏置Ron/瞬态。主22路P−上拉布线11.873→11.305Ω、下拉12.689→12.121，含poly+假定Ron总41.831→39.897/42.647→40.713Ω。未瞬态/PVT，不能宣称眼图/边沿改善。[寄生522](source-docs/522_parasitic_comparison.json)、[dummy断面525](attachments/525_NPR_junction.png)。

## S100–S102：FFE核心折叠、长线硬约束及bk0923竖排紧凑

[S100](archive/sst-predrv-ffe.md#s100--01a24b79-38f8-7851-a5b5-6a5887c4bda0)先只改4_tap_FFE_FIR，56完整子模块层级复用、42口、9真实MPP。首版LVS4外框27.14×9.30→13.74×16.50，面积252.402→226.710µm²（−10.18%），guard排距2.2→2.0。TG靠输出INV，4汇合net0113/117/121/125 C降29.5/29.8/37.2/31.7%，最坏R降13.5/22.6/23.1/22.7%；R含局部poly/接触不含MOS Ron、C不含本征，独立core typicalRC25°C。32clockC40.916→43.037fF（+5.18%），未瞬态/接TOP。[报告489](source-docs/489_evaluation.html)、[数值505](source-docs/505_final_metrics.json)。
首版报告清楚保留guard到异网M1 0.290/0.315µm未达紧目标，消除21处>4µm/0.05直段但仍有两条由短折线组成的0.05叶cell时钟M3接入（最长直段2.325/1.605µm）；不能将按直段检查说成所有连续路径合规。S101随后用户明确长线按≥4µm至少0.10、越长继续加宽，拆段不能规避，已直接写skill。
[S102](archive/sst-predrv-ffe.md#s102--01a24bac-9420-7ac3-964e-7f026f96c263)图示继续缩dummy，guard到最近异网低层金属≤0.25、与原0.15下限结合，换新版核心进bk0923竖排及共合法guard；用户先保存现layout_LVS3，再要求全面贯彻加宽。当前基准是保存后的版本。核心9条guard实测0.215–0.240，TG汇流0.14；父级最终按实际路径用0.12–0.28等分档，未给全局固定比例表。修旧无网金属残段/窄引脚/相位插值输入冲突、线端和双cut包围，核心及组合LVS/几何DRC通过两提示。
bk0923面积895.62→599.46µm²（约−33.1%），核心再约−8.4%；32时钟旧最坏至实际栅布线R约1.08kΩ。第一候选24R下降/C约+26%；最终23R下降，时钟C233.39→228.82fF仅相对中间版下降，相对保存原版仍约+24%，不是全寄生改进。源提示LATCH_3STATE_lvt8局部栅接入主导部分大R。用户嫌核对慢要求先看，两个cell layout_LVS4/calibre_LVS4先可只读打开，S102末尾重开仍后台；**S103后续明确重开完成、绑定/全部RC/功能MOS参数一致、保护文件未变**，该后续证据补足交付，而非倒写S102当时已完。[阶段对比497](attachments/497_layout_comparison.png)。

## S103：真实新旧FFE后仿对比，时钟退化而部分数据改善

[S103](archive/sst-predrv-ffe.md#s103--01a24c3b-b094-71a2-8eb5-aed0824c6c58)用户明确直接跑。旧为当时保存LVS3重新typical25°C提取，新为S102 LVS4，固定当前PRE_DRV3/calibre、SST_DRV_POSTSIM_V2/calibre及slicer_en schematic，连接来自当前TOP schematic、激励Interactive.180；**模块间理想连接、没有TOP跨模块RC**。新旧×TT40°C0.900V/SS−20°C0.855V四组4ns、统计2–4ns、maxstep0.25ps、APS postlayout=hpa/耦合保留、936节点。1844MOS W/L一致，除了FFE提取子电路和结果目录其他条件相同；无公共TB/config/原图/版图变更。[报告499](source-docs/499_edge_comparison.html)、[条件511](source-docs/511_simulation_audit.json)。
SS PRE栅SD0/1/2/3最坏rise旧21.69/14.07/9.60/16.32→新21.38/14.34/8.66/13.65ps；fall27.04/约16.10/11.29/16.73→23.77/14.89/9.85/13.83。数据多数好但SD0仍不15，SD1rise略差。主SDB_OUT1最坏TT19.80/SS20.86几乎不动，不能将主路负载瓶颈归为FFE。
24受激可比clock中TT仅3、SS仅2路rise改善；CKB2_BUFF0 SS22.78→48.60ps、CK1_BUFF3 TT20.89→39.52ps。32网clockC+24%与退化相符但非单变量因果证明。20代表原波形独立Python复算与OCEAN差<0.002ps，同节点同绝对时刻叠图无手工相移；图注网最坏可能不来自图中该旧栅端。0error不等于0warnings：旧TT36/新TT38/旧SS26/新SS23，启动过压和S参数外推提示保留；不完整计数允许窗口边界一次差，不能忽略摆幅不足。[CSV509](source-docs/509_edge_comparison.csv)、[全部节点510](source-docs/510_all_edges.csv)、[告警507](source-docs/507_warning_summary.json)。

## S104：仅bk0923四时钟重布并写回，局部改善未解决全体慢沿

[S104](archive/sst-predrv-ffe.md#s104--01a24c54-7ac2-70f3-94e6-9651858ce601)用户暂不管DRV输出，只按skill优化bk0923时钟。整批重布拥堵/短路未交付，局部四网CK1_BUFF2、CK1_BUFF3、CK2_BUFF0、CKB2_BUFF0收敛。源端已慢：CKB2_BUFF0 SS INV8漏端约38.4ps、栅48.6，说明源负载及下游接入均有贡献。保持原图/尺寸/排布；27.41×21.87=599.46µm²，改线M2–M5/主干0.10/0.12/0.16，源报告完整层级≥4µm的0.05段无残留、guard0.215–0.240、双cut。**旧未改信号仍M6/M7，不能称整个模块满足≤M5或用户准则已获豁免**。[报告502](source-docs/502_clock_optimization_report.html)。
LVS正确、几何DRC0/两工艺提示；**5项原有floating.nxwell_float ERC未清零**，本次未改阱。写回只bk0923/layout_LVS4、calibre_LVS4、physConfig_LVS4三view，73实例127口绑定，1844MOS/50175R/26359C与真实仿真源逐项相同、公开几何同PV，74保护文件核查无越界变化。[回读513](source-docs/513_release_verification.json)、[范围514](source-docs/514_protected_audit.json)。
同理想模块间连接隔离FFE测试、typicalRC、TT/SS与2–4ns/maxstep0.25ps，1152探针覆盖32clock+32上游；TT/SS0error但40/25warnings，TT器件电压超限仍在。SS CKB2_BUFF0 rise48.60→32.82，CK2_BUFF0 rise/fall36.94/31.80→25.06/22.96，CK1_BUFF3 rise36.22→33.29；TT CK1_BUFF3 rise39.52→30.19。全32最坏riseTT39.52→36.43/SS48.60→42.58ps（新最慢CKB2_BUFF2），仍不15。回退含CK1_BUFF2 SS32.68→33.34、TT fall27.84→28.34，未改CK1_BUFF0 TT rise+约1ps。[128行对照515](source-docs/515_focus07_comparison.csv)、[仿真516](source-docs/516_focus07_simulation_audit.json)。
CK2_BUFF0 C10.03→6.82fF、信号CC6.93→4.35；总32网C228.82→223.58fF含两端重复耦合统计，非独立总电容。CKB2_BUFF0 C9.28→9.50、R1018.00→1020.83Ω却边沿好，不能用单个总RC替代耦合对象/相位/分布及前驱波形，未分解贡献。[RC518](source-docs/518_rc_focus07.json)。
部分约1kΩ路径中872Ω集中于接收端三段局部连接，含局部栅接入，不能全归长金属；R是驱动均匀总1A到单接收栅的诊断，不含MOS Ron。[分解519](source-docs/519_focus07_resistor_trace.json)。另将32缓冲时钟连线RC理想化而MOS不变：TT最差rise/fall7.95/7.71、SS8.22/7.76ps，仅诊断改善空间，非真实可实现版图成绩，也不证明无需改驱动；上游CKBBUFF SS仍23.8ps。
46条代表波形独立复算与OCEAN一致，2.1–3.9ns的50%交点序列匹配、代表最大相位变化3.82ps；不替代全功能相位/占空比/全PVT/RC角/最终TOP签核。[波形复算517](source-docs/517_waveform_verification.json)。本同步只保存来源证据，不执行EDA。

## P90：DUMMY DRV换入排布版，逐连接距离约束

[P90](archive/pad-ota-digital.md#p90--01a25458-5a62-7062-89f9-d8beee913d35)完成`USB_TX_HW/TX_FFE_PRE_DRV_SST_V2/layout_PLACE_FAN_V2`及`PRE_DRV3`同名view的保存与回读，换入`SST_DRV_POSTSIM_V2_DMY/layout_LVS`；按用户最新保存版只剩FFE/PRE/DRV三块。DRV左移3.66µm，物理图形包围面积约−9.5%，FFE本体保持。36条FFE→PRE/内部/输出连接和24个并联管分排接入口预计距离均未增长，PRE内部预计总长约−6.7%。这是引脚距离估算和排布检查，不是完成TOP布线、跨层耦合提取或速度提升；该次没有新的DRC/LVS/PEX签核声明。[两张用户截图](attachments/528_codex-clipboard-6f8201bc-e23d-4430-a0ad-a27fe2dbcd7d.png)、[第二图](attachments/529_codex-clipboard-179b18bc-b65c-4a7a-822e-9379daaf2342.png)、[排布审查](attachments/530_placement_review.png)。该轮一次登录密码已在持久归档前移除，不保存登录凭据、不继承连接授权。

## P91：固定排布FFE布线及4个NAND匹配修正完成

[P91](archive/pad-ota-digital.md#p91--01a25475-92f1-7b52-80f0-25ff3a341c47)目标为父级I7实际调用的`USB_TX_HW/4_tap_FIR_quater_rate_lvt_w_cp_bk0923/layout_PLACE4_R2L`。基线存在dummy poly、阱/注入层等非布线DRC，用户明确允许局部修边界；后发现I338/I339/I340/I341所用`NANDX16_lvt_USB/layout`只有4指而原图8指，单靠连线无法LVS相符。经限定允许，换正确8指实现并利用各相位左侧空白安排，保留其他124叶单元位置/方向、15条可编辑共享ROD MPP guard和层次。原图未改。早期自动布线/候选阶段的通过不能替代后续原生正式版检查。

最终覆盖上述原view后重新导出核验：2724项DRC几何0，保留`IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1`和`DIODMY_L:WARNING`两项工艺提示；LVS CORRECT，86/86端口、350/350网络、1844/1844原始MOS及552/552合并器件；35项ERC0。按上下金属独立连接岛核查金属层间单cut落点0，poly→M1例外保留；信号≤M5、电源M6横/M7竖。正式OA对象/制造层几何与候选一致，13受保护OA文件哈希不变，仅FFE范围写回，PRE/DRV及父级物理文件保持。本次未PEX或瞬态，不宣称定量C/CC/边沿改善，亦不继承S104另一LVS4版的RC与波形。[正式报告](source-docs/535_RESULT_20261208.txt)、[最终图](attachments/534_routing_overview.png)。

正式层级依赖`layout_FFE_FINAL34`的core和27个局部修正子view；这些并非可按临时名称随意清理的视图。本轮未删除中间文件/view，服务器备份与原始验证路径只按报告留索引，不在知识同步中访问或执行。[NAND/位置检查图](attachments/531_fixed_lane.png)、[落孔上下文](attachments/532_via_context.png)、[局部接入图](attachments/533_jog_context.png)。当前其他聊天已手动新增的同层直连、等宽轮廓、INV拓扑规范保留；本轮不声称这些后续规则均由P91正式版验证通过。

