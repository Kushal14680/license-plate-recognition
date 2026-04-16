# 🚗 License Plate Recognition (YOLO OBB)

🚧 **Status: Work in Progress**

This project explores **license plate detection using YOLO (Oriented Bounding Boxes)** with **transfer learning**.

---

## 📌 Current Progress

* Using `yolo26s-obb` pretrained weights
* Training pipeline implemented in `data_preparation.ipynb`
* Combining datasets:

  * CCPD2019 (Chinese plates)
  * Indian license plate datasets (Kaggle)

---

## 📁 Structure

```
datasets/              # not included
runs/                  # training outputs
data_preparation.ipynb # main workflow (current)
main.py                # WIP
```

---

## 📥 Dataset

Datasets are **not included**.

Download manually:

* CCPD2019: https://github.com/detectRecog/CCPD
* Indian datasets: https://www.kaggle.com/

Place them inside:

```
datasets/
```

---

## ⚙️ Setup

```bash
git clone https://github.com/Kushal14680/license-plate-recognition.git
cd license-plate-recognition
uv sync
```

---

## 🚀 Training

Currently done via notebook:

```
data_preparation.ipynb
```

---

## 🧠 Notes

* Project is under active development
* Code and structure will change
* Script-based pipeline (`main.py`) coming soon

---
