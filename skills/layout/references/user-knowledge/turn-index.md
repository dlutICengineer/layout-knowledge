# 逐轮检索索引

P/S 轮次按时间排列；以下是定位索引，所有文字以 archive 完整正文为准。进行中轮次不表示任务完成。

## 版图PAD OTA 数字模块

### P01 — 01a20d27-94e9-7cb0-8aea-a72f46916f7c

[完整对话](archive/pad-ota-digital.md#p01--01a20d27-94e9-7cb0-8aea-a72f46916f7c) · 状态：completed

- 用户：OK你读取我询问版图那个聊天，读取你做过的事情和教训，访问我服务器里面USB_TX_HW的OTA_NOISE_CC，读取我绘制的版图，做以下优化，首先先把他改的对称一些，结构参考不要改，其次降低他的寄生电容和电阻，如果我有走线不合理的地方，然后尽量提升他的GBW,相位裕度，另外开一个版图来保存你的优化版图 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_c45a2b235bc7415ea90f38d92527513c\",0]","question":"OTA_NOISE_CC 的 GBW／相位裕度，你希望按哪个 testbench 或 ADE state 验证？如有固定的供电、偏置电流、负载电容和反馈连接，也请一并说明。我先读取已有仿真设置并继续版图检查。","answer":"TEST_OTA_NOISE_CC这个TB最近的两次是一个后仿真的一个前仿真的，暂时不要改原理图，版图也不要大改map"}] </send_user_message_question
- 用户：OK现在你稍微动一下，整体对称一下，至少做到N和P关于一个中轴线对称，但是排布尽量不要改 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_fb5ca1915c1946ef94381415b9fdbad3\",0]","question":"你说“N 和 P 关于一个中轴线对称”，是指下面哪一种？这会决定需要移动哪些器件组。","answer":"NMOS区域和PMOS区域对称，类似你的第一种回答"}] </send_user_message_question_reply> 
- 用户：OK你不用做后仿真，我自己做 

末次答复摘要：好的，不再启动后仿，后续由你验证。 优化版已保存为 **`USB_TX_HW / OTA_NOISE_CC / layout_OPT_SYM3`**。 - P 输入对、N 主阵列与外环已共轴；组内排布、器件尺寸和方向保留。 - 原理图、原版图保留；LVS 通过，DRC 无新增违规，保留原两项提醒。 - VOUT 至 M9 的等效互连电阻降低约 **29.6%**。 [版图预览](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_work/sym3.png) · [交付说明](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_work/OTA_NOISE_CC_版图交付.txt)

### P02 — 01a20d6f-9efa-7211-934b-edd707df9706

