# AI IMAGE Sorter

This is a deep learning-based image classification project I developed to automatically detect whether an image contains handwritten content or digitally printed (normal) text. The project is built using MobileNetV2, a lightweight convolutional neural network pretrained on ImageNet, which I fine-tuned on a custom dataset of handwritten and normal images.

This tool is helpful for sorting large collections of mixed images, such as scanned documents, study materials, or digital notes, into clearly labeled categories.


## Key Features
- Classifies images as either **handwritten** or **normal**
- Uses transfer learning with **MobileNetV2**
- Automatically **sorts images** into folders based on prediction
- Compatible with **GPU acceleration** for faster processing
- Simple and modular code structure

## 🛠️ Setup Instructions

### 1. Clone the repository

```bash
git clone 
cd deep_classifier
```

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Requirements
```bash
pip install -r requirements.txt
```

### 4. Run to train
```bash
python scripts/train.py
```

### 5. Run to Predict
```bash
python scripts/train.py
```
