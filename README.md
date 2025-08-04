# MexiVert: Smart Urban Farming with AI 🌱🤖

*A Multiclass Plant Classification Academic Project*

---

## Table of Contents

- [About the Project](#about-the-project)
- [Project Context](#project-context) 
- [Vision & Mission](#vision--mission)
- [Problem Statement](#problem-statement)
- [The MexiVert Solution](#the-mexivert-solution)
- [Project Objectives](#project-objectives)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage Examples](#usage-examples)
- [Results & Business Impact](#results--business-impact)
- [Roadmap](#roadmap)
- [References](#references)
- [License](#license)

---

<a id="#about-the-project"></a>
## About the Project 

**MexiVert** is an academic project developed at Universidad de Monterrey as a prototype for a scalable, AI-powered vertical farming platform. The focus is on building a deep learning pipeline capable of multiclass classification of plant species and health status using image data. The project demonstrates how actionable AI insights can empower sustainable urban agriculture, optimize plant care, and improve access to fresh food.

---

<a id="#project-context"></a>
## Project Context 

This repository was created as part of an undergraduate engineering course in Artificial Intelligence. While the project is academic, it is designed with a professional, open-source mindset, aiming to showcase modern practices in machine learning, computer vision, and reproducible data science.

---

## Vision & Mission 

**Vision:**  
To lead the global transformation of urban agriculture through smart, automated, and scalable vertical farming—empowering cities to achieve food self-sufficiency, environmental sustainability, and healthier communities.

**Mission:**  
To deliver innovative, AI-powered vertical farming solutions that maximize space, minimize resource use, and make fresh, healthy food accessible to everyone in urban environments.

---

<a id="#problem-statement"></a>
## Problem Statement 

Urban environments face shrinking green spaces, food insecurity, and a disconnect from nature. Most cities depend on imported produce, which increases the carbon footprint and reduces freshness. Traditional gardening is hard to scale in cities and requires expertise and time.

---

<a id="#the-mexivert-solution"></a>
## The MexiVert Solution 

- **Automated vertical gardens:** Modular, IoT-ready systems for buildings and homes.
- **AI-powered plant care:** Computer vision models to classify plant species and diagnose health status.
- **Data-driven recommendations:** Personalized care suggestions and analytics for users.
- **User-friendly deployment:** Easy setup, remote monitoring, minimal effort for maintenance.

---

<a id="#project-objectives"></a>
## Project Objectives 

- Develop a deep learning model for multiclass classification of plant species and health status using images.
- Build a reproducible data science pipeline: data cleaning, preprocessing, modeling, and evaluation.
- Provide actionable analysis based on classification results (e.g., care recommendations, disease trends).
- Lay the foundation for future IoT integration and business analytics.

---

<a id="#tech-stack"></a>
## Tech Stack 

- **Programming:** Python 3.x
- **Machine Learning:** TensorFlow, Keras, Scikit-learn
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Streamlit (demo app)
- **Deployment (optional):** Docker
- **Documentation:** Jupyter Notebooks, Markdown

---

<a id="#dataset"></a>
## Dataset 

- **Name:** PlantVillage Dataset ([Kaggle link](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset))
- **Description:** Contains 50,000+ labeled images of plant leaves (multiple species, healthy and diseased).
- **License:** For academic/non-commercial use.

---

<a id="#project-structure"></a>
## Project Structure  

```bash
mexivert/
│
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_basic_modeling.ipynb
│   ├── 04_advanced_modeling.ipynb
│   └── 05_evaluation_and_visualization.ipynb
│
├── src/
│   ├── data_utils.py
│   ├── model.py
│   ├── train.py
│   ├── predict.py
│   └── business.py
│
├── streamlit_app/
│   └── app.py
│
├── images/
│   └── examples/
│
└── docs/
    ├── business_presentation.pdf
    ├── technical_report.pdf
    └── references.txt
```

---

<a id="#getting-started"></a>
## Getting Started 

### Clone the repository
```bash
git clone https://github.com/your-username/mexivert.git
cd mexivert
```

### Create and activate a virtual environment (recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Install dependencies
```bash
pip install -r requirements.txt
```

### Download and place the dataset
* Download from Kaggle PlantVillage
* Unzip the contents in:
```bash
data/raw/
```

### Run notebooks step by step
Open and execute the notebooks located in the notebooks/ folder in order:
1.  01_dataset_exploration.ipynb
2.  02_preprocessing.ipynb
3.  03_basic_modeling.ipynb
4.  04_advanced_modeling.ipynb
5.  05_evaluation_and_visualization.ipynb

---

<a id="#usage-examples"></a>
## Usage Examples 

### 🔍 Data Exploration
Explore dataset distribution and visualize samples.

### 🧠 Train the Model
Run the training pipeline from the notebooks or src/train.py.

### 🔎 Make Predictions
Use the model to classify new plant images and receive care suggestions.

### 🌐 Streamlit Demo (optional)
```bash
streamlit run streamlit_app/app.py
```

---

<a id="#results--business-impact"></a>
## Results & Business Impact 

### Model Accuracy
*To be added*

### Confusion Matrix & Class Report
*To be added*

### Sample Predictions
*[Insert example image or predictions table here]*

### Business Impact
* Enables automatic plant diagnosis with minimal effort.
* Supports data-driven decisions for urban farming.
* Reduces care time and increases productivity in green spaces.

---

<a id="#roadmap"></a>
## Roadmap

* Project setup and initial data pipeline
* Data exploration and visualization
* Baseline CNN for multiclass classification
* Model improvement (transfer learning, data augmentation)
* Streamlit demo app
* IoT/hardware integration (future work)
* API and dashboard (future work)

--- 
<a id="#references"></a>
## References

* [PlantVillage Dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)
* [Stable Diffusion – HuggingFace]()
* [MexiVert Business Report *(Pending)*] 
* [MexiVert Technical Report *(Pending)*]

---

<a id="#license"></a>
## License

This project is licensed under the MIT License – see the [LICENSE](https://github.com/Danvalcor/Mexivert/blob/main/LICENSE) file for details.
