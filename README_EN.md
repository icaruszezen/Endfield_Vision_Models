# Endfield Vision — Arknights: Endfield Visual Models

> 🌐 [中文版本](README.md)

This project is dedicated to training object detection models for the game *Arknights: Endfield*, enabling automatic recognition of in-game items, equipment, and other elements.

## Project Structure

```
.
├── items/                  # Common item detection models
│   ├── classes.txt         # Item class list
│   ├── yolo11/             # YOLOv11 model weights
│   │   ├── EF_items_11m.pt # Medium variant
│   │   └── EF_items_11n.pt # Nano variant
│   └── yolo26/             # YOLOv26 model weights
│       ├── EF_items_26m.pt # Medium variant
│       └── EF_items_26n.pt # Nano variant
└── ...                     # More models coming soon
```

## ⚠️ Model Status

All models are currently in an early development stage, and detection results may not be fully stable. If you encounter any of the following issues, please feel free to report them via Issues:

- Misidentification (item recognized as the wrong class)
- Missed detection (items in the screenshot not detected)
- Other unexpected behavior

Your feedback will help us continuously improve model quality. Thank you for your support.

## Available Models

### [Common Items (items)](items/README_EN.md)

The first-generation common item detection model, covering 190+ common in-game items including various materials, food, potions, ores, and more. Each model architecture is available in both Medium (m) and Nano (n) variants to accommodate different inference performance requirements.

- YOLOv11: `items/yolo11/`
- YOLOv26: `items/yolo26/`

See `items/classes.txt` for the full class list, and [items/README_EN.md](items/README_EN.md) for detailed documentation.

## Demo

![Item detection demo](items/res/res%20(1).jpg)

More demo images available in [items/README_EN.md](items/README_EN.md).

## Usage

The models in this project are trained with [Ultralytics YOLO](https://github.com/ultralytics/ultralytics). Install it and you're ready to go.

```bash
pip install ultralytics
```

```python
from ultralytics import YOLO

# Load a model (YOLOv11 Nano as an example)
model = YOLO("items/yolo11/EF_items_11n.pt")

# Run inference on an image
results = model("screenshot.png")

# View results
for r in results:
    r.show()       # Display the annotated image
    print(r.boxes) # Print detection box info
```

For more usage details, refer to the official Ultralytics documentation: https://docs.ultralytics.com/

## Training Roadmap

| Model | Status | Description |
|-------|--------|-------------|
| Common Items | ✅ First version complete | 190+ common item classes. Ref: https://wiki.skland.com/endfield/catalog?typeMainId=1&typeSubId=6 |
| Valuable Items | 🔜 Planned | Rare materials, high-value props, etc. |
| Equipment | 🔜 Planned | Various in-game equipment and devices |
| ... | 🔜 Planned | More categories to be added |

## License

This project is open-sourced under the [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE).
