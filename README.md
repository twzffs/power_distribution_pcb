# Power Distribution Board - XT60 转 4x XT30

简单的电源分配板，适用于机器人、无人机等项目的电池供电分配。

## 规格

| 项目 | 说明 |
|------|------|
| 输入 | XT60 公头 ×1 |
| 输出 | XT30 母头 ×4 |
| 板厚 | 1.6mm (默认) |
| 层数 | 2层 |
| 板框 | 60mm × 40mm |
| 铜厚 | 1oz (默认，可加厚至 2oz) |
| 安装孔 | 4× M2.5 (孔径 2.7mm) |

## 铺铜方案

```
  顶层 (F.Cu) ─── VCC 铺铜
  底层 (B.Cu) ─── GND 铺铜
```

大面积铺铜提供低电阻、高载流能力，适合持续大电流场景。

## 引脚定义

| 接口 | 引脚 1 (方形) | 引脚 2 (圆形) |
|------|:-----------:|:-----------:|
| J1 (XT60 输入) | VCC (+) | GND (-) |
| J2~J5 (XT30 输出) | VCC (+) | GND (-) |

## PCB 布局

```
   ┌──────────────────────────────────┐
   │  O                          O    │  ← M2.5 安装孔
   │       XT60 IN (顶部中央)          │
   │          [ V+  G- ]             │
   │                                  │
   │    VCC 铺铜 (顶层整板)           │
   │                                  │
   │  [OUT1] [OUT2] [OUT3] [OUT4]    │
   │  XT30   XT30   XT30   XT30      │  ← 4路输出 (底部)
   │  O                          O    │  ← M2.5 安装孔
   └──────────────────────────────────┘
```

## 在 KiCad 中打开

```bash
# 方法 1: 双击项目文件
power_distribution.kicad_pro

# 方法 2: 命令行
kicad power_distribution.kicad_pro
```

## 生成 Gerber 文件

在 KiCad 中:
1. 打开 `power_distribution.kicad_pcb`
2. File → Plot (或按 `Alt+F,P`)
3. 输出目录选择 `gerber/`
4. 勾选图层: F.Cu, B.Cu, F.Silkscreen, B.Silkscreen, F.Mask, B.Mask, Edge.Cuts
5. 点击 Plot
6. 点击 Generate Drill Files

或使用命令行:
```bash
kicad-cli pcb export gerbers power_distribution.kicad_pcb
kicad-cli pcb export drill power_distribution.kicad_pcb
```

## 注意事项

- 顶层是 VCC、底层是 GND，焊接时注意不要短路
- XT60/XT30 焊接需要较大功率烙铁（建议 80W+），焊盘铜面积大散热快
- 如需更大电流，可加厚铜（嘉立创等支持 2oz 铜厚）
- 负极 GND 焊盘在顶层与 VCC 铺铜之间有热隔离，焊接需要稍长时间

## BOM

| 位号 | 器件 | 数量 | 封装 |
|------|------|:---:|------|
| J1 | XT60PW-M (公头) | 1 | 直插 |
| J2-J5 | XT30PW-F (母头) | 4 | 直插 |

## License

MIT
