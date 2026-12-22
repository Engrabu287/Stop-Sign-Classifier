# Stop Sign Classifier

A binary image-classification project built with **PyTorch** and **Torchvision**. It uses transfer learning with a pretrained **ResNet-18** model to classify an image as either `stop` or `not_stop`.

> Educational prototype: this project is not validated or safe for use in a real autonomous vehicle or other safety-critical system.

## Project goals

- Prepare and inspect a labelled image dataset.
- Resize, tensor-convert, and normalize images using ImageNet statistics.
- Split the images into training and validation sets (90% / 10% per class).
- Fine-tune a ResNet-18 classification head using transfer learning.
- Track training loss and validation accuracy.
- Run inference on a separate image.

## Model and approach

The notebook loads a pretrained ResNet-18 network, freezes its existing feature-extraction parameters, and replaces the final fully connected layer with a two-class output layer. The model is trained using cross-entropy loss and SGD with momentum. A cyclical learning-rate scheduler is enabled in the notebook.

## Results

The saved notebook output recorded the following validation accuracies during a 10-epoch run:

| Epoch | Validation accuracy |
|---:|---:|
| 1 | 89.74% |
| 2 | 76.92% |
| 3 | 89.74% |
| 4 | 92.31% |
| 5 | 92.31% |
| 6 | 94.87% |
| 7 | 92.31% |
| 8 | 94.87% |
| 9 | 94.87% |
| 10 | 94.87% |

The highest recorded validation accuracy was **94.87%**. The notebook's inference example classified `not-stop-1.jpeg` as `not_stop`.

These are results recorded in the submitted notebook run, not an independent reproduction or guarantee of performance. The validation set is relatively small, so accuracy may vary with a different split or dataset.

## Repository structure

```text
stop-sign-classifier/
├── notebooks/
│   └── stop_sign_classifier.ipynb
├── results/
│   └── README.md
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/stop-sign-classifier.git
cd stop-sign-classifier
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter lab
```

Open `notebooks/stop_sign_classifier.ipynb` and run the cells from top to bottom. The notebook downloads the course dataset archive and extracts it locally before preparing the training and validation folders. An internet connection is therefore required for the initial dataset download and pretrained ResNet-18 weights.

The notebook was originally developed in an IBM Skills Network course environment. Its dataset download URL is defined in the notebook; if that hosted dataset becomes unavailable, provide a compatible dataset and update the source path and annotation format accordingly.

## Generated files

Running the notebook creates local dataset folders and saves trained weights as `model.pt`. These generated files are intentionally excluded from Git by `.gitignore`; do not commit the full dataset. If you want to publish trained weights later, check the file size and use Git LFS or a model-hosting service if appropriate.

## Limitations and future work

- Evaluate on a larger, independently collected test set.
- Test robustness under different lighting, weather, distance, and camera angles.
- Add confusion matrix, precision, recall, and F1-score.
- Record exact dependency versions and compare repeated runs with a fixed random seed.
- Consider a dedicated inference script and a small demo interface.

## Author

**Abubakar Isah**  
Cybersecurity student exploring machine learning and computer vision.

## Acknowledgement

This notebook is based on the IBM Skills Network / Skills Network image-classification final-project learning material. The implementation and exercise responses were completed and adapted as a learning project.
