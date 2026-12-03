# COMSATS University, Islamabad
**Wah Campus**  
**Department of Computer Science**

---

## LAB Assignment

* **SUBMITTED BY:** MUHAMMAD ABDULLAH ZAKA
* **REGISTRATION NO:** CIIT/FA23-BAI-017/WAH
* **SUBJECT:** INTRO TO COMPUTER VISION
* **PROGRAM:** BS-ARTIFICIAL INTELLIGENCE

---

## Task No 1

### Objective
The objective of this practical is to implement and compare a Convolutional Neural Network (CNN) and a Mini Vision Transformer (Mini-ViT) for image classification. Both models are trained on the original CIFAR-10 images and evaluated on both original and patch-shuffled test images. The experiment examines how the two architectures respond when the spatial arrangement of image blocks is disrupted.

### Personalization
The last two non-zero digits of roll number `FA23-BAI-017` are $d_1 = 1$ and $d_2 = 7$. According to the assignment, the random seed is calculated as $(d_1 \times 10) + d_2 = 17$.

| Item | Configuration |
| :--- | :--- |
| **Roll number** | FA23-BAI-017 |
| **$d_1$ and $d_2$** | 1 and 7 |
| **Random seed** | 17 |
| **Dataset** | CIFAR-10 |
| **Selected classes** | Airplane, Automobile, Bird and Cat |
| **Training subset** | 2,000 images (500 per class) |
| **Testing subset** | 500 images (125 per class) |
| **Input image size** | $32 \times 32$ pixels |
| **Training epochs** | 10 |
| **Batch size** | 64 |
| **Optimizer** | Adam, learning rate 0.001 |
| **Loss function** | Cross-Entropy Loss |
| **Execution platform** | Google Colab with CUDA GPU |

### Dataset Preparation
The CIFAR-10 dataset was downloaded directly through `torchvision`. Four classes were selected: Airplane, Automobile, Bird, and Cat. A balanced subset was created by selecting 500 training images and 125 testing images from each class. This produced 2,000 training images and 500 testing images. The images were converted to tensors and normalized using the CIFAR-10 channel statistics.

### Experimental Results
The following values are taken from the results table saved in the submitted Google Colab notebook.

| Evaluation Metric | Model A (CNN) | Model B (Mini-ViT) |
| :--- | :--- | :--- |
| **Total Trainable Parameters** | 618,820 | 20,900 |
| **Training Time (10 Epochs)** | 10.40 seconds | 7.34 seconds |
| **Accuracy on Original Test Set** | 74.00% | 61.60% |
| **Accuracy on Patch-Shuffled Test Set** | 42.80% | 59.60% |
| **Accuracy Drop** | 31.20 percentage points | 2.00 percentage points |

Accuracy drop was calculated as original test accuracy minus patch-shuffled test accuracy. For the CNN, $74.00\% - 42.80\% = 31.20$ percentage points. For Mini-ViT, $61.60\% - 59.60\% = 2.00$ percentage points.

### Training Performance
The CNN training accuracy increased from $49.90\%$ in the first epoch to $91.25\%$ in the tenth epoch. The Mini-ViT training accuracy increased from $43.95\%$ to $68.75\%$ over the same number of epochs. These are training accuracies, whereas the comparison table reports test-set accuracies.