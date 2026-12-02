# 用户版图知识库

导入基准：2026-11-27，Asia/Shanghai。本库是可检索的持久文件，不是模型权重训练。

## 来源与覆盖

| 代号 | 来源聊天原名 | ID | 已导入 |
|---|---|---|---|
| P | 版图PAD OTA 数字模块 | 01a20d27-92bc-7420-a5fe-c4ebfa6e2b9a | 48 轮，830 条可见消息 |
| S | 版图SST_DRV PRE_DRV FFE,部分数字模块 | 01a2077e-5ce5-7f50-8899-b627c4a8c4bf | 61 轮，952 条可见消息 |

共 109 轮、195 条用户消息、1587 条助手消息。已走完所有轮次与轮内分页，未发现可见正文截断。包括用户纠正、异步回答、过程更新和最终答复。原始工具执行日志留在来源聊天，内部推理不归档。P32 的一次性设备授权码已脱敏，正文保留移除标记并附审计记录。本次自动同步截至 2026-12-02 17:49（Asia/Shanghai）左右；P48未变化且已完整覆盖，S61来源轮已结束，但面积减半未达、7个临时view清理仍待来源确认，本次只覆盖读取时已存在的可见消息。**P27 历史交付（当前物理视图位置见S58）**：44 个 TOP 实例均层级引用已有模块，比较器 6.33×4.40 µm、面积少 7.37%，48 端口 calibre 已更新、获准临时 calibre_portfix222 已删并留备份；独立提取网表加载 0 error，仍有模型/无效保存项提示，未性能后仿。报告说明 TB config 默认仍选 schematic DUT，用户做后仿前须绑定正式 calibre 并 Recreate，不能把独立验证当作 ADE 默认绑定已修好。

**P28 历史交付（当前物理视图位置见S58）**：按用户指定从 layout_work247 恢复正式 layout_LVS；比较器 6.33×4.22 µm、较 4.40 高度版再小 4.09%，TOP 物理外框不变。外侧 COMP_OUTP/N 限定区域逐层镜像、再生交叉段中心对称；子块 M6 凹口已修，比较器独立及 TOP 均 LVS/几何 DRC/ERC 通过，各保留两项原工艺全局 warning。PEX285 和正式 48 端口 calibre 已更新，CalibreView 零告警/零错误，xRC formatter 仍有 16 warnings。相对 PEX255，COMP_OUTP/N 静态 C 增 6.437%/4.539%，不代表全 TOP 镜像或电气完全匹配；独立加载通过，TB config 默认仍为 schematic DUT，未性能后仿。[本版交付与关联证据](source-docs/199_delivery291.md)。P29–P35 知识库发布记录保持；P36 最终交付证据已归档且本轮来源未变；S51 新三模块拼接最终交付、静态寄生结果与目标差距已归档；P37/S52 维护回执已归档；P38压缩版已交付后被P39布局纠正取代，P39相邻输入对管版已交付，P40仅清理两份FVF中间视图；P41的SST L1/L4引出与正式提取已完成，详细报告已存。P42中断的未完整请求已原样保留；P43独立inv256已交付，但CC和最差布线响应矩仍高于原192版；P44中心汇流试验CC未降且R增约14.6%，已拒绝候选并复验恢复17版。S53最终仅为通过验证的私有候选，正式库未覆盖；S54低R私有候选已完成，部分路径仍较原版更差；S55用户新授权另存layout_lvs2已执行，但对当前公共原理图LVS未通过；S56已完成三份指定查看版图的guard/接口收紧，原calibre未覆盖，对当前公共原图仍不匹配。P45旧原图对应的时钟/ADC数字优化已交付；P46按新原图完成时钟/ADC/4b数字比较器的正式版图与calibre，静态收益有限且有局部代价，5个临时view尚未获准清理；S57用户明确反向按OTA的layout_OPT_RVIA尺寸同步schematic，5MOS已改、LVS/ERC通过，未新做DRC/PEX。

