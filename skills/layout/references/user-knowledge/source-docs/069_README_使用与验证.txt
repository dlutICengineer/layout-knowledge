USB_TX_HW 4bit / 5bit comparator 使用与验证说明
更新：2026-11-23。物理、功能验证及安装后的独立会话重新打开确认均已完成。

这次实现保留原比较器的逻辑和接口，采用普通 SVT 标准单元，面向用户已确认的 2 GHz 时钟：周期 500 ps，高电平 200 ps，低电平 300 ps。最终选择为 4bit 的 PNR5 和 5bit 的 PNR4；交付时只使用这两个版本。

一、在 Virtuoso 中使用

原有 four_bits_comparator、5_bits_comparator 及原始工程 cells 未修改。新结果的目标位置为：

  Library：USB_TX_HW
  4bit cell：usb_tx_comparator_4bit
  5bit cell：usb_tx_comparator_5bit
  Views：schematic、symbol、layout_LVS

实际安装：两版均已写入以上新 cell/views，安装后原理图和版图检查均返回成功。随后在工程实际 cds.lib 环境下，以独立只读会话重新打开并核验两个 cell 的原理图、符号、版图、端口与依赖，确认通过。
上述名称中的 layout_LVS 是交付视图名，不能单凭名称判断 LVS 已通过；请看下方独立验证结果。

顶层电源为 DVDD / DVSS。TT 工作电压为 0.9 V，DVSS 为地。标准单元引用与工艺库依赖需在原服务器的 cds.lib 中保持有效；不要只复制顶层 OA cell 而遗漏其依赖库。换机器时，先把交付的 OA 归档解压到新目录，再将两个新顶层 cells 导入目标 USB_TX_HW，并在 cds.lib 注册解压目录中的 USB_CMP4_V1_PHYS 和 USB_CMP5_V1_PHYS；同时保持 tcbn28hpcplusbwp30p140、basic 与对应工艺库可用，最后在目标环境重新核验。

实际 OA 归档仅包含四个根：USB_TX_HW/usb_tx_comparator_4bit、USB_TX_HW/usb_tx_comparator_5bit、USB_CMP4_V1_PHYS、USB_CMP5_V1_PHYS，共 112 个文件。不要将新 cell 覆盖到同名的既有用户单元上。

二、端口和真实行为

  A_IN、B_IN、AB_IN：分别为 4 位或 5 位数据输入。
  A_greater、B_greater：在 CLK 上升沿更新的寄存输出。
  eql：组合输出，表示 A_IN 与 B_IN 每一位相等；没有额外寄存级。
  RESET：高电平异步清零，只将 A_greater、B_greater 清为 0。eql 仍由输入决定。
  CLK：实际使用的采样时钟。
  CLKB：为兼容原接口而保留，当前标准触发器只使用 CLK，CLKB 没有功能扇出。

特别注意 AB_IN 是独立输入，综合中没有擅自替换成 ~A_IN。只有当外部提供 AB_IN = ~A_IN 时，这个电路才具有通常的无符号 A/B 大小比较意义。若 AB_IN 与 ~A_IN 不同，新电路仍按原电路对这组独立输入的定义工作。

与旧两相时钟接口一起使用时，应保持原设计的 CLK/CLKB 互补约定。新结果没有增加流水级，也不以 CLKB 作为第二个捕获时钟。RESET 释放仍应遵守系统的复位时序要求；下述 STA 没有对异步复位 recovery/removal 作签核。

三、面积

                     4bit（PNR5）             5bit（PNR4）
  完整版图外框       8.235 × 7.800 µm          9.045 × 8.700 µm
  完整版图面积       64.233 µm²               78.6915 µm²
  逻辑标准单元面积   17.766 µm²               24.066 µm²
  功能单元数         15                       21
  输出触发器数       2                        2

“逻辑标准单元面积”不包含 filler、tap、边界单元、电源环和布线留白，不等于宏的完整占地。上表外框按 DEF 与制造几何计算，不计标准单元标签文字的延伸；Virtuoso 含文字的显示 bBox 可能更宽。4bit 的 eql 外部负载由独立 buffer 驱动，内部比较支路保持独立连接；该 buffer 不增加寄存级。

四、时序结果适用条件

以下结果来自真实布线、寄生提取后的 STA。三个单元工况为：

  TT：0.90 V，25 ℃
  SS：0.72 V，125 ℃
  FF：1.05 V，-40 ℃

