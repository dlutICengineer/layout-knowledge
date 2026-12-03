# CHIPLET 顶层 decap、layout_dum 与 dummy 的参考方法

核查日期：2026-12-03（Asia/Shanghai）。这是一次只读工程学习，不是改版、填充或签核交付。

## 适用范围与证据

用户要求只读 `CHIPLET_HD`、`CHIPLET_HD_LAYOUT`、`CHIPLET_HD_LAYOUT_G7`，学习 TOP decap、插空排布及 dummy 方法，并全部保存到 `$layout`。随后明确允许额外只读被引用的 decap 单元，核查了 `PAD_IO/Decap_V2_M1M2`、`Decap_V2_M1M10` 等相关视图；未修改设计、规则、runset 或 Calibre 设置。

- 数据来源：Virtuoso `dbOpenCellViewByType(... "r")` 的原生 OpenAccess 导出，已完成 82 个不同 view 的记录；包括布局、原理图、数组维数、放置、图层用途、器件参数与原图端口网络。
- 三库选定对象的 137 个 OA/CFG 基线文件 SHA-256 前后完全相同。
- `CHIPLET_HD_LAYOUT/CHIPLET_HD_TOP/layout` 在本次后台只读加载中触发工具内部 SIGSEGV，未成功读取，不将它列为已检查。其他已完成视图仍可用；不因读库失败修改该 cell。
- 三库路径内未找到可与这些视图版本一一对应的 DRC/LVS 报告、runset 或 fill recipe；本次未新跑 DRC/LVS/PEX。以下数量核对不是 LVS 通过证明。
- 独立 `DUMMY` 库的生成结果仅在父层发现引用，未主动展开该库；本次额外授权只涵盖 decap。不要推测其生成脚本、金属填充尺寸、连接方式、密度阈值或最终签核状态。
- 原始证据与复核脚本：`C:/Users/admin/Documents/ChatGPT/ADC_based补偿/decap_study_work/`，远端只读导出工作目录 `/home/hyjiang/decap_study_20261203/`。主数据为 `native02.txt`、`native03.txt`、`native04.txt`、`all_views.json`、`baseline_hashes.json`、`readonly_verify.json`。不把历史副本视图当作最新签核版本。

## 先看实际构造，再选择 M1–M2 / M1–M10

| 实际引用 | 已核查结构 | 可用于后续设计的选择依据 |
|---|---|---|
| `PAD_IO/Decap_V2_M1M2/layout_V2` | 两个物理 `nch_avt_mac`，原图为 `m=2` 的 MOS 去耦；`G=VDD`，`D/S/B=VSS`。基础视图只用 M1/M2 连接，包含 OD、注入、基底接触结构 | 器件层及 M1/M2 有合法空位，但 M3 以上已有信号/电源布线，需要保留上层通道时优先考虑 |
| `PAD_IO/Decap_V2_M1M10/layout_V2C2` | 同类 MOS 去耦上叠四块 `cfmom_2t`，**MOM 实际是 M2–M8**；另有 M9/M10 供电连接 | 器件层和中高层均有空间、需要更多局部去耦且能短接对应供电/回流时考虑。不能压到已有中高层信号之上 |
| `PAD_IO/Decap_V2_M1M10/layout_V2C2_M8` | 同样的 M2–M8 MOM；直接图形中不含 M9/M10 | M2–M8 有空间而 M9/M10 要给其他连接让路时的参考实现；仍需核对父级供电如何接入 |

关键纠正：这里的名字不是“只用两层或十层做纯金属电容”的意思。M1–M2 版也占用器件层，不能因为上面有空就压在现有 MOS 上；M1–M10 版的电容主体也不是 M1 一直叠到 M10。按**可用层空间、真实供电连接、所需电容、额外耦合与器件耐压**选型，不按“数字一律十层、模拟一律两层”或一个固定频率来选。

