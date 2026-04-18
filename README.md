# 🍅 Tomato Disease Classification using Hybrid Learning (SimCLR + Semi-Supervised)

## 📌 Overview

This project implements multiple machine learning paradigms for image classification of tomato plant diseases, including:

* Supervised Learning
* Semi-Supervised Learning (FixMatch, MixMatch)
* Self-Supervised Learning (SimCLR)
* Hybrid Approach (SimCLR + MixMatch)

The goal is to **improve classification performance with limited labeled data** by leveraging unlabeled data effectively.

---

## 🧠 Key Idea

```text
Learn representations first (SimCLR)
→ Then learn classification efficiently (MixMatch / FixMatch)
```

This hybrid approach enables better generalization and higher accuracy.

---

## 📂 Project Structure

```
Tomato-Disease-Classification/
├── Supervised_Baseline.ipynb
├── Semi_Supervised(FixMatch).ipynb
├── Semi_Supervised(MixMatch).ipynb
├── Self_Supervised(SimCLR).ipynb
├── Hybrid_Training(SimCLR+MixMatch).ipynb
├── README.md
```

---

## 📊 Models Implemented

### 🔹 1. Supervised Baseline

* Trained only on labeled data
* Acts as reference model

---

### 🔹 2. FixMatch (Semi-Supervised)

* Uses:

  * Weak + strong augmentations
  * Confidence-based pseudo-labeling
* Improves performance using unlabeled data

---

### 🔹 3. MixMatch (Semi-Supervised)

* Uses:

  * Pseudo-label averaging
  * Sharpening
  * MixUp regularization
* More stable than FixMatch in many cases

---

### 🔹 4. SimCLR (Self-Supervised)

* Contrastive learning framework
* Learns representations without labels
* Uses:

  * Strong augmentations
  * Projection head
  * Contrastive loss

---

### 🔹 5. Hybrid Model (SimCLR + MixMatch)

* Step 1: Pretrain encoder using SimCLR
* Step 2: Use pretrained encoder in MixMatch

✅ Combines:

* Representation learning (SimCLR)
* Efficient label learning (MixMatch)

---

## ⚙️ Methodology

### 🔹 Step 1 — Self-Supervised Pretraining

* Learn visual features using SimCLR
* No labels required

### 🔹 Step 2 — Semi-Supervised Training

* Use:

  * 10% labeled data
  * Remaining unlabeled data
* Apply MixMatch:

  * Pseudo-labeling
  * Sharpening
  * MixUp

---

## 📈 Results (Example)

| Model      | Accuracy  |
| ---------- | --------- |
| Supervised | ~50–60%   |
| FixMatch   | ~65–75%   |
| MixMatch   | ~75–83%   |
| SimCLR     | ~70%      |
| Hybrid     | **~83%+** |

---

## 📦 Dataset

* Tomato disease dataset with multiple classes:

  * Healthy
  * Early blight
  * Late blight
  * Leaf mold
  * Mosaic virus
  * etc.

⚠️ Dataset is not included due to size.


## 🛠️ Tech Stack

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib

---


 Run notebooks in order:

   * Supervised_Baseline
   * FixMatch / MixMatch
   * SimCLR
   * Hybrid

---

## 💡 Key Insights

* Self-supervised learning improves feature quality
* Semi-supervised learning leverages unlabeled data
* Hybrid approach gives best performance
* MixUp + sharpening improves generalization
* Training accuracy is not reliable in MixMatch (due to soft labels)

---

## 📌 Conclusion

This project demonstrates that combining **self-supervised and semi-supervised learning** significantly improves performance when labeled data is limited.

---

## 🔗 Future Improvements

* Add early stopping for MixMatch
* Hyperparameter tuning
* Use larger backbone (ResNet50)
* Deploy as web app

---

## 👤 Author

Shreyansh Sandilya(Sherry)

---

