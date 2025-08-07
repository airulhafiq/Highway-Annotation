#  Highway Data Annotation

This project focuses on the **data annotation of  highway equipments visual data** for highway equipments using image labeling tools. The annotated dataset will be used for training and evaluating machine learning models in the context of smart highway monitoring, infrastructure maintenance, and traffic analysis.

## 📁 Project Overview

This repository contains:

- Images captured along the  highway
- Annotations created using Labelstudio (bounding boxes, classes)
- Exported dataset in YOLO format

## 🧠 Objective

To annotate a comprehensive dataset of highway images with relevant objects and road conditions to support AI development for:

- Highway equipments monitoring
- Highway asset management
- Smart surveillance systems

## 🛠️ Tools Used

- **LabelStudio** – for image annotation and dataset export

## 📌 Folder Structure

```

├── images/ # Contains all raw input images for annotation
├── labels/ # YOLO-style annotation files for each image
├── classes.txt # List of all class labels used during annotation
├── labels.cache # Cached metadata from the labeling tool 
├── notes.json # Notes and metadata regarding annotation, class usage, or special considerations
└── README.md # Project overview and documentation

```

## 🧾 Annotation Classes

This dataset includes the following object classes:

- AES  
- Banner  
- Billboard  
- Cone  
- Emergency Phone  
- LED Screen  
- Lampu Jalan  
- Pembahagi Jalan Fly Over  
- Pole  
- Signboard  
- Speed Breaker  
- TNB DB  
- Teduhan Rider  
- Tol  
- Traffic Light

## 🧭 Future Work

- Dataset refinement with additional images
- Model training using YOLOv8 or similar architecture
- Evaluation and deployment in real-time highway monitoring systems

---
