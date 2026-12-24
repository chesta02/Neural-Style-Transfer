Neural Style Transfer using Adaptive Instance Normalization (AdaIN)

A deep learning project that transforms the visual style of an image while preserving its original content using Adaptive Instance Normalization (AdaIN) and a pretrained VGG-19 encoder.

The project explores neural style transfer through feature extraction, activation visualization, and image stylization. It also includes a Flask-based web application for applying artistic styles to uploaded images.

Features

Neural Style Transfer using AdaIN.

Content and style feature extraction using a pretrained VGG encoder.

Custom-trained decoder for image reconstruction.

Image stylization at 512 × 512 resolution.

Flask web interface for uploading content and style images.

Feature activation visualization using Matplotlib.

Support for Apple Silicon (MPS) and CPU.

Project Architecture

The project uses the following architecture:

VGG Encoder: Extracts hierarchical features from content and style images.

Adaptive Instance Normalization: Aligns the channel-wise mean and variance of content features with style features.

Decoder: Reconstructs the stylized image from the normalized feature representation.

How AdaIN Works

AdaIN transfers the statistical properties of a style image to the content image.

[
AdaIN(x,y)=\sigma(y)\left(\frac{x-\mu(x)}{\sigma(x)}\right)+\mu(y)
]

Where:

(x) represents content features.

(y) represents style features.

(\mu) represents channel-wise mean.

(\sigma) represents channel-wise standard deviation.

Project Structure

ai-nst-project/
│
├── .github/
│
├── code.ipynb
│
└── NST_CODE/
    ├── app.py
    ├── train.py
    ├── vgg_normalised.pth
    │
    ├── utils/
    │   ├── models.py
    │   └── utils.py
    │
    ├── templates/
    │   └── index.html
    │
    ├── content_data/
    ├── style_data/
    │
    ├── experiments/
    │   └── Big_Data_512_w5/
    │       └── best_decoder.pth
    │
    └── requirements.txt

The structure above represents the intended project layout. Add or adjust files according to the actual repository contents.

Technologies Used

Python

PyTorch

Torchvision

NumPy

Pillow (PIL)

Matplotlib

Flask

HTML

CSS

JavaScript

Jupyter Notebook

Installation and Setup

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL
cd ai-nst-project

2. Create a Conda Environment

conda create -n mhai python=3.13
conda activate mhai

3. Install Dependencies

cd NST_CODE
pip install -r requirements.txt

4. Prepare Model Weights

Ensure the following pretrained and trained model weights are available:

vgg_normalised.pth

experiments/Big_Data_512_w5/best_decoder.pth

These files are required to initialize the encoder and decoder.

5. Run the Flask Application

python app.py

Open your browser and visit:

http://127.0.0.1:5001

Jupyter Notebook

The code.ipynb notebook explores the internal working of Neural Style Transfer.

It includes:

Loading content and style images.

Extracting VGG feature representations.

Visualizing intermediate activation maps.

Comparing feature activations across original and stylized images.

Hardware Support

The project automatically selects the available computation device:

Apple Silicon GPU using MPS.

CPU fallback.

Future Improvements

Deploy the application for public access.

Improve stylization quality and reconstruction speed.

Support additional artistic styles.

Optimize model inference.

Enhance the user interface and user experience.