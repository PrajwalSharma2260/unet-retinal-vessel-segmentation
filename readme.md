## 🔹 Summary
Implementation and comparison of multiple **U-Net variants** for retinal vessel segmentation on standard datasets.

---

## 📊 Models
- Sequential U-Net  
- Residual U-Net  
- Recurrent U-Net  
- R2 U-Net  
- Attention U-Net  

---

## 📁 Datasets
- DRIVE → https://drive.grand-challenge.org/  
- CHASE-DB → https://www.kaggle.com/datasets/rashasarhanalharthi/chase-db1 
- HRF → https://www5.cs.fau.de/research/data/fundus-images/  

---

## ⚙️ Configuration
- Input: **19 channels (RGB + preprocessing concat)**  
- Image Sizes:
  - DRIVE → 576×544  
  - CHASE → 992×960  
  - HRF → 1024×1024  
- Optimizer: Adam  
- Loss: IoU (Jaccard Loss)  
- Epochs: 150  
- Batch Size: 2  

---

## 📈 Metrics Used
- Accuracy  
- F1 Score  
- AUC-ROC  
- IoU (Jaccard)  
- Sensitivity / Specificity

---

## 📊 Key Results (from experiments)
- Best Models: **R2 U-Net / Attention U-Net**
- Strong Metrics:
  - AUC: **~0.95+** (varies by dataset)
  - IoU: **high overlap on major vessels**
- Trade-offs:
  - Residual/Recurrent → better feature learning  
  - Attention → better focus on vessel regions  
- Weakness:
  - Thin vessel segmentation ↓  
  - Cross-dataset generalization varies
    
---

## WorkFlow
   <img src="images/work_flowchart.png" alt="Full Work Flow from Preprocessing to Segmentation Prediction" style="width:40rem;"/>

---

## Results

<img src="images/Drive_Results.png" alt="Decision Tree" style="width:40rem;" />
<img src="images/Chase_result.png" alt="Decision Tree" style="width:40rem;" />
<img src="images/Hrf_results.png" alt="Decision Tree" style="width:40rem;" />