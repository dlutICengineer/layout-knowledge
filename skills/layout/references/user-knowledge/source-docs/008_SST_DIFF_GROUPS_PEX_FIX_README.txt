SST_DIFF_GROUPS PEX 修复（2026-11-24）
库/单元：USB_TX_HW/SST_DIFF_GROUPS
原理图：schematic
版图：layout_LVS2
正式提取视图：calibre

在 Calibre Interactive PEX 中加载：
/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/calibre_run_dir/calibre_pex/SST_DIFF_GROUPS_LVS2_pex.runset

Run Directory：
/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/calibre_run_dir/calibre_pex

Rules File 使用同目录 SST_DIFF_GROUPS_keep_dummy.rcx 入口。
该入口原样调用用户指定的工艺规则：
/home/fwtop/PDK/T28PDK_updata/calibre_1P9M_6X1Z1U/rcx/calibre.rcx
它仅对 SST_DIFF_GROUPS 增加官方支持的空 unused-device filter，让已画入原理图的 dummy 也参与 LVS 映射；不修改原工艺文件、不排除器件/寄生、不放宽匹配判据。

CalibreView 参数：
Device Placement = arrayed
Parasitic Placement = arrayed
View = calibre
Reset Properties = (m=1)
Execute Callbacks = off
设置文件：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/calibreview.setup

原因：
1. 原 LVS unused-device 过滤器删去了等电位 dummy 的比较记录，导致304个物理片段在 CalibreView 中无原理图对应关系。
2. 原自动生成原理图中的272个 dummy MOS 存有非仿真的 m_ov_nf 显示缓存，内容如 m/nf=1/4；清理该缓存后消除 Calibre 的表达式解析提示，并完成原理图 Check and Save。

验证：
LVS CORRECT，141端口/335网络/327归并器件，未匹配数均0。
1,840个物理器件、49,206个寄生电阻、29,033个寄生电容全部保留。
完整RC图的连通性和数值与原结果一致；dummy源漏允许交换的参数也已逐项核对。
原理图清理前后429行非注释网表内容一致。
CalibreView生成汇总0 WARNINGs、0 ERRORs。
有效 MOS 和电阻倍数均为1；拆指后的宽度和电阻尺寸已核对。
没有执行新的瞬态或失配蒙特卡洛仿真。

备份与审核目录：
/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/sst_warning_20261124
其中 SST_DIFF_GROUPS_before_warning_fix.tar.gz 为修改前原理图/版图/symbol/calibre备份，
previous_canonical 保存原提取目录中被替换的文件及svdb。
