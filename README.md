# Endfield Vision — 明日方舟：终末地 视觉模型

> 🌐 [English Version](README_EN.md)

本项目致力于训练用于游戏《明日方舟：终末地》（Arknights: Endfield）的目标检测视觉模型，以实现对游戏内各类物品、设备等元素的自动识别。

## 项目结构

```
.
├── items/                  # 普通物品检测模型
│   ├── classes.txt         # 物品类别列表
│   ├── yolo11/             # YOLOv11 模型权重
│   │   ├── EF_items_11m.pt # Medium 规格
│   │   └── EF_items_11n.pt # Nano 规格
│   └── yolo26/             # YOLOv26 模型权重
│       ├── EF_items_26m.pt # Medium 规格
│       └── EF_items_26n.pt # Nano 规格
└── ...                     # 更多模型即将到来
```

## ⚠️ 模型状态说明

当前所有模型均处于初步开发阶段，检测效果可能不够稳定。如果您在使用过程中遇到以下情况，欢迎通过 Issue 反馈：

- 误识别（将物品识别为错误的类别）
- 漏识别（未能检测到画面中的物品）
- 其他异常表现

您的反馈将帮助我们持续改进模型质量，感谢支持。

## 已有模型

### [普通物品（items）](items/README.md)

初版普通物品检测模型，覆盖游戏内 190+ 种常见物品，包括各类材料、食物、药剂、矿石等。每个模型架构均提供 Medium（m）和 Nano（n）两种规格，以适配不同的推理性能需求。

- YOLOv11：`items/yolo11/`
- YOLOv26：`items/yolo26/`

完整类别列表见 `items/classes.txt`，详细说明见 [items/README.md](items/README.md)。

## 效果演示

![物品检测演示](items/res/res%20(1).jpg)

更多演示图片见 [items/README.md](items/README.md)。

## 使用方法

本项目模型基于 [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) 训练，安装后即可直接加载推理。

```bash
pip install ultralytics
```

```python
from ultralytics import YOLO

# 加载模型（以 YOLOv11 Nano 为例）
model = YOLO("items/yolo11/EF_items_11n.pt")

# 对图片进行推理
results = model("screenshot.png")

# 查看结果
for r in results:
    r.show()       # 显示标注后的图片
    print(r.boxes) # 输出检测框信息
```

更多用法请参考 Ultralytics 官方文档：https://docs.ultralytics.com/

## 训练计划

| 模型 | 状态 | 说明 |
|------|------|------|
| 普通物品 | ✅ 初版完成 | 190+ 类常见物品 详见：https://wiki.skland.com/endfield/catalog?typeMainId=1&typeSubId=6 |
| 贵重物品 | 🔜 计划中 | 稀有材料、高价值道具等 |
| 设备 | 🔜 计划中 | 游戏内各类设备与装置 |
| ... | 🔜 计划中 | 更多类别持续扩展 |

## 许可证

本项目基于 [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE) 开源。
