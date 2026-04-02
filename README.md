# Gujarati Digits MNIST

A handwritten Gujarati digit dataset structured in MNIST format — 8,000 grayscale images across 10 digit classes, ready to use with standard deep learning pipelines.

![Dataset Preview](samples/preview.png)

---

## Overview

Gujarati is a script used by over 55 million people, yet remains underrepresented in handwriting recognition research. This dataset provides a clean, consistently formatted collection of handwritten Gujarati digits (૦ through ૯) as a drop-in analogue to the original MNIST dataset.

| Property | Value |
|---|---|
| Total images | 8,000 |
| Classes | 10 (digits 0–9) |
| Images per class | 800 |
| Image size | 28 × 28 px |
| Color mode | Grayscale |
| Format | PNG |

---

## Class Mapping

Each folder name corresponds to its Gujarati digit:

| Folder | Gujarati Digit | Unicode |
|--------|---------------|---------|
| `0/` | ૦ | U+0AE6 |
| `1/` | ૧ | U+0AE7 |
| `2/` | ૨ | U+0AE8 |
| `3/` | ૩ | U+0AE9 |
| `4/` | ૪ | U+0AEA |
| `5/` | ૫ | U+0AEB |
| `6/` | ૬ | U+0AEC |
| `7/` | ૭ | U+0AED |
| `8/` | ૮ | U+0AEE |
| `9/` | ૯ | U+0AEF |

---

## Dataset Structure

```
gujarati-digits-mnist/
├── dataset/
│   ├── 0/
│   │   ├── 0_0000.png
│   │   ├── 0_0001.png
│   │   └── ... (800 images)
│   ├── 1/
│   ├── 2/
│   └── ... (up to 9/)
├── samples/
│   └── preview.png
├── README.md
└── LICENSE
```

Filename format: `{class}_{index:04d}.png` — e.g. `3_0042.png` is the 43rd image of digit ૩.

---

## Usage

### PyTorch

```python
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

transform = transforms.Compose([
    transforms.Grayscale(),
    transforms.ToTensor(),
])

dataset = datasets.ImageFolder(root="dataset", transform=transform)
loader = DataLoader(dataset, batch_size=32, shuffle=True)

print(f"Classes: {dataset.classes}")        # ['0', '1', ..., '9']
print(f"Total samples: {len(dataset)}")     # 8000
```

### TensorFlow / Keras

```python
import tensorflow as tf

dataset = tf.keras.utils.image_dataset_from_directory(
    "dataset",
    image_size=(28, 28),
    color_mode="grayscale",
    batch_size=32,
    label_mode="int",
)

print(dataset.class_names)   # ['0', '1', ..., '9']
```

### PIL (raw access)

```python
from PIL import Image

img = Image.open("dataset/0/0_0000.png")
print(img.size, img.mode)   # (28, 28) L
```

---

## License

The dataset compilation, structure, labeling, and organization in this repository are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.

The individual images were collected from publicly available internet sources. Original copyright of each image, where applicable, remains with its respective owner. This dataset is intended for research and educational use only.

If you use this dataset in your work, please cite or link back to this repository.

---

## Contributing

Found a mislabeled image or want to contribute more samples? Feel free to open an issue or pull request.

---

## Acknowledgements

Inspired by the original [MNIST dataset](http://yann.lecun.com/exdb/mnist/) and similar community efforts like [Kannada-MNIST](https://github.com/vinayprabhu/Kannada_MNIST) and [Arabic-MNIST](https://www.kaggle.com/datasets/mloey1/ahdd1).