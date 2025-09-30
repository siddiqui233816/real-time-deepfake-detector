# real-time-deepfake-detector
AI/ML-powered system for real-time detection of deepfake videos in live streams. Uses face and eye analysis with blink-rate heuristics and video frame processing to flag suspicious content. Includes dataset sampling, evaluation metrics, and annotated preview clips
## Features
- Real-time video frame processing with OpenCV  
- Face and eye detection (Haar Cascades / MediaPipe)  
- Blink-rate analysis & suspicious pattern detection  
- Support for FaceForensics++ C23 dataset  
- Annotated preview videos with detection results  
- Evaluation metrics (Accuracy, Precision, Recall, F1-Score, Confusion Matrix)  

---

## Dataset
This project uses the **FaceForensics++ C23 dataset**:  
[Kaggle: xdxd003/ff-c23](https://www.kaggle.com/datasets/xdxd003/ff-c23)

- `original/` → Real videos  
- `Deepfakes/` → Fake videos  

---

## Requirements
Python 3.8+
OpenCV
NumPy, Pandas, Matplotlib
scikit-learn
tqdm
