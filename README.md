# ML & GenAI Collection

This repository gathers a selection of my **Machine Learning (ML)** and **Generative AI (GenAI)** experiments, prototypes, and research notebooks.
It includes both independent exploratory projects and part of my **Master’s thesis work**. Specifically, the part focusing on **efficient fine-tuning of Vision–Language Models (VLMs)** for sign language translation using **offline embeddings**.

All notebooks were developed as part of my continuous learning and research in **ML** and **GenAI**.

---

## 🛠 Technical Stack

<div align="left">
  <img src="https://skillicons.dev/icons?i=py" height="40" alt="python logo"/>
  <img width="15"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg" height="40" alt="jupyter logo"/>
  <img width="15"/>
  <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" height="40" alt="huggingface logo" style="border-radius:10px;  "/>
  <img width="15"/>
  <img src="https://skillicons.dev/icons?i=pytorch" height="40" alt="pytorch logo"/>
  <img width="15"/>
  <img src="https://skillicons.dev/icons?i=tensorflow" height="40" alt="tensorflow logo"/>
  <img width="15"/>
  <img src="https://skillicons.dev/icons?i=gcp" height="40" alt="gcp logo"/>
</div>

---

## 🧩 Repository Overview

Below is a summary of the notebooks included in this collection. Each entry highlights its goal, the core techniques used, and a space to showcase a representative output.

---

### 🧠 **classification-image-trains.ipynb**

This notebook demonstrates a machine learning pipeline for classifying images of trains as 'Empty', 'HalfFull', 'Full' and 'Overloaded' using **TensorFlow** and **Keras**.
It showcases the design and training of fully connected neural networks with activation functions such as **ReLU** and **Sigmoid**.


#### 🧩 Key Concepts

* Neural network design and activation experimentation
* Model evaluation and visualization
* Basic image classification workflow

#### 🖼️ Example Output

| Model Accuracy Plot                                           | Sample Prediction                                       |
| ------------------------------------------------------------- | ------------------------------------------------------- |
| **Train Accuracy:** 0.9942 <br>**Validation Accuracy:** 0.9176 | ![Prediction](assets/train_output.png) <br>**Predicted:** HalfFull |

---

### 🧾 **gemini-text-anonymization.ipynb**

This notebook explores the use of **Google’s Gemini** model for automatic **text anonymization**.
It demonstrates how **Generative AI** can be used to remove **personally identifiable information** from text while maintaining everything else the same.
The goal was to evaluate **prompt engineering** and **LLMs** as tools for privacy-preserving applications.

#### 🧩 Key Concepts

* Prompt-based anonymization strategies
* Large Language Model output control

#### 🧾 Example Output

| Input                                                                | Anonymized Output                                                                |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| “Email: ana.maria​@hotmail.com <br>Número da Segurança Social: 12345678 <br> Histórico Médico: A paciente Ana Maria, mulher caucasiana de 47 anos, compareceu à consulta relatando dores abdominais intensas.” | “Email: * <br>Número da Segurança Social: * <br> Histórico Médico: A paciente * *, mulher caucasiana de * anos, compareceu à consulta relatando dores abdominais intensas.” |

---

### 🧮 **genai-evaluation-toolkit.ipynb**

An early prototype of a Generative AI Evaluation Toolkit, designed to automatically **assess and compare prompts and Generative AI models**. The toolkit allows users to define structured evaluation tasks via configuration files, enabling flexible and robust benchmarking of LLMs across diverse tasks.

The toolkit supports both single-model and multi-model evaluation flows, complete with built-in metric scoring, pass/fail criteria, and rubric-based comparisons using LLMs themselves (**LLM-as-a-Judge**). This prototype later led to the integration of an evaluation framework @ NOS Inovação.

(It was also used to participate in Google's [`Gen AI Intensive Course Capstone Project`](https://www.kaggle.com/competitions/gen-ai-intensive-course-capstone-2025q1) and is therefore very well documented 😆)

#### 🧩 Key Concepts

* GenAI evaluation and LLM-as-a-Judge
* Automated prompt-response comparison
* Metric prototyping for model benchmarking

#### 🧾 Example Output

| Prompt                  |  Eval Type                        | Criteria       | Model A Output                                     | Model B Output                                        | LLM Judgment                                               |
| ------------------------------ | ----------------------------------- | -------------- | -------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| “Write a short story about a robot discovering music.” | Pairwise Evaluation | Creativity | “The robot hummed a melody of curiosity and code...” | “The robot built a flute to play its own heartbeats...” | **Model B** - more imaginative and emotionally expressive. |


---

### ✋ **sign_language-feature_extraction-ml_models.ipynb**

This notebook explores the effectiveness of both **"classical" ML and deep learning approaches** for detecting the word “hi” in sign language videos.
It extracts visual features such as **motion energy**, **optical flow**, **mean pixel values**, and **pixel standard deviation** from video clips.
These features are then used to train and evaluate models like **Logistic Regression** and **Random Forest**, providing interpretable insights into which features contribute most to recognition.

To further improve results, the experiment extends into **hyperparameter optimization** (particularly for the Random Forest model) and later explores **Convolutional Neural Networks (CNNs) and Autoencoders** for automatic feature learning and dimensionality reduction.

This experiment served as a sandbox for refining my understanding of both feature extraction and model behaviors. Sign language videos were used at the time because of the broader context of my Master's Thesis.

#### 🧩 Key Concepts

* Feature Extraction
* Classical ML models (Logistic Regression, Random Forest, etc)
* Hyperparameter search and optimization
* CNN and Autoencoder exploration for learned representations
* Model interpretability and evaluation on video-based gestures

#### 🖼️ Example Output
For more results, feature visualizations and plots (t-sne, pairplot, etc) head over to the notebook itself.
| Feature Visualization (Motion-Energy Image)| Motion Features Pairplot |
| ---------------------- | ------------------------ |
| <img src="assets/motion_energy.png" alt="Motion Energy Map" width="300"/> | <img src="assets/pairplot.png" alt="Motion Features Pairplot" width="300"/> |

---

### 🎓 Thesis Section: Sign Language Translation

Located in [`/thesis`](thesis/), this folder includes some of the notebooks used during my **Master’s Thesis** in **Computer Science and Engineering** (completed at NOVA School of Science and Technology in 2025).

Read the directory's [`README`](thesis/README.md) for a summary of those notebooks.

---






