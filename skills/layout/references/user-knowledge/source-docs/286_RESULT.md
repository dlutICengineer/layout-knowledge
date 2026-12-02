# OTA_NOISE_CC 原理图尺寸同步

2026-12-01。已保存 `USB_TX_HW/OTA_NOISE_CC/schematic`，尺寸依据为当前 `layout_OPT_RVIA` 的实际 PCell 参数及新导出 GDS。

## 实际修改

| 器件 | 原尺寸 | 已同步尺寸 |
|---|---|---|
| M9 | 单指 W=0.6 µm，总 W=7.8 µm，L=60 nm，13 指 | 单指 W=1.4 µm，总 W=18.2 µm，L=150 nm，13 指 |
| M11 | 单指 W=0.6 µm，总 W=16.8 µm，L=60 nm，28 指 | 单指 W=1.4 µm，总 W=36.4 µm，L=150 nm，26 指 |
| M30、M35 | L=160 nm | L=170 nm；总 W=8 µm、8 指保持 |
| M34 | L=160 nm | L=150 nm；总 W=8 µm、8 指保持 |

其余 17 个 MOS 的尺寸已与版图一致。通过 PDK CDF 回调重新计算受影响的派生参数。

电阻、电容的真实几何参数及并联倍数原本一致，保持如下：

- C1：`cfmom_2t`，32 指，指长 1 µm，指宽/间距 50 nm，M1–M7，m=6，对应六个版图单体。
- R0：`rupolym_m`，W=400 nm、L=990 nm、m=2。
- R1：`rupolym_m`，W=400 nm、L=990 nm、m=8，对应八个 AVSS dummy 电阻单体。

未使用版图中可能陈旧的尺寸显示字符串代替实际参数。MOS 的 fingers 与 nf 按本 PDK 的含义分别处理；未把单体阻值与并联后的等效值重复折算。

## 本次验证

- Schematic Check & Save：0 错误、0 警告。
- 保存后逐项核对：33 个实例的连接、端口、位置、方向及 master 未变；非目标实例参数未变。
- OA 文件哈希：只有 `schematic/sch.oa` 改变；`layout_OPT_RVIA`、`layout`、`schematic_POSTSIM`、`symbol`、`calibre` 未改。
- 当前原理图重新生成 auCdl 网表，与当前 `layout_OPT_RVIA` 新导出的 GDS 比较：**Calibre LVS CORRECT**。
- ERC：执行 35 项检查，结果数 0。
- LVS 存在 “Ambiguity points were found and resolved arbitrarily” 提示；ERC 日志存在 layer-map runtime warnings，不能称为零告警。未更改工艺规则或其原有 unused-device 过滤设置。
- 本次没有修改版图，没有重新运行 DRC、PEX 或性能仿真，也没有更新 calibre 提取视图。

## 备份及证据

完整修改前 cell 备份（服务器）：

`/home/hyjiang/DESIGN/CADENCE/TSMC/TSMCN28_1P9M_6X1Z1U/ota_sync_20261201/apply/before.tar.gz`

- LVS：`apply/lvs/OTA_NOISE_CC.lvs.report`
- ERC：`apply/lvs/OTA_NOISE_CC.erc.summary`
- 修改清单：`apply/verified_changes.json`
- 新网表：`apply/source/source.cdl`
- 原理图检查及回调日志：`apply/apply.log`

未删除文件或创建额外 OA 版本。
