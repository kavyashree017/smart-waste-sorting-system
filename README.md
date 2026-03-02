# Smart Waste Sorting System ♻️  
### Computer Vision for Sustainable Waste Management  
**Course:** CIS 515 – AI & Data Analytics Strategy  
**Institution:** Arizona State University  

---

## 📌 Overview

To address the critical challenge of recycling contamination and support Arizona State University's strategic goal of achieving a **90% landfill diversion rate by 2025**, I developed the **Smart Waste Sorting System**.

This project reduces operational inefficiencies caused by manual sorting errors by deploying a scalable, data-driven computer vision solution capable of real-time waste classification and user feedback integration.

---

## 🎯 Objective

- Reduce recycling contamination through AI-driven waste classification  
- Improve sorting accuracy at disposal bins  
- Enable behavioral change via real-time feedback  
- Create a data foundation to track contamination trends over time  

---

## 🧠 System Architecture

The solution uses a hybrid deep learning pipeline combining classification and detection models:

### 🔍 Image Classification
- Fine-tuned **ResNet18** using PyTorch  
- Optimized for robust multi-class waste identification  

### 🎯 Real-Time Object Detection
- Integrated **YOLOv8s** for live detection  
- Enabled precise object localization at disposal bins  

### ⚡ Model Optimization
- Implemented **FP16 mixed-precision training**
- Reduced memory usage and improved computational efficiency
- Optimized for scalable deployment scenarios  

---

## 🛠️ Technology Stack

- **Python**
- **PyTorch**
- **YOLOv8**
- **OpenCV**
- **TensorFlow**
- **scikit-learn**
- **Streamlit**
- **SQLite**

---

## 📊 Features & Capabilities

- Classifies waste into **six distinct categories**
- Real-time object detection at disposal points
- Instant classification confidence scoring
- Smart recommendation engine for correct sorting guidance
- Interactive UI built with Streamlit
- User feedback loop for misclassification reporting
- Automated retraining data capture
- SQLite backend for logging detection events

---

## 🔄 Feedback & Continuous Learning

A key component of the system is the **Smart Bin feedback loop**:

- Users can flag incorrect classifications  
- Feedback stored in SQLite database  
- Misclassified samples captured for retraining  
- Detection accuracy improved by ~15% through iterative refinement  

This closed-loop system bridges advanced AI modeling with real-world behavioral intervention.

---

## 🗄️ Data Logging & Analytics

A lightweight **SQLite backend** logs:

- Classification results  
- Confidence scores  
- User feedback  
- Timestamped detection events  

This creates a structured dataset to:
- Monitor contamination trends
- Analyze waste patterns
- Support sustainability reporting

---

## 🌎 Impact

- Contributes to ASU’s **Zero Waste by 2025 Initiative**
- Reduces manual sorting inefficiencies
- Encourages proper recycling behavior
- Demonstrates practical deployment of AI for sustainability
- Bridges computer vision with operational strategy

---

## 🚀 Future Improvements

- Edge deployment on NVIDIA Jetson devices  
- Expanded waste category coverage  
- Real-time contamination rate dashboard  
- Predictive waste trend modeling  
- Integration with campus sustainability analytics  

---

## 🧩 Skills Demonstrated

Computer Vision · Deep Learning · PyTorch · Neural Networks · Real-Time Object Detection · Data Analysis · Model Optimization · MLOps Foundations

---

## 📜 License

This project was developed for academic purposes at Arizona State University.  
All data included is sample or anonymized.
