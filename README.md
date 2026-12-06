# PCB 设计作品集

用立创 EDA 完成的板级设计集合：**四块实际打样并焊接**，三块停在设计阶段。状态如实标注，没有打样的板子不会写成做出来的。

<table>
<tr>
<td><img src="photos/51-board-front.jpg" width="230"></td>
<td><img src="photos/51-board-powered.jpg" width="230"></td>
</tr>
<tr>
<td align="center">51 最小系统板 · 正面（丝印 Lazaxa）</td>
<td align="center">同一块板 · Type-C 供电中</td>
</tr>
</table>

## 状态总览

| 项目 | 时间 | 板层 | 状态 | 关键点 |
|---|---|---|---|---|
| [51 最小系统板](51-mcu-board/) | 2026.05 | 2 层 | ✅ **打样 + 手工焊接 + 一次上电点亮** | STC89C52RC（LQFP44）、Type-C 供电、AMS1117-3.3、12MHz 晶振、3D 打印外壳 |
| [三混合电源模块](power-module/) | 2026.06 | — | ✅ **打样 + 焊接** | 交付出 Gerber 与 BOM；PCB 图见 PDF |
| [USB 扩展坞](usb-hub/) | 2026.08 | — | ✅ **打样 + 焊接** | 配套外壳结构件（SolidWorks） |
| [STM32 四层性能板](stm32-4layer/) | 2026.06 | 4 层 | ⬜ 仅设计，未打样 | 四层叠层、BOM、InteractiveBOM |
| [STM32 最小系统板（仿画练习）](stm32-4layer/) | 2026.06 | 2 层 | ⬜ 仅设计 | 照现成板复刻，练布局与布线 |
| [其他功能板](other-designs/) | 2026.05–08 | — | ⬜ 仅设计 | CH340 USB 转串口、CH573F 蓝牙、人体存在感应、UWB 定位与感知 |

图例：✅ 有实物并通电验证 ｜ ⬜ 只有设计和 BOM，未投板

## 交付物形式

每块板尽量给出同一套四件东西，这也是我对"设计完成"的定义：

1. **立创 EDA 工程**（`.epro2`）——原理图 + PCB 可编辑源文件
2. **BOM**（`.xlsx`）——带立创商城器件编号，可直接下单
3. **制造文件**——Gerber（电源模块已导出）、PCB 视图 PDF
4. **实物验证**——打样后的实物图、上电测试记录；未投板的项目这一项为空

51 板额外包含：烧录文件 `LED.hex`、程序说明、3D 打印外壳模型（STL）。

## 目录

```
.
├── 51-mcu-board/        # 51 最小系统板：工程、BOM、hex、原理图/PCB PDF、设计文档、外壳
├── power-module/        # 三混合电源模块：Gerber、PCB PDF、BOM、工程
├── usb-hub/             # USB 扩展坞：BOM
├── stm32-4layer/        # STM32：四层性能板 + 最小系统板（仿画）工程与 BOM
├── other-designs/       # CH340 / CH573F / 人体存在感应 / UWB 四块功能板工程
└── photos/              # 实物照片
```

## 怎么打开

- `.epro2`：立创 EDA / 嘉立创 EDA 标准版，「文件 → 导入 → 立创 EDA 专业版工程」
- `.xlsx`：任意表格软件，BOM 含器件位号、型号、封装、数量、商城编号
- `Gerber.zip`：直接上传嘉立创下单页即可解析
- `.stl`：切片软件（Cura / Bambu Studio 等）

## 工具链

立创 EDA（原理图 / PCB）、SolidWorks（3D 与外壳）、Keil C51 + STC-ISP（烧录）、万用表与恒温烙铁（调试与手焊）。

## 说明

- 所有板子均为个人独立完成，不含他人交付的设计文件。
- 「仿画练习」类项目在标题里已标注，不代表原创设计。
- 器件选型优先立创商城常备件，便于打样后直接采购。