**P48 OTA新变体正式交付完成，旧calibre已不适配**：**USB_TX_HW/OTA_NOISE_CC_lvt_2/schematic、layout_OPT_RVIA** 正式重开与已验候选一致，8口LVS正确/ERC0/几何DRC0，保留两工艺提示；22原图/61物理MOS含dummy换LVT，MOS尺寸、m、排布及原图连线保持。R/C外部m1，R0内部2段、R1内部8段并联保持 **799.245/199.81125 Ω**；C1单个92指、lr2.12 µm、M1–M7、**127.476 fF（+0.0036 fF/+0.00282414%）**。C/R0中心x37.115 µm，四对dummyR镜像，底边增 **1.025 µm**，drawing面积 **366.802→386.81025 µm²（+5.45%）**；仅新R/C及接入的对称性已核，不代表整OTA全镜像。484顶层金属via对象共6676cut、每对象≥2，不代表重验全部PCell内部接触。**未PEX/更新calibre/性能仿真，旧calibre不能当新版提取**；旧layout及原OTA_NOISE_CC保持。[正式报告](source-docs/294_RESULT_20261202.txt)、[与正式几何一致的work14图](attachments/293_work14_layout.png)。

**S60独立BACKMON_CP_ADC历史基线；较新压缩结果见S61**：S60 **USB_TX_HW/BACKMON_CP_ADC/schematic、symbol、layout_LVS** 完成，实际drawing **39.65×37.40 µm＝1482.91 µm²**；24口LVS正确/ERC0/几何DRC0，两工艺提示及LVS合并/歧义提示保留。顶层17个层级实例；两组模拟连接新增金属/via逐层镜像，346个新顶层via为280双cut＋66四cut，审计不覆盖全部复用单元内部；无PEX/calibre/性能后仿。原BACK MONITOR未改，父级未替换symbol。[报告](source-docs/298_RESULT.txt)、[终版图](attachments/297_final.png)。

**S61压缩版已写回，50%目标未达，清理仍待确认**：**USB_TX_HW/BACKMON_CP_ADC/layout_LVS** 最终图标 **37.820×29.350 µm、1110.02 µm²**，相对S60的1482.91 µm² **减少25.15%**，没有达到用户整体减半目标≤741.455 µm²。来源最终报告顶层 **LVS正确、几何DRC0、ERC0，保留两条工艺提示**；原图直接截取用户原连线，20功能实例参数/连接核对一致，TG拼接实际两列共享dummy，关键模拟新增连线逐层镜像、金属via双cut或四cut。ADC核心约711 µm²不是整个模块面积；前期998.62 µm²只含器件布局，不可替代最终含布线外框。**未提供新版PEX/性能或calibre更新证据**。[最终图](attachments/301_final.png)。

