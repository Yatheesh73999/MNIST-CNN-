# MNIST Digit Classification

A compact TensorFlow/Keras example that classifies handwritten digits from the MNIST dataset using a dense neural network.

## Project files

- `mnist-digit-classification.ipynb` — loads and normalizes MNIST, builds and trains the model, evaluates it, and produces class probabilities.
- `requirements.txt` — TensorFlow dependency.

The notebook uses `tf.keras.datasets.mnist`, which downloads the MNIST data to the local Keras cache the first time it runs. The dataset files are not duplicated in this repository.

## Run locally

```powershell
python -m pip install -r requirements.txt
python -m pip install notebook
jupyter notebook
```

Open `mnist-digit-classification.ipynb` and run the cells in order. The model trains for five epochs by default.

## Technologies

Python, TensorFlow, Keras, and Jupyter Notebook.

## Model

Despite the repository name, the current notebook uses `Flatten`, `Dense`, and `Dropout` layers. It is a dense neural network (MLP), not a convolutional neural network (CNN).