已读原图中，基础 MOS 参数为单指 1.7 µm、6 指、L=600 nm、m=2；`layout_V2C2` 对应 C0 为 `cfmom_2t`、M2–M8、18 指、指长 2.03 µm、c 参数 21.6408 fF、原图 m=4。这些是本参考单元的参数，不是目标芯片通用去耦尺寸；MOS 电容总值不能从 W/L 直接给出一个与偏置无关的数。

**视图不能随便换**：同一 `Decap_V2_M1M10` 的 `layout/layout_V2/layout_V2_M8` 可见 20 指 MOM、c=24.1939 fF；当前 schematic/`layout_V2C2` 是 18 指、21.6408 fF。同名 cell 并不代表所有 layout 互相等效。`Decap_V2_M1M2` 另有名字带 `_M9/_M10` 的高层接入变体；必须核实被引用的精确 view，不能只按 cell 名断言无高层金属。

两参考库路径属于 `1P10M7X2R` 工程。迁入另一金属堆栈前，核对目标技术库、实际层/过孔、器件模型和 deck；不能把这套 M10 做法原样当作九层工艺规则。

## 插空方法：分层、分供电域、小阵列拼空隙

确认的实例：

1. `CHIPLET_HD_LAYOUT_G7/RX_ALL_TOP/layout` 同原点 R0 叠放 `RX_ALL_TOP_CORE/layout`、`RX_ALL_TOP_DECAP/layout` 和 `RX_ALL_TOP_POWER/layout`。因此能分别管理功能电路、去耦与电源，不用把全部内容展开在一个顶层。
2. `RX_ALL_TOP_DECAP/layout` 有 53 个 placement 对象，其中 47 个 mosaic；全部是 M1–M2 基础版，展开 **806 个 tile**。原图同样是 806 个：VDD_SPI 228、VDD_CKR 29、VDD_RX_TR 56、VDD_RX 493，均对 DVSS。**仅证明数量总计一致，不证明几何连通、参数或分域分配已完整 LVS。**
3. 其数组多数 `uX=uY=5.5 µm`，部分 `uY=5.7 µm`。细长空隙用一行/一列，较宽空隙用多行多列；例如 1×7、1×4、2×2、3×3。沿功能块边缘、行间和小空洞分割排布，电源连接另外在 M3–M8 汇流。
4. `CHIPLET_HD_LAYOUT_G7/TOP_DECAP/layout` 则混用：M1–M2 15424 个；M1–M10 `layout_V2C2` 48841 个；`layout_V2C2_M8` 8033 个；较旧 `layout_V2_M8` 359 个。数字是本 view 直接放置的数组展开数，不是全芯片总数，也不代表匹配当前 TOP 原图。这里采用大量外围大阵列和中心小块/条带的组合。
5. `TOP_DECAP/schematic` 不只给数字 VDD 去耦，还分列 VDDQ、VDD_RX、VDD_TX、VDD_CKR、参考/校准/偏置网络等。后续必须按该区域真实电源或偏置域接线，不能统一全部接 DVDD；偏置/参考增加电容属于电路功能变化，要按当前原图/授权核对。

可迁移的操作顺序：先确定功能模块与电源域 → 逐层扣掉器件/走线/禁入区 → 按空洞切成矩形、长条和小块 → 选择基础低层版或 MOM 叠层版 → 沿原有合法阵列方向拼接 → 接近端供电与回流 → 按每个电源域同步原图数量 → 在集成环境验证。

本例 **5.5 µm 是既有 tile 的阵列节距，不是 DRC 最小间距**。单元整体 bbox 可能被文字或层级范围扩大，邻接阵列也可能有设计好的同网 guard/tap 共用。后续按真实各层图形核对，不依据显示框相交或不相交作 DRC 判断，不把未知重叠强行套到异网。

## layout_dum 的实际内容：先保护，再补 dummy

要区分三件事：**有源/MOM 去耦、器件环境补齐 dummy、工艺密度填充**。它们不能共用一套“撒满空白”的规则。

