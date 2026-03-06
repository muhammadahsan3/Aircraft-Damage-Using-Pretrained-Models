# ✈️ Aircraft Damage Classification and Captioning

A Deep Learning project that automatically detects and describes aircraft damage using **VGG16** for image classification and **BLIP (Transformer)** for image captioning and summarization.

---

## 📌 Project Overview

Aircraft damage detection is critical for aviation safety. Manual inspection is slow and error-prone. This project automates:

1. **Classification** — Classifies aircraft damage images into `dent` or `crack` using feature extraction with a pretrained VGG16 model.
2. **Captioning & Summarization** — Uses a pretrained BLIP Transformer model to generate natural language captions and summaries of damage images.

---

## 🗂️ Project Structure

```
├── Final_Project_Classification_and_Captioning.ipynb   # Main notebook
├── requirements.txt                                     # Python dependencies
├── .gitignore                                           # Files to ignore in Git
└── README.md                                            # Project documentation
```

---

## 🧠 Models Used

| Task | Model |
|------|-------|
| Feature Extraction + Classification | VGG16 (pretrained, Keras) |
| Image Captioning & Summarization | BLIP (`Salesforce/blip-image-captioning-base`) |

---

## 📦 Dataset

- **Source**: [Roboflow Aircraft Damage Detection Dataset](https://universe.roboflow.com/youssef-donia-fhktl/aircraft-damage-detection-1j9qk)
- **License**: CC BY 4.0
- **Classes**: `dent`, `crack`
- **Download**: Automatically handled in the notebook via URL

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

> ⚠️ PyTorch (CPU version) is installed separately:
```bash
pip install torch==2.2.0+cpu torchvision==0.17.0+cpu torchaudio==2.2.0+cpu \
    --index-url https://download.pytorch.org/whl/cpu
```

### 3. Run the notebook
```bash
jupyter notebook Final_Project_Classification_and_Captioning.ipynb
```

---

## 📊 Project Workflow

### Part 1 — Classification
1. Dataset Preparation (auto-download & extract)
2. Data Preprocessing with `ImageDataGenerator`
3. Model Definition (VGG16 + custom Dense layers)
4. Model Training
5. Visualizing Training Results (accuracy/loss curves)
6. Model Evaluation
7. Visualizing Predictions

### Part 2 — Captioning & Summarization
1. Loading BLIP Model (`BlipProcessor` + `BlipForConditionalGeneration`)
2. Generating Captions and Summaries for damage images

---

## 🛠️ Tech Stack

- Python 3.12
- TensorFlow / Keras
- PyTorch
- Hugging Face Transformers
- Pillow
- Matplotlib
- NumPy
- Pandas

---

## 📄 License

This project uses the aircraft dataset under the **CC BY 4.0** license.  
Original dataset credit: [Roboflow](https://roboflow.com)
