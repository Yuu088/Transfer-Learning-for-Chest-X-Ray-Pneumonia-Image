# Transfer Learning for Chest XRay Pneumonia Image

## 📖 Introduction
This project explores the application of **Transfer Learning** in medical image diagnostics. Utilizing a **ResNet-18** architecture pre-trained on ImageNet, developed a binary classification system to distinguish between "Normal" and "Pneumonia" cases from chest X-ray radiographs.

The primary objective was to evaluate and compare three training strategies—**Training from Scratch**, **Feature Extraction**, and **Fine-tuning**—to determine the most effective approach for high-precision medical tasks under limited data conditions.

---

## 🛠️ Methodology

### Data Preprocessing & Augmentation
- **Resizing**: All images were resized to $224 \\times 224$ pixels.
- **Normalization**: Applied ImageNet statistics (mean: `[0.485, 0.456, 0.406]`, std: `[0.229, 0.224, 0.225]`).
- **Augmentation**: To improve generalization, training data included:
  - Random Horizontal Flips
  - Random Rotation (8 degrees)

### Model Architecture
The system employs **ResNet-18** as the backbone. The final fully connected (FC) layer was replaced with a custom linear layer to output binary classifications.

---

## 📊 Experimental Results

Performance was evaluated on a test set of 624 images. The results are summarized below:

| Strategy | Accuracy | F1-Score | AUC | Training Time |
| :--- | :---: | :---: | :---: | :---: |
| **Scratch Baseline** | 84.46% | 0.8852 | 0.9213 | 13.98 min |
| **Feature Extraction** | **89.26%** | **0.9157** | 0.9549 | **8.75 min** |
| **Fine-tuning** | 88.14% | 0.9127 | **0.9601** | 17.85 min |

### Key Observations
1. **Efficiency**: **Feature Extraction** provided the best balance, achieving the highest accuracy in the shortest time (8.75 min).
2. **Discrimination Power**: While **Fine-tuning** took longer, it achieved the highest AUC (0.9601), indicating superior potential for class separation.
3. **Instability**: The **Scratch** model suffered from significant overfitting and fluctuating validation loss, proving that pre-trained weights are essential for specialized medical datasets.

---

## ⚖️ Ethical Implications
- **Bias Propagation**: Pre-trained models can inherit biases from source datasets (e.g., ImageNet). If the target medical data lacks diversity, the model may exhibit performance disparities across different demographic subgroups.
- **Explainability**: In a clinical setting, "Black-box" models pose accountability risks. Future iterations should incorporate saliency maps to provide visual justifications for diagnostic decisions.

---

## 🚀 Future Directions
- **Few-shot Learning**: Optimizing the system to identify rare pulmonary conditions with minimal labeled samples.
- **Domain Adaptation**: Bridging the visual gap between natural images and medical radiographs to improve feature relevance.
- **Self-supervised Learning**: Pre-training on large-scale unlabelled medical data to learn domain-specific representations before fine-tuning.

## 📝 Note
Use for CDS 521 Foundation of A.I. Individual Project.
