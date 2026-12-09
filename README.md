<div align="center">

# 🖼️ 📝 Image & Text Classification with Keras

**Image and text classification from simple to expert level: pretrained models, custom networks and fine-tuned transformers**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

</div>

---

## 📊 At a glance

| Task | Best model | Result |
|---|---|---|
| 🖼️ Image classification (CIFAR-10) | Pretrained ResNet-50 | **87.7%** validation accuracy |
| 📝 Text classification (AG News) | Fine-tuned DistilBERT | **91.1%** test accuracy |
| 🐾 Image segmentation (Oxford-IIIT Pets) | U-Net | **80.7%** pixel accuracy |
| 🤖 No-code models | Teachable Machine | Image, audio and pose classifiers |

All results are the final numbers printed in each notebook.

---

## 🖼️ Image classification

Folder: [`image-classification`](image-classification) · 🎥 [Video walkthrough](https://youtu.be/Foo4fYi7w9w)

| Level | Notebook | Dataset | Model | Result | Colab |
|---|---|---|---|---|---|
| 🟢 Easy | [Simple Image Classification](image-classification/01_Simple_Image_classification_.ipynb) | CIFAR-10 | Pretrained **ResNet-50** from Keras Hub, fine-tuned | 87.7% val. accuracy | [Open](https://colab.research.google.com/drive/1xhIdKUH0QUIv8svBZdIHvtO82mNvX0Xg?usp=sharing) |
| 🔴 Advanced | [Custom CNN](image-classification/03_Advance_image_Classification.ipynb) | CIFAR-10 | CNN built from scratch with batch normalization and dropout | 74.3% test accuracy | [Open](https://colab.research.google.com/drive/1auQi-yOfSVwu7o0kMbezOb6y4YUm3KUB?usp=sharing) |
| 🔵 Expert | [Transfer learning on flowers](image-classification/04_Expert_Image_Classification.ipynb) | TF Flowers (5 species) | **MobileNetV2** transfer learning | 44.2% val. accuracy | [Open](https://colab.research.google.com/drive/173Qj8b5ywnxmZTyZmnauCif6haqEIuea?usp=sharing) |

> Comparing the first two shows the value of transfer learning: the pretrained ResNet-50 beats the CNN trained from scratch by about 13 points on the same dataset.

## 📝 Text classification

Folder: [`text-classification`](text-classification) · 🎥 [Video walkthrough](https://youtu.be/zXSa2M1pnGM)

| Level | Notebook | Dataset | Model | Result | Colab |
|---|---|---|---|---|---|
| 🟢 Easy | [Simple LSTM](text-classification/01_Simple_Text_classification_.ipynb) | IMDB reviews | LSTM | 51.7% val. accuracy | [Open](https://colab.research.google.com/drive/1pTvs9Z_MdUB7lZdD--2VoTpq8DQdgKBA?usp=sharing) |
| 🟡 Intermediate | [DistilBERT fine-tuning](text-classification/02_Intermediate_Text_Classification.ipynb) | AG News (4 topics) | **DistilBERT** | **91.1%** test accuracy | [Open](https://colab.research.google.com/drive/19XgtrMIBuGVikxUN8hdXDYzHEIA2G-CQ?usp=sharing) |
| 🔴 Advanced | [RoBERTa](text-classification/03_Advance_Text_Classification.ipynb) | IMDB reviews | **RoBERTa-base** encoder with a classification head | Test loss 0.32 | [Open](https://colab.research.google.com/drive/1lZIuyP740MhYoAI517lP3vl9APxlV4eR?usp=sharing) |
| 🔵 Expert | [Bidirectional LSTM](text-classification/04_Expert_Text_Classification.ipynb) | IMDB reviews | `TextVectorization` + embedding + **bidirectional LSTM** | 85.7% test accuracy | [Open](https://colab.research.google.com/drive/14jqAY6g5GF9QTATecPhAuUSOJMZ8JSUP?usp=sharing) |

> The simple LSTM stays near 50% after 3 epochs, which shows it hasn't learned yet. The bidirectional LSTM with built-in text vectorization reaches 85.7% on the same IMDB task.

## 🐾 Image segmentation

Folder: [`image-segmentation`](image-segmentation)

| Notebook | Dataset | Model | Result | Colab |
|---|---|---|---|---|
| [U-Net segmentation](image-segmentation/02_Intermediate_Image_Segmentation.ipynb) | Oxford-IIIT Pets | **U-Net** | 80.7% pixel accuracy | [Open](https://colab.research.google.com/drive/1Z3-NraFy_VVIm8YL8sNzk7UEhz0DaOt8?usp=sharing) |

Segmentation labels every pixel of an image (pet, border or background) instead of giving one label for the whole image.

## 🤖 Teachable Machine models

Folder: [`teachable-machine`](teachable-machine) · 🎥 [Video walkthrough](https://youtu.be/teC6Mwm7MbE)

Three classifiers trained with Google's no-code [Teachable Machine](https://teachablemachine.withgoogle.com/), exported as TensorFlow.js models (`model.json`, `weights.bin`, `metadata.json`).

| Model | Classes | Try it |
|---|---|---|
| [🖼️ Image](teachable-machine/image-cat-vs-dog) | Cat, Dog | [Open model](https://teachablemachine.withgoogle.com/models/Cv-DzmIcB/) |
| [🔊 Audio](teachable-machine/audio-clap-snap) | Clap, Snap, Background noise | [Open model](https://teachablemachine.withgoogle.com/models/pfSNQ9Q1D/) |
| [🧘 Pose](teachable-machine/pose-yoga) | Tree, Plank, Warrior pose | [Open model](https://teachablemachine.withgoogle.com/models/MjL6sdnAD/) |

---

## 🚀 Running the notebooks

Open any notebook in Google Colab and choose a GPU runtime (**Runtime → Change runtime type**). Datasets download automatically from TensorFlow Datasets or Hugging Face.

<div align="center">
<sub>Built as part of CMPE 258 (Deep Learning) · MS Software Engineering · San José State University · Spring 2025</sub>
</div>
