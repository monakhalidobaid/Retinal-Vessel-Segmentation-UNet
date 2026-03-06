# Retinal Vessel Segmentation using U-Net

This project implements a Deep Learning solution for the automated segmentation of blood vessels in retinal fundus images. This is a critical task in medical imaging for diagnosing conditions like diabetic retinopathy.

## 🛠️ Tech Stack & Architecture:
- **Architecture**: **U-Net** with a **Pretrained Encoder** (using Transfer Learning).
- **Framework**: PyTorch & `segmentation_models_pytorch` (SMP).
- **Dataset**: Custom Dataset class designed to handle medical images and their corresponding binary masks.
- **Tools**: KaggleHub for data sourcing.

## 🚀 Key Features:
- **Transfer Learning**: Leveraged pretrained weights to improve segmentation accuracy and reduce training time.
- **Custom Training Pipeline**: Full implementation of the training loop, including loss calculation and model evaluation.
- **Inference Script**: A dedicated function to predict and visualize vessel masks on new, unseen fundus images.

## 🧬 Medical AI Skills:
- Image Segmentation (Binary Classification per pixel).
- Handling medical imaging data formats.
- Fine-tuning pretrained Deep Learning models.
