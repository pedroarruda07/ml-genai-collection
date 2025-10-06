The thesis explores **sign language translation using Vision-Language Models** (specifically **Qwen2.5-VL**), emphasizing efficient architectures and fine-tuning.

Below is a brief summary of the different notebooks exposed in this repository.

### 🧠 Main Focus Areas

* **Data preprocessing and augmentation** of sign language videos
* **Bias and variance analysis** across datasets
* **Offline embedding generation** to reduce fine-tuning costs
* **Model adaptation** for vision-language inputs

### 📘 Notebooks Overview

| Notebook                                                                                                          | Description                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [`da-labels.ipynb`](da-labels.ipynb)                                                                       | Label-level exploratory data analysis (EDA) for the How2Sign dataset with different plot visualizations.                                                        |
| [`da-videos.ipynb`](da-videos.ipynb)                                                                       | Video-level exploratory data analysis (EDA) for the How2Sign dataset with different plot visualizations.                                                   |
| [`biases-videos.ipynb`](biases-videos.ipynb)                                                               | Complementary EDA on skin-tone biases in the How2Sign dataset.                                                    |
| [`videos-processing.ipynb`](videos-processing.ipynb)                                                       | Preprocessing and Augmentation pipeline designed based on the EDAs (e.g. FPS and Resolution normalization, background removal, brightness augmentations, dead-segments removal, etc).                                                  |
| [`offline_embeds/extract_video_embeds.ipynb`](offline_embeds/extract_offline_embeddings.ipynb)       | Extraction of offline embeddings for video inputs to optimize fine-tuning.                                              |
| [`offline_embeds/fine-tuning-offline-embeds.ipynb`](offline_embeds/fine-tuning-offline-embeds.ipynb) | Modification of Qwen2.5-VL architecture to support pre-computed embeddings while fine-tuning with LoRA, achieving ~40% training cost reduction. |