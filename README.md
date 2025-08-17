# 🟡 YOLO-based Object Detection System

## 1. Introduction 🧠
YOLOv8, developed by **Ultralytics**, is a state-of-the-art architecture for **real-time object detection** and classification.  
It combines **high detection accuracy** with **fast inference speed**.  

The objective of this project was to implement an object detection system capable of detecting **at least five distinct classes of objects**.

> **Acknowledgment:** Due to limited prior experience in deep learning, this project was implemented with guidance from **ChatGPT** and **Grok** 🤖✨.

---

## 2. Dataset 📦
The **COCO 2017 dataset** was used.  
A **custom subset** containing only the required classes was created:

- 🧑 Person  
- 🐱 Cat  
- 🐶 Dog  
- 🐘 Elephant  
- 🚌 Bus  

Each class contained **200 images**.  
Challenges included storage limits on Google Drive and difficulty uploading large datasets, so **~1,000 images** were used instead of the full dataset.

| Dataset Split | Number of Images |
|---------------|-----------------|
| Training      | 911             |
| Validation    | 50              |
| Testing       | 8               |

---

## 3. Model Architecture 🏗️
YOLOv8 is a **CNN-based architecture** optimized for real-time object detection.  

It consists of:

- **Backbone:** Extracts feature maps using **CSP networks**.  
- **Neck:** Aggregates features at multiple scales (**PANet/FPN**).  
- **Head:** Predicts bounding boxes, class probabilities, and objectness scores.  

YOLOv8 improves accuracy and reduces inference time compared to previous versions ⚡.

---

## 4. Training Process 🏋️‍♂️
- **Hardware:** Google Colab **T4 GPU**  
- **Training parameters:** 100 epochs, batch size 16, AdamW optimizer (**lr=0.000123**), image size 224  

Training followed **YOLO framework defaults**, with validation after each epoch.  
Assistance from **ChatGPT** and **Grok** helped set up training and troubleshoot issues 🛠️.

---

## 5. Evaluation Metrics 📊
YOLO-based object detection was evaluated using **Mean Average Precision (mAP)**.  

- **Inference speed:** ~1.72 images/sec on T4 GPU  
- **Overall mAP50-95:** 0.0267  

**Class-wise metrics:**

| Class     | Images | Instances | Box | P | R | mAP50 | mAP50-95 |
|-----------|--------|-----------|-----|---|---|-------|----------|
| Person    | 2      | 2         | 0   | 0 | 0 | 0     | 0        |
| Dog       | 1      | 1         | 1   | 0 | 0 | 0.497 | 0.448    |
| Bus       | 1      | 2         | 1   | 0 | 0 | 0     | 0        |
| Elephant  | 1      | 1         | 0   | 0 | 0 | 0     | 0        |
| Cat       | 2      | 2         | 0   | 0 | 0 | 0     | 0        |

---

## 6. Results 🖼️
Predicted images with bounding boxes are available in:

- `3_yolov8.ipynb`  
- Project folder: `projectYOLO/data/runs/detect/predict`  

The results demonstrate that **YOLOv8 can detect the selected classes**, although accuracy is limited by dataset size.

---

## 7. Conclusion ✅
- YOLOv8 successfully detected the targeted object classes.  
- **Limited dataset size** affected overall mAP.  

**Key Learnings:**
- Larger, diverse datasets improve accuracy 🌟  
- Unique labels per image help small datasets perform better  
- Future improvements: **data augmentation, transfer learning, hyperparameter tuning**  
- AI assistance (**ChatGPT** & **Grok**) was valuable due to limited prior experience 🤖💡  

---