统一接口假设：

  时钟周期 500 ps；高电平 200 ps；CLK 上升沿捕获。
  数据相对前一个 CLK 上升沿，最早 10 ps、最晚 100 ps 到达输入端。
  数据及 CLK 输入转换时间 10 ps。
  每个输出外接 5 fF 负载。
  setup uncertainty 为 20 ps；hold uncertainty 为 10 ps。
  最大转换时间限制 60 ps；最大负载限制 20 fF，同时保留更严格的库约束。
  输出暂按“下一次 CLK 上升沿接收，外部 setup 预算 100 ps、外部 hold 预算 0 ps”检查。

这 100 ps 是外部接收端预留时间，不是比较器内部 CLK→Q 延迟目标。当前输入只约定了转换时间，没有指定真实上游驱动器的输出阻抗。实际驱动和负载不同，应使用交付的网表、SDC、SDF/SPEF 重新验证。

五、布线后时序数值

下面的 setup/hold 为相应工况下已报告路径中的最小裕量，单位均为 ps，正数表示满足当前约束。

  最终版本            工况        setup 裕量        hold 裕量
  4bit PNR5           TT          202.400           16.822
  4bit PNR5           SS          150.100           30.074
  4bit PNR5           FF          226.800           11.395
  5bit PNR4           TT          214.900           18.400
  5bit PNR4           SS          171.604           32.306
  5bit PNR4           FF          235.000           12.379

SS 数据输入端到内部触发器 D 端的最大组合延时：
  4bit：160.000 ps；对应最差 input→D setup 裕量 187.244 ps。
  5bit：175.400 ps；对应最差 input→D setup 裕量 171.604 ps。

4bit 的整体最小 setup 裕量 150.100 ps 出现在外部 eql 组合输出路径。它满足本次自定的 150 ps 余量目标；这个目标不是工艺硬性下限。

SS 寄存输出延时：
  4bit：触发器 CP→Q 最坏 89.400 ps；从顶层 CLK 到输出端最坏 89.600 ps。
  5bit：触发器 CP→Q 最坏 89.600 ps；从顶层 CLK 到输出端最坏 89.700 ps。
  在暂定的下一上升沿输出接口预算下，寄存输出的最小 setup 裕量分别为 290.400 ps 和 290.300 ps。

最终两版均通过三个工况的最大转换时间、最大电容和原生时钟脉宽检查。实际 DFCNQD2 触发器的 SS 最坏高脉宽要求为 48.821 ps；200 ps 高脉宽对应余量 151.179 ps。TT/SS/FF 的最坏脉宽余量分别为 167.012 / 151.179 / 173.155 ps。

重要边界：
  三个单元工况共用一套 nominal RC；不是完整多 RC 工况签核。
  当前 SPEF 是对地电容模型，未保留显式耦合电容 CC；本次 STA 未做串扰/SI 分析。
  输入的固定 slew、外部输出预算和复位排除项均已明确保留，没有靠隐藏未约束功能路径来报告通过。
  当前结果支持上述 500 ps 周期/200 ps 高脉宽条件下的时序评估，不能直接保证任意接收器、半周期采样或具体脉冲生成电路都正确。实际下游采样边沿、接收门限、负载和所需脉宽需要另外验证。

六、版图与验证状态

已完成：
  两版 placement、信号连通、电源连通以及 Innovus routing DRC 均通过。
  最终 GDS 的层级、引脚、标准单元数量、布线 via 和外框与原 DEF/层映射逐项对应。
  最终主用 GDS 是 Virtuoso 原生导出的 layout.gds，交付时命名为 usb_tx_comparator_Nbit.layout_LVS.gds。其总线标签采用与原生 CDL 一致的 < > 表示法，已完成原生 LVS/DRC。
  参考文件 standalone_nm.gds 来自原布线 GDS 的精确 1000 DBU/µm 转换，无舍入且可逐字节反向还原。它保留原来的 [ ] 总线标签，仅用于追踪物理几何身份，不能直接拿来替代最终原生 GDS 与 < > CDL 配对做 LVS。
  原生导入的顶层总线标签与文字高度已统一，器件、金属、via 与端口几何保持原状。实际层几何一致性另见最终 identity 审计。

Foundry Calibre DRC：
  最终 4bit、5bit 的 Virtuoso 原生 GDS 均使用原 foundry deck 检查；没有修改规则或 PRECISION，也未添加 waiver。
  各执行 2724 项规则，结果各 2 条，均为以下全局提示；未出现其余几何规则违例：
    IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1 —— IO/core 混接网络的电压标记与规则选择提示。
    DIODMY_L:WARNING —— 对低漏电关注二极管的标记提示。
  这两条仍随原报告保留，不记为“零结果”。更大系统中是否涉及 IO 电压或低漏电二极管，仍需按集成情况检查。

