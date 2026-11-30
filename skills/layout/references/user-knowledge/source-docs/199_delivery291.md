已按用户确认，以 `layout_work247` 为基线继续优化，并恢复正式 `SAR_4bit_2G_1p9m_hyj/SAR_ADC4b_ch1_v2/layout_LVS`。比较器同步更新到 `StrongARM2_bk/layout_LVS`。最终状态分别为 `top284_symmetric_routes`、`cmp284_symmetric_smooth`。原始 `layout`、`layout_work247`、原理图及 symbol 哈希保持不变；本轮未删除任何文件、视图或电路。

本轮重点是比较器间距和 TOP 关键扇出的走线对称。比较器尾管上移 0.10 µm，再生器件组下移 0.08 µm，尺寸由 6.33 × 4.40 µm 降到 6.33 × 4.22 µm，面积减少 4.09%。TOP 物理外框仍为 33.76 × 37.30 µm，未将局部面积减少计作整体面积减少。

`COMP_OUTP/N` 的外侧分支（|x| > 1.5 µm、−10 < y < 0 µm）重新布线，M1–M5 各层金属与过孔实体的左右镜像差均为零。比较器内部 `on2/op2` 再生交叉段的 M3 接入和 M4 横线按中心对称配平。TOP 的 VPP/VPN、on2/op2 对应金属仍保持逐层镜像。中央驱动/异步逻辑入口由现有端点决定，这些检查不代表整个 TOP 所有网络都完全镜像，也不代表两路动态延时相等。

44 个已有子模块继续层级调用，没有把逻辑模块展开重画。层级审查无缺失 master，无单 cut 金属层间过孔；poly→M1 单接触例外保留。之前缩短的 poly 接入长度未增加。短边 M6 电源凹口已在比较器子单元内补平，独立检查与 TOP 检查均通过。

最终比较器及 TOP 均 LVS CORRECT、几何 DRC 0、ERC 0。每个 DRC 报告仍有两项原工艺全局 warning：`IO_CONNECT_CORE_NET_VOLTAGE_IS_CORE:WARNING1` 和 `DIODMY_L:WARNING`，未关闭规则。对应报告为 `../pv/server/s4_final284_cmp`、`../pv/server/s4_final284_top`。

已重新运行 typical RCC 提取 PEX285，并更新唯一正式 `SAR_ADC4b_ch1_v2/calibre`。CalibreView 导入自身为 0 warning、0 error；xRC formatter 为 0 error、16 warnings，不能称整个提取流程零 warning。原有自动导入配置保留。

导入后核对了 1678 个物理器件、87744 个电阻、36629 个电容，254702 个端点和 203719 个参数全部一致，没有遗漏或多余器件。48 个展开端口与当前原理图及 TB 的 I108 连接一一匹配，未加入旧兼容端口。

同一提取配置下，相对本轮之前的 PEX255，静态比较为：

| 网络 | C0+CC（fF） | C 变化 | 最坏测量路径 R 变化 |
|---|---:|---:|---:|
| on2 | 2.278946 → 2.235157 | -1.921% | +0.019% |
| op2 | 2.284073 → 2.291633 | +0.331% | +0.030% |
| COMP_OUTP | 5.634924 → 5.997629 | +6.437% | +0.005% |
| COMP_OUTN | 5.668276 → 5.925573 | +4.539% | +0.813% |
| CLKC | 8.195864 → 8.305776 | +1.341% | 未计算 |
| VPP | 179.382800 → 179.387600 | +0.003% | 未计算 |
| VPN | 180.147900 → 180.146500 | -0.001% | 未计算 |

总电容为 C0+CC，不是工作点下有效负载；电阻为选定源漏接入至接收栅的提取网络静态等效值，不含沟道导通。几何对称改善有代价：COMP_OUTP/N 电容增加约 6.4%/4.5%，内部 on2/op2 电容也并非完全匹配。因此本轮不宣称延时或速度改善。没有运行性能后仿真。

仅做 Spectre 加载和展开检查，移除了所有性能分析命令，结果 0 error；没有 SFE-46 端口数错误。仍保留 TB 的旧 warnings（包含失效保存项 `I108.I2:7`）。用户 ADE 测量设置未修改。当前 TB config 默认生成的仍是 schematic DUT；本次独立验证显式选用正式 calibre，并核对全部提取 R/C。用户后仿真时应将 DUT 绑定到正式 calibre 后重新生成网表，并重新选择平坦提取后的内部观测点。

服务器修改前备份：`/home/hyjiang/compact_digital_20261125/sar4b2g_work/edit264/before.tar.gz`。本轮 Calibre 导入前备份：`/home/hyjiang/compact_digital_20261125/sar4b2g_work/verify286/before_calibre286.tar.gz`。

详细核验：[audit287.json](200_audit287.json)、[audit287b.json](201_audit287b.json)、[audit287c.json](202_audit287c.json)、[hierarchy287.txt](203_hierarchy287.txt)、[rc285_comparison.json](204_rc285_comparison.json)、[pv291.json](205_pv291.json)、[verify286/final291.json](206_final291.json)、[verify286/audit286.json](207_audit286.json)、[verify286/interface289.json](208_interface289.json)、[verify286/elaboration289.log](209_elaboration289.log)。走线对照图为 [routes287.png](../attachments/197_routes287.png)，由真实数据库图形绘制，非示意生成。
