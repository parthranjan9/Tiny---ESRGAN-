# Tiny---ESRGAN-
This project uses a "tiny ESRGAN," which is a small artificial intelligence model, to perform super-resolution on medical images.  Specifically, it takes low-resolution images from the "Chest X-Ray (Pneumonia)" dataset and trains a model to enlarge them, creating high-resolution versions of the scans.

# Tiny ESRGAN for Chest X-Ray Images

This project uses a lightweight ESRGAN model to upscale low-resolution chest X-ray images. The code is based on the Kaggle notebook: [link to your notebook].

## Setup

1.  Clone this repository:
    ```bash
    git clone [https://github.com/YourUsername/chest-xray-esrgan.git](https://github.com/YourUsername/chest-xray-esrgan.git)
    cd chest-xray-esrgan
    ```

2.  Install the required Python libraries:
    ```bash
    pip install -r requirements.txt
    ```

## Data

This project uses the **Chest X-Ray Images (Pneumonia)** dataset from Kaggle.

**You must download the data separately.** It is not included in this repository.

1.  Download the dataset from:
    [https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)

2.  Unzip the file. You will need to modify the file paths in the notebook (e.g., `SRC_TRAIN = '...'`) to point to wherever you saved the `train`, `test`, and `val` folders.

## Usage

Once the data is downloaded and the paths are correct, you can run the `tiny-Esrgan code.ipynb` notebook.