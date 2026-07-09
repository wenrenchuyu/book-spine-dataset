# 书脊实例分割数据集 (Book Spine Instance Segmentation Dataset)

## 数据集简介

本书脊实例分割数据集包含 **442张** 书脊图片及其对应的LabelMe标注文件，可用于图像分割、目标检测等模型的训练与评估。

## 标注信息

- **标注工具**：[LabelMe](https://github.com/labelmeai/labelme) v6.3.1
- **辅助标注**：部分图片使用了 LabelMe 内置的 **SAM2 (Segment Anything Model 2)** 模型进行辅助标注
- **数据集规模**：442 张图片 / 11,751 个标注实例
- **标注类别**：`book`（书脊）
- **标注形状**：多边形 (polygon) 6,380个、定向矩形 (oriented_rectangle) 5,358个、矩形 (rectangle) 13个

## 标注者

| 姓名 | 学号 |
|------|------|
| 张天童 | 23101120 |
| 陈学礼 | 23101102 |
| 高喜鹏 | 23101103 |
| 边巴顿珠 | 23101101 |

## 目录结构

```
├── origin_images/      # 442张原始图片 (.jpg)
│   ├── 001.jpg
│   ├── 002.jpg
│   └── ...
└── labelme_jsons/      # 442个LabelMe标注文件 (.json)
    ├── 001.json
    ├── 002.json
    └── ...
```

## 使用方式

### 用 LabelMe 打开

```bash
pip install labelme
labelme
```

打开后通过 `File → Open Dir` 选择 `origin_images/` 目录，LabelMe 会自动加载同名标注文件。

### 格式转换

```bash
# 转 COCO 格式
labelme2coco labelme_jsons/ dataset_coco.json

# 转 YOLO 格式
labelme2yolo labelme_jsons/ yolo_dataset/
```

## 适用场景

- 实例分割 (Instance Segmentation)
- 目标检测 (Object Detection)
- 旋转框检测 (Rotated Object Detection)
- 语义分割 (Semantic Segmentation)

---

*标注日期：2026年6月   如不符合训练需求标准，请自行调整编辑*
