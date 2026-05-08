# Image Retrieval Using Image Captioning

Legacy Research Project (2021)

This repository contains a research-oriented deep learning project developed in 2021 for semantic image retrieval using image captioning techniques. The project explores multimodal learning by combining computer vision and natural language processing for retrieving semantically similar images.

The system generates captions from images using CNN-LSTM based encoder-decoder architectures and performs image retrieval using caption similarity matching.

---

## Project Overview

Traditional image retrieval systems mainly rely on metadata or low-level visual features. This project attempts to improve retrieval quality by generating semantic captions from images and using those captions for similarity-based retrieval.

The system supports:

* Image-to-image retrieval
* Natural language-to-image retrieval
* Caption-based semantic similarity matching

The project was trained and evaluated using the MSCOCO 2014 dataset.

---

## Architecture

The project uses an encoder-decoder architecture:

### Encoder

* ResNet101
* ResNet152

Used for extracting visual features from images.

### Decoder

* LSTM (Long Short-Term Memory)

Used for generating captions from extracted image features.

### Retrieval

Generated captions are compared using Jaccard similarity to retrieve semantically similar images.

---

## Models Experimented

Multiple model configurations were tested:

| Model   | Encoder   | Decoder                   |
| ------- | --------- | ------------------------- |
| Model 1 | ResNet152 | Single-layer LSTM         |
| Model 2 | ResNet101 | Single-layer LSTM         |
| Model 3 | ResNet152 | Reduced hidden dimensions |
| Model 4 | ResNet101 | Double-layer LSTM         |
| Model 5 | ResNet101 | GloVe embeddings          |

---

## Dataset

* MSCOCO 2014 Dataset
* Google scraped image dataset

Due to GitHub storage limitations, large datasets are not included in this repository.

Download COCO dataset:
https://cocodataset.org/

---

## Repository Contents

This repository currently contains:

* Trained model artifacts
* Vocabulary and annotation files
* Research paper/report
* Experimental assets related to the project

The original full training pipeline and preprocessing scripts are not fully preserved in this archive.

---

## Research Paper

The project paper is included in this repository:

`IEEE_ImageRetrieval.pdf`

---

## Technologies Used

* Python
* Deep Learning
* CNN
* LSTM
* ResNet101 / ResNet152
* Image Captioning
* Semantic Image Retrieval
* Jaccard Similarity
* ElasticSearch

---

## Note

This project was originally developed in 2021 before the widespread adoption of transformer-based multimodal models such as CLIP, BLIP, Florence, and other modern vision-language foundation models.

Although modern transformer architectures significantly outperform traditional CNN-LSTM pipelines today, this project reflects foundational work in:

* multimodal learning
* semantic retrieval
* image captioning systems
* cross-modal representation learning

---

## Future Improvements

Potential future improvements include:

* Transformer-based image captioning
* CLIP-based retrieval systems
* Cross-attention architectures
* Vector embedding similarity search
* FAISS integration
* Vision-language foundation models

