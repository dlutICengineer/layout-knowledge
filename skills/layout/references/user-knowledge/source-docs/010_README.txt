矩形走线/落点建议（本地分析，不写远端）

最终输入：recommended_plus_small.json
基于：sst11_work/final_geometry/*_geometry_cache.pkl，即已发布版真实drawing-only几何。
该方案不含电源/guard ring修改，可和只撤销sst11外围guard的计划合并。

PRE：27处，增加金属面积0.10105 um²。
FFE：4处，增加0.04385 um²。
DRV：1248处，增加14.6305 um²，所有落点均有完全相同的y镜像矩形。
DRV中的两处为输出专用M5 pad，其余是过孔落点局部填角，不是整条L弯bbox填满。

用户截图Z_DOWN-<8>已定位：
M3 bbox (-5.035,17.025)-(-4.465,17.215)，补齐为完整矩形；另一侧完全镜像。
原本过孔的50/110/130nm小桥和包围叠加产生细台阶，根因是旧算法过度最小化增面积。

DRV P+/P-输出：
0.82->0.91->1.0 um双台阶改成一块方正落点。
M5 bbox (4,14.155)-(7.69,15.175)及y镜像，宽1.02um。
选择1.02而非1.00是因为8×10 VIA5数组自身包围高度1.02um，否则还残留10nm突出。
每侧仅增加0.0662 um²，异网最近约0.145um。
上游0.82um直线保留，避免把整条4um长主干加宽导致邻线仅65nm、耦合增容。

字段说明：
add_shapes：矩形补片。net/root供静态审核，native创建时按net名称。
delete_shapes：完全被新的同网矩形覆盖的top-level drawing矩形。
不删除pin、path、via、层次器件或partial-overlap形状。
重要：DRV delete_shapes含14组完全相同signature各出现2次，源OA也各有2份。
native删除必须按signature分组，assert源计数==计划multiplicity，然后一次删全部；
不能按每项assert(length(found)==1)。

几何预检：
制造网格5nm、原有同网金属不减少、异网新旧间距至少50nm；
拥挤M5控制区域使用100nm；两侧全部镜像，电源/guard无更动。
静态几何检查不替代foundry DRC、LVS、PEX；需父任务统一跑PV。
不保证高频阻抗严格均匀（那需要场求解），本方案消除可见小台阶、空缺和局部瓶颈。

FFE增量落在SD<1>/<2>/<3>，分别0.0054/0.00765/0.0297um²；SD<0>本身方正无补片。
不能仅凭面积宣称四路RC完全相同，需要PEX比较。PRE输出本轮未任意加宽。

预览：drv_rectangular_before_after.png（原生金属几何+实际VIA cuts，已目视检查）
可重跑规划：plan_rect_landings.py -> plan_small_landings.py ->
finish_recommended_plan.py -> merge_small_landings.py -> plot_proposal.py。

独立审核由rollback_plan子任务完成，报告位于../rollback_review/。