[完整对话](archive/pad-ota-digital.md#p02--01a20d6f-9efa-7211-934b-edd707df9706) · 状态：completed

- 用户：OK现在再次改动一些布局，把米勒电容也考虑进去，让他整体对称，并且尽可能优化面积和寄生，不用做后仿真 
- 用户：OK因为你的guard ring占用了很多空闲面积，可以参考PAM3_TAPE_LAYOUT中的DFE，把guard ring拉变形，并且补充部分的电源走线，因为这个模块还是有相当的静态电流的，但是寄生一定要keep住 
- 用户：参考就行，我的运放大体的map不要改动，优化面积，keep住寄生优化寄生电阻和电容 
- 用户：OK现在重新提一下我的要求，除了电源线外，信号线要走M5以及一下，VDD和VSS的电源线竖着的用M7，横着的用M6 
- 用户：记得补上一点电源线 

末次答复摘要：电源线已补上，最终版保存为 **`USB_TX_HW / OTA_NOISE_CC / layout_OPT_MILLER3`**。 - 电源增加 **4 条 M7 竖向支路、2 条 M6 横向接入**；外部信号使用 M5 及以下。 - 保持整体 map，米勒电容左右镜像，面积较 SYM3 减少约 **15%**。 - LVS 通过，DRC 无新增违规，保留原有两项提醒；**未做后仿真**。 寄生有取舍：net083 电容下降约 **3.39%**，M9 源极回流电阻下降 **35.16%**；net034 电容增加 **0.424 fF**，M9 体回流电阻增加 **22.12%**。 [版图预览](<C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_work/miller3.png>) · [完整检查与寄生报告](<C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_work/miller3_delivery.txt>)

### P03 — 01a2110e-4751-70e3-b480-99336356795b

[完整对话](archive/pad-ota-digital.md#p03--01a2110e-4751-70e3-b480-99336356795b) · 状态：completed

- 用户：电源走线太少，多走一点M6走横线，M7走竖线，然后打孔打穿到M1合并到guardring上，多打孔 
- 用户：速度稍微快一点 

末次答复摘要：已加强，最终保存为 **`USB_TX_HW / OTA_NOISE_CC / layout_OPT_POWER2`**。 - 新增 **5 条 M6 横线、6 条 M7 竖线**。 - 新增 **36 处直达 M1 护环的连接，共 1628 个过孔切孔**。 - 原 map、信号线和面积保持；LVS 通过，DRC 无新增违规，保留原两项提醒。未做后仿。 相对 MILLER3，M9 源极回流电阻下降 **8.58%**；最大节点电容增加为 net032 的 **0.445 fF（3.83%）**。 [版图预览](<C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_work/power2.png>) · [寄生检查报告](<C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_work/power2_static_report.txt>)

### P04 — 01a21138-378d-7f20-862f-d388bd4570ac

[完整对话](archive/pad-ota-digital.md#p04--01a21138-378d-7f20-862f-d388bd4570ac) · 状态：completed

- 用户： M6M7走线太细了，孔还是少，这里面还能打，参考询问版图那个聊天看看数字的M6 M7能打多宽 

末次答复摘要：已改好，保存为 **`USB_TX_HW / OTA_NOISE_CC / layout_OPT_POWER3`**。 已参考“询问版图”：数字版图实际使用过 **M6 1.8 µm、M7 3.0 µm**。本版按现有空间完成： - **M6 横向主干加宽至 0.8–1.0 µm**；P 区 M7 竖向侧干至 **1.2–1.3 µm**，N 区内侧干至 **0.8 µm**。 - 补密叠孔连接到 **M1 guard ring**。总切孔 **5303→8273，增加 56%**；其中 M6–M7 切孔 **486→1130**。 - 器件排布、信号走线和面积边界保持不变。 **LVS 通过；2724 项 DRC 新增违规 0，仅保留原有两项提醒。未做后仿。** 静态提取相对 POWER2：M9 源端回流电阻下降 **17.55%**。加宽的代价是 net032 寄生电容增加 **1.42 fF（11.79%）**，最大信号电阻增幅约 **0.65%**。 [查看版图预览](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_wo

### P05 — 01a21163-349c-7250-934c-b0c72cf1908b

[完整对话](archive/pad-ota-digital.md#p05--01a21163-349c-7250-934c-b0c72cf1908b) · 状态：completed

- 用户：运放提取calire有warning修复一下 

末次答复摘要：已修复这次 **59 条 `_noxref` 实例映射警告**，正式视图已更新： `USB_TX_HW / OTA_NOISE_CC / calibre` 原因是沿用了 SST 专用配置，OTA 的 dummy 缺少原理图对应关系。现在已建立 OTA 专用配置，**CalibreView 生成结果为 0 warnings、0 errors**。 LVS 通过，器件参数和完整 RC 网络保持一致；未改原理图、版图，未做后仿。 以后提取请加载原 `calibre_run_dir/calibre_pex` 目录下的 **`OTA_NOISE_CC_pex.runset`**。 [查看实际导入日志](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_opt_work/warning_fix/import_publish_calview.log)。原生工具中的工艺提示、等价 dummy 分组提示仍保留。

### P06 — 01a21196-6b4f-7a83-a0f7-c4dbf9681332

[完整对话](archive/pad-ota-digital.md#p06--01a21196-6b4f-7a83-a0f7-c4dbf9681332) · 状态：completed

- 用户：读取PAM3_TAPE中TSPC_svt_X4_DQ中Layout_LVS_V2的画法（布局连线高度类似），将USB_TX_HW中的TSPC_lvt_X4_DQ，TSPC_lvt_X8_DQ版图补充完整，DRC LVS全过，然后画div5_TSPC 
- 用户：后台进行，SSH和密码全在锁相环的聊天里面 
- 用户：1.OK现在我的OTA_NOISE_CC原理图改了一些，主要是第一级以及米勒电容和调零电阻，帮我重新画版图，布局沿用以前，走线也大致沿用以前，DRC LVS全都要过，尽量减少寄生电容和电阻，稳住相位裕度但是不用后仿真 2.那几个小单元尽量走更少层数的线，尤其是单独的TSPC，尽量和参考走一样层数的线 

末次答复摘要：已完成，结果保存在 `USB_TX_HW`： | 单元 | 交付视图 | 走线层数 | |---|---|---| | OTA_NOISE_CC | `layout_OPT_REV1` | 信号≤M5；电源 M6 横、M7 竖 | | TSPC_lvt_X4_DQ | `layout_LVS` | M1–M3 | | TSPC_lvt_X8_DQ | `layout_LVS` | M1–M3 | | div5_TSPC | `layout_LVS` | 最高 M5 | OTA 已按新原理图更新第一级、米勒电容和调零电阻，保留原有分区与主要路由，维持左右对称。原理图及旧版图未改。 **全部 LVS 正确、ERC 为零、DRC 几何违规为零。** 保留两项工艺提醒及原有 OFFGRID/STAMP 日志警告，未新增 warning。 按要求未做后仿真，GBW／相位裕度留给你验证。 [OTA 验证报告](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ota_revision_work/pv/analysis/final_ota_validation

### P07 — 01a2123c-783c-74d0-8195-9a741e6bc90a

[完整对话](archive/pad-ota-digital.md#p07--01a2123c-783c-74d0-8195-9a741e6bc90a) · 状态：completed

- 用户： 1.div5的布局可以紧凑一些这里只留两个绿色的dummy，然后那三排guard ring可以只用一条长的guard ring，不用非得中断开， 2.然后画这个模块，布局紧凑，还是按照我这个要求，只留两个dummy，过掉DRC LVS,CLK_2G_BUF 

末次答复摘要：已完成，保存在 `USB_TX_HW`： - `div5_TSPC/layout_LVS_COMPACT`：**8.135 × 3.345 µm**，宽度缩小约 **24%**。 - `CLK_2G_BUF/layout_LVS_COMPACT`：**9.825 × 3.345 µm**。 交界处均保留两条 dummy，三排 guard ring 连续贯通，最高使用 M5。 两份均为 **LVS CORRECT、DRC 几何违规 0、ERC 0**；两项原有 PDK 工艺提示保留，未屏蔽。原理图和旧版图未改，未做后仿。 [完整验证报告](<C:/Users/admin/Documents/ChatGPT/ADC_based补偿/compact_work/pv/analysis/final_compact_validation.json>)

### P08 — 01a2129e-9a04-7f23-8952-09190e75c547

[完整对话](archive/pad-ota-digital.md#p08--01a2129e-9a04-7f23-8952-09190e75c547) · 状态：completed

- 用户： 简单修改一下，包括OTA还有这个，尽量减少这种空出来的或者阻抗不连续点，以及不要只用一个过孔，一次至少打两个 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_4bea021522844af489c417a308a49af2\",0]","question":"截图里的信号像是 DOWN<29>，看不出所属单元。“还有这个”具体是哪一个 cell/view？我先检查 OTA_NOISE_CC 和刚完成的 CLK_2G_BUF/div5。","answer":"截图的信号只是一个示例，修改刚完成的2G_BUFF以及他的单位，包括运放也看一看，有没有这种断开了一块的不连续点以及单个的过孔"}] </send_user_message_question_reply> 

末次答复摘要：已改好：清理了局部缺口、突出小块和落孔台阶，**金属层间过孔全部至少双孔**，器件排布和外框尺寸不变。 新版位于 `USB_TX_HW`： - OTA：`OTA_NOISE_CC/layout_OPT_RVIA` - CLK、div5、QEC：各自的 `layout_LVS_RVIA` TSPC、INV、NOR 原先已满足双孔要求，保留原版。 四份修改版均 **LVS CORRECT、DRC 几何违规 0、ERC 0**。两项原有 PDK 提示保留，未做后仿。 [完整验证报告](<C:/Users/admin/Documents/ChatGPT/ADC_based补偿/compact_work/reliability/FINAL_RVIA_VALIDATION.json>)

### P09 — 01a212d1-04d7-7d41-90d2-bf58f277a044

[完整对话](archive/pad-ota-digital.md#p09--01a212d1-04d7-7d41-90d2-bf58f277a044) · 状态：completed

- 用户：修改上述我让你画过的所有版图的guard ring，打成类似INV4_lvt中的layout_LVS的那种一个整体的multi_path,修改我让你在这个聊天里面画的所有的guardring 

末次答复摘要：已完成：参照 `INVX4_lvt/layout_LVS`，原地更新了 **13 个视图、51 个 guard ring**，均为可整体编辑的原生 MPP。TSPC X4、NOR 原有 MPP 也已核验。 布局、信号线及金属覆盖范围保持不变，已备份，未做后仿真。 **12 个视图 DRC 几何错误为 0**；早期 `layout_OPT_POWER` 原有的 93 项 DRC 完全未变。13 个视图均通过对应版本网表的 LVS，原有工艺提醒保留。 [查看修改与验证清单](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/compact_work/mpp/RESULT_MPP.txt)

### P10 — 01a212f5-64ce-7950-a74b-1f081a8861ff

[完整对话](archive/pad-ota-digital.md#p10--01a212f5-64ce-7950-a74b-1f081a8861ff) · 状态：completed

- 用户： 放大器哪个是你改过guard ring的 

末次答复摘要：打开你截图选中的 **`layout_OPT_RVIA`**，这是最新运放版图，guard ring 已改成整体 MPP。 `layout_OPT_REV1`、`POWER/POWER2/POWER3`、`MILLER3` 也同步改过 guard ring；原始 **`layout` 没动**。

### P11 — 01a212f6-db7f-7ef1-acd0-5f22e148b2ee

[完整对话](archive/pad-ota-digital.md#p11--01a212f6-db7f-7ef1-acd0-5f22e148b2ee) · 状态：completed

- 用户：清理一下中间版图，只留改过的最新版，所有的都清理 

末次答复摘要：已清理，**10 个中间版图和 1 个临时提取视图已归档移除**。本聊天的修改版仅保留： - OTA：`layout_OPT_RVIA` - CLK_2G_BUF、div5、QEC：`layout_LVS_RVIA` - TSPC X4/X8：`layout_LVS` - NOR：`layout_LVS_TSPC` 原始版图、原理图和参考版本保留。最新版内容未变，MPP 检查通过。刷新 Library Manager 即可看到。 [清理及备份记录](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/compact_work/mpp/CLEANUP_RESULT.json)

### P12 — 01a21308-f4c8-70e2-b21c-8b92be71f086

[完整对话](archive/pad-ota-digital.md#p12--01a21308-f4c8-70e2-b21c-8b92be71f086) · 状态：completed

- 用户： 1.直接覆盖当前版本，微调，guard ring和这种地方的距离不要卡着低层金属DRC的极限0.1，给我留到0.15 2.4_16decoder已经大致排布好了，连线过DRC,LVS，按照你前面学习到的习惯 3.画这个模块，布局紧凑按照前面的要求，过DRC LVS 

末次答复摘要：除 OTA 被编辑窗口锁定外，其余已完成并保存： | 单元 / View | 验证结果 | |---|---| | `4_16decoder/layout` | 几何 DRC 0，ERC 0，LVS 通过 | | `ADC1_CODE_DIGITAL/layout_LVS` | 几何 DRC 0，ERC 0，LVS 通过 | | `four_bits_comparator/layout_LVS` | 几何 DRC 0，ERC 0，LVS 通过 | 此前数字单元也已完成间距检查及所需微调。Guard ring 间距达到 **0.15 µm**；金属过孔至少双孔；信号≤M5，电源 M6 横向、M7 纵向。原理图未改，未做后仿真。Calibre 保留两项工艺提醒，未屏蔽规则。 **OTA 尚未完成本次间距微调**：`OTA_NOISE_CC/layout_OPT_RVIA` 仍被正在运行的 Virtuoso 编辑会话锁定，无法覆盖。请保存并关闭这个版图窗口，释放后才能完成最后这一项。

### P13 — 01a21640-2deb-7d51-80f7-562c5adc7978

[完整对话](archive/pad-ota-digital.md#p13--01a21640-2deb-7d51-80f7-562c5adc7978) · 状态：completed

- 用户： 1.拼接`ADC1_CODE_DIGITAL/layout_LVS`，这些逻辑的东西要优化下面积，我可以给你提出来几个点 第一个就是边界能缩紧就缩紧（最好边界只留两个dummy），guard ring 能融合就融合，其次电源线不要走到外面，最后再想想如何优化面积（包括小模块） 2.学习ADC,ADC的画法就是面积尽量小，寄生尽量小，对称性必须严格保证，学习，首先先画比较器的改了，按照SAR_4bit_2G_1p9m_hyj这个库里面的比较器和ADC的画法，布局一定要学习，然后先画出来一版5b 400M的，电源线先不用连，guard ring先画上过掉DRC LVS他的电源线布局不符合我的场景需求。记住对称第一，面积和寄生第二，学习他的对称布局 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_bba07aa4bd2e4262a5e0b7d6042fc7ad\",0]","question":"5b 400M 这一版，是否直接修改截图中的 `SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_5b_400M/layout`，并按它最新原理图中的比较器来画？","answer":"直接修改，但是只修改它一个"},{"questionItemId":"[\"request_user_input_async\",\"call_bba07aa4bd2e4262a5e0b7d6042fc7ad
- 用户：找不到的模块去找SAR_4bit_2G_1p9m这个库，但是不要改，如果有再引用别的库的东西全都换成SAR_4bit_2G_1p9m_hyj就行，作为 参考 
- 用户：1.拼接\`ADC1_CODE_DIGITAL/layout_LVS\`，这些逻辑的东西要优化下面积，我可以给你提出来几个点 第一个就是边界能缩紧就缩紧（最好边界只留两个dummy），guard ring 能融合就融合，其次电源线不要走到外面，最后再想想如何优化面积（包括小模块） 这个东西别忘了，搞完SAR ADC就搞这个 
- 用户： 1.dummy电容加上，按照示例版图，至少围上一圈，电容还可以排布密一些，然后围一圈guard ring，整体布局还可以再致密些，按照我前面跟你的训练，至少能优化百分之二十到三十的面积。 2.calibre netlist给我让他自动生成，现在他提取calibre会报warning，那个5b SAR那里 先解决calibre的设置，那个这里自动设置，我不想每次提取一次都改一次，等搞定ADC1 code digital这个工作再来搞这个 
- 用户：5b SAR 原理图又有更新，原理图哪里有更新，先终断任务告诉我一下 

末次答复摘要：已暂停任务。 检测到变化的是 **`SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_5b_400M/schematic/sch.oa`** 的文件校验记录，**尚未确认任何具体器件、参数或连线发生变化**。保存或数据库属性变化也可能导致文件哈希改变。 所以我刚才说“原理图又有更新”不够准确，抱歉。我没有执行原理图修改，目前不能据此认定电路变了。 自动审批也已按你的暂停要求拦下新的远程检查，该检查没有运行。

### P14 — 01a21802-5fdd-79b0-aed4-bf86773711bf

[完整对话](archive/pad-ota-digital.md#p14--01a21802-5fdd-79b0-aed4-bf86773711bf) · 状态：completed

- 用户：OK继续你的任务 
- 用户：OK要加dummy电容直接在原理图里面补 
- 用户：不要用，后台去做 
- 用户： 完成现在这个任务后新备份一个原理图，SAR ADC_5B_POST_SIM，包括那个CDAC的原理图也可以备份，因为后仿真存在寄生，m减到9，再画一份SAR ADC，同样要求更加紧凑，dummy也要撒上去 
- 用户：删掉文件前一定问我绝对禁止删除其他电路模块只允许删除中间太和前一个状态态。 

末次答复摘要：记住了：**删除任何文件或 cell/view 前都先问你**；只允许清理你确认的本任务中间态和上一版，绝不删除其他电路模块。本次没有删除文件。 新的 `SAR_4bit_2G_1p9m_hyj/SAR_ADC_5B_POST_SIM/layout` 已完成： - 独立复制原理图和 CDAC，C8 改为 **m=9**，dummy 已补齐。 - LVS 通过，几何 DRC、ERC 均为 0；保留两项工艺提示。 - 面积 **890.87 µm²**，比初版缩小 **20.58%**。 - 原 m=12 版本和备份均保留，未做后仿真。

### P15 — 01a21ada-adc6-7ae2-8caa-5f64f0b7c7c0

[完整对话](archive/pad-ota-digital.md#p15--01a21ada-adc6-7ae2-8caa-5f64f0b7c7c0) · 状态：completed

- 用户：按照前面我让你干过的活，帮我生成一组TX padring 初版，引脚按照我TXto里面考虑，面积的话项目的核心面积不超过500u×400u，你放PAD ring可以横向纵向再扩展一些比如50u- 

末次答复摘要：已新建 `USB_TX_HW/TX_PADRING_DRAFT/layout`，目前是 **corner＋filler 外围框架**，尚未分配信号 PAD、未跑 DRC/LVS。已有电路未改动，也没有删除文件。 核心预留 **500×400 µm**；现有 IO/ESD 单元深度为 **110 µm**，因此暂定外框 **720×620 µm**。[查看框架](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/compact_work/tx_padring/tx_padring_frame_preview.png) 继续排引脚需要明确两点： 1. “TXto”具体是哪一个？`TX_TOP_HW` 展开后是 **14 根引脚**，`TX_TOP_HW_wocp_bk11242026` 是 **182 根**。 2. 若用近期版本，EN/QEC 等控制总线是通过已有串行接口配置，还是全部独立引出？全部引出需要显著扩大 PAD 环。

### P16 — 01a21b1b-e94e-7113-bb52-d18ed22d0a02

[完整对话](archive/pad-ota-digital.md#p16--01a21b1b-e94e-7113-bb52-d18ed22d0a02) · 状态：completed

- 用户：按照最新时间备份的一版数字引脚用SPI，做好spi的外围PAD就行， 

末次答复摘要：初版已保存到 **`USB_TX_HW/TX_PADRING_DRAFT/layout`**，按最新备份 `TX_TOP_HW_wocp_bk11242026` 整理引脚。 - SPI 外围：SCLK、MOSI、MISO、RSTB。 - 共 **54 个 PAD**；核心预留 **500×400 µm**，外框 **780×740 µm**。 - PAD 外围 **LVS 通过、ERC=0**；DRC 尚余 ESD 钳位宽度和空核心区密度问题。 - 原有模块未改，未删除文件。 [查看引脚图](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/compact_work/tx_padring/tx_padring_pinmap.png) **是否允许把新草稿内的 `F_13_1`、`F_14_0` 两个 filler 实例替换为一个 ESD 钳位单元？** 外框和 PAD 数量不变，已备份。 自动审批拒绝了该实例替换，要求取得明确许可，因此这一步尚未执行。

### P17 — 01a21b84-a08e-7f03-b99e-f387022ad2f5

[完整对话](archive/pad-ota-digital.md#p17--01a21b84-a08e-7f03-b99e-f387022ad2f5) · 状态：completed

- 用户：允许 

末次答复摘要：已完成，保存在 **`USB_TX_HW/TX_PADRING_DRAFT/layout`**。 - 两个 filler 已替换为 ESD 钳位，外框和 **54 个 PAD** 不变。 - **LVS 通过、ERC=0，ESD 错误已清零。** - DRC 尚余 **10 个密度标记及 2 项工艺提示**，需在核心集成和金属填充后复查。 其他电路模块未改，未删除文件。

### P18 — 01a21b91-71aa-7f42-bcc3-c8d9b0877067

[完整对话](archive/pad-ota-digital.md#p18--01a21b91-71aa-7f42-bcc3-c8d9b0877067) · 状态：completed

- 用户：OK现在告诉我这个这个面积四周最多能填多少PAD，能拉出去多少根线 

末次答复摘要：**按当前 780×740 µm 外框、现有 PAD 和 40 µm 单排间距，四周最多排 54 个 PAD；保留当前电源地配置，可以引出 36 根独立信号线。** 四角各占用 110 µm，计算如下： | 边 | 扣除两端转角后的长度 | PAD 数量 | |---|---:|---:| | 上、下 | 每边 560 µm | 每边 14 个 | | 左、右 | 每边 520 µm | 每边 13 个 | | **合计** | | **54 个** | 按一个 PAD 接一根封装引线计算，当前分配是： - **18 根电源／地引线**：11 个电源 PAD、7 个地 PAD。 - **36 根信号线**：其中 SPI 接口及复位占 **4 根**，其余信号占 **32 根**。差分一对占两根。 - 电源地存在重复 PAD，所以这 **54 个 PAD 对应 44 个独立网络**。 **目前这 54 个位置已经全部分配，没有备用信号 PAD。** 这个容量以现有 PAD、40 µm 间距和四角结构保持不变为条件。

### P19 — 01a21b96-4370-7b21-ba24-3d51769e9e48

[完整对话](archive/pad-ota-digital.md#p19--01a21b96-4370-7b21-ba24-3d51769e9e48) · 状态：completed

- 用户：那我现在占满所有的PAD了么，还可以多出来几个引脚 

末次答复摘要：**是，现在 54 个 PAD 全部有用途，备用引脚为 0。** 其中重复的电源／地 PAD 也承担供电，不能算空闲。 保持现有 40 µm 间距，扩大外框可增加： | 外框尺寸 | PAD 总数 | 可新增引脚 | |---|---:|---:| | 当前 780×740 µm | 54 | **0** | | 820×740 µm | 56 | **2** | | 820×780 µm | 58 | **4** | 核心仍可保持 **500×400 µm**。因此，若想预留 **4 个备用信号引脚**，按现有排法把外框宽、高各增加 **40 µm** 就有位置，修改后需重新检查 DRC/LVS。

### P20 — 01a21bad-25a0-7c73-afaa-86d303a79487

[完整对话](archive/pad-ota-digital.md#p20--01a21bad-25a0-7c73-afaa-86d303a79487) · 状态：completed

- 用户：将截图所指 clock/window 版图迁回对应原 cell，面积优化目标 50%；异步回答确认上方为 back_monitor_clk_sample，来源核查实际 OA 名为 backmonitor_clk_sample。
- 过程纠正：旧 window COMPACT 门实现不同，必须保持原 cell 的原电路；真实双孔要求两颗独立 cut。
- 后续过程：展开辅助层级后保留时钟 27 条/window 26 条 guard 的 ROD 关联；230 个局部引脚先固定双孔引出，22 个宏曾通过几何 DRC。
- 最终来源交付：两份正式 `layout_LVS` 均存回原 cell 并复验，clock 11.475×10.88 µm=124.848 µm²、window 12.96×16.4 µm=212.544 µm²；LVS 正确、几何 DRC/ERC 0，各两条提示，MPP/0.15 µm/双孔核实。原电路保留，50% 面积目标未达到。
- 撤回 M6 信号误判：查出为原有浮置电容 dummy，原 MOM PCell 金属参数保留，器件间信号仍满足 M5 以下。
- 用户在列明对象后批准清理 6 个本次私有中间库，来源报告已清理且备份保留；旧 COMPACT 有其他改动、BM50 有父级引用，二者保留。[交付与清理报告](source-docs/138_delivery70.json)。

### P21 — 01a21c85-638c-77e1-84ba-d07da9be468b

[完整对话](archive/pad-ota-digital.md#p21--01a21c85-638c-77e1-84ba-d07da9be468b) · 状态：completed

- 用户：清理此次 CW/BM50 辅助单元，真实电路版图直接归回对应原理图 cell，SAR ADC 直接调用 hyj 库；再次明确 MOS 接口 dummy 要重叠，最终中间实际两条。
- 来源最终报告：18 个 CW+117 个 BM50 共 135 个单元已迁移/清理，反向引用为 0、备份核对完成，保留真实原 cell、旧 COMPACT/RPL2 和恢复文件。
- SAR 初步 wo_bs 提名被后续确认覆盖：用户针对 `SAR_ADC_5B_POST_SIM` 选择“只替换版图实例，原理图我随后调整”。来源已换 hyj 库该 layout；父原图采样未改，父版图仍待接线/核对，不能标顶层 LVS 通过。
- 用户补充“面积猛猛砍”；最终父草稿实测 44.86×60.595 µm，3178.56→2718.2917 µm²、缩小 14.48%，未达 50%；固定子块外框占比 95.60%。计数器宽度/接触、dummy 小缝与 COMPACT 地轨修复后对应子块 LVS/几何 DRC/ERC 通过，不能外推父级通过。[完整交付及证据](source-docs/144_delivery35.md)。

### P22 — 01a21d19-a3f6-7472-9654-eb3a88a026cc

[完整对话](archive/pad-ota-digital.md#p22--01a21d19-a3f6-7472-9654-eb3a88a026cc) · 状态：completed（该轮已答复；5b DRC/副本确认/编辑锁问题仍未解决）

- 用户调用 `$layout`，要求绘制 `SAR_ADC4b_ch1_v2` 4b 2G，模仿先前 5b SAR，强对称、低寄生/短延时，尤其比较器路径；先比较器后逻辑，撒 dummy 电容并压紧面积，MOS 交接能留两条 dummy 就留两条。
- 用户纠正 5b 子单元版图未同步，要求全部回写各自 cell 的 `layout_LVS`，4b 2G 同理。来源确认顶层展开/局部修改与子 cell 脱节，开始逐个更新和验证。
- 当前 4b `StrongARM2_bk` 输入对管/尾管 6.4 µm、CDAC 固定电容倍数 125，按原图保留；比较器连线层次/长度/过孔/接入成对匹配。已标忽略的理想比较器及测试器件不绘入物理电路。
- 来源报告 5b `StrongARM2_review/layout_LVS`、4b `StrongARM2_bk/layout_LVS` 分别 LVS/DRC/ERC 通过，另 10 个采样、位逻辑、异步时钟/共用门子单元回写且 DRC/LVS 通过。4b 首轮 CLK/公共源极短接等问题已修复后验证。
- 后续正在拼 CDAC 和逻辑，计划把 5b 外围 dummy 的 schematic 归属放回对应 CDAC 子单元，保持总量/接法；尚无 ADC 顶层交付或寄生延时/性能验证结果。

- 本次新增：5b 两版 CDAC 已分别回写 `SDAC_SW5b/layout_LVS`、`SDAC_SW5b_POST_SIM/layout_LVS` 且 DRC/LVS 通过，父级已建 layout_LVS；成对连接 LVS 通过，仍在修两处对称金属间距。4b CDAC 共质心、55 个接地 dummy、Calibre 识别 187 个电容，局部修整后完整 DRC/LVS 通过；TSPC 三级换层单孔补双孔、阱缝修复后也通过新 DRC/LVS。
- 4b 异步时钟原图驱动强于 hyj 同名版本，计划保留原尺寸并命名 `asclk_dylogic3_CI1st_2G`。仍在完成采样/时钟和顶层集成，关键路径寄生尚未完成；不能把比较器/CDAC 局部通过当整 ADC 交付。

- 本次后续：5b 两版 CDAC 拼接、两版顶层和已更新子单元均报告 DRC/LVS 通过；旧单元仅有文字 label 而缺原生端口的问题已进入补齐。4b 采样开关、异步时钟及按当前 schematic 修宽的 NAND 也已 DRC/LVS 通过。
- 4b 顶层已写入 `SAR_ADC4b_ch1_v2/layout_LVS`，仍在布线，未完整顶层验证。左右 CDAC 镜像、比较器居中、采样就近，三条参考跨接上 M5 且局部验证通过；比较器/采样节点成对同层宽/过孔。M6 横电源避开采样开关内部 M6 电容，关键路径提取延时尚未完成。此处更新取代前面“采样/时钟尚未通过”和“5b 拼接仍有两处 DRC”的阶段状态。

- 本次更新：4b/5b 等价原理图引用已归回 hyj，4b 时钟明确 `asclk_dylogic3_CI1st_2G`；5b m=12/m=9 顶层再次 DRC/LVS 通过。4b 核心/电源及数字互连补齐后，两处对称采样输出断点已修，**完整顶层 LVS 通过**；新增互连后的几何 DRC 420→46→最新 17 处，仍在修双孔包围/邻距。先前未接完时的 DRC 0 不代表当前版本。
- 4b 候选外框约 35.74×39.48 µm；比较器输出到完成检测两支路规划约 3.65/3.625 µm、换层一致，尚非最终寄生延时验证。可调延时局部 guard 外移 0.05 µm、保持 multi-path，子单元独立 DRC/LVS 通过；4b 仍未最终交付。这覆盖前面“4b 顶层 LVS 未完成”的阶段状态。

- 本次后续：4b 前一版最终 DRC/LVS 通过、ERC 0，保持约 35.74×39.48 µm；33 个有效子单元均有各自 cell 下 layout_LVS，5b 两版/子单元验证清单齐。VPP/VPN、on2/op2 顶层金属及 via 逐层镜像，988 组顶层 via 至少双孔；静态 RC 模板层次过滤仍在修正，不能当提取/延时已完成。
- 用户新增两条消息：要求 **5b、4b SAR 参考 CP5b counter 进一步压缩，MOS 交接留两条 dummy**，未改变 SAR 为一条。新改版已经开始：4b CDAC 收紧列距后 LVS 仍通过，但双孔/连接局部 DRC 待修；采样器 guard 收紧保持 multi-path，5b 侧边开关移到 CDAC 下方还是下一步规划。前一版通过不代表新改版通过，新的最终面积及 RC 尚未给出。

- 本次更新：再压缩的 4b 电容/采样器 guard 与 CDAC 层级、两版 5b CDAC 子单元均已 DRC/LVS 通过；5b 开关排为横排、保留实际两条 dummy 与完整电容 dummy 环。新 5b 顶层时钟移到逻辑两端、触发器排一行，顶层仍未完成验证。
- **4b 旋转时钟驱动的方案违反栅极方向规则**，来源改回原朝向，先前再缩约 15% 估算撤回待修正，不能当最终面积。采样/CDAC、比较器/缓冲关键连线继续按镜像重接。
- m=9 `SAR_ADC_5B_POST_SIM/layout` 被活跃 Virtuoso 编辑窗口锁定，来源已请求用户保存关闭；截至快照未有答复，不能把询问选项或计划写回当执行完成。4b 和另一版 5b 继续；没有新顶层最终面积/全部验证/静态 RC 结论。

- 本次 4b 再压缩版已报告 **LVS、几何 DRC/ERC 通过，33.76×37.30 µm、较前版约小 10.7%**，替代前面的未完成状态。两组比较器相关顶层差分线/via 镜像，新增顶层 via 至少双孔；静态 RC 显示输出/主时钟 C 略降、关键 R 基本持平，但 VPP/VPN C 增约 2.4%–3.0%，未跑后仿。
- 两版 5b CDAC 总成已通过，发现旧顶层 dummy/guard 修补未完整回子 cell，继续回填。展开 27 逻辑实例的操作被来源自动审批拒绝，未见用户同意；后续保留层级方案消除孔阵冲突、两个子单元重新通过，来源已明确不再需要展开，不能把原询问当已获许可。
- 前次阶段：5b 原层级内逻辑行共用重合 guard、寄存器两端加衬底接触，集成井层、对称比较器连接和 M6/M7 电源；当时新顶层未最终验证/报面积。以下最新结果覆盖该阶段状态。

- 最新 m12 信号/电源布线后 **LVS/ERC 通过，34.20×23.945 µm、约小 8.8%**，比较器关键差分线镜像一致；DRC 从约 590→70→35 降至 **9 个时钟口问题**，并未全部通过，当前版与 4b 已备份。密集控制端口采用 M3 横向引出、局部窄线及双孔外移。[m12 当前过程图](attachments/177_progress210_m12_layout.png)
- 为保留双孔，来源拟创建 `SAR_4bit_2G_1p9m_hyj/DFCND4BWP30P140/layout_LVS` 副本，调整一处内部金属接入并仅替换 `SAR_ADC4b_ch1_5b_400M/layout` 的 **5 个实例**。自动审批以可能影响其他设计为由拒绝；来源发出确认请求，**无用户答复、尚未执行**。不是前面的 27 实例展开提议，不得混淆两者状态。
- P22 最终仍确认 4b **33.76×37.30 µm、约小 10.7%、DRC/LVS 通过**；m=9 POST_SIM 仍被 Virtuoso 编辑锁阻挡。轮次已 completed、聊天 idle，**5b 工程未全部完成**，同步不代为答复来源确认或解除锁。S41 尾部复读没有新增/修订消息，应用 notLoaded 不改变已归档交付结论。

### P23 — 01a22000-32e7-7c20-aec3-28819e713828

[完整对话](archive/pad-ota-digital.md#p23--01a22000-32e7-7c20-aec3-28819e713828) · 状态：completed

- 用户要求汇总两个聊天所画的、layout skill 包含的所有版图，“名字即可”；这是本次输出要求，不扩展为所有未来版图答复都只能列名字。
- 来源助手按库列出 68 个名称：`USB_TX_HW` 32 个、`SAR_4bit_2G_1p9m_hyj` 36 个，包含初稿，同一 cell 的多次改版合并列名。名单正文完整保留在上述原始对话；没有新增附件或报告。
- 仅汇总名称，没有新 EDA 验证、版图修改或准则纠正。P22 的 5b m12 仍余 9 个时钟口 DRC，DFCND4BWP30P140 副本及 5 个实例替换未获答复/执行，m=9 编辑锁未报解除；不能把名单理解为全部工程已完成。

### P24 — 01a22075-2686-7432-b976-408b3a2604cd

[完整对话](archive/pad-ota-digital.md#p24--01a22075-2686-7432-b976-408b3a2604cd) · 状态：completed

- 用户提供后仿错误截图，要求处理 4b SAR 端口/Calibre 问题，并明确后续所有版图优先调用已有子版图；`INV_CLK_6X` 等用 hyj 库，`INVX64_lvt` 优先 USB_TX_HW，复用前核对当前参数/接口。
- 报错调用 75 个端口而模块定义 48；当前原图/symbol 81，物理 PEX 48。来源诊断 DOUTA/DOUTB/Din 等测试总线及 128 条 dummy/层次导入映射告警，写入先被自动审批拒绝，**用户随后明确允许修复并验证该 4b Calibre view/专用配置**。
- 临时视图验证后已更新正式 `SAR_ADC4b_ch1_v2/calibre`：补 33 个兼容接口而保留物理 48 个，**81/81 逐端口一致，Calibre 导入 0 warnings / 0 errors**；1,678 提取器件、50,586 R、22,548 C 及全部连接/参数保留。
- 同库 TB `test_SAR_buffer_w_FVF_buffer_bk1017/config` 网表与 Spectre 展开通过，Spectre 仍有 11 条模型/Verilog-A/选项提示；未跑性能后仿，schematic/symbol/物理版图未改，备份保留、无删除。导入配置持久化；当前打开的 Virtuoso 需来源用户加载一次配置并在 TB 重建网表，该手动步骤尚未见完成回报。[交付说明](source-docs/180_交付说明.md)
- 复用偏好已写入项目 AGENTS.md；没有批量替换旧实例。P24 的 4b 修复许可不批准 P22 的 5b 副本/5 实例替换，也没有解决那里的 9 个时钟口 DRC 或 m=9 编辑锁。

### P25 — 01a220b4-0433-7413-bb7c-78abf3585e03

[完整对话](archive/pad-ota-digital.md#p25--01a220b4-0433-7413-bb7c-78abf3585e03) · 状态：interrupted

- 用户要求 4b SAR 从比较器开始压紧上下间距并增强对称性；**poly 能短就短，只有 poly→M1 接触允许单孔**，金属跨层仍双孔；沿用已有库，更新用户删除的 pin，最终只保留一个正式 calibre。
- 来源重新核对原图/symbol 均为 **48 个端口**，P24 的 33 个兼容端口需随新提取去掉。INV_CLK_6X 已引用 hyj/layout_LVS，USB/INVX64_lvt 继续核对等效性。比较器上方两排合计下移 **0.35 µm**、poly 接触靠近栅端，临时候选开始验证；当时未覆盖正式 view。

### P26 — 01a220bd-6bbd-7b62-9d9e-11293581383c

[完整对话](archive/pad-ota-digital.md#p26--01a220bd-6bbd-7b62-9d9e-11293581383c) · 状态：completed（阶段答复，不是工程完成）

- 仅来源助手状态答复，无新增用户消息：比较器候选压缩 0.35 µm、短 poly、金属双孔；正式 layout_LVS 未覆盖、DRC/LVS 未确认，新原图 48 端口已核对，多余视图未删。后续 P27 的通过结果取代本阶段未确认状态。

### P27 — 01a220bd-f218-7ee0-82b6-c7effb082af8

[完整对话](archive/pad-ota-digital.md#p27--01a220bd-f218-7ee0-82b6-c7effb082af8) · 状态：completed（下列早期未完成项已由末尾交付取代）

- 用户要求继续优化到 SAR ADC TOP。来源报告比较器 **LVS/几何 DRC/ERC 通过，高度 4.75→4.40 µm、比较器面积约少 7.4%**，器件参数不变。USB_TX_HW/INVX64_lvt/layout_LVS 的器件/金属/过孔等效已核对，可切换引用。
- 用户已明确允许在重提取并验证通过后只删除 **SAR_ADC4b_ch1_v2/calibre_portfix222**，保留备份；该精确对象已获授权但截至快照未报告删除，其他 cell 的 Calibre 不动。
- 用户以 SAR_DYN_BITLOGIC_V3 截图强调已有完整模块直接调用；来源确认顶层 I1<1:3> 和 I82<4> 已引用 hyj 下该模块 layout_LVS，保留层级。
- 当前集成顶层 **LVS/几何 DRC/ERC 通过**，全层级无单孔金属跨层连接，比较器 poly 接触为获准单孔。**正式 layout_LVS 回写、48 端口 Calibre 重提取、新 TB 核验及临时视图删除仍未报告完成**；P24 的旧 81/81 和 P22 的旧 RC 不能冒充新版本验证。

- **P27 后续已交付**：用户再次要求完整模块都直接调用，TOP 44 个实例均为层级引用，INVX64_lvt 已绑定 USB_TX_HW；比较器及 TOP DRC/LVS/ERC 通过，比较器面积少 7.37%，TOP 外框报告不变。48 端口正式 calibre 导入零告警/零错误，1,678 器件、87,636 R、36,591 C 保留；已精确删除 calibre_portfix222 并保留备份。
- 静态 PEX255 对 PEX167：on2/op2 C 增 2.68%/3.75%，CLKC C 降 1.13%，无性能后仿。独立提取 TB 加载 0 errors/13 warnings；**用户 config 默认仍为 schematic DUT**，后仿需选 calibre 并 Recreate，I108.I2:7 旧保存项无效。[交付与八份关联证据](source-docs/186_delivery263.md)。本结果取代 P27 前面待回写/待提取/待删除状态，但不覆盖后续 P28 新版。

### P28 — 01a220de-0fca-70a2-a298-a379440c63c2

[完整对话](archive/pad-ota-digital.md#p28--01a220de-0fca-70a2-a298-a379440c63c2) · 状态：completed

- 用户纠正目前仅布局对称、走线不对称，并要求进一步压缩间距。来源发现正式 layout_LVS 已不在，当前 layout 是原始参考；用户明确选 **layout_work247 继续优化并恢复 layout_LVS**，不是自行覆盖当前参考版。
- 重做 COMP_OUTP/N 扇出绕行/转层和比较器再生交叉段；比较器 **6.33×4.22 µm、较 4.40 高度版再小约 4.1%**，TOP 外框暂不变。外侧扇出逐层镜像、交叉线配平。
- 先前阶段 TOP 通过时比较器独立尚有 **4 处 M6 标记**，被 TOP 电源金属覆盖；[过程图](attachments/187_routes280.png)。后续已在子单元补平并复验，以下最终结果取代该未完成状态。
- **P28 最终已交付**：`top284_symmetric_routes` / `cmp284_symmetric_smooth` 正式 layout_LVS，44 个子模块继续复用，子块与 TOP 均 LVS/几何 DRC/ERC 通过，各保留两项全局工艺 warning；原始 layout/work247/schematic/symbol 哈希未变，本轮无删除。外侧限定区域的 M1–M5 镜像与再生段中心对称不代表所有 TOP 网络完全匹配。[交付报告及 10 份证据](source-docs/199_delivery291.md)、[最终图](attachments/197_routes287.png)
- **PEX285/48 端口 calibre 已更新**：1,678 器件、87,744 R、36,629 C 完整保留；CalibreView 零告警/零错误，xRC formatter 仍有 16 warnings。相对 PEX255，COMP_OUTP/N C **+6.437%/+4.539%**、对应测量 R 变化均不足 1%；不宣称速度改善。独立 TB 加载 0 errors/13 warnings/7 notices，但 **config 默认仍为 schematic DUT**，后仿需绑定 calibre 并 Recreate；未性能后仿。

### P29 — 01a22bec-96e8-76a1-bc8f-78c88b09a5c9

[完整对话](archive/pad-ota-digital.md#p29--01a22bec-96e8-76a1-bc8f-78c88b09a5c9) · 状态：completed

- 用户要求为 layout skill 和两聊天创建 GitHub 仓库；来源本地准备私有 layout-knowledge、77 轮/1363 条消息的文本快照，首次登录未完成，此时尚未上传。

### P30 — 01a22bf8-68f8-7c13-8ea2-98c3ee49efab

[完整对话](archive/pad-ota-digital.md#p30--01a22bf8-68f8-7c13-8ea2-98c3ee49efab) · 状态：completed

- 用户要 GitHub 登录网页，来源提供登录入口；没有仓库发布动作完成记录。

### P31 — 01a22bfe-2ee3-77c3-b62c-62beceaa4929

[完整对话](archive/pad-ota-digital.md#p31--01a22bfe-2ee3-77c3-b62c-62beceaa4929) · 状态：completed

- 用户表示已登录；来源会话未能核实已登录页面，页面登录不能视为后台发布已获凭据或上传完成。

### P32 — 01a22c00-ab20-7451-b697-73f43bfb851e

[完整对话](archive/pad-ota-digital.md#p32--01a22c00-ab20-7451-b697-73f43bfb851e) · 状态：completed

- 用户附登录截图并要求后台操作；来源识别账号 dlutICengineer，后请求设备授权。一次性设备码已从新档案移除，正文有标记，身份与原因见 archive/redactions.jsonl；不保存或重用凭据。

### P33 — 01a22c06-d7e0-72e2-a4a5-c253dc81573a

[完整对话](archive/pad-ota-digital.md#p33--01a22c06-d7e0-72e2-a4a5-c253dc81573a) · 状态：completed

- 用户确认授权并附成功截图。来源报告私有仓库 https://github.com/dlutICengineer/layout-knowledge 已创建并上传 123 个文件，含当时 77 轮/1363 条消息快照；Git 推送失败后采用 API。截图未上传，此时还没有自动同步。本同步只归档声明，未检查远端。

### P34 — 01a22c0d-938e-74f3-a029-ff7a2ed55591

[完整对话](archive/pad-ota-digital.md#p34--01a22c0d-938e-74f3-a029-ff7a2ed55591) · 状态：completed

- 用户要求每半天更新 GitHub。来源报告启用“Layout 知识库 GitHub 同步”，每 12 小时检查、有变化才推送，保留每小时聊天→技能任务；失败通知、排除凭据/图片/版图数据库。不称实时同步，不在本轮重复创建任务。

### P35 — 01a22c10-229a-7d61-9400-22036e817a9c

[完整对话](archive/pad-ota-digital.md#p35--01a22c10-229a-7d61-9400-22036e817a9c) · 状态：completed

- 用户要求单独创建聊天并置顶；来源报告完成“Layout 知识库 GitHub 自动同步”，ID 01a22c11-2aa5-7a30-a861-cd0b0423e01b，12 小时任务迁入并保持启用。本次不读该第三聊天、不管理其任务。

### P36 — 01a22ce4-c1e1-7560-ba24-0612779c5dae

[完整对话](archive/pad-ota-digital.md#p36--01a22ce4-c1e1-7560-ba24-0612779c5dae) · 状态：completed；FVF layout_LVS已交付，LVS/ERC/几何DRC通过，未PEX/后仿

- 用户要求参考之前放大器布局绘制 input buffer、补 dummy，并做好输入管源体短接。[目标截图](attachments/238_codex-clipboard-ef62d1cc-dc4b-436a-89e3-e6d94fcf69b5.png)对应 SAR_4bit_2G_1p9m_hyj/FVF_BUFFER。
- 来源识别输入/调节 PMOS 的体分别接 VOUTP/VOUTN；拟左右独立 N-well、tap 接本路源/输出、与 VDD 阱隔离。旧 layout 为未布线旧摆放，缺两只调节输入管、部分网名过时。
- 初期输入管放入layout_LVS后补源体/阱环、对称布线；后续验证与最终交付如下，早期未通过状态已被取代。
- C0/C1 删除重建在来源被审批拒绝，随后原位修参数、未删除实例。该处理不引出本任务的新审批或工程操作。
- 闭合MPP端点生成失败后，来源先检查未遗留部分图形，再修参数；四组阱环保存后ROD完整性通过。首轮DRC涉及栅接触/不同电位N-well间距等问题（来源称本工艺需0.8 µm），逐项修正并核对9端口及全部器件连接。
- **最终layout_LVS**：34.30×13.25 µm、454.475 µm²；LVS CORRECT、ERC0、几何DRC0，两项工艺全局提示保留。607金属via阵列无单cut，无M5以上信号；M12/M14、M11/M15各2列dummy，四对关键网金属/过孔镜像核对。
- DRC已过仍发现电容接地落点到输出guard仅0.145 µm，最终修成VOUTP/VOUTN最小0.155 µm并复验；VDD/GND对应最小0.195/0.345 µm。用户0.15准则独立于DRC。
- 最终fvf26仅元数据更新、几何与fvf25验证一致，原schematic/symbol/layout哈希保持。**PEX和后仿均not_run**。[完整验证](source-docs/241_fvf_delivery.json)、[最终图](attachments/240_fvf25_layout.png)。不声称寄生/性能达标。
- 完整17条消息、15项产物引用、3页轮内补读；本次新增9条助手消息、2图和1报告，无新用户准则。

### P37 — 01a22f1e-9266-77a0-b188-968490c8a34c

[完整对话](archive/pad-ota-digital.md#p37--01a22f1e-9266-77a0-b188-968490c8a34c) · 状态：completed；维护提醒的助手确认

- 1条助手final_answer，无可见userMessage/附件/产物引用；触发元数据为codex_app.send_message_to_thread。
- 助手确认下次版图操作前重读三份准则，局部例外不推广、历史验证不代替当前验证。这是维护回执，不是新增人工教学、规则修改、工程授权或已经执行的新验证。
- P36完整尾部已复读且正文/产物引用保持；本轮归档不代做来源工程任务，也不向任何聊天发送消息。

### P38 — 01a22fea-0c0d-7160-b37e-614ecbe40bf7

[完整对话](archive/pad-ota-digital.md#p38--01a22fea-0c0d-7160-b37e-614ecbe40bf7) · 状态：completed；历史压缩版已交付，后被P39纠正取代

- 用户明确整个bbox至少减75%，器件也压紧、guard可阶梯、下方对称。454.475 µm²基线对应≤113.61875；当前输入有源区87＋电容48.21 µm²已超目标，不授权改参数。[当时图](attachments/249_codex-clipboard-fb1fe5cb-fa21-4a16-b17b-28c01e24418c.png)、[guard示意](attachments/250_codex-clipboard-a2061734-916a-4de8-8b0d-207ec4cb5f21.png)。
- [fvf31竖向初稿](attachments/251_fvf31_layout.png)因栅方向改上下镜像/M6横M7竖；收敛金属/过孔后正式layout_LVS为294.65 µm²、少35.17%，阶梯整体MPP、独立源体阱/原参数/两dummy保持，双孔、guard最小0.175 µm。[历史fvf40](attachments/254_fvf40_layout.png)。
- 最终LVS正确、几何DRC/ERC0，两提示，明确未PEX/后仿，75%未达。输入上下分离被P39否定；当前布局与面积见P39，不继承本版guard值。本轮16消息（3用户13助手）、7引用（5文件2图像）、2页补读，本次补1图。

### P39 — 01a2301c-1dba-7152-bfbf-e219cb980909

[完整对话](archive/pad-ota-digital.md#p39--01a2301c-1dba-7152-bfbf-e219cb980909) · 状态：completed；恢复左右相邻输入对管，当前FVF交付

- 用户纠正勿大改布局、输入对管勿离太远，按[原布局参考](attachments/255_codex-clipboard-4e2fcd45-4fbc-4039-9351-c73679daa4e3.png)恢复左右同排/电容在上/小管靠中轴，明确dummy自行加原理图。独立源体阱保持，隔离仍合法。
- MD_P/MD_N已同步schematic，原功能器件参数/连接不变；四组输入/调零/输出/反馈金属与过孔镜像，局部短接/via/dummy边界/接地已修。[阶段图](attachments/256_fvf52_layout.png)。
- 正式FVF_BUFFER/layout_LVS已更新，[最终图](attachments/257_fvf55_layout.png)35.50×12.05 µm=427.775 µm²，较最初少5.9%、75%未达。LVS正确、几何DRC/ERC0、两提示，未给本轮PEX或性能结果。本轮8消息（1用户7助手）、8引用（6文件2图像）、1页补读，3张唯一新图。

### P40 — 01a23030-b804-7d02-b4ee-e561437745ca

[完整对话](archive/pad-ota-digital.md#p40--01a23030-b804-7d02-b4ee-e561437745ca) · 状态：completed；来源仅删除FVF两中间版

- 用户要求删除中间态、留最终；来源核对备份后仅删layout_compact31/layout_pair51，优化版保留layout_LVS；原layout/schematic/symbol/备份清理前后未变，其他模块未动。此许可不扩展为常设清理权限，同步未执行删除。
- 本轮4消息（1用户3助手）、2文件引用，无补读/新图；schematic未变是相对清理前，P39新增dummy仍保留。

### P41 — 01a2303f-97d4-77d3-a3a5-735fef0349d7

[完整对话](archive/pad-ota-digital.md#p41--01a2303f-97d4-77d3-a3a5-735fef0349d7) · 状态：completed；两SST模块main观察端口与正式提取已交付

- 用户L1＋后补L4已引出，真实 **L<1>/L<4>**，U_PLUS I497/Y与U_MINUS I486/Y，各INVX192_ulvt驱动main22slicer原接法保留。两顶层schematic/symbol及四子单元同步，标量口141→143、总线列项11→13；现有M5设0.30×0.08 µm观察pin，无新增长线/转层。
- DIFF正式 **layout_LVS7/calibre_LVS7**，复用TX_CHAIN补原图两C0并同步TX_CHAIN pin；POST正式 **layout/calibre**，原图无两电容所以未添加。原功能实例参数/连接保持，逐层/保存后对应详见[本版报告](source-docs/258_RESULT.txt)。
- 六schematic Check and Save零告警/错误；两块独立LVS CORRECT、143/143、ERC0、几何DRC0，各两工艺提示。RCC提取PDB各45/FMT各16 warnings、0 errors，nominal thickness等提示保留；Calibre导入和临时/正式Spectre网表均0告警/错误，全部R/C端点和值与物理参数核对一致。
- 复制正式view后过期连接检查状态已刷新并独立回读。旧正式提取替换，仅本次两calibre_L1L4_check临时view删、备份保留；未性能后仿，ADE旧端口缓存需刷新/Recreate。本轮13消息（2用户11助手）、22文件引用、1页补读，新存1报告；S53合入另行验证。

### P42 — 01a23083-a614-7cf3-9f93-b9c88b9748be

[完整对话](archive/pad-ota-digital.md#p42--01a23083-a614-7cf3-9f93-b9c88b9748be) · 状态：interrupted；用户未写完的main RC请求

- 拼接用原版、L1/L4边沿慢/负载大、以节点RC常数小为目标，正文止于“然后把INV192_ulvt”。只有1用户消息，无产物/轮内分页；不是读取截断，不补写内容或标为工程完成。完整后续要求与范围纠正见P43。

### P43 — 01a23085-1168-73b0-8a85-e9a6d4ca89c5

[完整对话](archive/pad-ota-digital.md#p43--01a23085-1168-73b0-8a85-e9a6d4ca89c5) · 状态：completed；独立inv256已交付，CC未低于原192

- 用户将两SST覆盖范围收窄为 **SST_DRV_POST_SIM_inv256**，原两SST/INV192保留；[原L4波形](attachments/259_codex-clipboard-cef54769-1ca2-406d-aafe-4a0e56e6fed9.png)近30 ps/50 ps周期仅用户观察。N/P宽4/3、26.88/34.56 µm/L30 nm、4×32指已落实。
- 用户新增教学：补M6横向DVSS，信号加宽同时拉开信号间距、主要降CC且不套电源线；来源已写准则，本同步保留补出处。[INV图](attachments/261_inv256_15.png)4条0.32 µm M6 VSS到DVSS，最终main M4宽0.16 µm/data2间隙0.125 µm、另一侧0.085，早期双侧0.135未通过。
- schematic/symbol/layout/calibre已保存，独立INV/TOP LVS/ERC/几何DRC通过，两工艺提示；143端口/全部器件及80585R、41496C网表核对通过，CalibreView/网表生成0告警错误，xRC PDB45/FMT16提示保留。原文件哈希不变、不删他模块。
- [typical完整对比](source-docs/262_RESULT.txt)：L4 R28.1091→25.5421 Ω（−9.13%），CC55.7531→59.8416 fF（+7.33%），总C58.2114→61.9789 fF；L1CC+7.76%。同尺寸256相比布线C下降，但均值布线矩改善/最大值变差，输入附加C也增，未后仿、不称30 ps已修。28消息（7用户21助手）、31引用（30文件1图像）、4页补读；AI模型设置消息不当PDK变更。

### P44 — 01a230eb-ce04-70e3-83fe-1ed74192f83e

[完整对话](archive/pad-ota-digital.md#p44--01a230eb-ce04-70e3-83fe-1ed74192f83e) · 状态：completed；中心汇流候选无净改善，已恢复17版

- 用户要求继续降CC并说明恶化项；保持独立inv256/256尺寸。分区确定L4较192约3.77 fF额外总C中3.75来自INV内部，转向中心输出汇流。
- 候选20独立INV/TOP LVS/几何DRC/ERC通过，全耦合PEX却显示L4 CC59.8416→59.8824 fF、R25.5421→29.2761 Ω（+14.619%）、最大布线矩2.0170→2.1371 ps。避控制线公共串联段≈2.8664 Ω解释约77%新增R。已拒绝候选20、恢复17版并精确几何/器件/端口核对与INV/TOP复验；正式calibre从未被20覆盖且哈希保持。原256前级附加布线C较192增10.28%–11.55%仍在，无瞬态/眼图/PVT。[报告](source-docs/267_FURTHER_RC_RESULT.txt)、[弃用候选20图](attachments/266_inv256_20.png)。
- 14消息（2用户12助手）、7引用（6文件1图像）、2页补读；本次新增8助手消息、1图/1报告。试验完成不等于继续降CC成功。

### P45 — 01a2312e-5932-7c30-a790-6064c348db22

[完整对话](archive/pad-ota-digital.md#p45--01a2312e-5932-7c30-a790-6064c348db22) · 状态：completed；两模块时钟/FF寄生优化与正式calibre交付

- 用户要求CLK_2G_BUF/ADC1_CODE_DIGITAL尤其时钟及触发器寄生优化，明确不查具体时序；联合后仿异常未证明修复。CLK/layout_LVS_RVIA及ADC/layout_LVS、calibre已更新，器件/端口/原图保持。
- ck_2gb信号CC−12.146%，ADC两时钟R−7.446%/−10.462%，Q3/Q4互耦−39.926%；net96总C+1.066%、DOUT2和部分FF内部响应恶化。FF拉直先拟撤回，隔离比较后最终保留；ADC07与PEX05几何精确一致，6/49端口及全部RC网表核对，LVS/DRC/ERC通过，两工艺提示保留，无性能后仿。
- 精确获准3临时calibre已删并留备份；23消息（4用户19助手）、23文件引用、3补页，1用户图/1报告。[报告](source-docs/270_RESULT.txt)、[截图](attachments/269_codex-clipboard-6bf7f6d0-0e31-44e2-8c97-d27b95f7657f.png)。

### P46 — 01a23163-01b2-75f2-bff1-553a74ef16ab

[完整对话](archive/pad-ota-digital.md#p46--01a23163-01b2-75f2-bff1-553a74ef16ab) · 状态：completed；新原图版三模块正式交付，5临时view清理未获准

- CLK I0/I1层级复用INVX8_lvt/layout_LVS、ADC I2670–I2673复用INVX4/layout；原INVX4两view按用户明确要求修为2指N210/P270 nm、L30 nm、10 nm局部补偿，宏观布局保持，ADC第二级x0.13 µm修实际两dummy。
- 最终仅保留CMP及ADC的I31/I28 net6各3段M4→2段；net015/net03改M5因电源C/RC恶化已撤回。ADC两net6总C−0.84%/−2.87%、信号CC−1.17%/−4.02%，但I31/net6、net03、CMP CLK矩+0.40%/+1.20%/+3.32%，最大门极R仅少约0.088 Ω至约2046.6 Ω，未证明时序修好。
- CLK10、ADC/CMP15及INVX4/layout_LVS06 LVS/ERC/几何DRC通过，保留2工艺提示；INVX4/layout只在ADC上下文验证。三个正式calibre重提并核对6/49/20端口及全部R/C/MOS参数，旧INVX4独立calibre未提；保护33OA不变。
- P46当时5个acm临时view待确认而保留；P54后续仅清理CLK/ADC三项，CMP两项仍无清理回执。不套用P45的3个acp旧许可。23消息（2用户21助手）、14文件引用、4补页，增10助手消息/9引用/1报告。[正式报告](source-docs/283_RESULT.txt)。

### P47 — 01a23213-a4cd-7281-8c38-75139d674a0d

[完整对话](archive/pad-ota-digital.md#p47--01a23213-a4cd-7281-8c38-75139d674a0d) · 状态：failed；准备阶段中断，后由P48请求继续，未工程交付

- OTA_NOISE_CC_lvt_2全部MOS/dummy换LVT，MOS尺寸、排布和原图连线保持；R/C m1且等效值不变，同步版图/检查对称。限定新变体，不是S57原OTA。
- 来源核到22MOS、C1单体目标127.4724 fF、两R目标799.245/199.81125 Ω；编辑锁未确认释放，R1单段合法范围不支持约199.8 Ω，PCell内部并联分段仍研究。无正式写回/DRC/LVS/PEX完成证据。
- 8消息（2用户6助手）、4文件引用、无补页；新增1用户图。[截图](attachments/289_codex-clipboard-ced322b6-f6fa-4d3d-9823-6b5d836aff3b.png)。

### P48 — 01a23525-b5bf-7fe0-b7c9-185872b89234

[完整对话](archive/pad-ota-digital.md#p48--01a23525-b5bf-7fe0-b7c9-185872b89234) · 状态：completed；OTA正式schematic/layout_OPT_RVIA完成，旧calibre不适配

- 22原图/61物理MOS含dummy全LVT、MOS尺寸/m/map/连线保持；R/C外部m1仅改变无源等效实现。R0两/R1八个400×990 nm原段并联，799.245/199.81125 Ω保持；C1 92指、lr2.12 µm、127.476 fF，偏差+0.0036 fF/+0.00282414%披露。
- C/R0 x37.115 µm居中、四对dummyR镜像，5MPP/M6桥保留；底边+1.025 µm、面积366.802→386.81025 µm²（+5.45%），仅新增R/C接入对称核验，不称全OTA镜像。
- 正式native重开与候选一致，8口LVS正确/ERC0/几何DRC0，两提示；484顶层metal via共6676cut、每对象≥2，非全部PCell内部孔审计。
- 仅两个OA文件变化，原layout、symbol、schematic_POSTSIM、calibre及原OTA_NOISE_CC保持。未PEX/性能后仿，旧calibre不得当新版提取。
- 13消息（1用户12助手）、13引用（9文件4图像）、1补页；本次增2助手消息/1报告，重复work14图按哈希复用。[正式报告](source-docs/294_RESULT_20261202.txt)、[最终几何图](attachments/293_work14_layout.png)。

### P49 — 01a236c9-3bf7-7ed0-972b-dede5a04dccd

[完整对话](archive/pad-ota-digital.md#p49--01a236c9-3bf7-7ed0-972b-dede5a04dccd) · 状态：completed；原192SST只读CC诊断完成

- 实际第三路SD_OUT3/SDB_OUT3；电阻连通分组统计含电源CC、Cg另列，不含MOS本征。L1/SD3总CC55.802085/17.116594 fF，差38.685491/比3.2601；TST/电源/数据/其他占差50.58/27.69/18.23/3.50%。
- 自身22/4slice的TST27.524867/4.972998 fF，单slice1.251130/1.243250；不是全TST类别27.613801/8.046327。L1驱动侧17.996943/负载37.805141 fF、含M5连接，SD3外驱动不在cell内。
- main/第三路M4长19.03/26.23、同宽0.13 µm，main长直段夹在两邻线间各0.10 µm。导出无逐电容位置/层，不能归因到单图形。只读现有正式PEX/哈希核对，无改版图/新EDA/性能签核。
- 6消息（1用户5助手）、4文件引用、无补页；本次补1助手/1引用/1报告。[详细诊断](source-docs/303_RESULT.txt)。

### P50 — 01a236ff-33be-7c71-9f08-42158b4860ab

[完整对话](archive/pad-ota-digital.md#p50--01a236ff-33be-7c71-9f08-42158b4860ab) · 状态：completed；明确先不改，先说明方法与代价

- 用户要先了解降CC方法/走线损失再决定。来源提出短栅接入、加邻距、局部Y汇流及换层，披露R/线长/via/面积/邻通道/电源C代价；候选0.15–0.20 µm非用户规则或已实施。
- 两邻数据线共5.09 fF仅9.1%总CC，不能全部消除；引用独立inv256中心馈电CC未降/R+14.62%旧失败，不是原192本轮结果。无新PEX/候选改动。3消息（1用户2助手）、无工具引用/补页；[既有试验记录](source-docs/267_FURTHER_RC_RESULT.txt)。

### P51 — 01a23702-335b-79c3-bae8-59f30c353f5d

[完整对话](archive/pad-ota-digital.md#p51--01a23702-335b-79c3-bae8-59f30c353f5d) · 状态：completed；条件讨论面积增加与供电取舍

- 用户问能接受面积或电源布线取舍能否改，未给实施选择或允许IR/EM损失。来源建议先增面积/通道、局部电源避让，区分布线不整齐与真实供电阻抗恶化；仍未改正式版。
- 电源CC13.57/驱动侧11.72 fF不能全视为可挪走；保持电源能力、多cut和既有层分配是助手方案。3消息（1用户2助手）、无工具引用/补页。[现有拆分](source-docs/303_RESULT.txt)。

### P52 — 01a23704-47d7-7150-acbe-68bac734ea27

[完整对话](archive/pad-ota-digital.md#p52--01a23704-47d7-7150-acbe-68bac734ea27) · 状态：completed；追问原192总CC集中区域

- 来源重述TST27.61/49.5%、电源13.57/24.3%、数据10.17/18.2%、其他4.45/8.0%，分母为L1总量；负载37.81/驱动18.00，TST_MIDDLE14.74、Y→输入约4.60 fF。Cg2.35及MOS本征不在总CC内。
- 2消息（1用户1助手）、无工具引用/补页、无新设计动作。[拆分报告](source-docs/303_RESULT.txt)。

### P53 — 01a23705-9657-7623-9cee-79667950486b

[完整对话](archive/pad-ota-digital.md#p53--01a23705-9657-7623-9cee-79667950486b) · 状态：completed；允许面积增加时的粗估，未采纳/未验证

- 来源在保192尺寸/22slice前提下估计可争取5–10 fF，即55.80→约46–51 fF（9%–18%），实际可能更低；分区1–3/2–4/2–3 fF为目标预算，不是已提取可删电容。
- 来源建议先约10%并守信号R/供电，不承诺30%/50%或面积百分比等比例换CC。没有用户采纳、候选实施或新PEX结果，先不改要求继续适用。2消息（1用户1助手）、无工具引用/补页。

### P54 — 01a2370e-04ae-7772-a8cb-212200077758

[完整对话](archive/pad-ota-digital.md#p54--01a2370e-04ae-7772-a8cb-212200077758) · 状态：completed；CLK/ADC三份acm临时提取清理完成，各保留calibre

- 用户限定CLK_2G_BUF及ADC1_CODE_DIGITAL；来源核对CLK10/ADC15为正式calibre，备份后删CLK的calibre_acm_10及ADC的calibre_acm_14/15。原图/物理版图/正式提取未改，four_bits_comparator两份临时view不在范围。6消息（2用户4助手）、2文件记录/3路径、0补页，2用户图。

### P55 — 01a23724-8062-7c20-b2ed-ca7c491f9238

[完整对话](archive/pad-ota-digital.md#p55--01a23724-8062-7c20-b2ed-ca7c491f9238) · 状态：completed；4b比较器三角双高只读定位，未实施修复

- TEST_ADC_CP_POSTSIM/Interactive.336绑定与正式calibre一致；net02/eql→I27/net03毛刺被I31主锁存成约0.49 ns错误A_greater，B仍高。TT约62 ps毛刺、D回低到CLK仅5.3 ps，FF20.6 ps仍未恢复；同相FF时钟skew<0.1 ps。TB主动50 mV扰动非IR drop，旧前仿INVX2/现INVX4非同版。12消息（2用户10助手）、22引用（21文件1图像）、1补页、2用户图；无新仿真/工程修改。[诊断](source-docs/309_诊断报告.md)、[内部波形](attachments/308_three_corner_capture.png)。

### P56 — 01a2373c-e537-73e0-92c4-eb7fd9274a37

[完整对话](archive/pad-ota-digital.md#p56--01a2373c-e537-73e0-92c4-eb7fd9274a37) · 状态：completed；说明比较器CLK/CLKB补延时位置，未执行

- 来源建议I2670/Y(net96)→两级INV→I2613/CLK，I2673/Y(net95)→两级INV→CLKB，同型同尺寸、保极性、额外30–50 ps仅起始试验；不延后I72<1:4>数据采样、不在net03/D补。需三角/下一拍检查，不是用户固定准则或修复保证。2消息（1用户1助手）、无引用/补页。

### P57 — 01a2373e-0829-7de2-a6d9-c8a31c702c3c

[完整对话](archive/pad-ota-digital.md#p57--01a2373e-0829-7de2-a6d9-c8a31c702c3c) · 状态：completed；用户箭头图确认位置，仍方案问答

- 来源确认现有第二级INV之后、比较器之前两支路补延时。截图符号文字为four_bits_comparator_clock_control，与P55诊断four_bits_comparator名字不同；后续重读当前master/接口，不能沿用旧验证。2消息（1用户1助手）、0引用/补页、1用户图。[位置图](attachments/310_codex-clipboard-7ec603a3-252a-42d5-902d-9435bf3da6e6.png)。

### P58 — 01a2373e-6966-7b83-8434-50a97664fd6a

[完整对话](archive/pad-ota-digital.md#p58--01a2373e-6966-7b83-8434-50a97664fd6a) · 状态：completed；交换采样时钟的条件问答，未执行

- 来源按交换比较器CLK/CLKB理解：相移半周期量级，可能与I72数据采样同相造成DOUT_delay竞争及跨拍变化；建议保相位试小延时，若交换须成对并查码/判决对应和hold。P58时未实施或获采纳；后续P59按用户已修改的新原图获准补版图/提取，不能继续套用旧先不改边界。2消息（1用户1助手）、无引用/补页。

### P59 — 01a23746-5ea8-7cb1-a4a4-f97b743e71f4

[完整对话](archive/pad-ota-digital.md#p59--01a23746-5ea8-7cb1-a4a4-f97b743e71f4) · 状态：completed；ADC新延时版layout/calibre交付及两临时view清理完成，时序未复验

- 用户已改延时原图，来源仅ADC按4INV＋6TG更新，实际每相原INV→TG→原INV→TG→新INV→TG→新INV，EN=DVDD_NOISE/ENB=DVSS、不交换时钟；754/756旧实例保持，仅移I2670/I2673、增I0–I9。114变更顶层via为84双/30四cut，3原生MPP延长，bbox684.0893 µm²（+2.6429%）。
- adl09 LVS/ERC/几何DRC通过、2工艺提示；typical RCC error nets0/errors0、formatter16warning；导入0/0，49口/2710MOS/62804R/29962C正式重开逐项匹配。07→09同电路M3长干改M5，末端两时钟C约少0.9%/1.0%，输入CK_2G/CK_2GB C增约1.018%/0.531%，net013最坏R+1.63Ω且一阶矩增加。不是性能时延结论，未三角瞬态。
- 用户精确批准的layout_adl_work/calibre_adl_09已清理、备份保留；正式哈希/重开保持。15消息（2用户13助手）、18引用（13文件5图像）、2补页；本次增2助手/1文件引用/1报告。[完整报告](source-docs/317_RESULT_20261203.txt)、[09整体](attachments/316_whole_09.png)。

### P60 — 01a23a5c-55fb-7e20-9c5b-13c7616640df

[完整对话](archive/pad-ota-digital.md#p60--01a23a5c-55fb-7e20-9c5b-13c7616640df) · 状态：completed；eql两种原因只读诊断

- Interactive.341/340同新增延时电路，后仿匹配正式提取。SS相等窗口69→39 ps、net3低11.25 ps、eql峰0.878→0.181 V；另一处CK_2G晚30.021 ps跨理想ADC码1/0边界，后仿A=B=0使7.85 ns持续高正确。I72/XNOR/等值树优先核查，不只放大I9；无新仿真/设计修改。
- 保存三角0–10 ns未见旧整拍双高，仅限此结果；P61建议未实施。10消息（1用户9助手）、14引用、1补页。[报告](source-docs/321_RESULT_20261203.txt)、[短脉冲](attachments/320_ss_eql_pulse.png)、[采样码](attachments/319_ss_sampling_code.png)。

### P61 — 01a23a76-0c31-7873-83ec-d2cd7e3db15b

[完整对话](archive/pad-ota-digital.md#p61--01a23a76-0c31-7873-83ec-d2cd7e3db15b) · 状态：completed；延时位置讲解，未修改

- 助手建议仅在ADC1_CODE_DIGITAL通往I2613 A/AB输入的专用分支配套非反相延时，四位匹配、互补保留，不延后共享vd译码/I73→I74→I72/D；B路及之前输出CLK/CLKB延时区别处理。
- 30 ps令39→69 ps是理想时移估计，0/20/40/60 ps待扫描；大小判断同步变晚、setup余量减少，上游采样码不同根因仍在。非用户固定准则或新实施授权；4消息（1用户3助手）、无工具产物。

### P62 — 01a23a7d-b3dc-7800-bc87-53c435b010fe

[完整对话](archive/pad-ota-digital.md#p62--01a23a7d-b3dc-7800-bc87-53c435b010fe) · 状态：completed；CLK链延时量级问答

- SS问题附近后半CLK链约50–57 ps、整链82–89 ps，不能凭相同级数套到不同边沿/负载的A路。助手建议先40 ps再扫30/40/50/60 ps，A/AB专用分支配套，39→79–99 ps仅窗口估计，需选满足eql和输出采样的最小延时；非用户固定规则。
- 3消息（1用户2助手）、1脚本引用，无新图/报告或实施。后续P63按用户新版本重读，不能让“旧CLK先保持”的建议阻止用户新改时钟TG。

### P63 — 01a23a85-3089-7122-8bbd-012f1c9d0b20

[完整对话](archive/pad-ota-digital.md#p63--01a23a85-3089-7122-8bbd-012f1c9d0b20) · 状态：interrupted；误发CML暂停，P64明确撤回并续作

- ADC局部24新单元/两时钟TG删除、保留主体与原框约684.09 µm²，曾有via短接/metal台阶；旧09图是基线，非此轮交付。末尾用户误发CMLBUFFER2核查后中断，不把它留成PAD当前任务。
- 17消息（3用户14助手）、13引用、3补页；本次仅增1用户。P64完成正式版，P65清理完成，S66新时序诊断仍有问题。

### P64 — 01a23aad-7085-7d93-8aa4-cf04a874c3e6

[完整对话](archive/pad-ota-digital.md#p64--01a23aad-7085-7d93-8aa4-cf04a874c3e6) · 状态：completed；ADC正式layout/calibre交付

- 用户明确撤回误发消息、继续ADC。49口LVS/几何DRC/ERC通过、两提示；xRC零错误，2798物理器件/65827R/32001C逐项匹配，正式layout_LVS/calibre已发布复核。27.38×24.985 µm、764原实例保持（排除删掉两TG）。
- CK_2G/CK_2GB互连C较旧版约+6.8%/+9.4%，部分时钟约+3–11%，拓扑也变化、未时序复验。列明layout_eql_work/calibre_adu_11待清，P65随后确认完成。12消息（1用户11助手）、2脚本引用、1补页，无新报告链接。

### P65 — 01a23ac8-6940-7693-a35a-27c49d4833d3

[完整对话](archive/pad-ota-digital.md#p65--01a23ac8-6940-7693-a35a-27c49d4833d3) · 状态：completed；两指定临时view清理完成

- 在P64精确清单上下文，用户要求删除中间态；来源仅删ADC1_CODE_DIGITAL/layout_eql_work、calibre_adu_11，保留正式layout_LVS/calibre、schematic/symbol/备份，正式文件不变、未动其他模块。3消息（1用户2助手），无产物。

### P66 — 01a23ad7-4014-7003-a544-ed876cbeee10

[完整对话](archive/pad-ota-digital.md#p66--01a23ad7-4014-7003-a544-ed876cbeee10) · 状态：completed

- CP失配诊断完成，局部固定边界量得M12敏感性；去随机失配不删器件。DCC是助手建议，未实施。报告333/图332。
- 13消息（3用户10助手）、8产物引用，轮内补页1。

### P67 — 01a23b00-04a6-78a1-9b5c-71a4ec8913a8

[完整对话](archive/pad-ota-digital.md#p67--01a23b00-04a6-78a1-9b5c-71a4ec8913a8) · 状态：completed

- 用户指出仍需INV驱动；澄清未做等延时等驱动INV对照，不能把1.24个百分点敏感性当实际优化。
- 2消息（1用户1助手）、0产物引用，轮内补页0。

### P68 — 01a23b08-509b-7f00-9874-12cd981edbf7

[完整对话](archive/pad-ota-digital.md#p68--01a23b08-509b-7f00-9874-12cd981edbf7) · 状态：completed

- layout_SYM_WORK验证完成，301.609 µm²/−20.40%，新增两路各7.57→2.45 µm；器件/低层/电源镜像，交叉仅层等长等孔。LVS/几何DRC通过两提示，未PEX。正式layout/layout_QEC_CORE/physConfig覆盖被来源自动审批拒绝待确认，正式版未改。最终图340。
- 10消息（1用户9助手）、15产物引用，轮内补页1。


### P69 — 01a23b9d-5e52-78e3-ac39-c18048a99838

[完整对话](archive/pad-ota-digital.md#p69--01a23b9d-5e52-78e3-ac39-c18048a99838) · 状态：completed；正式四模块交付与25项清理完成

- PRE密供电/16个M2信号口、FFE各回原cell，TX_FFE_PRE_DRV_SST正式schematic/symbol/layout_LVS/physConfig：65.11×64=4167.04 µm²，4实例/200标量口XL绑定，AZ＋EN/ENB及CDF同步。子块/完整TOP本轮LVS、几何DRC0、两提示，ERC0，正式几何差0；无新calibre/PEX/性能/IR/EM。
- 用户精确批准25项，已清且236保留文件哈希一致，正式layout_TX_CORE/旧TOP layout_lvs2依赖及备份保留；清单360是批准前状态，完成见报告361。P70后续要求整体再减半；P68独立待写回不变。
- 56消息（11用户45助手）、101产物引用，本次8轮内补页；本次新增23消息/55引用，图358/359、报告360/361。


### P70 — 01a23c50-2e57-7452-8e49-d442792146e0

[完整对话](archive/pad-ota-digital.md#p70--01a23c50-2e57-7452-8e49-d442792146e0) · 状态：completed；正式面积压缩交付，CODE_BUFF待范围答复

- 正式layout_LVS完整33.99×61.16=2078.8284 µm²、−50.1126%，子cell归回layout_LVS、父级4实例/200口，正式LVS/ERC0/几何DRC0两提示；52840cut/15801落点无单孔/非方形。新calibre6340物理＋210229R＋113348C=329917实例，136展开电阻multi误2已改1；原TB200端逐序/全RC与参数通过，网表0/0，xRC45/22warning保留。
- AZ C下降而SD/SD_OUT多路C/R上升，未新完整性能/IR/EM；报告376、图374/375。DATA_PREDICT/CODE_BUFFER_RX13组两级INV参考已读，当前TX TOP30位EN不同于组合32位；单缓冲阵列/完整TOP尚待用户选择，无新CODE_BUFF版图/清理。
- 114消息（4用户110助手）、280产物引用，25轮内补页；本次新增14助手/25引用/2图1报告。

### P71 — 01a23e92-0448-7c03-b158-800080767ad2

[完整对话](archive/pad-ota-digital.md#p71--01a23e92-0448-7c03-b158-800080767ad2) · 状态：completed

- 1条助手维护回执，承诺重读skill，等待CODE_BUFF范围确认；无新人工教学、工程修改或授权。

### P72 — 01a23f89-d2aa-7813-8709-18ce8a60656c

[完整对话](archive/pad-ota-digital.md#p72--01a23f89-d2aa-7813-8709-18ce8a60656c) · 状态：completed

- VCDL_ONLY_P_lvt4_bk1201按新原图修尺寸，坐标/方向/框保持；正式layout_LVS的LVS/ERC/几何DRC通过两提示、5落点双cut；未新calibre。
- 8消息（1用户7助手）、0文件/0图引用，轮内补页0。

### P73 — 01a23fac-7c22-79c0-aba8-4e009e457372

[完整对话](archive/pad-ota-digital.md#p73--01a23fac-7c22-79c0-aba8-4e009e457372) · 状态：completed

- 同VCDL的layout更新为无guard核心、5M1端口齐全；带外部guard上下文LVS/几何DRC/ERC0，上层负责阱/衬底接触；带guard的layout_LVS保留。
- 5消息（1用户4助手）、0文件/0图引用，轮内补页0。

### P74 — 01a23fe5-b872-7303-83cf-b3eb7c26abb8

[完整对话](archive/pad-ota-digital.md#p74--01a23fe5-b872-7303-83cf-b3eb7c26abb8) · 状态：completed

- 固定14级CP_CLK_LINE_POSTSIM正式layout/calibre已交付；M3直连优于M5候选，CVSS_CP与CVSS独立；5口/182物理/4508R/1741C核验，LVS/ERC/几何DRC通过两提示；未时序后仿。报告382含随后P75清理回执。
- 16消息（2用户14助手）、11文件/1图引用，轮内补页1。

### P75 — 01a24013-6b28-78f0-bd60-cbb7595b7b5a

[完整对话](archive/pad-ota-digital.md#p75--01a24013-6b28-78f0-bd60-cbb7595b7b5a) · 状态：completed

- 用户精确确认删除layout_CPCLK_work/layout_CPCLK_M5，扫描542view无父引用；来源已删除，两份备份及正式15保护文件保持，不授权其他清理。
- 7消息（2用户5助手）、5文件/0图引用，轮内补页0。

### P76 — 01a243bd-4ffb-7cb3-b5dc-1cc2e10c6917

[完整对话](archive/pad-ota-digital.md#p76--01a243bd-4ffb-7cb3-b5dc-1cc2e10c6917) · 状态：completed

- 1条助手维护回执：下次重读layout、高速寄生优先，不为等长增负载；本提醒不触发修改。清理完成是P75历史状态，没有新用户教学/工程结果/产物引用。

### P77 — 01a24516-689e-7951-91a5-9d50b938c7ab

[完整对话](archive/pad-ota-digital.md#p77--01a24516-689e-7951-91a5-9d50b938c7ab) · 状态：completed

- 正式CP时钟layout/calibre更新：13间隔各减2.5 µm，总高减32.5 µm，M3宽0.25 µm；LVS/ERC/几何DRC通过两提示，提取/全部R/C核验，级间C−6.46%、信号CC+0.53%，未性能后仿。
- 7条可见消息（1用户/6助手）。

### P78 — 01a2452d-ab3d-7920-9cc3-7396ad7efdfa

[完整对话](archive/pad-ota-digital.md#p78--01a2452d-ab3d-7920-9cc3-7396ad7efdfa) · 状态：completed

- 新授权PRE_DRV3横向重画，正式layout_LVS为32.155×12=385.86 µm²、28实例18端、7共享MPP；LVS/ERC/几何DRC通过两提示，TG10单孔在父级补双，未PEX。详见报告404；P79随后优化并补calibre。
- 10条可见消息（1用户/9助手）。

### P79 — 01a2454d-27cc-7420-b9b1-aeb3a74afb5c

[完整对话](archive/pad-ota-digital.md#p79--01a2454d-27cc-7420-b9b1-aeb3a74afb5c) · 状态：completed

- 去低层窄电源绕行，最新用户寄生/驱动/上升沿优先、不强求四路等延时。正式layout_LVS/calibre已验，1096MOS/21042R/6469C；独立TT27°C0.9V10fF上升5.9452–9.9926 ps，边沿变化−0.0234至+0.1176 ps，不能称明显提速或实际DRV负载通过。报告408。
- 21条可见消息（2用户/19助手）。

### P80 — 01a245a2-cd43-7c32-bfaa-cd0146a01952

[完整对话](archive/pad-ota-digital.md#p80--01a245a2-cd43-7c32-bfaa-cd0146a01952) · 状态：completed

- Amp_buffer2_hyj只补M103/M104校准管及接线，34原实例坐标/方向/参数/PCell/引脚不变。8端LVS/ERC/几何DRC通过两提示，正式layout/calibre63物理5440R1194C核验，无AC/瞬态。报告412。
- 13条可见消息（1用户/12助手）。

### P81 — 01a248dd-c6b0-7aa0-94bb-3a467a0c5896

[完整对话](archive/pad-ota-digital.md#p81--01a248dd-c6b0-7aa0-94bb-3a467a0c5896) · 状态：completed

- 日常版图约束维护提醒的助手确认；下次操作前重读layout，本次不启动修改/验证。触发为codex_app.send_message_to_thread，无新可见人类教学。
- 1条可见消息（0用户/1助手）。

### P82 — 01a249ca-cc8f-7223-8ddf-287ce7d03a94

[完整对话](archive/pad-ota-digital.md#p82--01a249ca-cc8f-7223-8ddf-287ce7d03a94) · 状态：completed

- Bootstrap按用户纠正横向数量翻倍、尺寸/节距不变，允许下方右扩；18×2+24×2=84 OD/PO dummy正式layout_LVS交付，功能几何保持。LVS/ERC/几何DRC0、两工艺提示，未PEX；后来P83用户删至54个并复验。
- 13条可见消息（3用户/10助手）。

### P83 — 01a24a15-8983-79a3-9a74-a61540824b56

[完整对话](archive/pad-ota-digital.md#p83--01a24a15-8983-79a3-9a74-a61540824b56) · 状态：completed

- 指定TB schematic3的CVSS加3并联bonding_2nH（2nH+0.2Ω/支），防直连旁路、连接/网表通过；随后只验用户删dummy后的Bootstrap，84→54，LVS/ERC/几何DRC0、两原提示，未改其删减、无PEX/全芯片密度签核。报告443。
- 10条可见消息（2用户/8助手）。

### P84 — 01a24a6f-db2d-7a61-8584-c318874e18b6

[完整对话](archive/pad-ota-digital.md#p84--01a24a6f-db2d-7a61-8584-c318874e18b6) · 状态：completed

- FVF_BUFFER2继承FVF邻接布局/guard，合法边界2dummy、bias收紧及M6/M7供电，直接layout_LVS/calibre覆盖；18.90×14.25µm，158器件/8499R2161C，4真实MPP，PV/提参核对通过，两个不同输出body阱隔离。尺寸收益含电路与电容删减。
- 15条可见消息（2用户/13助手）。

### P85 — 01a24af6-d9fd-70f3-a39d-0b3518d584ae

[完整对话](archive/pad-ota-digital.md#p85--01a24af6-d9fd-70f3-a39d-0b3518d584ae) · 状态：completed

- 用户明确原图补左右dummy、电阻对称；22MOS+2Rdummy，重读最新M7/M8 L150nm，182器件正式schematic/layout_LVS/calibre已更新；LVS/几何DRC/提取核对通过，2工艺提示，无性能结果。
- 15条可见消息（2用户/13助手）。

### P86 — 01a24b20-444d-76a3-ab10-af777bb417fb

[完整对话](archive/pad-ota-digital.md#p86--01a24b20-444d-76a3-ab10-af777bb417fb) · 状态：completed

- FVF_BUFFER2压guard已完成正式layout_LVS/calibre覆盖，高度−0.45µm，上区下移0.20µm、异电位NW0.81µm；LVS/几何DRC通过两提示，182器件及全RC核对，无动态体可靠性仿真。
- 7条可见消息（1用户/6助手）。

### P87 — 01a24bba-19f7-7260-9c22-ce0f5480e202

[完整对话](archive/pad-ota-digital.md#p87--01a24bba-19f7-7260-9c22-ce0f5480e202) · 状态：completed

- 只读阱/体连接/ERC解释：当前NW.S.2异电位NW边距≥0.80µm，M16/M20 S=B=VOUTP、M17/M21 S=B=VOUTN；35ERC0结果不证明动态体偏置可靠性，未做启动/大摆幅结电压电流验证。
- 4条可见消息（1用户/3助手）。

### P88 — 01a24e0a-b2e8-7543-91cb-94310f2e4855

[完整对话](archive/pad-ota-digital.md#p88--01a24e0a-b2e8-7543-91cb-94310f2e4855) · 状态：completed

- 维护提醒的助手回执：下次操作前重读$layout三份准则；本次不触发工程修改或重复验证。仅归档可见回执，没有新增人类用户教学、纠正或操作授权；不重复提炼既有规则，不执行来源任务。
- 1条可见助手消息，0条用户消息。维护工具输出和内部推理不归档。

### P89 — 01a25332-2c3a-7473-b41c-e7b5fccf1b05

[完整对话](archive/pad-ota-digital.md#p89--01a25332-2c3a-7473-b41c-e7b5fccf1b05) · 状态：completed

- 维护提醒的助手回执：后续版图操作依据最新$layout及当前用户指令。本次提醒不触发修改或重新验证。仅归档可见回执，没有新增人类用户教学、纠正或操作授权；不重复提炼既有规则，不执行来源任务。
- 1条可见助手消息，0条用户消息。维护工具输出和内部推理不归档。

### P90 — 01a25458-5a62-7062-89f9-d8beee913d35

[完整对话](archive/pad-ota-digital.md#p90--01a25458-5a62-7062-89f9-d8beee913d35) · 状态：completed

- 换入DUMMY DRV，收紧PRE/DRV，信号逐连接预计距离不增长；36连接+24接入口检查，面积约−9.5%、PRE预计总长−6.7%，尚为排布版，无PEX/性能结论；一次登录密码已移除。
- 14条可见消息（3用户/11助手）。

### P91 — 01a25475-92f1-7b52-80f0-25ff3a341c47

[完整对话](archive/pad-ota-digital.md#p91--01a25475-92f1-7b52-80f0-25ff3a341c47) · 状态：completed

- 只FFE固定排布布线；限定允许修dummy/阱边界和4个NAND4→8指，其他124单元固定、15共享ROD保持；正式layout_PLACE4_R2L的LVS/ERC/几何DRC通过两工艺提示，未PEX/瞬态。正式core与27子view依赖须保留。
- 32条可见消息（6用户/26助手）。

### P92 — 01a25855-9baa-7441-b5d0-2c37dbbf8ab9

[完整对话](archive/pad-ota-digital.md#p92--01a25855-9baa-7441-b5d0-2c37dbbf8ab9) · 状态：completed

- 维护提醒的助手回执：下次版图操作前重读最新准则，执行短直走线、连续等宽、过孔排齐、避免无必要换层，本次不触发额外修改。P92重复此前FFE交付状态不构成新验证，也不证明后续手动准则均已验收。
- 1条可见助手消息，0条用户消息；未新增人类教学、纠正、操作授权或工程执行。维护工具输出和内部推理不归档。

### P93 — 01a26ceb-c9e5-7631-bc3c-2bb8f528d622

[完整对话](archive/pad-ota-digital.md#p93--01a26ceb-c9e5-7631-bc3c-2bb8f528d622) · 状态：completed

- 助手确认下次操作前会重读版图准则，并按模块核对交接资料。回执重述了 FFE 的历史交付情况，未提供新的验证结果。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### P94 — 01a27736-d965-7c62-8ef7-dddfa740315f

[完整对话](archive/pad-ota-digital.md#p94--01a27736-d965-7c62-8ef7-dddfa740315f) · 状态：completed

- 助手重述独立双孔、最小合法方孔、模拟管单指宽度、层级复用与差分对称等既有准则。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### P95 — 01a28bd1-e2dd-77d3-83f1-3738a4c5e6a4

[完整对话](archive/pad-ota-digital.md#p95--01a28bd1-e2dd-77d3-83f1-3738a4c5e6a4) · 状态：completed

- 助手确认按需调用交接技能，并重述护环连续性、双孔、实际 dummy 数量和差分走线对称性等检查项。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### P96 — 01a29623-ce84-7042-b2a2-15585d359a51

[完整对话](archive/pad-ota-digital.md#p96--01a29623-ce84-7042-b2a2-15585d359a51) · 状态：completed

- 助手确认下次版图操作前会按模块核查最新准则。回执未提供新的工程进展或验收结果。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### P97 — 01a2a06e-b2f3-7663-a0a1-d3ecb078d3a5

[完整对话](archive/pad-ota-digital.md#p97--01a2a06e-b2f3-7663-a0a1-d3ecb078d3a5) · 状态：completed

- 助手重述[已有的 MOS 栅接入准则](user-rules.md#fvf-single-edge-access)。包括 dummy 在内，每指栅只从一侧接 M1，同一阵列方向一致。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

## 版图SST_DRV PRE_DRV FFE,部分数字模块

### S01 — 01a2077e-6076-7ee0-a847-aea6fe47254d

[完整对话](archive/sst-predrv-ffe.md#s01--01a2077e-6076-7ee0-a847-aea6fe47254d) · 状态：completed

- 用户： 现在跟你询问一点版图的事情，我现在要绘制高速接口的SST_DRV的版图，现在这个图是20个slicers一起画，但是我不想按照单位的slicer一样排布PMOS,NMOS和电阻，我想按我自己的理解重新对称排布P管N管，但是受操作单元限制，我只能对下面的一个单元整体操作，我要重改原理图还太麻烦（重新连20组单元）你有什么方法么 

末次答复摘要：有，**不用重改原理图，也不用重新连 20 组。你需要的是“原理图保留 slice 层级，版图展开到器件层级”。** 从截图和描述看，你现在选到的是整个 slice 的版图实例，所以内部 P 管、N 管和电阻只能一起移动。展开这一层后，它们就能分别摆放，同时仍对应原理图中各自所属的 slice。 **如果现在还没正式布线，我更推荐用 Configure Physical Hierarchy 重新生成器件。** 在 **Layout XL/GXL** 中，操作思路是： 1. 新建一个试验用 layout view，以原来的 SST_DRV 原理图作为 source。 2. 打开 **`Launch → Configure Physical Hierarchy`**。 3. 在 **`Hierarchy Configuration → Instances`** 中，找到这些 slice 实例，右键 **`Set/remove force descend`**，将它们设为强制向下展开。下面若还有封装层级，按需继续展开，直到 MOS、电阻等器件一级。 4. 保存配置，再执行 **`Genera

### S02 — 01a207a3-41fc-7050-bb5c-f600164eacff

[完整对话](archive/sst-predrv-ffe.md#s02--01a207a3-41fc-7050-bb5c-f600164eacff) · 状态：completed

- 用户： 参考这些PPT中的SST_DRV，然后针对我服务器里面的SST_GROUP,帮我map一下P管和N管还有电阻，要求对称性一定要高，最好P管单独放一堆，N管单独放一堆，然后走线一定能短尽量短，GUARD RING不用画，我打算P画一圈，N画一圈，再统一画一圈，SSH和密码在锁相环里面 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_96484ddd63ea4677ad61b91e065b8d57\",0]","question":"SST_GROUP 的输出 P- 有没有固定的引出方向？这会影响电阻阵列和公共输出金属的摆放；如果没有，我按对称阵列的中央汇出安排。","answer":"没有固定方向，中央汇出"}] </send_user_message_question_reply> 

末次答复摘要：已在服务器完成 **器件 mapping 和对称摆放**，打开： **`USB_TX_HW → SST_GROUP → layout_sym_pnr`** - **上方 64 个 PMOS，下方 64 个 NMOS，中间 32 个电阻**；前驱放在中央通道，输出中央汇出。 - **80 对同类型器件严格左右镜像**，四个数据分组的横向重心一致。 - 每组数据管靠近自己的电阻，串联节点局部连接，减少后续绕线。 - 保留原理图连接和器件参数，**未画 guard ring**。 **XL 映射及参数检查无不匹配。当前完成的是摆放版，金属布线、DRC/LVS/PEX 尚未完成，因此还不能保证实际线长或寄生最优。** 原有版图保留。 参考了所给 PPT 第 90–92 页的常规 SST 结构：:codex-file-citation{path="C:/Users/admin/Desktop/存储器接口ISSCC2022_Session_28_Slide.pdf" purpose="source"} ![SST_GROUP 对称摆放](C:/Users/admin/Documents/ChatG

### S03 — 01a207bc-5280-7a50-b675-027a463d53dd

[完整对话](archive/sst-predrv-ffe.md#s03--01a207bc-5280-7a50-b675-027a463d53dd) · 状态：completed

- 用户： OK现在帮我进阶修改一下，我还有一个groupB，然后我纠正一下你的误区，group和groupB一起组成的P+和P-才是这样的map，现在你要做两个事情，一个是单边的P+重新布局，我这个是差分的，inv按我这个样子摆，然后顺时针旋转90度，我的两个差分输出要从右边走出，第二个，把能贴在一起的管子这样贴在一起，中间的dummy只留两个，然后做下一个事情，把group和groupB结合起来放到一个layout里面，首要考虑第一个对称第二个走线短 

末次答复摘要：已在服务器完成并保存，库名 **`USB_TX_HW`**： | 用途 | Cell | View | |---|---|---| | 单边 P+ | `SST_GROUPB` | `layout_compact_r270` | | 单边 P− | `SST_GROUP` | `layout_compact_r270` | | **差分组合版** | **`SST_DIFF_GROUPS`** | **`layout_diff_compact`** | 这次已按你的纠正处理： - **P+ 在上、P− 在下**，对应器件逐一镜像；顺时针旋转后，两颗 INV 在左，两个输出 pin 在右。 - 每半 P 管、N 管分别集中，电阻折成两列，压缩阵列长度。 - 相邻 MOS 已贴紧，全部 **248 处拼接中间均只保留两条 dummy**，有效 OD 没有重叠。 - 原有原理图和版图保留，组合单元新增了对应原理图。 **322 个实例、2,760 项端子映射及镜像检查全部通过，XL 源对照检查通过。** 当前完成的是摆放与映射；顶层布线、guard ring 尚未绘制，也未做 DRC/LVS

### S04 — 01a207f5-3d55-7362-942e-a20f0a9332f2

[完整对话](archive/sst-predrv-ffe.md#s04--01a207f5-3d55-7362-942e-a20f0a9332f2) · 状态：completed

- 用户：布局再密一点，然后把能连的走线走上，在DRC允许范围之内尽量走短 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_5dd391b9f63144da8901cedf4485ea55\",0]","question":"DRC 已确认：30 nm 栅极旋转成水平会违反 PO.W.2（水平 poly 最小宽度 80 nm）。是否按 DRC 优先，保留右侧差分输出和 P/N 分区，但把 MOS、INV 调回工艺允许的方向并重新紧凑排布？","answer":"按 DRC 优先调整器件方向（推荐）"}] </send_user_message_question_reply> 

末次答复摘要：已完成并保存，服务器中打开： **`USB_TX_HW / SST_DIFF_GROUPS / layout_routed_dense`** - P/N 分区、差分上下严格镜像，输出从右侧引出；MOS/INV 采用 DRC 允许的方向。 - 尺寸 **16.15 × 58.40 µm**，面积比上一版减少约 **9.75%**。 - 信号、电阻、输出及电源已布线；335 个网络检查为**零开路、零短路**。 - 完整 DRC 跑了 **2724 项**，非 warning 违规为 **0**，保留电压标记和二极管标记两条提示。 未画 guard ring；LVS、PEX、EM 尚未运行。[交付说明与检查记录](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst_route_work/交付说明.txt) ![最终实际版图](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst_route_work/output/SST_ROUTED_final_compact_review.png)

### S05 — 01a20847-5dfd-7c12-bc50-5faa1ed4545b

[完整对话](archive/sst-predrv-ffe.md#s05--01a20847-5dfd-7c12-bc50-5faa1ed4545b) · 状态：completed

- 用户：给你一个calibre分析寄生电阻和C和CC，读取我的INVX256_lvt，calibre，提取输出节点的寄生电阻和C和CC，重点是寄生电阻，我很难读出来寄生电阻 

末次答复摘要：已读取并核对 **`USB_TX_HW / INVX256_lvt / calibre`**。最关键的是：**Y 网上显示的 7095.02 Ω 是全部分段电阻的算术和，不能当作输出串联电阻。** 你的输出 Y 包含 **773 段寄生电阻**，按实际连接关系计算： | 电阻的定义 | PMOS 侧 | NMOS 侧 | |---|---:|---:| | Y 到单个漏极的等效电阻范围 | 54.064～62.564 Ω | 48.525～57.094 Ω | | 同组 128 个漏极等电位时，到 Y 的互连等效电阻 | **1.3266 Ω** | **1.2283 Ω** | 第二行保留了支路并联和共用干线，**仅代表互连电阻，不包含 MOS 的导通电阻 Ron**，所以还不能直接当作反相器的实际输出阻抗。 你可以拿这一段来理解网表： ```text mr_pp 'r "rY_1330" '("c_1755_p" "Y_1924") 45 ``` 它表示：**两个内部节点之间有一个 45 Ω 电阻**。在 `calibre` 视图查看同名实例，其 `r` 属性也是 45。 最差 P

### S06 — 01a20854-6275-79a2-b9b7-9911284141a7

[完整对话](archive/sst-predrv-ffe.md#s06--01a20854-6275-79a2-b9b7-9911284141a7) · 状态：completed

- 用户：电阻你不要说每一个，我说想问的就是整体，整体等效到原理图我要多考虑多大的电阻还有就是输出节点到地我要模拟后仿真需要挂多大的电容 

末次答复摘要：明白，**如果你要在原理图上用“一个串联 R＋一个对地 C”近似输出寄生，先用：** - **额外串联电阻：约 1.3 Ω** - **输出对地电容：约 21 fF**，用于输入、输出同时等幅反向翻转的粗估。 连接方式就是： ```text 原理图 INV 输出 ── 1.3 Ω ── Y │ 21 fF │ VSS ``` **21 fF 是有条件的等效值。** 电源固定时，你提取到的电容可合并为：对地 **7.847 fF**，输入 A—输出 Y 之间 **6.447 fF**。等幅反向翻转时，耦合电容近似按两倍计，因此： \[ C_{\mathrm{eq}}\approx7.847+2\times6.447=20.741\ \mathrm{fF} \] 这种近似取决于输入、输出边沿关系。[耦合电容近似依据](https://csg.csail.mit.edu/6.375/6_375_2006_www/handouts/lectures/L06-Physical-Design-Issues.pdf) **更推荐的手工模型是：串 1.3 Ω，Y 对地挂 7.85 fF，再在 A—Y 

### S07 — 01a20862-2465-7703-a9eb-ed098b0667d1

[完整对话](archive/sst-predrv-ffe.md#s07--01a20862-2465-7703-a9eb-ed098b0667d1) · 状态：completed

- 用户：OK下面进行一个比较大型的工作：在你生成的SST_DIFF_GROUPS的版图中，借鉴PAM3_TAPE中NN_DRV_lvt的环形guard ring，帮我在你生成的版图中，除了反相器外的DRV的N和P分别都打上对应电源的guard ring，铺上电源线，然后反相器加上我INV256版图里面的guard ring，过掉LVS，版图布局可以再致密一点，直接在你生成的版图上基础上改，最后生成一个命名为layout_LVS的版图，总体规则不变，寄生一定要小，电源布线要致密，面积要小 

末次答复摘要：已完成，服务器最终视图为 **`USB_TX_HW / SST_DIFF_GROUPS / layout_LVS`**。 - **Guard ring 与电源**：DRV 的 P 管环接 VDDQ，N 管环接 DVSS；INV 按 INV256 的体接触结构处理，接 VDD_PREDRV／DVSS，并补齐电源金属和过孔阵列。 - **布局**：保持差分镜像、P/N 分区、右侧输出。最终尺寸 **16.15 × 58.61 µm**，加环后面积比原无环版本增加约 **0.36%**。 - **验证**：LVS **CORRECT**，141 个端口、335 个网络全部匹配；DRC **0 个非提示违例**，保留原有 2 个全局提示；ERC 0 个结果。 - **寄生优化**：增加 M8 并联输出干线后，每侧公共输出互连等效电阻从 **8.65 Ω 降至 3.37 Ω，下降 61%**；汇总寄生电容每侧增加约 2.30 fF。电阻按 32 个 slice 等流计算，不含原理图电阻本体和 MOS 导通电阻。 另外修正了原 INV 版图与原理图不一致的器件规格，使用独立配套视图；原理图及原 I

### S08 — 01a208c5-b03c-7f11-84b3-e79e96c686ba

[完整对话](archive/sst-predrv-ffe.md#s08--01a208c5-b03c-7f11-84b3-e79e96c686ba) · 状态：completed

- 用户：读取USB_TX_HW，的4bit和5bit comparator的逻辑，帮我综合出来一个能导入到virtuoso的原理图，以及版图，版图要求面积比较小，时序裕度比较宽松，一些要求去查取以往的对话，总结下来就是有2G的脉冲 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_0164b543a85a439dac94406b01e22e22\",0]","question":"这次 2 GHz 脉冲的最短高电平宽度，是否沿用此前验证用的 200 ps？周期按 500 ps；脉宽会影响触发器和半周期时序检查。","answer":"沿用 200 ps（按较窄脉冲验证）"}] </send_user_message_question_reply> 

末次答复摘要：已按 **500 ps 周期、200 ps 高脉宽**完成，并安装到服务器 `USB_TX_HW`。两版均使用普通 SVT，包含 **schematic、symbol、layout_LVS**，原有单元未修改。 | 新 Cell | 完整版图尺寸 | SS 最差 setup 裕量 | |---|---:|---:| | `usb_tx_comparator_4bit` | 8.235 × 7.800 µm | 150.1 ps | | `usb_tx_comparator_5bit` | 9.045 × 8.700 µm | 171.6 ps | - 保留原逻辑和接口，没有增加流水级；全输入组合功能核验通过。 - 两版 **LVS CORRECT、ERC 0**；DRC 无几何违规，保留两条工艺规则全局提示。 - TT／SS／FF 布线后时序及 SDF 仿真全部通过，setup、hold、脉宽均满足当前约束。 时序结果基于 **每个输出 5 fF 负载、nominal RC**；尚未包含耦合串扰及完整下游系统检查。 [完整交付包](C:/Users/admin/Documents/Ch

### S09 — 01a20c05-655c-7af2-978c-fddb3081e5fa

[完整对话](archive/sst-predrv-ffe.md#s09--01a20c05-655c-7af2-978c-fddb3081e5fa) · 状态：completed

- 用户：OK回到那个DRV的版图，学习我跟你说的PAM3_TAPE里面DRV中加dummy管子的方法（还可以看运算放大器的），你的版图再叠代一版，你自动在原理图和版图中帮我加上合适数量的dummy来保证他的匹配（失配不会过大，包括P管和N管还有电阻，都加上，然后生成一版layout_LVS2的版本，另外你的面积还可以优化，寄生电阻和电容还可以优化） 

末次答复摘要：已在服务器 **`USB_TX_HW/SST_DIFF_GROUPS`** 完成并保存： - **`layout_LVS2`**：新版版图。 - **`schematic_LVS2`**：加入对应 dummy 的原理图。 - **`physConfig_LVS2`**：配套配置，全部 598 个实例已正确关联。 参考你 PAM3_TAPE 的方法，在器件行两侧和阵列端部加入 **136 个 PMOS、136 个 NMOS、4 个电阻 dummy**。P dummy 接 VDDQ，N 和电阻 dummy 接 DVSS；保持差分镜像、P/N 分区、guard ring 和右侧输出。 | 指标 | 原 `layout_LVS` | 新 `layout_LVS2` | |---|---:|---:| | 面积 | 946.55 µm² | **909.56 µm²** | | 每侧输出互连等效 R | 3.37 Ω | **2.43 Ω** | | 输出到 DVSS 的寄生 C | 约 12.94 fF | **约 11.76 fF** | | 其他节点固定时输出总 C | 20.84～20.

### S10 — 01a20c3a-1b62-7db3-8d38-50f5a6bb710f

[完整对话](archive/sst-predrv-ffe.md#s10--01a20c3a-1b62-7db3-8d38-50f5a6bb710f) · 状态：completed

- 用户： 帮我在这个top DRV上生成一个长成这样的symbol 

末次答复摘要：已在服务器生成 **`USB_TX_HW / SST_DIFF_GROUPS / symbol`**，采用你图中的三角形外观： - 输入总线在左，P+、P− 在右。 - 两路电源在上，DVSS 在下。 - 11 个端口的名称、位序和方向均与原理图核对一致。 在原理图中按 **I**，选择上述 library / cell / symbol 即可调用。 [查看符号预览](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst_symbol_work/output/SST_DIFF_GROUPS_symbol.png)

### S11 — 01a20c4c-d0c3-7660-adcf-ccf8e023d397

[完整对话](archive/sst-predrv-ffe.md#s11--01a20c4c-d0c3-7660-adcf-ccf8e023d397) · 状态：completed

- 用户： 清理一下，只留你最近生成的LVS2原理图版图，symbol 

末次答复摘要：已清理，`USB_TX_HW / SST_DIFF_GROUPS` 现在只保留： - `schematic_LVS2` - `layout_LVS2` - `symbol` 其余 8 个视图已移出库并备份。必要的 XL 配置放在 `SST_DIFF_GROUPS_support`，598 个实例关联完整，原理图和版图内容保持不变。 刷新 Library Manager 即可看到。

### S12 — 01a20ca4-0467-7b41-aae1-4b58b6babedb

[完整对话](archive/sst-predrv-ffe.md#s12--01a20ca4-0467-7b41-aae1-4b58b6babedb) · 状态：completed

- 用户： 现在你生成的原理图没法跑仿真，我也找不到I576，帮我找下原因，这个是什么报错 

末次答复摘要：查明了，**阻止仿真的是 `OSSHNL-116`，对应 `I659`。** `I659` 引用 `SST_DIFF_GROUPS`，目前只有 `schematic_LVS2`，但 ADE 的视图列表只包含默认的 `schematic`，所以无法向下生成网表。**我上次清理时漏了同步仿真设置。** 修复方法：打开对应 test 的 **Setup → Environment**，把 **Switch View List** 改成： ```text spectre cmos_sch cmos.sch schematic_LVS2 schematic veriloga ``` 保存设置，再执行 **Netlist → Recreate**。 关于 **`I576`**：日志实际提示的是它的 **`nlAction` 属性发生变化**，属于增量网表更新警告。服务器上当前保存的原理图中，确实已经没有 `I576`；这条警告来自之前的网表状态，所以你现在找不到它。`OSSHNL-514` 则是前面出错后的失败汇总。 你刚才按 Escape 停止了电脑操作，我已停止，**尚未修改 ADE 设置，也

### S13 — 01a20cb3-7fea-7aa2-a88c-688d77437577

[完整对话](archive/sst-predrv-ffe.md#s13--01a20cb3-7fea-7aa2-a88c-688d77437577) · 状态：completed

- 用户：OK我现在提取你这个DIFF_GROUPS的时候出现了两百多个warning，帮我修正下，全选的array阵列 
- 用户： OK设置提pex的设置我给你一个runset 

末次答复摘要：已按你给的 1P9M 工艺规则完成修复，正式视图为 **`USB_TX_HW/SST_DIFF_GROUPS/calibre`**。 - **LVS：CORRECT** - **CalibreView 生成：0 warning、0 error** - 器件和寄生元件均设置为 **arrayed** - 304 个 dummy 片段全部恢复映射，寄生 R、C 完整保留。 原告警来自 dummy 被 LVS 过滤后丢失原理图对应关系；相关显示缓存也已清理。 以后在 Calibre PEX 中加载这个 runset： ```text /home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/calibre_run_dir/calibre_pex/SST_DIFF_GROUPS_LVS2_pex.runset ``` 它通过专用入口调用你提供的原始规则，并保留 dummy 映射设置。修改前的文件已备份。

### S14 — 01a20d12-974a-75d3-bda6-2019a3c2887e

[完整对话](archive/sst-predrv-ffe.md#s14--01a20d12-974a-75d3-bda6-2019a3c2887e) · 状态：completed

- 用户：OK现在优化SST_DIFF,电源走线密度到VDDQ的电阻至少减少一倍，因为我后仿真发现这个地方有静态的IR_DROP(因为他有静态的工作电流，现在他的IRdrop相当于供电直接减掉90mV，把电源走线走密至少一倍，然后着重优化输出节点的寄生电容) 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_80b409245bdc423aa4f6aeb6f164d397\",0]","question":"你测到约 90 mV 静态压降时，VDDQ 总电流是多少、Z_PULL/Z_DOWN 开启了多少组？如果暂时没有这些数值，我先按全部驱动支路开启、按器件宽度分配电流来比较修改前后的供电电阻。","answer":"VDDQ的静态电流有8mA左右，这边开启了25组，但是你不用管这些，你就尽量把电源走线走密，电阻减少，可以参考PAM3_TAPE中的DATA RX TOP走的电源线就行"}] </send_user_
- 用户： 
- 用户：VDDQ的阻抗性能至少优化百分之八十，电容你尽力优化 
- 用户：OK也不用叠代那么多版本，有一个最优秀的先拿出来我后仿真用，创建视图layout_LVS3 

末次答复摘要：已生成 **`USB_TX_HW / SST_DIFF_GROUPS / layout_LVS3`**，对应的 **`calibre` 后仿真视图和 PEX runset 已更新**，采用当前最佳供电方案。 - VDDQ 等效供电电阻：**3.021 → 0.289 Ω，降低 90.4%**；单侧开启25组的组合中，最差改善 **83.3%**。 - P+/P− 输出寄生电容：**17.21 / 17.18 fF**，降低约 **4%**，面积不变。 - **LVS 通过**；DRC 保留原有两条提醒；CalibreView 生成 **0 warning、0 error**。 **顶层 VDDQ 必须接新版的 M9 主引脚，才能保证上述降阻指标。** 原 `layout_LVS2` 已保留，临时版本已清理。[交付说明](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst_power_work/release/SST_DIFF_GROUPS_layout_LVS3_README.txt)

### S15 — 01a20d69-f501-7791-bfc6-f47aada22a73

[完整对话](archive/sst-predrv-ffe.md#s15--01a20d69-f501-7791-bfc6-f47aada22a73) · 状态：completed

- 用户： OK我现在后仿真并没有优化百分之90，反而优化的效果很小，CTLE的输出节点才往上抬了7mV，原来可是降低了37mV，首先VSS的电源也要和VDD同步优化，其次现在给我查你的走线寄生电阻的事情，寄生电阻绝对超标，SST差分的这条路径，因为黄色的电流是前仿真紫色是后仿真，降低的幅度很大，针对走线优化，走宽线，keep住寄生电容 
- 用户：寄生电阻一定要大幅度优化，该走宽的线走宽 
- 用户：你不用跑后仿真只管优化就行 
- 用户：新的要求：信号线全都走M5以及一下，电源线M7竖着布线，M6横着布线，优化下布局以及寄生电阻 

末次答复摘要：已完成，正式版为 **`USB_TX_HW / SST_DIFF_GROUPS / layout_LVS4`**，配套 **`calibre` 已更新**。 - 所有信号及信号 pin：**M5 及以下**。 - 电源：**M7 竖走、M6 横走**，VDDQ、DVSS 同步加强，加宽导线并增加并联过孔。 - 保留差分对称、dummy、guard ring，输出继续从右侧引出。 实际 PEX：相同24组开启条件下，完整差分互连回路由约 **23.3 Ω → 19.8 Ω，降低约15%**。输出 C+CC 约 **21.8 fF/端，比 LVS3 增加约27%**。受新层限制，VDDQ 单独电阻也高于原来使用高层金属的 LVS3，这个代价没有隐藏。 **LVS CORRECT；DRC 无新增违规，仅保留原两条全局提醒。** 提取视图及实际网表检查通过，未跑后仿真。你使用新版 `calibre` 前先 **Recreate Netlist**。 [完整交付说明及 R/C 对比](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst_path_wo

### S16 — 01a20e03-5ec7-7b30-88cb-4a5dc7fc41e2

[完整对话](archive/sst-predrv-ffe.md#s16--01a20e03-5ec7-7b30-88cb-4a5dc7fc41e2) · 状态：completed

- 用户： 1.输入从左边进来，我看你现在的输入有从右边进来的地方 2.label标签打大一点让我能看到 3.继续优化寄生电阻，能走宽的地方就走宽，尽量让电流接近前仿真同时帮我检查，每个差分路径对应的slicer他们的寄生一定要相同，如果不同要微调布局 4.读取我的PRE_DRV版图，优化设计先过DRC LVS，布局大体不要变基本处在横线的排布，但是要尽量令他进入DRV的线短，且四条FFE路径对称，新创建版图。 
- 用户：再次重申只允许在我自己的ho'me里面写入不影响系统的文件，继续你的工作 

末次答复摘要：本轮修改已落盘，**远程写入全部限定在你的 `/home/hyjiang/` 内，未修改系统或公共 PDK。** | 内容 | 最终视图 | |---|---| | DRV 版图 | `USB_TX_HW/SST_DIFF_GROUPS/layout_LVS5` | | DRV 提取视图 | `USB_TX_HW/SST_DIFF_GROUPS/calibre`，已更新 | | PRE_DRV 新版图 | `USB_TX_HW/PRE_DRV/layout_OPT_DRV` | 输入已统一左入、标签放大；信号全部在 M5 及以下，电源 M6 横走、M7 竖走。两个版图均 **LVS CORRECT**，DRC 仅剩原有两条全局提醒。旧版本已备份，临时视图已归档。 实际提取结果： - **DRV 总互连回路 R 降低约 8.3%**，未达到此前希望的 80–90%。对应 slicer 金属路径 R 最大相对差约 **0.071%**。 - 宽线的代价是 DRV 每边输出寄生 C 增加约 **4.08 fF**。 - PRE_DRV 在指定等流条件下，DVDD／DVSS 供电 R 分别降低

### S17 — 01a2110d-8505-70e0-ae6d-f1d76b30b77f

[完整对话](archive/sst-predrv-ffe.md#s17--01a2110d-8505-70e0-ae6d-f1d76b30b77f) · 状态：completed

- 用户： 1.没必要走这么宽的信号线 2.诸如此类的电源这么打，M6走的模块电源线要穿到对应的M1的guardring上面 3.PRE_DRV输出走线不用这么宽，你要理解这里是高速数据线，你的寄生电阻小了他的寄生电容也会变大 重新修改，PRE_DRV和SST_DRV 稍微快速一点，保证PRE_DRV的四条路径的寄生尽量一定 

末次答复摘要：已修改并保存，仍使用： - `PRE_DRV/layout_OPT_DRV` - `SST_DIFF_GROUPS/layout_LVS5`，对应 `calibre` 已更新。 **PRE_DRV 输出改为单层 M5、宽 0.26–0.30 µm**，去掉长段双层宽线；SST 数据线收窄至约 0.20–0.26 µm。M6 电源已覆盖对应 M1 guard ring，并补齐跨层接入。 实际 PEX 结果： - PRE 的 8 个输出电容降低 **9.3%–26.2%**。 - 四对 SD/SDB 的电容差为 **6.11%、4.52%、3.77%、2.31%**，最坏值从 21.38% 明显改善。 - 收窄后 PRE 长输出金属 R 增至约 **21–24 Ω**，这是降低电容的代价。四条 FFE 因原有尺寸及路径长度不同，完整寄生尚未完全相等。 两版均 **LVS CORRECT**，完整 DRC 仅原有两条提醒。未跑后仿真，所有远程写入都在你的 home 内。 [查看新版 PRE 布局](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/ss

### S18 — 01a21135-c702-7902-8399-41cf16c07386

[完整对话](archive/sst-predrv-ffe.md#s18--01a21135-c702-7902-8399-41cf16c07386) · 状态：completed

- 用户：OK现在针对DRV，先不用修改版图各个差分slicer之间的寄生是否匹配，如果不匹配的话能差多少 

末次答复摘要：**同编号 slicer 的 P+/P− 两半匹配较好，但不同编号的 slicer 之间，还没有做到等寄生。** 我读取了刚交付的 `layout_LVS5` 最终 PEX，没有修改版图。 同编号的 P+/P− 配对，最坏差异为： | 项目 | 最大绝对差 | 最大相对差 | |---|---:|---:| | P 管支路互连 R | 约 0.088 Ω | 0.065% | | N 管支路互连 R | 约 0.071 Ω | 0.049% | | P 管串联中间节点 C | 0.0076 fF | 0.58% | | N 管串联中间节点 C | 0.0086 fF | 0.61% | | 电阻前 `TST_MIDDLE` 节点 C | 0.0365 fF | 1.34% | **如果比较阵列里不同编号的 slicer，差异明显更大：** | 项目 | 不同 slicer 的范围 | 最大跨度 | |---|---:|---:| | P 支路互连 R | 133.42–146.29 Ω | **12.87 Ω，约 9.2%** | | N 支路互连 R | 132.93–150.99 

### S19 — 01a2113b-ce68-7a73-8ee4-3dcd80eb4644

[完整对话](archive/sst-predrv-ffe.md#s19--01a2113b-ce68-7a73-8ee4-3dcd80eb4644) · 状态：completed

- 用户：OK现在修改版图，把不同编号的寄生也尽量改匹配一些，不仅一个编号的+-匹配，不同的也要匹配，要补充dummy管子或者电阻随时补充 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_3cc12395124a479b8c320c19c1d67e61\",0]","question":"请保存并关闭 Virtuoso 中的 `USB_TX_HW/SST_DIFF_GROUPS/layout_LVS5` 编辑窗口，然后告诉我已关闭。该窗口持有 OpenAccess 编辑锁，释放后才能安全写入这版已准备好的修改。","answer":"另起一版LVS6"}] </send_user_message_question_reply> 

末次答复摘要：已完成 **`USB_TX_HW/SST_DIFF_GROUPS/layout_LVS6`**，后仿真请绑定对应的 **`calibre_LVS6`**。 相对 LVS5，本轮跨编号匹配结果： | 指标 | 改善 | |---|---:| | P 支路互连电阻最大值与最小值之差 | 缩小约 **46%** | | N 支路互连电阻最大值与最小值之差 | 缩小约 **60%** | | MIDDLE 节点电容差值范围 | 缩小 **35.3%** | | MIDDLE 平均电容 | 降低 **4.2%** | 这些是**匹配程度的改善**；支路平均寄生电阻下降约 1%。输出总电容增加约 **2.7–2.8%**。控制栅充电路径仍有约 25–28% 的跨编号电阻离散范围，尚未达到所有路径完全一致。 **LVS 正确；2724 项 DRC 检查无新增几何违规，保留原有两条工艺提示。** 提取视图与实际 Spectre 网表已核对，未跑后仿真。现有 dummy 保留，LVS5、原理图和 symbol 未改。 [详细结果](C:/Users/admin/Documents/ChatGPT/ADC

### S20 — 01a21187-795a-7b40-b7fb-18d933272095

[完整对话](archive/sst-predrv-ffe.md#s20--01a21187-795a-7b40-b7fb-18d933272095) · 状态：completed

- 用户： 1.现在你的电源线一封我的P+P-出不来，现在你给我把这里跳到M9走出来一段，我后面这里要接到PAD上面，所以跳到M9问题不大 2.学习CHIPLET_HD里面DATA_TX_TOP和DATA_RX_TOP，查看库里面的4_tap_FFE_FIR，我这个是FFE逻辑，一定和PRE_DRV一样要控制四条路径的寄生和延时尽量一致和小，然后考虑下这三个模块连接到一起再修改FFE，布局参考不要大改，过掉DRC和LVS 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_c35a99c989264ab2bd62b88088fb0327\",0]","question":"`CHIPLET_HD` 里找到了 `DATA_RX_TOP`，发送端实际有 `DATA_TX`、`DATA_TX_W_PRBS`、`TX_ALL_TOP`，没有名为 `DATA_TX_TOP` 的单元。我先沿这些发送端单元的层次查看；你指的是其中哪个？","answer":"TX_ALL_TOP"}] </send_user_message_question_reply> 

末次答复摘要：已完成，参考的是你确认的 **TX_ALL_TOP** 和 **DATA_RX_TOP**。新视图都在 `USB_TX_HW`： | 单元 | 版图 | 提取视图 | |---|---|---| | SST_DIFF_GROUPS | `layout_LVS7` | `calibre_LVS7` | | 4_tap_FFE_FIR | `layout_OPT_CHAIN` | `calibre_OPT_CHAIN` | - **DRV**：P+/P− 已通过 M9 向右引出，方便接 PAD。每侧新增约 **1.034 Ω、1.2–1.3 fF**，原 slicer 输出电阻的离散保持。 - **FFE**：保留原有 55 个实例及排布，修复断接，并按 PRE_DRV 输入位置匹配四路出口。提取的四路互连电阻差异 **≤0.12%**，输出电容约 **2.089–2.236 fF**，差异 **6.85%**。时钟电容仍有残差，不能据此认定完整 tap 延时一致。 - 两个单元均 **LVS 通过、DRC 几何违规为 0**，保留两条原有全局提醒；实际仿真网表也已核验。 三模块连接规划及

### S21 — 01a211ed-24df-7fc1-b089-4c7b3e819922

[完整对话](archive/sst-predrv-ffe.md#s21--01a211ed-24df-7fc1-b089-4c7b3e819922) · 状态：completed

- 用户：1.FFE 铺电源，把我瞎连出来的电源删了，就是右侧左侧竖着的DVDD和VSS，按照之前的方式多铺电源，再优化寄生 2.整个TXmap一下，读取我的TX_TOP备份十一月后的版本，帮我map一下布局，可以基于现在已有的版图，包括参考的版图，ADC就有大致参考的版图，虽然和原理图不太一样。 

末次答复摘要：已保存到 `USB_TX_HW`： - **`4_tap_FFE_FIR/layout_POWER`**：删除两侧旧电源分配线，改为 M6 横向、M7 纵向网格，多点下接。LVS 正确，DRC 无几何违规，剩两条原有全局提醒。提取视图为 **`calibre_POWER`**。 - **`TX_TOP_HW_wocp_bk11242026/layout_MAP`**：已完成整个 TX 的布局规划，包含 550 个实际宏和 50 个明确预留框，FFE→PRE_DRV→SST_DRV 紧凑排列。 相同提取边界下，FFE **DVDD 电阻降低 43.1%，VSS 降低 44.5%**。输出 C0+CC 为 **2.50–2.60 fF**，仍比原版增加约 14–23%，这部分代价已记录。 ADC、CML 不一致的参考区域已标明；**整 TX 尚未完成布线及 DRC/LVS**。未跑后仿真，服务器写入均在你的 home。 [查看实际布局预览、坐标表和详细结果](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst9_work/delivery/de

### S22 — 01a21241-f0b8-7273-af9e-fdacc0901757

[完整对话](archive/sst-predrv-ffe.md#s22--01a21241-f0b8-7273-af9e-fdacc0901757) · 状态：completed

- 用户：FFE电源还可以走的更密集，M6的孔还能更多，再优化一下 

末次答复摘要：已更新 `USB_TX_HW/4_tap_FFE_FIR/layout_POWER`，对应提取视图 `calibre_POWER` 也已更新。 - 新增 **94 组 M1→M6 完整过孔连接**，M5/M6 切孔数量 **420→762，增加81%**。 - 相比上一版，提取的 **DVDD/VSS 等效走线电阻分别降低6.14% / 6.26%**。 - 输出平均寄生电容增加 **0.24%**；四路电容离散由 **4.00%→5.45%**，略有增加。 - **LVS通过，DRC无几何违规**，保留两条原有全局提醒；实际建网表检查通过。未跑瞬态后仿真。 [查看布局与提取对比报告](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst10_work/delivery/report.html)

### S23 — 01a21264-024b-7c60-a436-42470ae77996

[完整对话](archive/sst-predrv-ffe.md#s23--01a21264-024b-7c60-a436-42470ae77996) · 状态：completed

- 用户： 1.按照我的OTA_NOISE_CC的要求，看里面的guard ring ，尽量把guard ring排成一个整体 2.尽量减少这种空出来的或者阻抗不连续点，尤其尤其是DRV的输出线 3.过孔不要单独出现，至少打两个以上 PRE_DRV SST_DRV FFE FIR都要重新优化，叠代版本不要过多，要把问题都解决了 

末次答复摘要：已完成，正式视图保存在 **USB_TX_HW**，本次临时视图已清理，没有继续堆叠编号版本。 | 单元 | 版图 | 对应提取视图 | |---|---|---| | PRE_DRV | `layout_OPT_DRV` | `calibre_OPT_DRV` | | SST_DIFF_GROUPS | `layout_LVS7` | `calibre_LVS7` | | 4_tap_FFE_FIR | `layout_POWER` | `calibre_POWER` | 本次修改： - 参考 OTA_NOISE_CC，把外围地环连成闭合整体，保留各电源域的独立连接。 - 修整局部空隙、窄颈和突变，尤其是 DRV 差分输出。 - 按实际金属连接检查过孔落点，**独立落点均至少两个 cut**；DRV 输出关键跳层扩大为 **8×10 阵列**。 提取对比：DRV 输出等效走线电阻 **4.54 Ω → 4.28 Ω，降低约5.8%**；输出寄生电容降低约 **0.85%～1.02%**。VDDQ、DVSS 走线电阻分别降低约 **4.58%、4.52%**。 三个模块均 **LVS 

### S24 — 01a212c4-c34f-7cd3-b2c2-b957a1e560a5

[完整对话](archive/sst-predrv-ffe.md#s24--01a212c4-c34f-7cd3-b2c2-b957a1e560a5) · 状态：completed

- 用户： 首先你完全理解错了我的意思，退回到上一个版本，我不是让你在外边再加一圈整体的DVSS guard ring，FFE 和PRE_DRV你不用管guardring，继续优化类似这种阻抗不连续的点，给我画成方方正正的不要像这种有棱有角，然后SST DRV我是让你把类似这里的VDDQ的 guard ring打成类似INV4_lvt中的layout_LVS的那种一个整体的multi_path,修改我让你在这个聊天里面画的所有的guardring 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_21110457e6ef481a9c7744fd58bc4508\",0]","question":"是否明确授权我从你此前指定的“锁相环”聊天中读取你提供的 SSH 登录信息，仅用于本次服务器连接？自动审批拦截了旧脚本读取历史会话密码的方式，需要确认这一点；密码不会输出或写入交付文件。","answer":"授权读取并用于本次连接"}] </send_user_message_question_reply> 

末次答复摘要：已按你纠正后的要求完成： - 撤回误加的外圈 DVSS guard ring，恢复 PRE_DRV、FFE 原有 guard。 - SST 原位置的 VDDQ、DVSS 环及内部 INV guard 已改为真正可整体编辑的 **ROD multipart path**。 - 规整截图中的台阶、零碎落点和输出接续处，层间过孔均至少两孔。 正式视图仍在 `USB_TX_HW`： | 模块 | 版图 | |---|---| | PRE_DRV | `layout_OPT_DRV` | | SST_DIFF_GROUPS | `layout_LVS7` | | 4_tap_FFE_FIR | `layout_POWER` | 三模块 **DRC 几何错误为 0、LVS 正确**，保留两条规则提示。对应 Calibre 视图已更新并通过网表核对，未跑后仿真。临时视图已清理，远端备份均在你的 home 内。 局部加宽节点的电容最高增加约 8.9%，具体比较已如实记录。 [版图细节预览](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst12_work/

### S25 — 01a2130c-657f-7d01-ab47-c662ebfb621c

[完整对话](archive/sst-predrv-ffe.md#s25--01a2130c-657f-7d01-ab47-c662ebfb621c) · 状态：interrupted

- 用户：1.直接覆盖当前版本，微调，guard ring和这种地方的距离不要卡着低层金属DRC的极限0.1，给我留到0.15，环形的guard ring可以暂时不关注，重点看长条的guard ring 

该轮无最终答复；请看过程更新及后续轮次。

### S26 — 01a2130c-aacc-7e50-a286-15181cfd8423

[完整对话](archive/sst-predrv-ffe.md#s26--01a2130c-aacc-7e50-a286-15181cfd8423) · 状态：completed

- 用户： 1.直接覆盖当前版本，微调，guard ring和这种地方的距离不要卡着低层金属DRC的极限0.1，给我留到0.15，环形的guard ring可以暂时不关注，重点看长条的guard ring 

末次答复摘要：已直接覆盖当前版本： - `PRE_DRV/layout_OPT_DRV` - `4_tap_FFE_FIR/layout_POWER` 共检查 **14 条长条 guard**，至邻近非相连 M1 的间距均已达到 **≥0.15 µm**。 两者 LVS 均 CORRECT，DRC 几何违规为 0，保留原有两项规则提醒。对应提取视图已更新，网表核对通过。 环形 guard 和 INV 内部短接触条本次未改；未新增版本号，服务器写入均在你的 home 内。

### S27 — 01a21656-e397-7391-a83a-b44f27f12bab

[完整对话](archive/sst-predrv-ffe.md#s27--01a21656-e397-7391-a83a-b44f27f12bab) · 状态：completed

- 用户：OK你现在帮我计算一个事情，我的DRV提取出来的后仿真寄生参数对比前仿真而言，不考虑任何寄生的情况，寄生电阻大概增加多少，每条路径大概加了多少 
- 用户：并联之后我的总电阻也会变少，所以他增加的电阻显得格外重要，我正在考虑要不要减少原理图的电阻与寄生相吻合（带宽），这些寄生电阻与PVT敏感么 

末次答复摘要：**可以减小原理图中的电阻来补偿，但要按并联后的端口附加电阻来定，而且这些寄生对工艺和温度确实敏感。** 按最后交付的 `SST_DIFF_GROUPS/layout_LVS7` 提取文件计算，排除 MOS 本身的导通电阻和原理图已有电阻，结果如下： | 导通路径 | 单个 slicer 附加电阻 | 25 组并联后 | 32 组并联后 | |---|---:|---:|---:| | VDDQ → P+ | 132.69 Ω | **8.82 Ω** | 7.75 Ω | | P+ → DVSS | 135.36 Ω | **8.96 Ω** | 7.87 Ω | | VDDQ → P− | 132.71 Ω | **8.83 Ω** | 7.76 Ω | | P− → DVSS | 135.37 Ω | **8.95 Ω** | 7.86 Ω | 这里采用等电流近似，25 组以编号 **0～24 同向导通**为例；实际开启编号不同会有变化。因此，25 组时可以先理解为：**每侧额外约 9 Ω，完整差分电流回路额外约 17.8 Ω。** 你考虑减小设计电阻是有依据的。固定在 25 组

### S28 — 01a2165e-d62e-7e20-bb83-fff0ad08dd0f

[完整对话](archive/sst-predrv-ffe.md#s28--01a2165e-d62e-7e20-bb83-fff0ad08dd0f) · 状态：completed

- 用户：我这些slicer并联一共一个上拉端/下拉端一共才50欧姆左右的电阻，这下会让我电阻加百分之二十的话影响也不小，换算到每个slicer的poly电阻我应该让他减少多少阻抗 

末次答复摘要：**按你之前的“25 组开启”计算：每个 slicer 的 poly 合成电阻应减少约 223 Ω。** 我核对了提取网表，每个 slicer 是 **两条相同 poly 并联**，所以对应： | 调整对象 | 应减少的阻值 | |---|---:| | 一个 slicer 内，两条 poly 并联后的等效电阻 | **约 223 Ω** | | 每一条物理 poly 电阻 | **约 446 Ω** | 换算关系是： \[ \Delta R_{\text{slicer}}=25\times8.9\approx223\ \Omega \] \[ \Delta R_{\text{每条poly}}=2\times223\approx446\ \Omega \] 如果你的 **50 Ω 是单侧、25 组开启时的前仿总电阻**，那么目前后仿约为 **59 Ω**。补偿的目标是先把前仿总电阻降到约 **41 Ω**，加上约 9 Ω 互连后回到 50 Ω。 **上拉和下拉共用这组 poly，建议统一以“每条减少约 445 Ω”为参数试扫中心。** 上拉精确估算需每条减少约 441 Ω，下拉约 44

### S29 — 01a21661-622e-71a2-b378-fee971dbf429

[完整对话](archive/sst-predrv-ffe.md#s29--01a21661-622e-71a2-b378-fee971dbf429) · 状态：completed

- 用户：啥玩意，我MOS占300欧姆，poly占了600欧姆，原理图这样，你就告诉我原理图应该一下子砍掉400欧？ 

末次答复摘要：**不是，不能把你原理图的 600 Ω 直接砍掉 400 多欧。** 我上一条把物理分段电阻和原理图等效电阻的口径混在一起了，“每条减 445 Ω”的建议撤回，抱歉。 按你现在明确的数值：**每个 slicer 是 MOS 约 300 Ω＋poly 约 600 Ω。** 若仍按之前假设的 **25 组并联、端口额外增加约 8.9 Ω**，换算应该是： \[ R_{\text{poly,new}}\approx600-25\times8.9 =\boxed{377.5\ \Omega} \] 也就是 **600 Ω 减少约 223 Ω，变成约 378 Ω**，不是减少 445 Ω。 但这里还有一个需要纠正的条件：\((300+600)/25=36\ \Omega\)，与你说的总共约 50 Ω 不一致。说明开启数量或 MOS 工作点与此前假设不同。**因此连 378 Ω 也只是条件计算，不能直接定为改值；目前先保留 600 Ω。**

### S30 — 01a21664-f7e8-7d71-a07b-3ef350e01791

[完整对话](archive/sst-predrv-ffe.md#s30--01a21664-f7e8-7d71-a07b-3ef350e01791) · 状态：completed

- 用户：OK现在帮我做一件事情，备份一个SST_DRV_POST_SIM，把这一堆slicer中原理图的poly电阻砍掉150欧姆，变到450欧姆（并联两个不够小就把poly改成并联三个），重新画版图，布局依旧不用变，电阻之间间距还可以拉近减少些面积，过DRC LVS 
- 用户：一会生成完了后把中间态都给我清理干净了 

末次答复摘要：已完成，使用 **`USB_TX_HW/SST_DRV_POST_SIM`**： - 保留 `schematic`、`symbol`、`layout`、`calibre` 四个视图，原版未改动。 - 64 个 slicer 的 poly 改为 **449.914 Ω≈450 Ω**，仍用两条并联，4 个 dummy 同步调整。 - 整体排布保留；为满足 DRC，两侧各外移 **0.15 µm**，总宽增加 0.30 µm。 - **LVS：CORRECT；DRC：0 条几何违规**，保留两条全局规则提醒。 - 前、后仿网表校验通过，已修正提取视图中重复计算并联倍数的问题。 **本次中间态已清理干净**，只保留最终设计及必要子单元、原版备份和验证资料。未运行波形后仿真。 [交付说明](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/sst_post_work/final/交付说明.txt)

### S31 — 01a2169d-c2d2-7e21-9892-1f6da3bc1a72

[完整对话](archive/sst-predrv-ffe.md#s31--01a2169d-c2d2-7e21-9892-1f6da3bc1a72) · 状态：completed

- 用户： 这个模块帮我布局连线版图下，核心就是电阻一定要匹配，电阻反馈那里寄生电阻一定要小，整体必须对称，dummy电阻你可以自己撒，要什么样的撒什么样的，新建一个原理图搞这个 
- 用户： 理想元件踢走，换成这俩 

末次答复摘要：已完成，新单元：**`USB_TX_HW/VGA_FOR_ALL_PVT_5b_MATCH`**，包含 `schematic / symbol / layout / calibre`。 - 理想 R、C 已删除，换成图中的 `rupolym_m`、`cfmom_2t`，沿用参数：约 **800 kΩ、16.245 pF（m=16）**。 - 增益电阻采用 **64 个统一单元共中心排列**，补充 **40 个 dummy 电阻**。 - **DRC 几何违规为 0，LVS 通过**；保留两条规则提示。 - `calibre` 已通过网表核对，未跑瞬态仿真。 - 原版保留，中间态已清理。 [查看版图与电阻排列](</C:/Users/admin/Documents/ChatGPT/ADC_based补偿/vga_match_work/release/layout_preview.png>)

### S32 — 01a21780-293e-7983-b7fe-a6eeebea055a

[完整对话](archive/sst-predrv-ffe.md#s32--01a21780-293e-7983-b7fe-a6eeebea055a) · 状态：completed

- 用户：OK优化一下面积间距，有些电阻和传输门之间空隙太大了，至少优化一半面积 

末次答复摘要：已更新 `USB_TX_HW/VGA_FOR_ALL_PVT_5b_MATCH/layout`。 - **面积从 9000.34 降至 4492.88 µm²，缩小 50.08%**。 - 电阻与传输门靠近排布，保留共同质心和 dummy。 - **DRC 几何违规为 0、LVS 正确**；剩两条工艺提醒。`calibre` 已更新并核对网表。 - 旧版已备份，中间态已清理，只保留标准四个视图。 反馈接入与互连电阻：12 档下降，4 档增加约 5–24 Ω，包含端部和接触电阻。 [版图预览](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/vga_compact_work/release_final/layout_preview.png) · [寄生对比](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/vga_compact_work/release_final/feedback_comparison.json)

### S33 — 01a217bf-bfc6-7783-898c-0bb74ed8a5ac

[完整对话](archive/sst-predrv-ffe.md#s33--01a217bf-bfc6-7783-898c-0bb74ed8a5ac) · 状态：completed

- 用户： 还能小，再降低百分之二十五的面积，这里压缩后可以把电容和电阻对称的插入 
- 用户： 再提醒你一下，dummy可以用不着撒上去一整个400K的，一共才800K,把其中串联的模块拆开撒上去就可以，这个800K电阻用不着很高的失配性能尝试面积能不能优化百分之三十到四十 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_9a38c61dea234c9b9a946b6bf059eb76\",0]","question":"工艺核查确认：电容的 50 nm 线宽/间距、poly 电阻的 400 nm 宽度已到该器件允许下限。现有电容本体约占 2617 µm²，缩小 30%–40% 后总面积仅剩 2696–3145 µm²；仅拆开 800 kΩ 电阻、消除空隙很难达到。你更优先保留现有总 R/C，还是允许另改电容方案以追求面积目标？","answer":"RC总值保持一样，探寻最小面积实现方案，然后如果可以的话告诉我让我批准另建立一

末次答复摘要：核查完了：**保持总 R、C 不变，目前没有找到能再缩小 30%–40% 的可靠方案，但还可以继续压缩排布。** 当前面积约 **4493 µm²**，其中电容本体约 **2617 µm²**；全部完整 PCell 的边界面积合计约 **4007 µm²**。这不是绝对面积下限，但说明剩余空隙已经有限。 建议下一版这样做： - **800 kΩ 支路**：把现有 30 个串联单元拆成 **6 组、每组 5 个**，分布填入空隙，总阻值保持约 **800.021 kΩ**，不额外放整块 400 kΩ dummy。 - **电容**：保持现有 16 个单元、总计 **16.24496 pF**。改成长条或大块，估算只能节省几十 µm²，收益很小。 - 保留 OTA 居中及关键反馈电阻的匹配结构，重新安排小电阻组、传输门和电容间的空间。 **先以 4300 µm² 以内作为尝试目标，约再缩小 4.3%，继续向下优化。** 这是实施目标，尚未完成布线、DRC/LVS，不能当成已验证面积。 当前正式版本未改，临时测试单元已清理。按你要求先确认：**是否批准新建 `USB_TX_HW/VGA_FO

### S34 — 01a217d9-9639-78f0-9ac9-5236e178cfb1

[完整对话](archive/sst-predrv-ffe.md#s34--01a217d9-9639-78f0-9ac9-5236e178cfb1) · 状态：completed

- 用户：批准，可以减少电容加大电阻试试 

末次答复摘要：已完成试验版：`USB_TX_HW/VGA_FOR_ALL_PVT_5b_MINAREA`，包含 `schematic / symbol / layout / calibre`，原版保留。 | 项目 | 原版 | 新版 | |---|---:|---:| | 电容 | 16.245 pF | **8.122 pF** | | 偏置电阻 | 800 kΩ | **1.60 MΩ** | | 面积 | 4492.88 µm² | **3768.58 µm²** | 面积减少 **16.1%**，未达到此前 30%–40% 的目标。关键反馈电阻值和共心阵列保留。 **LVS 正确；DRC 几何违规为 0，保留两条工艺提示。** 提取视图已通过 Spectre 网表生成及寄生参数一致性核验，可用于后仿。 标称 RC 乘积保持不变；尚未运行性能仿真，完整带宽、噪声及漏电造成的偏置变化仍需比较。 [布局预览](<C:/Users/admin/Documents/ChatGPT/ADC_based补偿/vga_minarea_work/release_final/placement.png>) · 

### S35 — 01a21840-6498-71c1-baff-9e3bbb933971

[完整对话](archive/sst-predrv-ffe.md#s35--01a21840-6498-71c1-baff-9e3bbb933971) · 状态：completed

- 用户： 现在帮我画两个个模块，要求跟你画的OTA那个聊天差不多，拼接处尽量减少面积密集排布，一定以减少面积为主，1.这个2.这个，（标注的地方）以面积优先，寄生大一点无所谓，别大太多，这里是低速路径，有些数字模块综合好了可以直接拿进来，但是还是一样，优化面积信号左入右边出，label打的大一点 
- 用户：<send_user_message_question_reply> [{"questionItemId":"[\"request_user_input_async\",\"call_65dac71042a5487ca9978a07336248ae\",0]","question":"第一张图的箭头靠近 CP_idea_3b_counter，但灰色选中的是 CP_idea_5b_counter。第一个模块要画哪一个？第二个我识别为 testwindow_switch。","answer":"CP_idea_5b_counter（灰色选中行）"}] </send_user_message_question_reply> 

末次答复摘要：已在 `USB_TX_HW` 新建两个单元，均有 `schematic / symbol / layout_LVS`，原单元未改。 | 单元 | 尺寸 | 面积 | |---|---:|---:| | CP_idea_5b_counter_COMPACT | 42.39 × 28.40 µm | 1203.88 µm² | | testwindow_switch_COMPACT | 12.15 × 8.80 µm | 106.92 µm² | 均已完成左入右出、放大标签、M6 横向/M7 纵向供电。**LVS 均通过，几何 DRC 为 0**，各保留两项工艺提示。 **CP 的原图接线疑点尚未修改**：两路 START 无驱动，SAMPLE_CLK 与 NAND 输出并接。当前版保持原连接，功能修正仍待你确认。 [交付说明](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/cp_window_work/delivery/交付说明.txt)

### S36 — 01a218b9-db35-70f3-9628-11e6b7c85716

[完整对话](archive/sst-predrv-ffe.md#s36--01a218b9-db35-70f3-9628-11e6b7c85716) · 状态：completed

- 用户： 优化面积，CP那个面积太大至少优化一半实在优化吧不了就探寻原理图解决方案 
- 用户： 删掉文件前一定问我，只准删掉中间态和前一个状态，绝对不允许碰其他电路 

末次答复摘要：记住了：**删除前先列出具体对象，等你确认；只限本任务中间态和前一版本，其他电路绝不动。** 本次没有删除任何文件、cell 或 view。 CP 独立候选版已完成： - 面积 **1203.876 → 587.992 µm²，缩小 51.16%**。 - LVS **CORRECT**，几何 DRC **0**，保留两项工艺提醒。 - 采用触发器和 QEC 反相器标准化；时序、QEC 再生尚未验证，原版接线疑点仍保留。 原版未替换，待你确认是否正式采用该方案。[查看面积与版图对比](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/cp_area_work/area_review.png)

### S37 — 01a21ad7-2210-7540-b3cd-dec988c659ef

[完整对话](archive/sst-predrv-ffe.md#s37--01a21ad7-2210-7540-b3cd-dec988c659ef) · 状态：completed

- 用户：面积看看还能不能缩小，然后那个已经有的版图看一看back monitor 5blvt那个版本生成一个版图初稿，面积一定要尽量小，所用子模块全都生成一组备份 

末次答复摘要：已生成独立初稿： `BM5_USB_TX_HW/back_monitor_5bit_adc_lvt_replica_line/layout_DRAFT` - **196 × 48 µm**，176 个实例，左入右出，标签已放大。 - **249 个可用子模块、1493 个文件已备份**；原文件校验未变，没有删除任何内容。 - CP 暂未找到更小的可行排布，最小已验证候选仍为 **588 µm²**。初稿暂用保留原实现的 1204 µm² 版本，等待你确认替换。 这是**未布线的布局初稿**；ADC、延时和 CDAC 的缺失引用及接口仍需补齐，未宣称顶层 DRC/LVS 通过。[查看布局](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/back_monitor_work/draft_floorplan.png) · [备份与交付说明](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/back_monitor_work/delivery_notes.txt) 自动审批拒绝了修改共享 `cds.lib` 的

### S38 — 01a21b1d-6fbf-7a50-8303-e86bb17cc7f7

[完整对话](archive/sst-predrv-ffe.md#s38--01a21b1d-6fbf-7a50-8303-e86bb17cc7f7) · 状态：completed

- 用户：面积太大至少砍掉百分之五十，那个replicaline2画一下 我看看多大面积，过掉DRC LVS 

末次答复摘要：已放到 **`USB_TX_HW`**： - **`back_monitor_5bit_adc_lvt_replica_line/layout_DRAFT50`**：48 × 67 µm，**3216 µm²，缩小 65.8%**。这是布局初稿，顶层尚未布线、未过 DRC/LVS，旧子模块仍有缺失引用。 - **`replica_line2/layout_LVS`**：16.2 × 15.1 µm，**244.62 µm²**。已连线，**LVS 通过、几何 DRC 零违规**，保留两条工艺提示。 子模块已按 `BM50_*`、`RPL2_*` 成组备份；原有电路未改，未删除文件。 ![replica_line2 版图](C:/Users/admin/Documents/ChatGPT/ADC_based补偿/replica_line_work/replica_line2_layout.png)

### S39 — 01a21b8b-a3b1-7bd0-9920-36a9ae26529a

[完整对话](archive/sst-predrv-ffe.md#s39--01a21b8b-a3b1-7bd0-9920-36a9ae26529a) · 状态：completed

- 用户：counter 直接归属原 cell、绑定 schematic；共用 guard、接口尽量两根 dummy，面积目标原为缩小 70%。
- 用户后续选择：保持现有电路，接受实际压缩极限；不得替换 20 个 DFF、QEC 或原始比较器。
- 清理纠正顺序：先要求保留两个库，后明确改为整体删除 USB_CW_CP_PHYS 与 USB_CW_COMPACT_PHYS；VIA 使用处就地生成，不另存专用库。较新用户消息覆盖旧解释。
- 来源助手已报告：两个库及注册项删除完成，真实依赖保存、VIA 内嵌、图形和引用核验通过；同步本身不执行这些历史操作。
- 过程纠正：曾提前宣称 DRC 清零，随后在完整报告发现 VIA2 包围错误并撤回，修复后重新验证。
- 最终来源交付：`USB_TX_HW/CP_idea_5b_counter/layout`，关联原 schematic，原电路保持；面积 752.6 µm²、约缩小 37.5%，LVS CORRECT、几何 DRC 0、两条工艺提示，保存版与验证版几何一致。过程 723 µm²/37.7% 被最终结果取代。后续 S40 是新的压缩任务，不代表此交付版即为最新最终结果。

### S40 — 01a21c08-2a13-7e81-8ea9-8f18fe9fa888

[完整对话](archive/sst-predrv-ffe.md#s40--01a21c08-2a13-7e81-8ea9-8f18fe9fa888) · 状态：completed；以下过程限制由末尾交付更新，guard 旧间距限制仍单列

- 用户：边缘仍不够致密，两个 dummy 准则，圈出阵列间 guard 希望共用；以本版为基础再压缩至少 20%。
- 用户明确纠正：“不只是两个dummy对齐，是指的是两个mos交接时中间只留两个dummy，有两个dummy重叠起来”。两边边缘 dummy 应重叠共用，按最终实际 poly 数量核对。
- 来源助手承认之前只在阵列内部共用 guard，阵列间仍保留独立边界与较宽通道；当前按 752.6 µm² 基准尝试约 602.1 µm² 以下，DFF 2.60→2.08 µm 节距仍需验证，先收进 Q/CLK 引线。
- 后续已核对 164 处接口 dummy 重叠为实际两条；提取确认 MOS/电容数与原图一致、未增有效器件，共用 VDD/VSS guard 已接对应电源。早期约 570 µm² 规划调整为预计约 597 µm²（约缩小 20.7%），底部标准单元区增加一行给双孔接入，仍非最终面积。
- 较早阶段：LVS 受局部短接阻挡。M1 小引脚改用局部 M1 短引出再上 M2，为仍需 M1 接出的 51 个单元两侧留空间，DFF Q/CLK 已找到双孔位置并在核对局部 DRC；没有该轮最终面积、完整 DRC/LVS 或交付结论。
- 后续助手询问 22 个单元/24 个窄 M1 引脚的条形 via 例外；用户没有批准，而是要求查看库内 NAND 窄孔并附图。来源实际查到 `NANDX8_lvt`，2×1 独立方孔、0.05 µm cut、0.08 µm 间距、M1/M2 横向包围 0/纵向 0.03 µm。窄孔方案已进入整块核查，仍需处理接入、M1 拐角/M2 最小面积等问题，原版未宣称覆盖。
- 前次进度：收窄外伸 M1 包围，双孔连续抬到 M3；77 类窄引脚有候选、37 类有效栅几何一致，25 个自绘 M1 接口中 23 个已局部 DRC 通过。整块 LVS 仍报供电节点不一致，排查共享 guard 后源极漏接；旧辅助引用曾使导出失败，计划内嵌留存几何，尚无最终交付。
- 来源前次记录完整提取 SPICE 下载被自动审批拒绝，继续使用本地几何/LVS 报告；本知识同步没有执行该下载或要求额外授权。
- 本次进度：共享电源条调整留下 17 个 NAND、1 个 NOR 的 70 段源极漏接，已补；DFF 左 Q 碰右内部节点改 M4 局部跨接后通过局部金属 DRC。剩下两个窄引脚也通过局部 DRC，阵列 514 个端口及器件数对应；共享电源条后续已全部接入顶层 VDD/VSS。
- 保存候选外框 26.325×22.7 µm，约 597.5775 µm²、较 752.6 µm² 缩小 20.6%；3235 个新增层间落点至少双独立方孔，取代较早 3174 的阶段计数。新 guard 最小 0.155 µm，但旧 passive delay 两处 0.11 µm 保留，未获用户豁免，不能称全层次符合用户间距要求。
- 来源已报告 Calibre 器件数量/参数一致；最后短接移开后正重跑完整 DRC/LVS。12 条几何违规+2 条提示等是中间报告，当前无最终通过/覆盖正式 layout 的结论。
- 最终来源交付：已覆盖 `USB_TX_HW/CP_idea_5b_counter/layout`，**752.625→597.578 µm²，缩小 20.60%**；164 处实际双列 dummy、10 条共享 MPP、新走线双独立方孔。最终 LVS 通过、几何 DRC 0+两条提示，备份保留、schematic/symbol 未变、回库几何一致。此更新取代前述未通过/未覆盖的阶段状态；没有后仿或旧 passive delay 两处 0.11 µm 已整改的声明。

### S41 — 01a21d54-0e28-7492-a0c5-97999a06a36f

[完整对话](archive/sst-predrv-ffe.md#s41--01a21d54-0e28-7492-a0c5-97999a06a36f) · 状态：completed；以下过程状态以末尾最终交付为准

- 用户：学习最新 counter 紧凑布局，压缩 `testwindow_switch` 与 `backmonitor_clk_sample`，各至少 50%，中间可只留一个 poly。本次一条要求限这两块，不自动覆盖 SAR/其他模块的两条准则。
- 正式 `layout_LVS` 基线分别约 212.54、124.85 µm²；保持原电路，QEC 以实际六个反相器展开，按器件高度分紧凑行、共用 guard。
- 单条 dummy 试片内部初检无错，外缘缺第二条报错，正采用内部一条/外缘两条并扩展检查不同门/尺寸/阈值边界。两块紧凑阵列已报告几何 DRC 通过，原 delay 独立几何 DRC 通过；新 guard–异网 M1 最小 0.165 µm。
- 当前反相器输入局部双孔接入仍挤邻网，正在处理后布线；未有全模块 LVS、最终面积或正式覆盖，减半仍是目标/估算。
- 本次用户明确：“inv版图和原理图不同更换版图”，保持原 schematic。时钟块参考 INVX4 的 N/P 总宽 400/560 nm 改为原图 420/540 nm，同时调整变化的接触孔及邻线。
- `backmonitor_clk_sample/layout_LVS` **已写回并重跑 DRC/LVS 通过**，schematic/symbol 未改；约 **49.41 µm²，较 124.85 µm² 缩小 60.4%**。此结果取代该块前面的未验证/未交付状态。
- 271 个信号/控制引脚有双孔接入，阵列与 delay 局部几何 DRC 通过仍不足以保证自动路由无单孔：后续发现拥挤处会回退，已限制双独立 cut。window 候选约 10.5×10.0 µm，接口/delay 电源及密集输入还在修布线；左侧边界由 M4 转接改为 M5 水平引入、固定引脚顺序，仍无该块完整 LVS/正式回写结论。
- 收尾经验：M6 对齐共用 guard 后定点下接；输入端口移入逻辑阵列高度，减少穿越电容区。信号短路清除后仍发现两条 VSS 条带和电容辅助电源端未接，补双孔后完整复验。
- **最终交付已完成**：两者写回 `USB_TX_HW` 原 cell 的 `layout_LVS`；window **105.30 µm²、减少 50.46%**，clock **49.41 µm²、减少 60.42%**。两者 LVS 通过、几何 DRC 0，各保留两条提示；共用条形 guard、可合并处一列 dummy、新增过孔至少双孔。原图未改、旧版备份保留、未删除文件；本条取代前面未覆盖/未验证状态，没有性能后仿声明。


### S42 — 01a220d5-671d-7de3-b5a7-2c19f69fd9e6

[完整对话](archive/sst-predrv-ffe.md#s42--01a220d5-671d-7de3-b5a7-2c19f69fd9e6) · 状态：completed

- 用户要求恢复 Calibre 最初设置，以后不再手改；对象 testwindow_switch/calibre_LVS7。来源诊断 91,940 条 warning 主要是 LE-104223/ELI-00103 导入许可状态提示，另有通用 runset 错用 OTA keep_dummy.rcx、默认名 calibre_LVS7 的残留。
- 已恢复原工艺 calibre.rcx、通用默认 calibre、器件/寄生 Arrayed 并保存启动配置；专用文件/备份保留，现有原图、版图和 calibre_LVS7 未改。同份 PEX 原生导入 **0 warning/0 error，37 端口、22,548 总元件及连接/RC 一致**。
- 用户未选择暂停 VNC，而是明确要求后台同步当时三个已打开的 Virtuoso。来源校验 Cadence 通信入口，避开仿真子进程，最终 **三个主会话均已后台加载、独立回读确认**，无需重启或手动改参数。这里是来源已完成记录，知识同步未操作 GUI/会话。

### S43 — 01a22154-7c3c-76b1-ab93-d0a379913527

[完整对话](archive/sst-predrv-ffe.md#s43--01a22154-7c3c-76b1-ab93-d0a379913527) · 状态：completed；先前阶段状态以后续最终交付为准

- 用户已改 counter 原图，要求只局部重画并提参、**不改大布局**；另要求 clock sample 上下 guard 间距 **0.15–0.20 µm** 并提参。[counter 标注](attachments/210_codex-clipboard-3895844e-2ca1-41a2-b07e-be9594165a65.png)、[guard 标注](attachments/211_codex-clipboard-e21f6326-fc95-4c20-906a-5ccdd5e184a4.png)
- 来源核对 counter 一条延时链删 4 级 INVX2、pair_pulse 路径增 10 级，净增 6 级，计划利用右侧空位、只重连受影响链，不改变主体排布；本版完整验证/提参/交付尚无完成结论。
- clock 外侧 M1 间距约 0.305 µm，初拟内收 0.15 µm 因注入层边界冲突撤回；改为内收 0.12 µm、目标约 0.185 µm，内部已有 0.16–0.17 µm 间距保持。新候选 LVS 通过、几何 DRC 0、两项工艺提示保留，正在 RC 提取，最终正式交付仍未报告。
- **最终已交付**：counter `layout/calibre`、clock `layout_LVS/calibre` 写回 USB_TX_HW，LVS 正确、几何 DRC 0、各保留两项工艺提示，R/C/CC 提取完成。counter 278 个原有组件及端口位置、26.325×22.700 µm 外框不变；clock 外侧 guard 各内收 0.12 µm，最近异网 M1 间距 **0.185 µm**，外框保持，未宣称整体面积缩小。
- 自动路由两处单孔/一处条形孔及同网窄缝已修，双独立 cut 复查后再次提取。counter 的 **20 条 FDI3034 导入提示仍保留、0 error**；查到 XI241 下 12 个 MOS 的 40/60 nm 长度被默认为 30 nm，已按提取网表修正。counter 150,072/clock 8,974 个导入总实例无缺失额外，检查的参数及全部寄生 R/C 数值一致；clock 导入零告警/零错误。
- 正式 calibre 与验证视图的属性/端点一致，正式版图与验证版逐层 XOR 为零；本次 schematic/symbol 未改，备份保留，无删除、未瞬态后仿。[交付证据](source-docs/212_RESULT.txt)。本结果取代本轮上面的待提取/待交付状态。

### S44 — 01a225fc-1a7e-7a53-80c8-9108d4e507c9

[完整对话](archive/sst-predrv-ffe.md#s44--01a225fc-1a7e-7a53-80c8-9108d4e507c9) · 状态：completed；早期排查以后续接口核对为准

- 用户提供[错误截图](attachments/213_codex-clipboard-ae0170b6-7d43-49ec-a919-2b44db42d016.png)，询问如何修改。Spectre **SFE-45**：`input.scs:5460` 的 `I79` 调用 `back_monitor_5bit_adc_lvt_replica_line` 只有 **76 个端子**，定义需要**至少 77 个**；层级展开时失败，截图结尾 1 error/46 warnings/0 notices。
- 来源正在核对相关视图/网表，历史该模块为 76 端口；“原图新增 pin，而 symbol/父级调用/绑定仍旧”仅为待核实方向。尚无具体缺失端口或修复完成结论，不沿用其他 cell 的端口修复方案或 S43 子块交付作为父级验证。
- **S44 最终读取确认**：当前 schematic、symbol、Spectre termOrder 都有 77 端口，新增名为 **COUTER_RESET**；父级 `ADC_BASED_CP_WO_MSB_EARLY_16DECODER/schematic` 的 I79 已接到 RESET。无需重画 symbol 或手改一致的 CDF；来源建议 Check and Save、完整 Recreate，必要时保存后重开会话。旧网表/缓存是优先排查方向，未有用户重建后的验证回报。

### S45 — 01a2261a-731c-73e1-b31e-d4f1ca160aa1

[完整对话](archive/sst-predrv-ffe.md#s45--01a2261a-731c-73e1-b31e-d4f1ca160aa1) · 状态：completed

- 用户要求修复 TEST_BACK_monitor/adexl 网表失败，并追加 TEST_TX_RX_ALL_TOP_lvt 蒙特卡洛问题。[BACK 截图](attachments/214_codex-clipboard-dd301871-ba2a-4332-85bf-3e4d0af8e2fe.png)、[MC 截图](attachments/215_codex-clipboard-756c1032-cf18-4d3f-b7cc-b4caedf816b4.png)。实际日志根因分别为 **OSSHNL-109** 和四组并联理想源 **rigid-branch loop**，不是沿用 S44 端子数量诊断。
- counter calibre 在 S43 参数修正后连接检查状态过期；与验证视图逐项核对 150,072 个实例后更新状态，再次核对参数/端点未变，12 个长度修正与寄生数据保持。BACK 三个角网表生成、模型/层级展开和拓扑检查均 **0 errors/21 warnings/12 notices**，未完整瞬态。
- 用户已保存关闭有编辑锁的 schematic3，来源备份后比较全部 CDF 参数/端点，停用等效重复源 **V19、V171、V172、V91**，分别保留 **V173、V97、V214、V42**，180 个原图实例均保留，激励设置未改。MC **单个 mismatch 采样点 DC+1 ps 瞬态**完成，**0 errors/40 warnings/36 notices**；完整 30 ns/全部样本/良率未验证，SOA/S 参数等 warning 保留。
- 正式 ADE 设置/统计模型未改，来源指示原 ADE 重新 Run，未记录用户完整重跑结果；备份保留，无删除。[修复主报告](source-docs/216_RESULT.txt)、[连接状态](source-docs/217_repair_status.txt)、[重复源核对](source-docs/218_mc_source_fix.txt)、[验证摘要](source-docs/219_validation_summary.json)。同步未运行这些修复/仿真。

### S46 — 01a2267b-f6b7-7d13-9736-6d10a4bc0b29

[完整对话](archive/sst-predrv-ffe.md#s46--01a2267b-f6b7-7d13-9736-6d10a4bc0b29) · 状态：completed；此前待核实状态由最终答复更新

- 用户要求定位蒙卡失配贡献对应 MOS，并标注贡献度。[截图](attachments/220_codex-clipboard-2a66ff0f-84f8-499a-9a59-494c852cf8f6.png)可见完整实例路径及百分比。来源称核对 IC6.1.8 帮助后，给出选中行 → Highlight on Schematic/H，高亮相应层次实例；双击数值为下钻。
- `/I7/I281/M206` 15%、`/I7/I311/I801/M8` 10%、`/I7/I282/M215` 8%。来源解释为所选输出方差的估计贡献，不是器件自身失配；R²=N.A. 时估计质量仍需核实。
- 临时文字标注按完整实例路径/输出指标映射仅为方案，没有实施或证明原生百分比注释功能；不能给共享子单元固定同一百分比。已完成的是指导，没有实际高亮/标注或完整 MC 验证报告。

### S47 — 01a22691-52d8-7302-b189-7121f57c8a31

[完整对话](archive/sst-predrv-ffe.md#s47--01a22691-52d8-7302-b189-7121f57c8a31) · 状态：completed；单次选角操作已答复，持久自动默认未配置

- 用户询问 ADE XL 多角仿真后默认只打印一个角的值。[截图](attachments/221_codex-clipboard-59420cd3-62a7-42f8-b74f-08d49d08b547.png)三角 40tt900m、-20tt855m、105tt945m 下均显示 canceled，不能作为成功仿真证据。
- 来源建议从指定角的具体结果格右键进入 Print 或 Direct Plot → Main Form，再选原理图器件/节点；保留其他角的仿真。不要把 Test/Output 层操作与具体角的数据格混同。
- 来源检查 IC6.1.8 普通设置后未确认每次自动固定一角的开关；一次选中不等于持久默认。自动单角脚本只是选项，未编写/设置；用户尚未说明是 MOS 工作点还是自动波形，没有新工程变更或验证。

### S48 — 01a22729-c206-7313-a465-b695df7a7717

[完整对话](archive/sst-predrv-ffe.md#s48--01a22729-c206-7313-a465-b695df7a7717) · 状态：completed；早期阶段状态以下述最终交付为准，未瞬态后仿

- 用户报告 -20tt855m 后仿 A_greater/B_greater 同时为高导致计数问题，已再次改原图；要求比较器恢复独立小模块、过 DRC/LVS 供单独仿真，两个观察点加 label，优化关键寄生。[pair_pulse 标注](attachments/222_codex-clipboard-3970ab34-744f-4be7-9115-fde89e9ec93b.png)、[D 输入标注](attachments/223_codex-clipboard-d4675bd4-4ddb-4d29-9263-604ad87120d7.png)。故障原因不能直接归为寄生。
- 来源识别 `USB_TX_HW/5_bits_comparator` 原仅 schematic/symbol，无独立 layout；新时钟链加 INVX4→INVX8→INVX16、末端两级 INVX32。旧 INVX32/layout 管宽不符，按当前原图修版图，不改原图迁就旧实现。
- I31/D、I28/D 已在原图分别命名 **A_GREATER_D、B_GREATER_D**，Check and Save/新顶层网表导出已报告；不代表提取节点观测或波形已验证。
- 旧 PEX 的 pair_pulse 对地约 0.48 fF、耦合约 5.73 fF；B 输入额外驱动生成 A 判决的 NOR，功能负载并不相等。来源优先缩短/减少并行走线、减布线附加差异，未补电容做数值平衡。
- 新候选将接收反相器靠近驱动端、判决逻辑靠近输出触发器，同时处理 CLK/CLKB 接入与局部 DRC。独立层级恢复仍在进行，正式旧版保留；没有最终 DRC/LVS/PEX、性能后仿或故障修复结论。
- 后续：INVX32 P/N 管宽已在本次器件副本修正，公共单元未改；部分 NOR/NAND 源极接共用电源条、延时单元四个 VDD 控制栅已补。来源报告阵列内部 LVS、局部几何 DRC（仍两条规则提示）及比较器器件块边界检查通过，范围不含完整顶层/供电验证。
- 反相器链横移 **0.13 µm** 后补齐输入双孔、原 M1 冲突消除；上层布线冲突降到个位数，仍在处理。正式旧版未覆盖，独立比较器层级交付、新 PEX/寄生对比及两个提取观察节点仍是待完成项，不宣称 A/B 重叠故障解决。
- **最终已交付**：USB_TX_HW 两模块正式 layout/calibre，counter I2570 恢复独立 5_bits_comparator 层级；两者 LVS CORRECT、几何 DRC 0、各两条 deck 提示，正式与验证版几何一致。比较器 18,235/counter 146,851 总实例（含 RC）的模型/参数/端点核对通过，counter 12 个 MOS 导入长度修正为原有 40/60 nm。
- 比较器 Calibre 导入零告警/零错误；counter 保留 20 条 FDI3034、xRC 工艺提示仍在。两正式 calibre 的 **Spectre 网表生成**均 0 error/0 warning，阶段不能混同。
- I31/D、I28/D 分别 A_GREATER_D/B_GREATER_D；独立比较器提取保留同名，counter 平坦提取中为 **XI2570_A_GREATER_D、XI2570_B_GREATER_D**。nominal Cg＋ΣCc 分别 **pair_pulse 6.2181→0.93993 fF（-84.88%）、A 2.3924→1.5858（-33.72%）、B 6.2433→2.5752（-58.75%）**；pair_pulse 同端点等效寄生 R 降约 21%–28%，含 poly/接触/布线，不含 Ron。
- 旧版备份保留，正式交付取代前述未覆盖状态；**尚未跑瞬态，不能称 -20tt855m 双高故障解决**。静态 C 口径非 Miller/内在 C，不再外挂到完整 PEX。[完整验证与口径](source-docs/224_交付与寄生对比.txt)。

### S49 — 01a22bb0-efe9-79d3-9569-2fd5ea0ef516

[完整对话](archive/sst-predrv-ffe.md#s49--01a22bb0-efe9-79d3-9569-2fd5ea0ef516) · 状态：completed；历史交付完成，FFE 随后被 S50 要求恢复重做，完整链路性能未验证

- 用户再次小改 counter 原图，要求重新版图；初始消息未列新差异，后续核对如下；不沿用 S48 验证作为新版本通过。
- 用户已大致 map 好 **4_tap_FIR_quater_rate_lvt_w_cp_bk0923**，要求完成 DRC/LVS；明确反复强调**四路径对称、失配尽量小**，未给出量化预算。
- 来源计划核对新原图和既有布局，以用户 map 为基础比较四路径器件、层次、长度及过孔后验证。这是初始计划；后续进度如下，未完成项仍不能提升为完成。
- **用户新增明确要求**：直接调用已有 **4_tap_FFE_FIR**，不要另画核心，考虑其与 PRE_DRV、DRV 相接。完整目标仍含 CP/时钟/控制外围，四路径对称、低失配要求保持。
- counter 差异：两控制支路各加 4 级 INVX4、脉冲链删 4 级 INVX2；新阵列局部几何通过，计划保留 348 条旧网络、重接 14 条，后续 counter LVS/几何 DRC、提取及正式写回已报告，见最新进展。
- 电容组“缺失应补”的早期判断已被 **用户原图 nlAction=ignore** 的核对取代，保持排除；不补放，也不将排除扩成通用豁免。现有 **4_tap_FFE_FIR/layout_POWER** 独立 LVS/几何 DRC 通过、两条全局提示保留；部分端口定义旧名与物理网络标签不一致，须在层级接入前处理。
- **PI_8bit_ulvt/layout** 的 8P/8N 源极供电、DVDD/DVSS 端口和工艺包围问题修复后，来源报告 PI、FFE 核心及 INV/NAND/TG/QEC 均独立 LVS/几何 DRC 通过。初期按统一顺序/间距组合四路，并对齐 SD 输出与 PRE_DRV 四输入；此时尚无父级结果，后续静态验证/写回如下。
- **counter 最新写回**：原生 LVS 正确、几何 DRC 0，保留两项工艺全局提示；上一阶段线端间距问题不再是当前未解决项。提取参数/连接和最新原图核对通过，正式 USB_TX_HW/CP_idea_5b_counter/layout、calibre 已更新，Spectre 网表生成检查通过。独立比较器层级保留；没有本版瞬态或双高故障消除结论。
- **FFE 最新静态验证**：修复核心/外围供电及接入后，通过原生 LVS/几何 DRC；初期重复级间线长仍差 0.2–0.8 µm，后统一 14 组走线。局部调线宽仍不能消除末级时钟 R 差，改同层次/线宽/过孔的等长接入；该版 LVS 正确、几何 DRC 0、两项全局提示，14 组局部线长/过孔一致，末级线长差小于等于约 0.01 µm。新金属转层落点检查为至少两颗独立 cut。
- **提取和代价**：末级四相时钟等效 R 离散约 1.3%、互补时钟约 1.9%，SD 输出 74.2–76.6 Ω；最终报告补充离散=(max−min)/mean，R/C 定义见下。时钟平均 C 比短线候选增 19%–20%，SD 平均 C 略降；不能据 R 匹配推定完整链路时延或 Monte Carlo 失配通过。Calibre 导入 0 warning/0 error，随后报告正式 layout/calibre 写回、核心继续层级调用 4_tap_FFE_FIR/layout_POWER。
- **模块对接**：SD 已按 PRE_DRV 输入间距排列，同方向可用四段等长短线对接；DRV 相位次序不同，须按网络名对应，不按上下顺序直接接。没有完整跨模块链路后仿结论。[前一候选图](attachments/228_layout_core.png)、[等长版图](attachments/229_layout_balanced.png)。
- 来源后台只读进程首次关闭被审批拒绝，后核实未打开设计文件并重新获批，仅关闭该批处理；用户交互会话保持。该事件已在来源解决，不是知识同步失败。
- **最终答复与报告已捕获**：两顶层 LVS CORRECT、几何 DRC 0、各两项 deck 提示，PEX、正式保存几何 XOR、参数/连接及正式 Spectre 网表生成检查通过。[交付报告](source-docs/230_交付与四路寄生核对.txt)确认 FFE 91,720/counter 147,770 个提取实例；FFE xRC 16 warnings、counter 导入 20 条 FDI3034 保留，12 个 MOS 长度默认映射已纠正。不能把 CalibreView 的零告警扩大到其他阶段。
- FFE 核心只修 OA 时钟端口元数据、实际合并几何保持；PI 最终为 **layout_LVS** 并保留原 layout。父级 97 原生层级实例、127 标量端口，外框 83.970×33.000 µm；CK3/CKB3 用 M4/M5、0.08 µm、每网 6 双 cut 落点。这些是旧 S49 版本值。
- R 以短接驱动漏端/负载栅端求网络等效，输入和 SD 采用对应端口端点；包含接入/过孔/布线，不含 Ron。C=Cg+ΣCc、其他网接地、不含本征 MOS C。离散=(max−min)/mean，**外部 CK 51.32%**，不能被末级 CK3/CKB3 的 **1.30%/1.85%** 掩盖。末级平均 C 比内部短线候选增 **20.3%/18.9%**，SD 平均 C 降 3.3%；该基线不是此前用户正式版。
- PRE_DRV 同向平移及 2.672 µm 等长短桥仅接口规划，未创建三模块连接顶层；没有瞬态/PVT/MC 后仿。S49 完整 35 条消息、41 项产物引用，轮内补读 7 页。本轮新增最终答复和报告；**S50 随后否定 FFE 布局并要求恢复，不能把历史交付视为用户接受**。

### S50 — 01a22c5e-def7-7183-b7ad-2a87a83f5379

[完整对话](archive/sst-predrv-ffe.md#s50--01a22c5e-def7-7183-b7ad-2a87a83f5379) · 状态：completed；原 layout 恢复、layout2_lvs 已交付，原始 PEX 完成但已有 calibre 未覆盖

- 用户要求先恢复原布局、助手版另存 **layout2_lvs**，否定旧版面积及冗余走线；N/P 间实际两条 dummy、可贴合模块压紧，敏感节点先短线，实在不能短再局部加宽。[空隙标注](attachments/231_codex-clipboard-f7f0fed7-1016-4e08-aa10-a7183ebb9ed7.png)、[长线标注](attachments/232_codex-clipboard-0663c793-c921-4e89-8857-ac80a0b30990.png)。
- 来源报告原 layout 与覆盖前备份逐字节一致恢复，助手版已另存；最终明确已有 calibre 未覆盖，不能将其视为新 layout2_lvs 的提取视图，也不假定已与恢复后的 layout 配套。
- 用户追加 **FFE/FIR guard 能共用就共用**，覆盖 S24 旧任务范围限制。来源复用既有核心/QEC 共享经验、同供电 INV/QEC 成排，跨行共用长条 guard、实际两列 dummy；TG 不同供电保持隔离，长条 guard–异网 M1≥0.15 µm 仍须验证。
- 候选布线范围约 **53×13 µm** 对比之前约 84×33 µm，未获最终 DRC；取消中央长绕线，QEC 靠近缓冲、观察 pin 靠实际节点。阱/注入边界及 TG 重叠待修，紧贴后的输入窄双独立 cut、电源转接至共享 guard 正在处理。
- **最终交付已完成**：USB_TX_HW 对应原 cell 的 layout2_lvs，原 layout 保持恢复；核心 layout_POWER 几何未改。18 条真实 ROD multipart path，80 处新增拼接实际两列 dummy，guard–异网 M1 最小 0.155 µm，14 组局部线长/层次/过孔对齐，新金属转层无单 cut。
- **实测外框取代早期候选估算**：56.97×12.925 µm，736.33725 µm²，较上一版助手的 83.97×33 µm 版面积少73.427%；并非较用户原布局。LVS CORRECT、几何 DRC 0、两项工艺提示保留；原始 PEX 完成，现有 calibre 未覆盖。未瞬态/PVT/MC 或完整路径时延/失配验证。
- CK3/CKB3 平均 R 分别 278.34→178.39、278.00→175.72 Ω，C 6.657→3.850、6.402→4.041 fF；残余极差/均值 **8.67%/1.52%**。SD 平均 R75.76→67.76 Ω，但 C2.848→2.983 fF（约+4.8%）。局部加宽另降约2.3 Ω、增约0.06 fF，不做等长绕线。
- QEC_lvtx8/layout2_lvs 依赖父级共享 guard，不能独立作为完整带 guard 的版图使用；无新增 VIA 辅助引用或删除。详情见[报告](source-docs/235_RESULT.txt)、[最终图](attachments/234_layout2_lvs.png)。
- 完整18条消息、8项产物引用、3页轮内补读；本轮增加8条助手消息、2图和1报告。每日审计证据保留；S51后续再压核心与链路拼接需独立验证。

### S51 — 01a22cbf-c1ab-7341-bc5f-89088032655d

[完整对话](archive/sst-predrv-ffe.md#s51--01a22cbf-c1ab-7341-bc5f-89088032655d) · 状态：completed；bk0923及新TX_FFE_PRE_DRV_SST已交付，75%/近方形目标及残余C差明确保留

- 用户要求进一步减少75%面积，检查圈出元件180°翻转与下排共用DVDD，缩小上下间距、坚持实际两条dummy、收短伸出边框过远的电源线。[核心标注](attachments/236_codex-clipboard-f7ff73fa-eab4-428c-b032-bb6b290c8c1c.png)。75%仅目标，不能用S50的73.427%结果替代或预报达成。
- 新建拼接原理图和版图，范围为FFE＋PRE_DRV＋DRV；紧凑、尽量方形，**低寄生优先，面积可稍让**。[链路截图](attachments/237_codex-clipboard-56e52e56-7c1a-48c5-9da5-ddd2ffd258a2.png)。
- **用户后续澄清顺序**：第一张图是第一个 bk0923 任务，与新拼接无关；**先改完 bk0923/layout2_lvs、先砍面积，再拼接**。消息01a22cc9-5238-76d0-95a1-c57610b857d3；来源提出的模块选项不能当作已选择。
- 来源后续定位为**四组 PI_8bit_ulvt**，取代最初“圈出是 FFE 核心”的猜测。PI 候选从独立上下电源环改共用guard，所述32个MOS参数/连接保持；四PI交替上下翻转共用中间电源条，缓冲链收紧。
- 早期阱/注入碎缝及双孔接入经过修正，候选先通过DRC/LVS；改16组局部镜像布线后又查出观察端口延长过近/跨网碰线，改同一路径镜像复制再验证。
- 前期native2候选DRC/LVS通过、137处两列dummy、guard–异网M1最小0.15 µm、新过孔无单cut；[阶段预览](attachments/242_layout_preview.png)不冒充最终native4。后续39段长关键线局部加宽到0.07–0.12 µm，SD改直接向右引出，再过DRC/LVS；核心81个内部/接口网连通。
- **第一项已正式交付**：layout2_lvs＋calibre2_lvs，原layout保留。精确57.375×10.055 µm、576.905625 µm²，比S50再小21.651984%，未达到额外75%；21条共享ROD MPP，137处两dummy、0.15 µm间距。LVS正确、几何DRC0（两提示），PEX导入0 warning/error、保存几何XOR0，未后仿。[简报](source-docs/243_RESULT.txt)、[RC报告](source-docs/244_RESULT.json)。
- SD0..3静态R/C均下降但仍不相等；16组局部四路径的最大极差/均值R5.55%、C8.81%，不代表全部端到端路径。INPUT及部分时钟节点有增加，不能称整体寄生全面改善；目标184.084 µm²与当前叶子bbox并集331.305 µm²也非通用下限证明。
- **交付后开始第二项**：PRE第1路INVX128、其他三路INVX64的当前原图差异保留；新三模块原理图已生成并导出网表，电源域/总线位序核对，首版布局保留三个原生层级，FFE→PRE新增线约1.4–3.2 µm。DRV高窄结构的近方形/短线取舍仍在验证。
- **两只缺失电容已补齐**：当前SST原图U_PLUS/C0、U_MINUS/C0为70指/1 µm，置PRE上下空白、镜像连接；新SST_DIFF_GROUPS/layout_TX_CHAIN保留原DRV器件布线并补电容，原layout_LVS7不改。电容M4跨M5输入、电源接入问题修复后通过全链验证。
- **正式新单元TX_FFE_PRE_DRV_SST**：schematic、symbol、layout_LVS、calibre俱全，3原生模块层次、SST598原实例＋2电容；旧bk0923/layout、PRE/layout_OPT_DRV、SST/layout_LVS7保持。最终公开重导出LVS CORRECT、几何DRC0（两项全局提示）、全部图形层XOR0，Calibre导入0 warning/0 error。[简报](source-docs/247_RESULT.txt)、[完整报告](source-docs/248_RESULT.json)、[最终预览](attachments/246_layout_preview.png)。
- 外框含边界/标记/M9为116.240×61.250 µm、7119.700 µm²，约1.90:1仍偏长方形，不能用JSON的61.0 µm物理图形高度混算cell面积。FFE→PRE新增线1.415–3.160 µm；新信号M4/M5、电源M6横M7竖，P+/P−右侧M9，新增金属过孔≥2独立cut。
- PRE→DRV每编号正负R成对差0.056%/1.526%/0.106%/0.072%，相对本轮加宽前候选改善；C差10.467%/2.334%/0.008%/0.659%。原图phase1为INVX128、其余INVX64及FFE负载差保留，不能称跨路完整电路匹配。R不含MOS导通R，C为其他节点固定的Cg＋ΣCc，非瞬态时延。
- xRC45条提示、0 error，缺密度窗口使用名义金属厚度；视图导入无warning不等于整个提取无提示。未瞬态/PVT/Monte Carlo/fill后签核；32个QEC/QECB标量端口按来源直通/未连接保留并LVS匹配。75%及方形目标仍未充分达成，completed不代表全部指标达标。
- 完整37条消息（2用户、35助手）、80项产物引用（77文件修改、3图像）、8页轮内补读；本次新增9条助手消息、20项引用、2图及2报告，无新用户教学/维护摘要。

### S52 — 01a22f1e-12c4-7721-8bc8-aafa9b6b04ea

[完整对话](archive/sst-predrv-ffe.md#s52--01a22f1e-12c4-7721-8bc8-aafa9b6b04ea) · 状态：completed；维护提醒的助手确认

- 1条助手final_answer，无可见userMessage/附件/产物引用；触发元数据为codex_app.send_message_to_thread。
- 助手确认下次操作前重读三份准则，并明确本提醒不触发重画或重复验证；不把该回执当成新增人工教学、工程授权或已完成新的检查。
- S51完整尾部已复读且保持不变，既有交付的面积/匹配差距和提取限制继续按原版本记录；此次不重复提炼规则或触发通知循环。

### S53 — 01a22fde-dde9-79b1-82e1-694b630c5872

[完整对话](archive/sst-predrv-ffe.md#s53--01a22fde-dde9-79b1-82e1-694b630c5872) · 状态：completed；私有候选完成，正式未覆盖，S54要求先降寄生

- 用户子块再减25%/链再减50%、[跨接口两dummy](attachments/252_codex-clipboard-757d95c6-fd9c-4e80-a694-4ddea2f2f26d.png)。最终bk30.105×14.145=425.835225 µm²（−26.186%），链54.84×61.25=3358.95（−52.822%）；149/22两dummy，bk guard0.150、PRE/拼接0.155 µm，10759落点/41458方孔、无单孔/非方孔。
- 独立bk/整链LVS/DRC/ERC通过（两提示）、RCC与导入通过，冻结原192/SST依赖不混inv256，未后仿。[早期dense1](attachments/253_layout_preview.png)、[chain9](attachments/260_layout_preview.png)、[最终私有chain12](attachments/263_layout_preview.png)。
- [最终报告/未执行清单](source-docs/264_交付与写回清单.txt)给PRE→DRV R差/均值0.023/0.521/0.320/0.329%、C差0.646/0.791/2.162/0.637%；FFE→PRE四SD R却增36.9/41.2/61.6/103.2%，后3路C也增，不能称全链优化。
- 来源自动审批拒绝9覆盖/14新增view及I659绑定TX_CHAIN_SST_ORIG，正式库未动；4冻结功能cell非VIA辅助，父级258标量口、TX_CHAIN上下文view依赖父guard。写回备份仅计划，S54后来明确不准写回；不要将completed误作已安装或在同步重发批准请求。34消息（1用户33助手）、130引用（126文件4图像）、10页补读，本次新增1图/1报告。

### S54 — 01a230bc-691f-7491-a283-9ce8a74350e5

[完整对话](archive/sst-predrv-ffe.md#s54--01a230bc-691f-7491-a283-9ce8a74350e5) · 状态：completed；lowrc_native6私有候选完成，部分寄生仍较最初版差

- 用户寄生第一/面积可增且暂不写回；PRE初移2.4 µm造成MOM短接，最终0.8 µm，17段0.05→0.15 µm加宽并留≥0.15间距，减少升降层。12连接/初轮R及11→2.1 Ω为阶段数值，最终报告优先。
- lowrc_native6/calibre_lowrc1201_review对冻结schematic_tight的LVS/DRC/ERC通过；258口、170267R/79732C/5570器件、导入0告警/错误，xRC45/18提示保留。41312方孔/10682落点、22两dummy、guard0.155 µm。PRE R较原版降18%–34%、成对差0.137%–0.898%；FFE较S53 R降33%–42%、信号CC降27%–29%，但SD2/3较最初R+8%/+17.36%、总C+18.16%/+63.68%、信号CC+17.85%/+55.68%。未性能后仿/全链达标，原版未覆盖。
- 29消息（3用户26助手）、51引用（47文件4图像）、5补页；本次新增6助手消息、2图/1报告。[最终报告](source-docs/273_RESULT.txt)、[直接接入阶段图](attachments/271_layout_preview.png)、[最终图](attachments/272_layout_preview.png)。

### S55 — 01a2313e-af1a-70b0-946d-b234fddc633c

[完整对话](archive/sst-predrv-ffe.md#s55--01a2313e-af1a-70b0-946d-b234fddc633c) · 状态：completed；按新授权另存layout_lvs2供查看，当前公共原图LVS失败

- 用户“写回为layout_lvs2我看看”。已新增USB_TX_HW/TX_FFE_PRE_DRV_SST/layout_lvs2、独立保存必要子版图，常用工程层级可解析，几何/标签一致、原视图/原理图哈希保持。
- 当前公共原图已不同于冻结版本，重跑LVS未通过；此另存完成不等于新原图签核，也不授权改原图或执行S53旧覆盖清单。6消息（1用户5助手）、8文件引用，无补页/新附件。

### S56 — 01a23152-ae0b-77a2-9aa3-dd48a8b054db

[完整对话](archive/sst-predrv-ffe.md#s56--01a23152-ae0b-77a2-9aa3-dd48a8b054db) · 状态：completed；三份查看版图局部收紧交付，冻结源验证/公共原图差异分开

- 10MPP及叠加M1收端91.68 µm，移除24多余低层电源塔，保留M6/M7/供电；DRV近1 µm，53.84×61.25=3297.70 µm²、再少1.82%。40836cut/10563落点全双独立cut，22两dummy，guard最小0.155 µm。两异电源阱0.82 µm接近本工艺0.8最低，未硬压/合阱。
- 两M4短线向空侧加宽后八条PRE→DRV R降1.6%–7.4%，R差0.912/0.028/0.153/0.184%；SD_OUT2总C+0.527%、信号CC约+1.29%，C0接入布线矩+1.2%–1.3%，非全节点改善。冻结LVS/DRC/ERC通过、RCC0error/45及18warnings，保存几何标签一致；仅TOP/layout_lvs2、PRE及SST/layout_lvs2_TXCHAIN更新，原calibre未覆盖。
- 本轮未改原图。公共相对冻结：两C0nr70→80、两理想35Ω、单侧A/Y同接net011的INVX16、对外L4悬空、父141对子143端口错配；poly电阻136/68初计数旧版已存在且规约均65，不应误修。当前公共源LVS仍未通过，不自行实物化理想电阻/删INV/回滚电容或改接口。
- 16消息（2用户14助手）、13引用（10文件3图像）、2补页；新增10助手消息，1图/主报告及5关联证据。[交付和关联报告](source-docs/277_refine1201_bundle/refine1201_publish/RESULT.md)、[原图差异](source-docs/277_refine1201_bundle/current_schematic_delta/RESULT.md)、[预览](attachments/276_layout_preview.png)。两次同路径预览仅快照当前可读取内容。


### S57 — 01a2319b-9808-7c73-81c6-c31aff97836a

[完整对话](archive/sst-predrv-ffe.md#s57--01a2319b-9808-7c73-81c6-c31aff97836a) · 状态：completed；OTA限定按版图尺寸改原图，非新提取交付

- 用户明确USB_TX_HW/OTA_NOISE_CC/schematic尺寸按layout_OPT_RVIA同步。实际改5MOS：M9/M11单指W1.4 µm/L150 nm、13/26指，总W18.2/36.4 µm；M30/M35 L170 nm、M34 L150 nm且总W8 µm/8指保持。其余17MOS已一致。
- R/C几何及倍数已匹配，C1 32指M1–M7 m6、R0 400×990 nm m2、R1同尺寸m8保持，按实际PCell/CDF而非显示字符串。33实例非尺寸结构及位置/master保持，只有schematic/sch.oa变。
- Check & Save0错误0警告，新auCdl对新GDS LVS CORRECT、ERC35项结果0；歧义及layer-map runtime warnings保留。未改layout/schematic_POSTSIM/symbol/calibre，未新跑DRC/PEX/性能仿真。
- 5消息（1用户4助手）、3文件引用、无补页；2用户图/1报告。[报告](source-docs/286_RESULT.md)、[对象1](attachments/284_codex-clipboard-db97dcef-22d7-461b-baa4-320d345de257.png)、[对象2](attachments/285_codex-clipboard-fd3bdb48-623b-4e40-b085-3440fdde80a6.png)。


### S58 — 01a231d4-cbe9-79e0-b42b-8230a3afebef

[完整对话](archive/sst-predrv-ffe.md#s58--01a231d4-cbe9-79e0-b42b-8230a3afebef) · 状态：completed；两套SAR物理view已暂存USB_TX_HW，旧绑定和旧缺失master未修

- 用户要求两个SAR的layout/calibre先暂移USB_TX_HW并自由命名；5b SAR_ADC4b_ch1_5b_400M的layout/calibre→ADC5B_PHYS_HOLD，4b SAR_ADC4b_ch1_v2的layout/layout_LVS/layout_sym273/layout_work247/calibre→ADC4B_PHYS_HOLD。原SAR_4bit_2G_1p9m_hyj两cell只留schematic/symbol。
- 7view原生复制及新进程重开核对；两calibre分别67390/126051实例、56/48端口，保留全部参数/连接/metadata。源view目录移入归档保留，未删原文件；子模块原库引用保持，无新DRC/LVS/PEX/性能仿真。
- 4b旧layout原有缺失high_speed_pipeline_sar_guixp/INV_CLK_6X/layout_V2SP仍在；test_SAR_5b/config仍绑定旧calibre，后仿前需调整，本次测试平台未改。另一个buffer测试config仍选4b schematic。
- 7消息（1用户6助手）、6文件引用、无补页；1图/1报告。[报告](source-docs/288_RESULT.md)、[用户对象图](attachments/287_codex-clipboard-5a752e08-f0fa-44af-b73d-13e64d9f90ab.png)。


### S59 — 01a2320f-9240-7d63-bf4e-bcbe27a13a31

[完整对话](archive/sst-predrv-ffe.md#s59--01a2320f-9240-7d63-bf4e-bcbe27a13a31) · 状态：failed；BACK MONITOR下方CP/ADC独立集成准备中断，S60继续

- 用户要求新原图/版图、高对称极紧凑、复用及DRC/LVS通过；来源定位CP/电容、延时INV、4TG、两外置采样CDAC与SAR_ADC4b_ch1_5b_400M_wo_bs。
- 按有效网表检查ignore MOS与阈值差异，紧凑ADC去内部采样开关后网表对应wo_bs；外置开关旧版仍有器件不一致/缺失引用待修。无新模块交付、面积/对称审计或DRC/LVS通过证据。
- 5消息（1用户4助手）、5文件引用、无补页；新增1图。[用户范围图](attachments/290_codex-clipboard-6ad9dc28-3125-427d-87ac-19a663f1a106.png)。

### S60 — 01a23525-e2a5-7fa3-b1d4-9f6a206b19ef

[完整对话](archive/sst-predrv-ffe.md#s60--01a23525-e2a5-7fa3-b1d4-9f6a206b19ef) · 状态：completed；BACKMON_CP_ADC独立模块交付，后续S61再压缩

- schematic/symbol/layout_LVS完成，20功能实例＋13noConn/24口，顶层17层级实例；39.65×37.40 µm＝1482.91 µm²。原M38 ignore、CP20C、采样SVT3 µm/30 nm、CDACm12保持，原BACK MONITOR及父级symbol绑定未改。
- 三子块及NOR独立副本通过后，顶层从供电开路/NOR参数错误/接缝DRC逐项修正。最终top06 LVS24/24、ERC35项0结果、几何DRC0；两工艺提示及LVS合并/歧义提示保留，5新原图CheckSave0/0，保存几何与通过版SHA相同。
- net081/net220及net070/net010新增金属/via逐层镜像，采样计划中心线各1.665 µm；346新顶层via为280双cut/66四cut。不代表所有控制时钟等长或复用单元内部全审计。无PEX/calibre/性能后仿、未删中间态。
- 最终20消息（1用户19助手）、53引用（51文件2图像）、4补页；本次增3助手消息、2图/1报告。[正式报告](source-docs/298_RESULT.txt)、[终版图](attachments/297_final.png)、[patch06阶段图](attachments/296_patch06.png)。

### S61 — 01a2358e-1835-75d3-b72b-faa3b8011de9

[完整对话](archive/sst-predrv-ffe.md#s61--01a2358e-1835-75d3-b72b-faa3b8011de9) · 状态：completed；压缩版写回，25.15%降幅未达50%，7临时view尚待确认

- 用户要求整体从1482.91减半至≤741.455 µm²、拼接实际两共享dummy、直接截取原图连线，并清理本任务中间态。最终BACKMON_CP_ADC/layout_LVS为37.820×29.350 µm/1110.02 µm²，减少25.15%，仍未达50%；原998.62 µm²只是放置阶段，ADC核心约711 µm²也非整个模块面积。
- 原图20功能实例参数/连接核对一致，保留原器件/连线画法；TG共用两列dummy、关键模拟新连线逐层镜像、新metal via双cut或四cut。新版顶层电源阱断点及via落点折角修完后，来源最终LVS正确/几何DRC0/ERC0、保留两工艺提示。无新增PEX/性能/calibre证据，不沿用S60旧via总数。
- 清理问题call_6381ce72fed949cb8ec48d5fcc12d660列出BACKMON_CP_ADC的schematic_crop/crop2/crop5/crop6和layout_compact、BACKMON_ADC5B_CORE/layout_compact、BACKMON_CP_CORE/layout_seed，共7view；未见用户确认、未删。保留正式view/备份/被引用子块，不把问题当许可。
- 最终17消息（2用户15助手）、7引用（4文件3图像）、4补页；本次增5助手消息（含清理问题）、1终版图，无新用户规则。[最终图](attachments/301_final.png)、[阶段图](attachments/300_placed5.png)、[用户要求图](attachments/299_codex-clipboard-514fd146-74b0-48aa-8747-6c73f1a76058.png)。API轮次完成不表示面积和清理要求全部完成。


### S62 — 01a23680-8c6a-7e41-931f-7a8267d3c963

[完整对话](archive/sst-predrv-ffe.md#s62--01a23680-8c6a-7e41-931f-7a8267d3c963) · 状态：completed；截图ron的Y/K后缀问答

- 用户询问字母所代表的ron量值；来源解释9.423Y Ω＝9.423×10²⁴ Ω（yotta），左侧403.2K＝403.2 kΩ，并引用BIPM SI前缀表。
- 右侧PMOS M0/pch_uhvt_mac的VGS=+479.4 mV，来源据该偏置解释近似关断；不是正常导通电阻指标或用户新增版图准则。没有工程修改、新验证或S61清理许可。
- 3消息（1用户2助手）、0工具产物引用、无补页/1用户附件。[工作点截图](attachments/302_codex-clipboard-c4525091-32fc-4642-ab80-d395a6f076d4.png)。

### S63 — 01a23736-a417-7251-bf52-71c3190cd247

[完整对话](archive/sst-predrv-ffe.md#s63--01a23736-a417-7251-bf52-71c3190cd247) · 状态：completed；TG修正、SST自身绑定、独立EN交付

- LVT TG单指210/270、nf/m/连接保留；TG128改为64指/两个TG64层级，noise保留四管。只两份TG原图管宽需改，完整独立view LVS/几何DRC通过；父级共享guard裸核心不作独立通过，BACKMON父级补接缝后LVS/几何DRC/ERC通过，未重验全库父级。
- SST_POST_SIM重开598实例/143端口绑定自身，31567条几何网络不变；EN256TG/512MOS/198口全绑定，17.52×64=1121.28 µm²、3474via/7216cut/落点至少2cut，enc LVS/几何DRC/ERC通过，保留两工艺提示。
- 128模拟输出与实际SST引脚Y对齐，图中虚线待父级接入；无组合cell、PEX/calibre更新或性能后仿。19消息（1用户18助手）、43引用、3补页；本次增8助手/20引用/1图/1报告。[报告](source-docs/323_RESULT_20261203.txt)、[摆放图](attachments/322_en_sst_placement.png)。

### S64 — 01a23a6b-d476-72a0-9ce4-801d91191036

[完整对话](archive/sst-predrv-ffe.md#s64--01a23a6b-d476-72a0-9ce4-801d91191036) · 状态：completed；SST_POSTSIM_WITH_EN正式交付

- 正式schematic/symbol/layout/physConfig，只组合SST_DRV_POST_SIM与slicer_en；EN layout压缩到13.92×64=890.88 µm²（−20.55%），行M6横带128→48（−62.5%，非全部金属面积），另两跨列供电。新组合37.61×64=2407.04 µm²、128模拟线逐k对应、水平接口3.5 µm；25保护文件哈希/原SST实体几何不变。
- 父级按原TX真实连接合并U_SST/DVSS与U_EN/CVSS到CVSS；DVDD/VDDQ/VDD_PREDRV独立。enc2/parent5/sst0各LVS/几何DRC/ERC通过、两工艺提示；仅运行副本补真实电源识别，未改公共PDK/通用Calibre。重开EN256实例/198口、父级2实例/84口绑定；父级261via为258双/3四cut，10处复用既有双VIA3。
- 无PEX/组合calibre/后仿/EMIR；未删cell/view，layout_compact_work仍保留且正式不依赖。15消息（2用户13助手）、6引用、2补页；新增9助手/3引用/1图/1报告。[正式报告](source-docs/325_RESULT_20261203.md)、[预览](attachments/324_parent_final.png)。

### S65 — 01a23a97-c487-75f2-815c-c1330cb95a7d

[完整对话](archive/sst-predrv-ffe.md#s65--01a23a97-c487-75f2-815c-c1330cb95a7d) · 状态：completed；用户指定CMLBUFFER2替换及正式CLK版图交付

- 用户条件式无M10就替换，递归核layout3/layout_half通过M10检查、锁释放确认后仅改I64引用PAM3_TAPE/CMLBUFFER→USB_TX_HW/CMLBUFFER2，保持13实例含pin、7口/线形/参数。旧layout3本轮LVS/DRC失败，正式CMLBUFFER2/layout另修后验证，不混用。
- 正式CLK_BUFFER/layout/physConfig及CMLBUFFER2/layout，6层级实例/7口绑定，23.800×15.920=378.896 µm²，无原顶层同口径面积基线。TOP/CML各LVS/几何DRC/ERC通过、2提示；M7最高/M10递归0。原生1207via对象/11516cut、去重1178落点/11435方孔、单孔0（PO→M1另列），190绑定签名保持/独立重开一致。
- VIP/VIN新增各M3 21.355＋M4 1.000 µm/4双cutvia，主M5各7.570、输出M4各7.395；输入绕行/环境及QEC旧内部非全镜像，无PEX/calibre/后仿/EMIR。LCE-2066仍保留、工作view未删。20消息（4用户16助手）、17引用、2补页。[报告](source-docs/330_RESULT_20261203.txt)、[预览](attachments/329_CLK_BUFFER_layout_overview.png)。

### S66 — 01a23ad8-f4aa-7d83-a019-e5e4e851ef75

[完整对话](archive/sst-predrv-ffe.md#s66--01a23ad8-f4aa-7d83-a019-e5e4e851ef75) · 状态：completed

- 343三角双高及I31内部恢复不足，342仍有I8/I9并非同版；诊断完成，CLK/CLKB成对延时60 ps只是未验证试验建议，报告337/图336。
- 10消息（2用户8助手）、11产物引用，轮内补页0。

### S67 — 01a23af3-fc8f-7201-9859-835b2a796a73

[完整对话](archive/sst-predrv-ffe.md#s67--01a23af3-fc8f-7201-9859-835b2a796a73) · 状态：completed

- 确认下方比较器CLK/CLKB支路成对非反相延时，保末级驱动/数据分支；两INV不保证60 ps。
- 2消息（1用户1助手）、0产物引用，轮内补页0。

### S68 — 01a23af8-2b46-70f0-97b6-10764175e2a1

[完整对话](archive/sst-predrv-ffe.md#s68--01a23af8-2b46-70f0-97b6-10764175e2a1) · 状态：completed

- INVX2/layout及layout_LVS按210/270 nm、L30/nf1修正并直接引用；ADC正式layout_LVS/calibre交付及createNetlist核验完成，49口2794器件65869R32016C。裸核心仅集成验证，独立view及ADC PV通过两提示、导入0/0但xRC45/16warning保留；末级C约+0.2%、R变化<0.1%，未瞬态/PVT。报告341。
- 17消息（4用户13助手）、19产物引用，轮内补页1。

### S69 — 01a23b25-df54-76d1-a5b6-930c56749f88

[完整对话](archive/sst-predrv-ffe.md#s69--01a23b25-df54-76d1-a5b6-930c56749f88) · 状态：completed

- 用户请求清中间态，列ADC/layout_clock_work、calibre_clock_work及INVX2/layout_ADC_CLK，核636版图无引用并备份，当时待精确清单确认未删除；旧layout_ADC_CODE排除。后续S72已清两个ADC项，INVX2/layout_ADC_CLK仍无删除回执。
- 4消息（1用户3助手）、2产物引用，轮内补页0。


### S70 — 01a23b66-a0a4-7561-ab92-450c41dbb638

[完整对话](archive/sst-predrv-ffe.md#s70--01a23b66-a0a4-7561-ab92-450c41dbb638) · 状态：completed

- 344/345拓扑已对齐当前TG/INVX2；TT486ps双高为I31内部恢复不足，SS上游缺码另因；CLK/CLKB额外30–40ps仅建议未实施，图348/349。
- 6消息（1用户5助手）、7产物引用，轮内补页0。


### S71 — 01a23b7b-1521-7c70-868b-2b6e510bb98e

[完整对话](archive/sst-predrv-ffe.md#s71--01a23b7b-1521-7c70-868b-2b6e510bb98e) · 状态：completed

- 当前ADC每相再增2INVX2+2TGX4，正式layout_LVS/calibre交付；798实例/49口绑定、54真实网络标签及CSV351、2818物理器件/全RC核验，几何DRC0/两提示，未新瞬态。两时钟C约+1.9/+1.6%、等效R各+3Ω。
- 13消息（1用户12助手）、19产物引用，轮内补页1。


### S72 — 01a23ba7-b338-7a10-9169-01e2e114aec7

[完整对话](archive/sst-predrv-ffe.md#s72--01a23ba7-b338-7a10-9169-01e2e114aec7) · 状态：completed

- ADC的layout_clock_work/layout_probe_work/calibre_clock_work/calibre_probe_work/physConfig_probe五项已删；正式view/备份与798绑定54标签保持。仅覆盖S69两个ADC项，INVX2/layout_ADC_CLK未见删除。
- 5消息（1用户4助手）、3产物引用，轮内补页0。


### S73 — 01a23bae-e70a-70b1-bcac-ab6b41ec7141

[完整对话](archive/sst-predrv-ffe.md#s73--01a23bae-e70a-70b1-bcac-ab6b41ec7141) · 状态：completed

- PAD普通TEXT注释操作建议，Create→Label/Manual/text-drawing，5–10µm为图示建议；无实际GUI操作或电气提取证明，图353。
- 3消息（1用户2助手）、0产物引用，轮内补页0。


### S74 — 01a23bb3-0027-7461-800a-ebbbdd098833

[完整对话](archive/sst-predrv-ffe.md#s74--01a23bb3-0027-7461-800a-ebbbdd098833) · 状态：completed

- 文字不必选已有图形，手选当前输入层、关闭Attach/不取shape层；仍有层归属，非无层对象，也非S71电气label。
- 2消息（1用户1助手）、0产物引用，轮内补页0。


### S75 — 01a23bc3-4843-7c62-9596-3438f06650d2

[完整对话](archive/sst-predrv-ffe.md#s75--01a23bc3-4843-7c62-9596-3438f06650d2) · 状态：completed

- 限定三CHIPLET库加所引用PAD_IO decap masters只读学习；完整decap/dummy专题和两图已直接写skill并保留，82views/137hashes、1SIGSEGV未读，无独立DUMMY库展开或签核。MOM/MOS、分域插空、DMEXCL/POBLK/PO填充区分见专题。
- 13消息（3用户10助手）、4产物引用，轮内补页0。


### S76 — 01a23c11-bf03-7d91-b27f-a22e60659995

[完整对话](archive/sst-predrv-ffe.md#s76--01a23c11-bf03-7d91-b27f-a22e60659995) · 状态：completed

- Interactive122/Stat_seq3固定样本诊断完成；四相高宽39.2/58.8/39.5/60.4ps，DCC_EN3高→低且ENB3低令ctle眼宽32.071→23.801ps，不能全算失配。MC0已完50点与MC1仅11点最差指标范围分开，无控制/电路改动或新仿真。报告364。
- 9消息（1用户8助手）、2产物引用，轮内补页0。


### S77 — 01a23c64-244d-7902-9b78-981de7230829

[完整对话](archive/sst-predrv-ffe.md#s77--01a23c64-244d-7902-9b78-981de7230829) · 状态：completed；原TB端口错误修复

- 旧calibre/新版接口导致I83实参194对声明130；按当前正式layout_LVS/schematic重LVS/PEX，正式calibre200标量口/305603总实例，导入0/0。原TB/config网表重建0错误0网表告警，I83/定义200端逐序匹配。
- 原三角SS−20°C/0.855V、TT40°C/0.900V、FF105°C/0.945V各1ps启动0errors/退出0、仍各27warning，不是完整10ns或性能。物理/CDF/config/原接线/ADE等保持，未重DRC、未删view；历史失败保留，报告368。
- 9消息（1用户8助手）、7产物引用，1轮内补页；本次新增5助手/5引用/1报告。

### S78 — 01a23e91-b785-7062-9887-c9703b0538d1

[完整对话](archive/sst-predrv-ffe.md#s78--01a23e91-b785-7062-9887-c9703b0538d1) · 状态：completed

- 1条助手维护回执，重读skill且本次不修改/重复验证；无新人工教学或工程结果。


### S79 — 01a23f67-ed3c-7143-899c-b8cd9bd591a3

[完整对话](archive/sst-predrv-ffe.md#s79--01a23f67-ed3c-7143-899c-b8cd9bd591a3) · 状态：completed

- 旧Interactive.168仍194/200来自增量缓存；用户亲自Recreate后，来源核实际Interactive.169三角200/200逐序正确、瞬态约0.8/10ns无ERROR。端口故障消除，完整性能未检查；非助手/data写入许可。
- 8消息（2用户6助手）、4文件/0图引用，轮内补页0。

### S80 — 01a23fae-dedd-7570-ab5d-004077fdab62

[完整对话](archive/sst-predrv-ffe.md#s80--01a23fae-dedd-7570-ab5d-004077fdab62) · 状态：completed；私有候选已验，目标未全达，正式版未覆盖

- 新教学已于前轮归档；本轮无用户新指令。layout_slew_close完整TOP LVS/ERC/几何DRC通过两提示，54656方cut/15925落点全双；200端、6340物理/211844R/112823C核验，formatter21warning，有限TT0–4ns复测0error/42warnings/22notices。
- 八条PRE→DRV RC均降，SD互连C−61%至−77%；PRE内部C增加及SDB0/2边沿略恶化保留。SD_OUT1约17/18ps、3约13.3/14.7ps，SDB1约21.6/22.7ps，仍非全部≤12ps；部分新末级guard0.295–0.320µm未满足用户目标。FFE两处TG汇流只诊断，未改内部，正式layout_LVS/calibre/原图未覆盖。
- 75消息（4用户71助手）、121文件/6图引用，14轮内补页；本次增12助手/16引用/2图及报告391。[本轮完整结果](source-docs/391_RESULT_20261204.txt)。

### S81 — 01a243bd-191e-7980-be62-eea7bd8b6280

[完整对话](archive/sst-predrv-ffe.md#s81--01a243bd-191e-7980-be62-eea7bd8b6280) · 状态：completed

- 1条助手维护回执：高速寄生优先、INV8严控C/CC，低于1G再优先对称；没有新用户教学/工程结果/产物引用，S80未达目标限制保持。

### S82 — 01a244b0-b31e-7753-9fe3-f2b99c4562ed

[完整对话](archive/sst-predrv-ffe.md#s82--01a244b0-b31e-7753-9fe3-f2b99c4562ed) · 状态：completed

- 长条N—P—R候选layout_lowrc_work已完成，N/P各一可编辑MPP、同区实际两条共享dummy；LVS/ERC/几何DRC通过，2992物理63838R32722C提取，未正式calibre/边沿。后续S83正式交付、S88恢复拼接，旧停止范围按时点保留。报告415。
- 42条可见消息（7用户/35助手）。

### S83 — 01a24538-6ddc-7c13-9fff-ffad8a79030c

[完整对话](archive/sst-predrv-ffe.md#s83--01a24538-6ddc-7c13-9fff-ffad8a79030c) · 状态：completed

- 电阻内移/供电加密及输出过孔扩大，按用户新授权正式layout_LVS/calibre。面积−6.02%，VDDQ/DVSS R−40%左右、输出8.872→5.995Ω，输入C最大+1.111%；140端2992物理69310R34717C，物理通过，未边沿。报告417。
- 13条可见消息（2用户/11助手）。

### S84 — 01a24558-da8c-7a92-a8f4-6ca07cab32f5

[完整对话](archive/sst-predrv-ffe.md#s84--01a24558-da8c-7a92-a8f4-6ca07cab32f5) · 状态：completed

- 取消TEST_DRV_POSTSIM/config中SST_DIFF_GROUPS_V2的Stop，保calibre绑定；用户关闭锁后保存。独立140端网表与完整R/C通过，Spectre读入0error/11warning；未瞬态，用户实际ADE仍须Recreate，未声称已执行。报告420。
- 8条可见消息（2用户/6助手）。

### S85 — 01a2456f-1357-72f3-84ac-2b2fe32463a6

[完整对话](archive/sst-predrv-ffe.md#s85--01a2456f-1357-72f3-84ac-2b2fe32463a6) · 状态：completed

- 先指定减阻独立层级，随后用户停止修改转SD1 main旧新比较。输入栅端R/C旧POST约28.5Ω/58.21fF，新V2约20.48Ω/41.55fF，信号管尺寸和内部INV不同；不含MOS本征C，不可抵扣输出poly180Ω。
- 5条可见消息（2用户/3助手）。

### S86 — 01a24584-d511-7140-8d2e-20229f7f53c7

[完整对话](archive/sst-predrv-ffe.md#s86--01a24584-d511-7140-8d2e-20229f7f53c7) · 状态：completed

- 只诊断输出阻抗补偿，180Ω约补一半至六成；22/25/32支路下输出多出的阻抗仍约4.7–5.9Ω。固定MOS Ron/名义PEX对同尺寸无布线原图估算，不含改尺寸Ron差异，无电路修改。
- 3条可见消息（1用户/2助手）。

### S87 — 01a2458d-7623-7a82-9008-394e6481af37

[完整对话](archive/sst-predrv-ffe.md#s87--01a2458d-7623-7a82-9008-394e6481af37) · 状态：completed

- 用户新授权独立减阻版SST_DRV_POSTSIM_V2及slicer/group新层级，布局保留。有效R538.875→359.088Ω，实际−179.787Ω，外框未缩；输出C+CC每侧增约2fF，输出布线R降约6.8–7.9%，140端107769总实例已验，无瞬态。报告419。
- 8条可见消息（1用户/7助手）。

### S88 — 01a245b3-8179-72a1-af51-0a8201fd2494

[完整对话](archive/sst-predrv-ffe.md#s88--01a245b3-8179-72a1-af51-0a8201fd2494) · 状态：completed

- V2拼接已有正式版/全RCC及TT/SS诊断，13/16ps未达；较新供电低R优先、密铺guard上、收回外伸条。随后用户改要求V2 dummy300/325nm及另减30Ω，再暂停询问finger；这些器件改动尚未写回。密电源候选尚未正式写回。
- 72条可见消息（9用户/63助手）。

### S89 — 01a246a0-adc6-7e10-a77c-ad9314d8bcff

[完整对话](archive/sst-predrv-ffe.md#s89--01a246a0-adc6-7e10-a77c-ad9314d8bcff) · 状态：completed

- 独立SST_DRV_POSTSIM_V3，功能W保持、VIN单指/控制4指、dummy获准1.2/1.3µm单指；纠正最初源助手角色颠倒和额外并联设想。LVS/几何DRC/RCC/绑定通过，140端69868总元件；main C41.55→35.69fF但R20.48→65.02Ω、面积1513→3237µm²，未瞬态，V2未覆盖。报告427。
- 18条可见消息（4用户/14助手）。

### S90 — 01a246c9-9611-7c72-899b-2f756ba55d20

[完整对话](archive/sst-predrv-ffe.md#s90--01a246c9-9611-7c72-899b-2f756ba55d20) · 状态：completed

- V2正式layout_LVS/calibre供电地优化已交付及绑定，TT/SS低电平51.0/46.2→6.93/6.05mV，地等效R5.47→1.04Ω。LVS/ERC/几何DRC0两提示、327711总实例197口已核；完整两角仍未全达13/16ps，未移动模块/信号线，新增耦合与模型warning保留，V3/原图/尺寸未改。报告431。
- 17条可见消息（1用户/16助手）。

### S91 — 01a24716-36f5-7a02-a29e-9db26934b31c

[完整对话](archive/sst-predrv-ffe.md#s91--01a24716-36f5-7a02-a29e-9db26934b31c) · 状态：completed

- 用户要求原排布供电版与PRE接口对齐版各自保留，PRE也两版不覆盖；layout_PWR2/layout-LVS2及父级calibre_PWR2/calibre_LVS2/配套绑定均完成，原版/V3保护。受检两角上升均更快但完整目标仅TT4/12、SS5/12通过；部分信号R/内部C增、低电平变差且TT启动Vgd超限，未全性能/可靠性签核。报告434。
- 38条可见消息（2用户/36助手）。

### S92 — 01a248dd-81af-78b2-8353-3f900454c9d6

[完整对话](archive/sst-predrv-ffe.md#s92--01a248dd-81af-78b2-8353-3f900454c9d6) · 状态：completed

- 日常维护提醒的助手确认，两种PRE/父级版本分开保留、V3不动；不触发额外修改/重复验证，不重复提炼用户规则。
- 1条可见消息（0用户/1助手）。

### S93 — 01a24939-f5f2-7593-976e-75ed296adc60

[完整对话](archive/sst-predrv-ffe.md#s93--01a24939-f5f2-7593-976e-75ed296adc60) · 状态：completed

- 用户认可接口对齐版边沿更快；源引用既有SD_OUT1 TT19.28→17.60ps、SS19.84→18.23ps并建议修本地VSS。不是新仿真/低电平故障已解决或覆盖原版授权。
- 2条可见消息（1用户/1助手）。

### S94 — 01a2495d-7ec0-7a10-86a9-74af07f13124

[完整对话](archive/sst-predrv-ffe.md#s94--01a2495d-7ec0-7a10-86a9-74af07f13124) · 状态：completed

- 获用户具体许可后写回接口对齐版及calibre/绑定，原图/尺寸/原排布版/V3不改。main最坏正相TT17.37/SS18.00ps，反相19.98/20.76ps，未全15；互连R降伴C小增。S2D TG翻倍仅独立仿真，反相最坏19.33/20.02ps、另一支略慢，保旧线RC，未改正式尺寸。CSV446/447。
- 42条可见消息（3用户/39助手）。

### S95 — 01a249fe-736b-71a1-89ae-33b054a05515

[完整对话](archive/sst-predrv-ffe.md#s95--01a249fe-736b-71a1-89ae-33b054a05515) · 状态：completed

- 初始长条FFE layout_LVS3/calibre_LVS3已交付，24直接可比时钟网（早期32已纠正），完整拼接PV/PEX/公开几何网表一致；4ns运行/2–4ns窗口TTSS多边沿改善但未全15ps，宽+10.3%、供电R代价；report461及CSV467–470/JSON471–473。
- 41条可见消息（4用户/37助手）。

### S96 — 01a24a91-0291-7ef0-8243-c686490e53ff

[完整对话](archive/sst-predrv-ffe.md#s96--01a24a91-0291-7ef0-8243-c686490e53ff) · 状态：completed

- LVS3供电加密、横向减4.01µm，PRE104/FFE144 guard→M6；FFE DVDD R−13.4%。SD_OUT0/2/3 TTSS双沿达15ps，1及部分SDB/时钟仍未达。用户明确允许和CheckSave后已正式写回，几何/网表核对；电路建议未执行。report465、CSV474–476，比较基线为S95top05。
- 58条可见消息（3用户/55助手）。

### S97 — 01a24b36-708b-74c1-ae7b-e24d5ef92f05

[完整对话](archive/sst-predrv-ffe.md#s97--01a24b36-708b-74c1-ae7b-e24d5ef92f05) · 状态：completed

- 眼图截图问答，初判断下降更快只是目测；后S98真实波形明确撤回，不能按负交叉点直接改DRV N/P。
- 3条可见消息（1用户/2助手）。

### S98 — 01a24b3c-0d98-7a60-b920-6101f2ab20a3

[完整对话](archive/sst-predrv-ffe.md#s98--01a24b3c-0d98-7a60-b920-6101f2ab20a3) · 状态：completed

- Interactive.185三角2–7ns真实波形debug，确认276712定义与当前calibre_LVS3一致；TT rise/fall中位12.36/12.94ps但rise过零晚2.61ps，负交叉含FFE/S2D偏斜与电平偏置；CSV482/波形480–481，未改电路。
- 11条可见消息（1用户/10助手）。

### S99 — 01a24b59-a9ed-7fb0-b821-b09b2433fd8e

[完整对话](archive/sst-predrv-ffe.md#s99--01a24b59-a9ed-7fb0-b821-b09b2433fd8e) · 状态：completed

- 明确恢复减30Ω/300-325nm dummy精简，独立SST_DRV_POSTSIM_V2_DMY交付329.027Ω、dummy272→264/Rdummy8→4，面积−8.26%，PV/提取/绑定通过；TOP/V2/V3保留，输出C增约2.8fF/侧，无瞬态。报告484。
- 16条可见消息（3用户/13助手）。

### S100 — 01a24b79-38f8-7851-a5b5-6a5887c4bda0

[完整对话](archive/sst-predrv-ffe.md#s100--01a24b79-38f8-7851-a5b5-6a5887c4bda0) · 状态：completed

- 只改4_tap_FFE_FIR，独立layout_LVS4/calibre_LVS4/绑定交付，56实例42口、面积−10.18%，TG汇合C/R降，clockC+5.18%。guard0.290/0.315未达紧目标，两段弯折细接入仍在，后S101/S102纠正；报告489。
- 12条可见消息（1用户/11助手）。

### S101 — 01a24ba6-7325-76c2-ae89-fdb16b22cadb

[完整对话](archive/sst-predrv-ffe.md#s101--01a24ba6-7325-76c2-ae89-fdb16b22cadb) · 状态：completed

- 用户直接要求写skill：≥4µm禁0.05、≥0.10且越长越宽；按完整连接不拆段。已手动保存4文件，本轮保留并补齐归档。
- 4条可见消息（1用户/3助手）。

### S102 — 01a24bac-9420-7ac3-964e-7f026f96c263

[完整对话](archive/sst-predrv-ffe.md#s102--01a24bac-9420-7ac3-964e-7f026f96c263) · 状态：completed

- 紧凑dummy/guard≤0.25准则写skill，已保存版集成bk0923竖排重布、分级加宽，共合法guard；核心/父LVS4及calibre先供查看，bk面积−33.1%，32时钟C+24%、23R降。该轮结束重开仍后台，S103后来确认完成。
- 44条可见消息（4用户/40助手）。

### S103 — 01a24c3b-b094-71a2-8eb5-aed0824c6c58

[完整对话](archive/sst-predrv-ffe.md#s103--01a24c3b-b094-71a2-8eb5-aed0824c6c58) · 状态：completed

- 按用户要求跑新旧FFE×TTSS四组4ns/2–4ns、936探针，相同PRE/DRV负载且模块间理想连接。SD多数好、时钟明显差，SS CKB2_BUFF0 rise22.78→48.60ps，主路未15；0error但有告警/过压。S102重开/绑定及全RC核验完成。报告499。
- 11条可见消息（1用户/10助手）。

### S104 — 01a24c54-7ac2-70f3-94e6-9651858ce601

[完整对话](archive/sst-predrv-ffe.md#s104--01a24c54-7ac2-70f3-94e6-9651858ce601) · 状态：completed

- 只bk0923四时钟重走、真实PV/PEX/TTSS后写回LVS4三view，73实例127口/1844MOS/50175R26359C核对。SS CKB2_BUFF0 rise48.60→32.82，但32网最坏TT36.43/SS42.58，部分回退；ERC5floating、旧M6M7信号段未清，理想RC8ps仅诊断。报告502。
- 22条可见消息（1用户/21助手）。

### S105 — 01a24e0a-70b2-71b3-bdc2-bcab0c59b09b

[完整对话](archive/sst-predrv-ffe.md#s105--01a24e0a-70b2-71b3-bdc2-bcab0c59b09b) · 状态：completed

- 维护提醒的助手回执：下次操作前重读$layout三份准则；本次不触发工程修改或重复验证。仅归档可见回执，没有新增人类用户教学、纠正或操作授权；不重复提炼既有规则，不执行来源任务。
- 1条可见助手消息，0条用户消息。维护工具输出和内部推理不归档。

### S106 — 01a25331-f28b-7ba0-a583-8c36e7e349bf

[完整对话](archive/sst-predrv-ffe.md#s106--01a25331-f28b-7ba0-a583-8c36e7e349bf) · 状态：completed

- 维护提醒的助手回执：后续版图操作依据最新$layout及当前用户指令。S106提及此前AGENTS.md约定撤销，仅是本次可见助手回执；没有新增可见人类撤销指令，不据此改写本库准则或当前项目AGENTS.md。仅归档可见回执，没有新增人类用户教学、纠正或操作授权；不重复提炼既有规则，不执行来源任务。
- 1条可见助手消息，0条用户消息。维护工具输出和内部推理不归档。

### S107 — 01a25855-532a-73f2-8b75-a759f0c3ffa9

[完整对话](archive/sst-predrv-ffe.md#s107--01a25855-532a-73f2-8b75-a759f0c3ffa9) · 状态：completed

- 维护提醒的助手回执：下次版图操作前重读最新准则，执行短直走线、连续等宽、过孔排齐、避免无必要换层，本次不触发额外修改。P92重复此前FFE交付状态不构成新验证，也不证明后续手动准则均已验收。
- 1条可见助手消息，0条用户消息；未新增人类教学、纠正、操作授权或工程执行。维护工具输出和内部推理不归档。

### S108 — 01a26ceb-0c20-7460-998f-906034f526f0

[完整对话](archive/sst-predrv-ffe.md#s108--01a26ceb-0c20-7460-998f-906034f526f0) · 状态：completed

- 助手确认下次操作前会重读版图准则，并按模块核对交接资料。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### S109 — 01a27736-5e54-7f23-97e2-24f7514b5686

[完整对话](archive/sst-predrv-ffe.md#s109--01a27736-5e54-7f23-97e2-24f7514b5686) · 状态：completed

- 助手重述 FFE 层别限制和逐相供回电检查。回执写作“M5 以下”。[用户原准则](user-rules.md#tx-adc-routing-scope)仍为“M5 及以下”，包含 M5。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### S110 — 01a28bd1-6482-7d40-b5b6-bd0412fad2c2

[完整对话](archive/sst-predrv-ffe.md#s110--01a28bd1-6482-7d40-b5b6-bd0412fad2c2) · 状态：completed

- 助手重述护环覆盖、孔阵居中、双独立 cut、高速路径寄生及仿真队列与结果目录的既有要求。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### S111 — 01a29623-26df-7462-9b88-57d384fcda18

[完整对话](archive/sst-predrv-ffe.md#s111--01a29623-26df-7462-9b88-57d384fcda18) · 状态：completed

- 助手确认下次版图操作前会核对相关准则，本次未改动工程或启动仿真。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

### S112 — 01a2a06e-14c3-7270-b68a-cb0f855e53ae

[完整对话](archive/sst-predrv-ffe.md#s112--01a2a06e-14c3-7270-b68a-cb0f855e53ae) · 状态：completed

- 助手重述[含 dummy 的 MOS 阵列单侧接入要求](user-rules.md#fvf-single-edge-access)和[FFE/bk0923 信号及时钟使用 M5 及以下的要求](user-rules.md#tx-adc-routing-scope)。
- 仅有 1 条助手维护回执，用户消息为 0 条。没有新增准则或操作授权。

