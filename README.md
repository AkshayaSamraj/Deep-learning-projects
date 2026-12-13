# Deep Learning Projects

This repository contains Jupyter notebooks for ANN, CNN, computer vision, and applied AI projects.

## Notebooks

- `human_emotion_detection_cnn.ipynb` — human emotion detection using a CNN.
- `fashion_mnist_ann.ipynb` — ANN classification on Fashion-MNIST.
- `cnn_project.ipynb` — CNN project (provided notebook).
- `lablens_ai.ipynb` — LabLens.AI project.
- `face_mask_detection_cnn.ipynb` — face-mask classification and webcam inference using CNN + OpenCV.
- `face_detection_ssd.ipynb` — face detection using OpenCV's SSD detector.

## Getting started

1. Clone this repository.
2. Create and activate a Python environment.
3. Install the packages required by the notebook you want to run (commonly TensorFlow/Keras, NumPy, Matplotlib, OpenCV, scikit-learn, and pandas).
4. Open the notebook in Jupyter or Google Colab.
5. Update dataset paths to match your local dataset folders before running.

## Notes

- The supplied `CNN .ipynb` and `CNN (1).ipynb` files were byte-identical; only one copy is included.
- `ANN FASION DATASET.pdf` is an exported copy of the Fashion-MNIST ANN work, so the supplied `ANN.ipynb` is retained as the editable notebook instead of adding a duplicate.
- Dataset files and trained model weights were not included in the uploads; provide them separately if a notebook requires them.
- The two face-detection PDFs were exported notebook printouts. Their extracted text is preserved in valid `.ipynb` containers as reference material; they are not fully reconstructed executable code-cell notebooks. Review and separate code from output before running.

## Libraries used in Human Emotion Detection using CNN

The `human_emotion_detection_cnn.ipynb` notebook imports and uses:

- **NumPy (`numpy`)** — converting pixel strings into arrays, reshaping images, normalization, and prediction operations.
- **Pandas (`pandas`)** — loading and inspecting the FER2013 CSV dataset.
- **Matplotlib (`matplotlib.pyplot`)** — displaying facial images, training/validation curves, and the confusion matrix.
- **TensorFlow / Keras (`tensorflow`)** — building, compiling, training, evaluating, and saving the CNN model; includes Keras layers, image utilities, callbacks, and model APIs.
- **OpenCV (`opencv-python`, imported as `cv2`)** — reading images, drawing prediction labels, and converting image color channels.
- **scikit-learn (`sklearn`)** — train/test splitting and classification evaluation with a classification report and confusion matrix.
- **Python standard library (`os`)** — file and folder path handling and directory listing.

### Install dependencies

```bash
pip install numpy pandas matplotlib tensorflow opencv-python scikit-learn
```

The notebook also expects the FER2013 dataset file (`fer2013.csv`). Update the dataset folder path in the notebook to the location on your computer before running it. The notebook uses Python's built-in `os` module, so it does not need a separate installation.
