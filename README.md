# Image Classification using CNN ✅

A small project that demonstrates training and inference of a Convolutional Neural Network (CNN) on the Fashion MNIST dataset.

- Interactive demo: `interface.py` (Streamlit)
- Training / exploration: `CNN.ipynb` (Jupyter Notebook)
- Pretrained model: `trained_fashion_mnist_model.keras`
- Example/test images: `test_images/`

---

## Features ✨
- Simple CNN for Fashion MNIST (10 classes)
- Streamlit-based web UI for quick inference (`interface.py`)
- Notebook for training, evaluation and visualizations (`CNN.ipynb`)
- Pre-trained model included so you can run predictions immediately

---

## Quick start (Windows) 🔧
1. Create a virtual environment (recommended):

   python -m venv .venv
   .\.venv\Scripts\activate

2. Install dependencies:

   pip install -r requirements.txt

3. Start the Streamlit web UI (makes predictions using `trained_fashion_mnist_model.keras`):

   streamlit run interface.py

4. Open `CNN.ipynb` in Jupyter / VS Code to inspect or retrain the model.

---

## Usage — Streamlit interface 🖼️
- Open the app with `streamlit run interface.py`.
- Upload an image (jpg, jpeg, png). The app:
  - Resizes to 28×28, converts to grayscale
  - Normalizes and runs the model
  - Shows predicted class (e.g. `Sneaker`, `T-shirt/top`)

Tips:
- Use simple photos of single garments on a plain background for best results.
- See `test_images/` for sample inputs.

---

## Reproduce / Retrain (Notebook) 📓
- Open `CNN.ipynb` to find cells for data loading, model definition (CNN), training, and evaluation.
- Run cells in order to retrain the model from scratch or to modify architecture/hyperparameters.
- After training, save a Keras model via `model.save('trained_fashion_mnist_model.keras')` and re-run the Streamlit app to use the new model.

---

## Model information 📊
- Dataset: Fashion MNIST (10 classes)
- Input size: 28×28 grayscale
- Output: 10-class softmax
- Inference preprocessing: resize to 28×28, convert to grayscale, scale to [0,1]
- Class labels (index → label):
  0: `T-shirt/top`, 1: `Trouser`, 2: `Pullover`, 3: `Dress`, 4: `Coat`, 5: `Sandal`, 6: `Shirt`, 7: `Sneaker`, 8: `Bag`, 9: `Ankle boot`

---

## Project structure 📁
- `CNN.ipynb` — notebook (training, evaluation, plots)
- `interface.py` — Streamlit app for inference
- `trained_fashion_mnist_model.keras` — pretrained Keras model
- `test_images/` — example images to try
- `requirements.txt` — Python dependencies

---

## Dependencies
Install everything with:

pip install -r requirements.txt

(Primary packages used: `tensorflow`, `streamlit`, `Pillow`, `numpy`, `opencv-python` — full list in `requirements.txt`.)

---

## How to add your own images ✅
1. Place your image file in the `test_images/` folder (or upload it in the Streamlit UI).
2. Ensure the image clearly shows a single clothing item on a plain background for best accuracy.
3. Run `streamlit run interface.py` and upload the file.

---

## Troubleshooting & notes ⚠️
- If Streamlit cannot find the model, verify `trained_fashion_mnist_model.keras` is in the same folder as `interface.py`.
- For GPU training, ensure TensorFlow is installed with GPU support and CUDA/cuDNN compatible versions are present.

---

## License & Acknowledgements
- Small demo project — adapt freely for learning and experimentation.
- Dataset: Fashion MNIST (Zalando Research)

---

If you want, I can: add a requirements subset for production, create a small demo GIF, or add CLI inference — tell me which next. 💡