来源列出 **7个临时view** 等用户确认，**尚未删除**；具体对象见[模块记录](design-ledger.md#s61backmon_cp_adc压缩版写回减2515但50目标未达清理待确认)。来源轮completed不等于面积目标和清理全部完成，本同步只归档清单，不转发确认问题或执行删除。用户原图截取/两dummy/减半准则继续优先。[原始要求图](attachments/299_codex-clipboard-514fd146-74b0-48aa-8747-6c73f1a76058.png)。

**S58 SAR物理视图当前位置**：用户要求两个SAR的layout/calibre先移出原处并暂存USB_TX_HW。来源已将 **SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_5b_400M → USB_TX_HW/ADC5B_PHYS_HOLD**（layout、calibre），**SAR_ADC4b_ch1_v2 → USB_TX_HW/ADC4B_PHYS_HOLD**（layout、layout_LVS、layout_sym273、layout_work247、calibre）；原两个cell只留schematic/symbol。7个目标view经原生复制、内容核对及新进程重开，源原目录移入任务归档保留，未删除。**无新DRC/LVS/PEX/性能仿真**；4b旧layout已有缺失时钟master仍保留，不能称依赖完整。**test_SAR_5b/config仍绑定旧位置calibre，后仿前需调整；本次未改测试平台**。其他子模块保持原库引用，不推广为全项目物理view迁移。[转移报告](source-docs/288_RESULT.md)、[用户指定对象图](attachments/287_codex-clipboard-5a752e08-f0fa-44af-b73d-13e64d9f90ab.png)。

**P29–P35 知识库发布记录**：来源报告已创建私有 [layout-knowledge 仓库](https://github.com/dlutICengineer/layout-knowledge)，首批上传 123 个文件、当时 77 轮/1363 条消息；该数字是发布时快照。用户随后要求每半天更新，并单独创建置顶聊天；来源报告已将每 12 小时发布任务迁至“Layout 知识库 GitHub 自动同步”。本轮仅归档这些记录，没有检查或操作 GitHub/第三段聊天；每小时聊天→技能与每 12 小时技能→GitHub 是两个独立任务，不能据此声称实时同步。[过程与边界](design-ledger.md#p29p35知识库-github-发布及独立同步任务)。

**P39 FVF相邻输入对管版已交付，优先采用本轮纠正**：用户要求**不要大改原布局，两个输入对管不要远离，按原图左右相邻**，并明确dummy自行加入原理图。当前 **FVF_BUFFER/layout_LVS** 恢复左右同排输入管、电容在上方、小管与四组关键走线左右镜像，独立源体阱保留；**MD_P/MD_N已同步schematic**，原功能器件参数/连接保持。面积 **35.50×12.05 µm=427.775 µm²**，比最初454.475小 **5.9%**，75%仍未达；来源报告LVS正确、ERC0、几何DRC0，两工艺提示保留，未提供本版PEX/性能结果。[用户布局参考](attachments/255_codex-clipboard-4e2fcd45-4fbc-4039-9351-c73679daa4e3.png)、[本版最终图](attachments/257_fvf55_layout.png)。**P40已清理**本次layout_compact31、layout_pair51，保留最终layout_LVS、原layout、schematic、symbol与备份；本同步只记录，未执行清理。

**P38历史压缩版已被P39取代**：整个bbox75%目标对应≤113.61875 µm²，当前PCell输入有源区与电容约135.21 µm²已超目标。该轮最终294.65 µm²、少35.17%，阶梯整体MPP，guard–异网M1最小0.175 µm，LVS/几何DRC/ERC通过，两提示保留，明确未PEX/后仿。但其上下分离输入管被用户否定，**294.65和0.175均不得冒充P39当前版数值**。[历史终版图](attachments/254_fvf40_layout.png)、[阶梯guard要求](attachments/250_codex-clipboard-a2061734-916a-4de8-8b0d-207ec4cb5f21.png)。

**P43 独立inv256已交付；P44追加试验无净收益，已恢复17版**：**USB_TX_HW/SST_DRV_POST_SIM_inv256** 的schematic/symbol/layout/calibre已保存，原两SST/INV192哈希保持。N/P宽4/3（26.88/34.56 µm、L30 nm）、4×32指，补4条横向M6 VSS到顶层DVSS。用户新教学：**信号线适当加宽且拉开信号间距、优先降CC，仅针对信号线，不套用电源线**；已保留来源直接写入的准则并补可追溯出处。独立INV及TOP LVS/几何DRC/ERC通过，143端口和正式提取网表核对通过；xRC提示保留、未性能后仿。L4等效R **28.1091→25.5421 Ω（−9.13%）**，但CC **55.7531→59.8416 fF（+7.33%）**，总附加C **58.2114→61.9789 fF**，最差布线响应矩也上升，不能称30 ps边沿已修好。[完整对比](source-docs/262_RESULT.txt)、[INV图](attachments/261_inv256_15.png)。**P44追加试验已结束，未净改善**：中心汇流候选20通过INV/TOP LVS/几何DRC/ERC和全耦合PEX，但L4 CC **59.8416→59.8824 fF**、等效R **25.5421→29.2761 Ω（+14.619%）**、最坏布线矩 **2.0170→2.1371 ps**，故拒绝20并恢复17版。恢复后器件/端口/金属/过孔精确一致，INV/TOP复验通过，正式calibre从未被20覆盖且哈希保持。原256较192的前级附加布线C **+10.28%–11.55%** 仍是既有代价；未瞬态/眼图/PVT。[试验及恢复报告](source-docs/267_FURTHER_RC_RESULT.txt)、[已弃用候选20图](attachments/266_inv256_20.png)。

**P41 SST main节点引出与正式提取已完成**：两模块 **L<1>/L<4>** 在现有M5上设输出观察pin，无额外长引线或新增转层；两个顶层及四个子单元schematic/symbol同步，**143标量端口**。**USB_TX_HW/SST_DIFF_GROUPS** 为 **layout_LVS7 / calibre_LVS7**（复用完整TX_CHAIN补原图两电容，TX_CHAIN也加pin），**SST_DRV_POST_SIM** 为 **layout / calibre**（原图无两电容，未加）。独立LVS正确、ERC0、几何DRC0（各两工艺提示），RCC重提后器件及全部寄生R/C端点和值与Spectre一致；**xRC PDB各45、FMT各16 warnings/0 errors**，CalibreView及临时/正式Spectre网表生成均0 warning/0 error，复制后连接检查状态已刷新。旧正式提取替换、仅两份calibre_L1L4_check临时view清理，备份保留；**未做性能后仿**。旧ADE/config端口缓存须刷新绑定并Recreate。[本版详细报告](source-docs/258_RESULT.txt)。

**S53–S56链路当前状态**：S53私有紧凑版面积 **3358.95 µm²（−52.822%）** 但FFE→PRE R较原版增36.9%–103.2%，原定覆盖清单没有执行。S54按“寄生第一、面积可增、暂不写回”完成 **USB_CP_DENSE_PRIVATE/TX_FFE_PRE_DRV_SST/lowrc_native6** 及 **calibre_lowrc1201_review**，对冻结schematic_tight的LVS/几何DRC/ERC通过、258端口/170267R/79732C/5570器件及导入核对通过，CalibreView0告警/0错误，xRC45/18提示保留。PRE→DRV R较原版降18%–34%，成对R差0.137%–0.898%；FFE→PRE较S53 R降33%–42%、信号CC降27%–29%，但 **SD2/3较最初版R仍高8.00%/17.36%、总C高18.16%/63.68%**，未全链性能签核。[详细双基线对比](source-docs/273_RESULT.txt)、[S54最终图](attachments/272_layout_preview.png)。

**S55另存及S56收紧已交付，验证仍限冻结原电路**：S55用户要求另存查看后，S56已更新 **TX_FFE_PRE_DRV_SST/layout_lvs2、PRE_DRV/layout_lvs2_TXCHAIN、SST_DIFF_GROUPS/layout_lvs2_TXCHAIN** 三个指定视图。10条MPP及下方M1收短累计91.68 µm、删去24组多余低层电源塔，实际供电/M6/M7保持，guard最小0.155 µm；DRV靠PRE 1 µm，外框 **53.84×61.25=3297.70 µm²（再少1.82%）**。八条PRE→DRV R降1.6%–7.4%，但SD_OUT2总C+0.527%/信号CC约+1.29%，C0接入布线矩约+1.2%–1.3%。冻结LVS/几何DRC/ERC及RCC通过，保存几何标签一致；**原calibre未覆盖，不对应当前公共原图通过**。[报告及5份关联证据](source-docs/277_refine1201_bundle/refine1201_publish/RESULT.md)、[本版图](attachments/276_layout_preview.png)。

**S56原图差异已核清，本轮未改原图**：C0 nr70→80、两组各加理想35 Ω、仅SST_GROUP加A/Y同接net011的INVX16；main改名net011但新增L4悬空，父I659旧141口对子143口发生位置错配。不能仅补端口就认定LVS会通过，也不擅自实现理想电阻、删INV或回滚电容。两处INV/TG异电源N-well间距0.82 µm、该工艺最低0.8 µm，保留不强压。[逐实例审计](source-docs/277_refine1201_bundle/current_schematic_delta/RESULT.md)；当时用户[空隙](attachments/274_codex-clipboard-4685e52f-24cc-473f-ac5f-39ad5025daa1.png)/[guard](attachments/275_codex-clipboard-de2d093d-d766-4c10-b1ad-ad8030f488e7.png)要求作为历史依据。

**P46最新原图版已交付，时序改善未验证**：CLK_2G_BUF/**layout_LVS_RVIA+calibre（10）**、ADC1_CODE_DIGITAL及four_bits_comparator/**layout_LVS+calibre（15）** 均按当前原图重验/重提；现有INVX4两个版图直接修为2指N210/P270 nm、L30 nm，原布局外框保持。比较器最终仅保留I31/I28 net6各3段M4→2段，net015/net03改M5试验因电源C/RC增大撤回。ADC两net6总C少0.84%/2.87%、信号CC少1.17%/4.02%；**I31/net6、net03及独立CMP CLK布线矩分别+0.40%/+1.20%/+3.32%，最大门极路径R仍约2046.6 Ω，仅少约0.088 Ω**。三块LVS/ERC/几何DRC通过、两原工艺提示保留，6/49/20端口及全部R/C/MOS网表核对通过；未性能后仿。INVX4旧独立calibre未更新，layout仅在ADC上下文验证。**5个本轮acm临时view保留待精确确认，P45旧清理许可不能套用**。[详细结果](source-docs/283_RESULT.txt)。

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

## 读取顺序

来源中的维护摘要须按上下文识别：即使位于 user 角色，“用户授权的版图重点每日提醒”“用户授权的 GitHub 版图知识更新”也不自动等于用户亲自新增教学或工程操作授权。全文可归档；外部贡献与重复提醒不反复提炼为用户准则，实际用户的后续认可/纠正再按既定优先级处理。外部贡献入口、接收目录及接收/投递状态由相应任务维护，本小时同步保留而不改写。

1. [用户优先准则](user-rules.md)：每次版图任务必读，包括例外和修改权限。
2. [错误修正与工程教训](lessons.md)：操作、验证、PEX、MPP、面积与寄生的真实教训。
3. [模块与版本记录](design-ledger.md)：定位历史 cell/view、参数、结果和未完成项。
4. [逐轮检索索引](turn-index.md)：覆盖 P01–P48、S01–S61，每轮指向完整来源。
5. [报告与附件目录](artifact-catalog.md)：相关报告快照、用户附件副本和未能复制的来源路径。

## 按主题找原始记录

| 主题 | 来源轮次 |
|---|---|
| FVF/input buffer、源体短接、独立阱与动态体节点 | P36/P38历史交付；P39纠正不要大改原布局、输入对管左右相邻，电容在上；MD_P/MD_N同步原图，当前layout_LVS为427.775 µm²、比原始小5.9%，LVS/ERC/几何DRC通过，75%未达；P40仅删两中间view |
| SST_DIFF_GROUPS / SST_DRV_POST_SIM 的 main 观察端口 | P41已交付；L<1>/L<4>现有M5观察pin，143标量口/13总线列项；DIFF为layout_LVS7/calibre_LVS7，POST为layout/calibre，四子单元接口及TX_CHAIN pin同步；LVS/DRC/ERC/提参网表通过，xRC提示保留，无性能后仿 |
| L1/L4慢边沿、INV256 ULVT独立变体及RC取舍 | P43已交付独立inv256及calibre，R降9.13%但CC仍增7.33%/7.76%，最差布线矩增加，未后仿；信号加宽须同时拉开信号间距，优先降CC且不套电源；P44试验20使R增约14.6%且CC未降，已拒绝并复验恢复17/正式calibre保持；前级布线C较192增10.28%–11.55% |
| 知识库 GitHub 发布、12 小时同步及置顶聊天 | P29–P35；来源报告私有仓库首次发布及独立任务创建；本自动化只维护两聊天到本地技能的小时同步 |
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
| TSPC、CLK_2G_BUF、div5、decoder、ADC 数字 | P06–P13、S08；P45旧原图时钟/FF优化交付且有局部代价；P46已按新原图补CLK两级INVX8及ADC四INVX4，修原INVX4两view并保持布局，三模块正式LVS/DRC/ERC/PEX与calibre交付；只留net6短接、M5试验撤回，有限RC收益及局部代价，5临时view未删 |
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
