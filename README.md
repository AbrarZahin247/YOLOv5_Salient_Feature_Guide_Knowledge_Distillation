# YOLOv5 Salient Feature Guided Knowledge Distillation on a Lightweight YOLOv5n-attention-light Model

## Introduction

This repository implements a novel approach to enhance lightweight YOLO models using **Salient Feature Guided Knowledge Distillation (SFGKD)**. We propose:

- **YOLOv5n-attention-light**: A compact YOLOv5n variant with integrated attention modules
- **SFGKD training strategy**: Distills key feature knowledge from a strong teacher model to a lightweight student

This achieves a high balance between **speed**, **accuracy**, and **model size**.

---

## Features

- 🚀 Salient Feature Guided Knowledge Distillation (SFGKD)
- 🧠 YOLOv5n-attention-light — attention-enabled lightweight student
- ✂️ Optional Conv2D pruning support for further compression
- 🎯 Maintain accuracy while reducing model complexity
- ⚡ Deployment-ready lightweight detector

---

## Installation

```bash
git clone https://github.com/AbrarZahin247/YOLOv5_Salient_Map_Guided_Knowledge_Distillation.git
cd YOLOv5_Salient_Map_Guided_Knowledge_Distillation
pip install -r requirements.txt
```

---

## 📌 How to Train

### 🟢 1️⃣ Standard YOLOv5 Training

```bash
python train.py --img 640 --batch 16 --epochs 100 \
--data data/custom.yaml \
--weights yolov5n.pt \
--project runs/train --name baseline
```

Resume training:

```bash
python train.py --resume runs/train/baseline/weights/last.pt
```

---

### 🔵 2️⃣ Training with SFGKD (Student + Teacher Distillation)

Use: **train_sfkd.py**  
*(Previously `train_dynamic.py`)*

```bash
python train_sfkd.py --img 640 --batch 16 --epochs 100 \
--data data/custom.yaml \
--weights yolov5n-attention-light.pt \
--teacher-weight yolov5s.pt \
--prune-perc 0.0 \
--project runs/distill --name sfkd_training
```

#### Additional Important Flags

| Argument | Description | Example |
|---------|-------------|--------|
| `--teacher-weight` | Path to teacher model checkpoint | yolov5l.pt |
| `--prune-perc` | % of convolution weights pruned | 0.4 |
| `--prune-epoch` | Epoch to prune | 50 |
| `--img` | Image size | 640 |
| `--batch` | Batch size | 16 |

Example **with pruning enabled**:

```bash
python train_sfkd.py --img 640 --batch 16 --epochs 120 \
--data data/custom.yaml \
--weights yolov5n-attention-light.pt \
--teacher-weight yolov5l.pt \
--prune-perc 0.5 --prune-epoch 50 \
--project runs/distill --name sfkd_pruned
```

---

## 🧪 Inference

```bash
python detect.py --weights runs/distill/sfkd_training/weights/best.pt \
--source path/to/images --img 640
```

---

## Results

The SFGKD-optimized YOLOv5n-attention-light:

- Shows improved detection accuracy
- Remains lightweight for edge deployment
- Outperforms standard YOLOv5n under same constraints

*(Add benchmark charts/tables here)*

---

## Contributing

We welcome improvements!  
Submit issues or PRs for ideas, fixes, or enhancements.

---

## License

This project follows the AGPL-3.0 license used by YOLOv5.

---