| 对象 | 本次看到的内容 | 学到的方法 |
|---|---|---|
| `CHIPLET_HD_LAYOUT/TX_ALL_TOP/layout_dum` | 只有 73 个 BLOCKER mosaic，没有功能 TX 实例、没有直接绘制图形 | 这是禁填覆盖层，不是可替换 TX 功能版图的完整 view |
| `TX_ALL_TOP_REDUN/layout_dum` | 143 个 BLOCKER mosaic | 对冗余发送链也按局部区段保护，而非全版图一刀切 |
| `CHIPLET_HD_LAYOUT/BLOCKER/layout` | 1×1 µm 方块，10 个 `DMEXCL` purpose：dummy1…dummy9、dummya | 用小方块数组拼连续保护带；这些图形用于排除填充，不是电容或接地屏蔽金属 |
| `CHIPLET_HD_LAYOUT_G7/RX_ALL_TOP/layout_dum` | CORE/DECAP/POWER 三部分＋16 个 BLOCKER mosaic；直接 40/28/17/41 个 M5/M6/M3/M4 对应 DMEXCL purpose，202 个 `POBLK/dummy` | 既有全层保护块，也有逐层、沿长信号线的窄带/拐弯区域；PO 的处理单独控制 |
| `CHIPLET_HD_LAYOUT_G7/DATA_RX_TOP/layout_dum` | 引用已有 DATA_RX_TOP/layout；9 个相同轮廓的 DMEXCL/dummy1…9 多边形，并有局部 M1–M4 接线 | 保留原功能层次，在外层加避让轮廓；不要误删这些看似空白的保护区域 |
| `CHIPLET_HD_LAYOUT/CHIPLET_HD_TOP_DUM/layout`（G7 同样） | 一个完整顶层引用＋31654 个 `PO/dummy1` 矩形 | 附加 poly 是集中在指定行/器件区域的补齐层，不是均匀撒遍整个 die 的金属 fill |

上述 31654 条 PO：宽 0.03 µm；长度分别为 0.925 µm（13933 条）、1.56 µm（11221 条）、1.13 µm（5980 条）、0.97 µm（520 条）。同一 y 范围的相邻条主要 x 节距为 0.13/0.135 µm，分布成重复局部簇。**这些是参考图形测量，不是新工艺规则、生成密度目标或“所有 dummy 统一 30 nm”的许可。**未从生成脚本验证其选择算法，因此只记录结构事实。

另外 `CHIPLET_HD_LAYOUT/DUMMY_SVT/layout` 包含 OD/NW/注入和 3 条 PO/dummy1，无正式端口；`CHIPLET_HD/SSD_dum/layout` 是带大指数组的 pch PCell 与阱/注入。二者不能与无器件的金属 fill 混为一类，也不能因为 cell 名称带 DUM 就保证 LVS 会忽略或电气安全。

用户截图所选的层次已核实：

- `CHIPLET_HD/CHIPLET_HD_TOP/layout_dum_01_02` 组合 `layout_dum_NEW`、`TOP_SSD_DUM/layout`、`channel_path_top_NEW/layout_V2`。
- `layout_dum_NEW` 组合功能 `CHIPLET_HD_LAYOUT/CHIPLET_HD_TOP/layout_lvs`、TX 禁填覆盖层和 BLOCKER。
- `CHIPLET_HD/CHIPLET_HD_TOP/layout_DUM` 再引用前述组合及 `DUMMY/CHIPLET_HD_TOP/layout`。
- 外层 `CHIPLET_HD_LAYOUT/CHIPLET_HD_TOP_DUM/layout` 又加局部 PO/dummy1。

因此不能把 `layout_dummy/layout_dum/layout_DUM` 当成统一类型；有的是保护层，有的是功能装配，有的是填充叠加。还应检查父子层级是否重复引用同一 dummy 覆盖层；“名字不同”不证明几何没有重叠。

后续应用原则：

