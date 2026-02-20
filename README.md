# 🎓 Classroom Cheating Detection — YOLOv8 Pose

> Real-time exam cheating detection using body pose estimation with YOLOv8n-Pose.

---

## 🏆 Model Performance

> Validated on **203 images / 878 instances** — Tesla T4 GPU

| Metric | Box | Pose |
|--------|-----|------|
| **Precision** | 97.3% | 97.4% |
| **Recall** | 96.8% | 96.5% |
| **mAP50** | **98.6%** | **98.2%** |
| **mAP50-95** | **91.3%** | **90.8%** |

### Per-Class Breakdown

| Class | Images | Instances | Precision | Recall | mAP50 | mAP50-95 |
|-------|--------|-----------|-----------|--------|-------|----------|
| **Cheating** | 112 | 344 | 98.8% | 99.4% | 99.3% | 94.8% |
| **Normal** | 128 | 534 | 95.7% | 94.2% | 97.9% | 87.8% |

### Inference Speed (Tesla T4)
```
Preprocess  :  2.8ms
Inference   :  6.3ms   ← real-time capable
Postprocess :  4.9ms
```

---

## 🎯 Project Objective

Detect cheating behavior during exams by analyzing student body poses in images. The model classifies each detected person as either **cheating** (suspicious pose) or **normal** (focused on their own work).

**Use cases:**
- Exam hall monitoring
- Post-exam review of CCTV footage
- Automated proctoring systems

---

## 🧠 Model

| Property | Value |
|----------|-------|
| Architecture | YOLOv8n-Pose |
| Parameters | 3,290,159 |
| GFLOPs | 9.2 |
| Input Size | 640 × 640 |
| Framework | PyTorch 2.10 + CUDA |
| Classes | `cheating`, `normal` |

## 📊 Interpreting Results

| mAP50 | Meaning |
|-------|---------|
| > 90% | 🟢 Excellent |
| 75–90% | 🟡 Good |
| 50–75% | 🟠 Fair |
| < 50% | 🔴 Needs improvement |

**This model scores 98.6% mAP50 — Excellent ✅**

---

## 🛠️ Built With

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- [Streamlit](https://streamlit.io)
- [PyTorch](https://pytorch.org)
- Google Colab + Tesla T4 GPU