原生 Calibre LVS / ERC：
  两版使用 Virtuoso 原生导出的版图和原生原理图 CDL，实际 LVS 均为 CORRECT。
  4bit：20 个端口、96 个网络、合并后的 162 个器件全部匹配；5bit：23 个端口、113 个网络、合并后的 190 个器件全部匹配。
  未匹配端口、网络、器件均为 0；未报告器件属性不一致。foundry MOS 宽长属性比较保留。
  ERC 各执行 35 项，结果均为 0。
  LVS 各保留 2 个歧义匹配提示，均位于两个输出触发器内部的对称 net0145 网络，不是端口或器件不匹配。CLKB 作为仅连接顶层端口的兼容网络也被保留。
  输入 GDS、原生 CDL、提取网表和报告的 SHA256 以及 foundry deck 原始字节复核结果见 final_physical_audit.json。

门级 / SDF 仿真：
  两版分别通过零延时、TT、SS、FF，共 8 组最终仿真；所有最终运行均无编译、仿真或 SDF warning，精度为 1 fs。
  4bit 每组覆盖 4096 个独立 A_IN/B_IN/AB_IN 组合，5bit 每组覆盖 32768 个组合；同时检查寄存保持和高电平异步清零。
  6 个 SDF 工况选择各自 MAXIMUM 延时；实际观测的 2286 个输出/内部 eql 分支事件与原始 SDF 数值匹配。
  已安装 VCS 对跨顶层输出的 INTERCONNECT 存在已实测的注释限制，因此测试平台仅在 3 个外部输出端增加零延时恒等接收器，并只改写对应 SDF 端点名称。原 SDF 的延时数值、条件和时序检查均未改变，内部 eql 负载没有被改接。
  这些 receiver 仅属于仿真平台，不是物理单元；不要把 adapted 测试网表导入 Virtuoso 或用于 LVS。设计交付始终使用原始最终 postroute 网表和原 SDF。
  MAXIMUM SDF 仿真不替代 min/hold STA；这也不是任意真实下游模拟接收器、任意输入波形或任意复位相位的保证。细节见 final_simulation_audit.json 和 flow_simulation_readme.txt。

最终安装验收：
  两个新 cell/views 已在工程实际 cds.lib 环境的独立只读会话中重新打开并通过核验。4bit 为 15 个功能单元、45 个物理实例、146 个 native vias、20 个标量端口；5bit 为 21 个功能单元、60 个物理实例、156 个 native vias、23 个标量端口。
  结果见 final_oa_reopen_audit.json；OA 归档四根目录和 112 个文件的审核见 final_oa_archive_audit.json。

七、结果文件的选择

  4bit 最终来源：comparator_work/server/pnr/4bit/pnr5/
  5bit 最终来源：comparator_work/server/pnr/5bit/pnr4/

每版的关键文件：
  *.postroute.v                 最终含电源端口的门级网表，原理图须与此版本对应。
  *.def                        最终放置、端口及布线信息。
  *.layout_LVS.gds              最终主用原生 GDS，见下面 native_export_v1/layout.gds 来源。
  source.cdl                   最终主用原生原理图 CDL；配合记录的原 SVT 标准单元模型依赖。
  *.standalone_nm.gds           物理身份追踪参考文件，保留 [ ] 标签，不作为最终 LVS 主输入。
  *.sdc                        本次使用的时钟与接口条件。
  *.tt.sdf / *.ss.sdf / *.ff.sdf 三个工况的布线后延时。
  *.spef                       本次 nominal RC 寄生网络。
  reports/tt、reports/ss、reports/ff  原始 STA 报告。
  pnr4_audit.json               本地审计结果；这是通用审计文件名，4bit 文件内部实际路径为 PNR5。
  gds_audit_nm.json、gds_nm_conversion_manifest.json  GDS 的接口、层级与精确精度转换证明。

最终主用原生 GDS：
  comparator_work/server/native_final/oa_cmp4_v1/native_export_v1/layout.gds
  comparator_work/server/native_final/oa_cmp5_v1/native_export_v1/layout.gds
最终原生 CDL：comparator_work/server/source4_v1/source.cdl、source5_v1/source.cdl。
最终原生 Calibre 报告：comparator_work/server/native_final/native4_lvs_v1、native5_lvs_v1、native4_drc_v1、native5_drc_v1。
原精度转换参考 GDS 的先前 DRC 报告仍保留于 comparator_work/server/final4_drc_nm.* 和 final5_drc_nm.*，与最终原生报告分开存放。

后仿真和系统集成时，请始终使用同一最终版本的原理图、门级网表、版图和寄生文件。不要混用 4bit 的早期版图或 5bit 的其他迭代结果。