- 功能去耦先安排，剩余空间再按 PDK fill 流程处理。去耦不能替代所有层的密度要求，金属 fill 也不能直接计作有端口的功能去耦。
- 先给敏感信号、差分线、时钟、参考/采样节点建立按层保护区；同一差分对两侧填充环境尽量一致。这里的保护方式有实物依据，但具体保护宽度仍由目标寄生预算与工艺规则决定。
- 保护范围不能无依据扩大到整芯片；填充后仍要检查局部/全局密度，不能只满足总面积比。当前未获得窗口尺寸和密度上下限，不编造数值。
- 用户“两个 MOS 交界实际共用两条 dummy”的准则仍用于器件拼接；不能把这一条当成芯片 fill 密度算法。指定 clock/window 的一条 poly 例外也不扩大到 TOP fill。
- 浮置还是接电源的金属填充取决于目标工艺和实际提取流程，不能擅自全部接地，也不能默认浮置 fill 无耦合。

## DRC、LVS 与提参怎样闭环

1. **先核对选定 master/view 与当前原图**：MOS 类型/耐压、W/L/nf/m，MOM 起止层/指数量/倍数，端口与分域数量；不要将 m 和已展开的物理实例再次相乘。RX 的 806 是计数检查，不替代 LVS。
2. **小单元和拼接边界 DRC 都检查**：器件/阱/注入、guard/tap 连接、MOM 周边保护、金属/via 间距包围、阵列交界、不同供电域隔离；沿整条供电 via stack 检查当前用户的独立双 cut 要求。参考单元已有结构不等于已符合当前全部用户准则。
3. **功能 decap 参与原图表达和 LVS**：本例原图明确有 MOS 与 MOM，不能只在 layout 新撒而不计入 source，不能用任意 blackbox/忽略器件把不匹配隐藏掉。无正式 OA terminal 的参考 layout 仍需核对真实金属连接及 deck 端口识别，不能把图形 net=nil 直接判成开路或已接通。
4. **密度 dummy 的识别由正式 deck 决定**：DMEXCL/POBLK 是生成控制，PO/dummy1 等 purpose 是否出流、如何派生和参与提取，要依本工程 layer map/deck；不能只凭名字说一定忽略 LVS。导电 fill 若连电源则有真实连接与寄生，浮置 fill 的处理也要与 PEX 设置一致。
5. **在最终装配/填充版本上核查**：几何 DRC、density、LVS/ERC、fill 后 PEX 分开记录。敏感节点比较新增 C/CC、不平衡和电源接入 R；不以“多放电容”或“填充前过了 DRC”代替最终验证。

本次结论可用于选型、层次组织、插空及保护区规划；尚不能给出参考工程的正式密度阈值、fill recipe、最终 DRC/LVS 通过证明或具体有效去耦总容值。

## 图示和公开方法依据

- [TOP/RX 去耦阵列位置图](attachments/chiplet_decap_placement_20261203.png)：来自上述 OA 的放置外框；不是逐层间距或 DRC 图。右图灰色为功能子模块外框，绿色为低层去耦数组。
- [直接 PO/dummy1 分布](attachments/chiplet_dummy_poly_20261203.png)：展示局部簇分布，未包含独立 DUMMY 库中的金属 fill。
- 对敏感网络设置有选择的 fill 保护、同时控制填充引入的电容，是 Siemens 公开的 design-aware fill 方法；它支持这里的保护思路，但**不能证明本工程 deck/阈值或脚本采用同一设置**。[Siemens：保护关键网络的填充](https://blogs.sw.siemens.com/calibre/2023/08/15/optimize-metal-fill-insertion-while-protecting-critical-nets-and-devices-automatically/)
- 填充后的寄生建模不能省略；公开资料明确讨论 fill 带来的附加电容及针对敏感形状的建模。实际使用方法仍查本机工具版本、PDK 及 runset，不从旧网上手册套用菜单或开关。[Siemens：metal fill extraction](https://blogs.sw.siemens.com/calibre/2025/04/29/smart-strategies-for-metal-fill-extraction/)
