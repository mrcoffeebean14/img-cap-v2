# Image Captioning Model (v2)

This repository contains a Deep Learning-based image captioning project. Using an Encoder-Decoder architecture, the model learns to generate descriptive captions for images. It has been trained on the [Flickr30k dataset](https://www.kaggle.com/datasets/adityajn105/flickr30k).

## 🚀 Features
- **Encoder-Decoder Architecture:** Extracts image features and sequentially generates word tokens for captions.
- **Custom Training Pipeline:** End-to-end implementation including data exploration, text preprocessing, model building, and training.
- **Pre-trained Inference:** Re-use the trained model (`img-cap-v2.keras`) and vectorizer (`vectorizer_v2.pkl`) to generate captions for new images instantly.
- **Efficient Loading:** Extracted image features are saved offline to speed up model training and evaluation.

## 📁 Repository Structure
- **`model_train.ipynb`**: Complete Jupyter Notebook for training the model from scratch. It covers data prep, feature extraction, model building (Encoder + Decoder), and training.
- **`img_cap_v2_implementation.ipynb`**: Inference notebook. Contains the specific code necessary to load the trained model and pass a new image to obtain a generated caption.
- **`models/`**: Directory where the exported model weights (`img-cap-v2.keras`, `img_feat_extractor.keras`) and text vectorization layers (`vectorizer_v2.pkl`) are stored.
- **`model_features/`**: Contains pre-extracted dictionaries and feature mappings saved as `.npy` arrays for fast data loading (`captions_dict_v2.npy`, `imagefeatures_v2.npy`, `imagefilenames_v2.npy`, `img_features_dict_v2.npy`).
- **`images/`**: Contains sample images used to test the model.
- **`requirements.txt`**: List of Python library dependencies.
- **`image-cap-ppt.pdf/pptx`**: Project presentation covering architecture and methodology.

## 🛠️ Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <your-repo-link>
   cd img-cap-v2
   ```

2. **Install the dependencies:**
   Make sure you have Python installed. Then, configure your virtual environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *Required packages include: TensorFlow, NumPy, Pandas, and OpenCV (`cv2`).*

3. **(Optional) Training the Model:**
   If you wish to train the model from scratch, you will need to download the full [Flickr30k dataset from Kaggle](https://www.kaggle.com/datasets/adityajn105/flickr30k). Execute the cells in `model_train.ipynb`.

4. **Generating Captions (Inference):**
   To test the pre-trained model:
   - Ensure you have the `models/` directory intact.
   - Execute the `img_cap_v2_implementation.ipynb` notebook.
   - Point the model to an image of your choice to see its generated caption!

## 📜 Acknowledgements
- [Flickr30k Dataset (Kaggle)](https://www.kaggle.com/datasets/adityajn105/flickr30k)
- Papers on Encoder-Decoder models for Image Captioning referenced heavily during model building.
