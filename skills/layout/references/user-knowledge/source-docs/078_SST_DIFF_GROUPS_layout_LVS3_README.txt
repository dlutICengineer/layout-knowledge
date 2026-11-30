SST_DIFF_GROUPS / layout_LVS3 交付说明（2026-11-24）

已完成，可使用服务器 USB_TX_HW / SST_DIFF_GROUPS / layout_LVS3。
calibre 已更新为本次 layout_LVS3 对应的 RCC 后仿真视图，器件和寄生元件采用 arrayed 放置。
原 layout_LVS2 保留优化前的版图；schematic、symbol 内容哈希未改。
本次临时 layout_PWR_* 和 calibre_PWR_CHECK 视图已清理，最终视图：schematic、symbol、layout_LVS2、layout_LVS3、calibre。

VDDQ 集成要求
主供电引脚使用 M9，中心仍为 (5.73, 0) µm。顶层需要从该 M9 主引脚接入 VDDQ，才能采用下面的降阻结果。
原 M6 金属仍导通，但若顶层仅接旧 M6 入口：全64组供电R降低85.27%，单侧25组最差仅降低79.84%，并非所有组合满足80%。

同一 PDK、25°C typical PEX 设置下，静态供电电阻比较
全64组等权开启：3.021493 Ω → 0.289341 Ω，降低90.4239%。
单侧32组开启：P+ 4.595505 → 0.576189 Ω；P− 4.589957 → 0.576268 Ω。
逐一比较每一侧32选25的3365856种相同开启组合，两侧合计6731712种；最差改善83.3272%，全部满足80%要求。
单侧25组新等效R约0.715～0.743 Ω；8 mA下相应电流加权平均供电压降约5.72～5.94 mV，仅为本单元互连网络估算。
R定义为供电网络耗散功率/I_total²，相当于按支路电流加权的源极平均压降/I_total；不是逐段电阻相加，也不含MOS导通电阻、外部供电、封装或板级电阻。
开启支路按相同器件宽度分配电流；单侧25组检查未被冒充为任意两侧混合25/64组合的穷举。

输出寄生
P+ 总互连电容：17.902388 → 17.211755 fF，降低3.858%。
P− 总互连电容：17.900710 → 17.182149 fF，降低4.014%。
输出金属等效R：约2.428539 → 2.362343 Ω，降低2.726%。
上面总C为其余节点固定时的 C0+CC；不是所有工作状态下都可用单个对地电容替代。P+ 的 C0为5.726432 fF，CC总和11.485322 fF，其中输出对VDDQ耦合约1.538 fF；供电加密后该耦合上升，完整RCC已保留于calibre。
后仿真直接使用新的calibre，不要把这些报告电容再次并到输出而重复计算。

版图与验证
采用已验证方案 power4：连续M9主干、加密源极过孔、M8局部连接金属和缩短的输出电阻接入。
VDDQ顶层drawing按层求并集金属面积为原版2.955倍；VIA1–8实际切孔为2.505倍。
外框保持不变；598个原生器件、端子连接、dummy、guard ring和器件位置/方向/参数保持不变。
LVS：CORRECT。DRC共2724项，无新增几何违规；保留原版同样的两条全局提醒：
  IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1
  DIODMY_L:WARNING
没有修改工艺检查条件来消除提醒。
正式LVS3的72991条递归几何与候选逐项一致；重新导出的102412条GDS记录除日期和XStream生成名称外完全一致，因此使用该候选已完成的DRC/LVS/PEX结果。
正式calibre：81686实例=1840物理器件+50499寄生R+29347寄生C；141端子、47122网。含304个物理dummy片段。生成结果0 WARNINGs、0 ERRORs。
全部1840物理器件的尺寸、倍数、DB/CDF和Spectre参数映射逐项核对通过；本次未运行完整顶层瞬态或Monte Carlo，未把90 mV的原系统压降全部归因于本单元。

服务器文件
版图：USB_TX_HW/SST_DIFF_GROUPS/layout_LVS3
后仿真：USB_TX_HW/SST_DIFF_GROUPS/calibre
PEX runset：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/calibre_run_dir/calibre_pex/SST_DIFF_GROUPS_LVS3_pex.runset
默认hyj_log已指向上述LVS3设置，source view仍为schematic；工艺规则及dummy映射设置保留。
PEX netlist：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/calibre_run_dir/calibre_pex/SST_DIFF_GROUPS.pex.netlist
DRC/LVS/PEX原始报告：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/sst_power_20261124/power4/
发布审计：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/sst_power_20261124/release/
修改前原生备份：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/sst_power_20261124/SST_DIFF_GROUPS_before_power.tar.gz
旧PEX及svdb备份：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/sst_power_20261124/previous_canonical/
临时视图清理前备份：/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/sst_power_20261124/SST_DIFF_GROUPS_power_before_cleanup.tar.gz
