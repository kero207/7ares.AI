
<p align="center">
  <img
    width="900"
    alt="machine-learning-banner"
    src="https://media2.giphy.com/media/v1.Y2lkPTZjMDliOTUybmgxMW1qaGR2NjYxMXBlYjZvbnEza2I4bWU3eXJ5YXpzcTU5NTV1diZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3o7bu8wWbyQyingb6M/giphy.gif"
  />
</p>

<h1 align="center">7ares AI Team</h1>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3000&color=007ACC&center=true&vCenter=true&width=700&lines=Building+Intelligent+AI+Systems;Exploring+Computer+Vision+and+Deep+Learning;Developing+AI+Powered+Surveillance+Systems;Turning+Data+into+Intelligent+Solutions;From+Machine+Learning+to+Real+World+AI" />
</p>

<h2 align="center">Team Members</h2>

<p align="center">
  Kerolles Abo alnasr Kamal<br>
  Pavly Wageh Gerges<br>
  Peter Ehap<br>
  Amira Hany<br>
  Youstina Khalil
</p>

<p align="center">
  <img
    src="7ares_AI_Roadmap.png"
    alt="7ares AI Project Roadmap"
    width="95%"
  />
</p>

---

## Project Overview

**7ares AI** is an AI-powered school safety system designed to help protect students by detecting potentially dangerous incidents through Computer Vision.

The system focuses on three main detection modules:

- Falling Detection
- Violence Detection
- Fire and Smoke Detection

The goal is to support early incident detection and provide timely notifications to help school staff respond more quickly.

## System Architecture

The project consists of a web application that connects the detection models with a user-friendly interface.

**Main Components:**

- **Frontend:** HTML
- **Backend:** FastAPI
- **AI Modules:** Three Computer Vision detection models
- **Notifications:** Telegram integration

The current application supports image and video uploads for detection. Integration with existing school CCTV systems is a planned future development.

## Detection Modules

### 1. Falling Detection

This module detects falling incidents to help identify situations where a student may need immediate assistance.

**Model:** YOLOv8m

**Performance:**

| Metric | Score |
|---|---:|
| Precision | 0.768 |
| Recall | 0.705 |
| mAP50 | 0.710 |
| mAP50-95 | 0.457 |

**Class Performance:**

| Class | mAP50 | mAP50-95 |
|---|---:|---:|
| Fall | 0.686 | 0.430 |
| No-fall | 0.734 | 0.483 |

### 2. Violence Detection

This module identifies violent incidents to help improve student safety and enable faster intervention.

**Performance:**

| Metric | Score |
|---|---:|
| Recall | 0.949 |
| False Positive Rate (FPR) | 0.101 |
| AUC | 0.977 |
| F1-Score | 0.930 |

### 3. Fire and Smoke Detection

This module detects fire and smoke incidents that may represent a safety risk within the school environment.

**Final Model V1 Performance:**

| Metric | Score |
|---|---:|
| Precision | 0.775 |
| Recall | 0.691 |
| mAP50 | 0.759 |
| mAP50-95 | 0.438 |

**Class Performance:**

| Class | mAP50-95 |
|---|---:|
| Smoke | 0.512 |
| Fire | 0.364 |

## Web Application

The project includes a web application that allows users to interact with the detection system.

**Current Features:**

- HTML-based user interface.
- FastAPI backend.
- Image upload for detection.
- Video upload for detection.
- Access to the three detection modules.
- Display of detection results.
- Telegram notifications for detected incidents.

## Tools and Technologies

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Computer_Vision-007ACC?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Deep_Learning-FF6F00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</p>

## Development Methodology

The project development process follows these main stages:

1. Data Collection
2. Data Understanding and Exploration
3. Data Preparation
4. Data Preprocessing
5. Model Development
6. Model Training
7. Model Evaluation
8. Performance Analysis
9. Backend Development
10. Model Integration
11. Web Application Development
12. System Testing

## How to Use

1. Open the 7ares AI web application.
2. Select the required detection module.
3. Upload an image or video.
4. Run the detection process.
5. Review the detection results.
6. Receive Telegram notifications for detected incidents.

## Project Outcomes

The project delivers an integrated school safety prototype combining three Computer Vision models with a web application.

It demonstrates how AI-based detection can support the identification of falling incidents, violence, and fire or smoke, while providing notifications through Telegram.

## Future Development

Potential future improvements include:

- Integration with existing school CCTV systems.
- Support for real-time video monitoring.
- Further improvement of detection reliability.
- Enhancements to the notification and response workflow.
- Testing and evaluation in real school environments.

## Project Link

[Access Project Files on Google Drive](https://drive.google.com/drive/folders/1nJA8oBAAJ-Ir63alAvJKUeM3un5LP371?usp=drive_link)

## LinkedIn Profiles

- **Kerolles Abo alnasr:** [LinkedIn](https://www.linkedin.com/in/kerolles-abo-alnasr)
- **Pavly Wageh Gerges:** [LinkedIn](https://www.linkedin.com/in/pavly-w-4841b5337?utm_source=share_via&utm_content=profile&utm_medium=member_android)
- **Peter Ehap:** [LinkedIn](https://www.linkedin.com/in/peter-ehab-2419282a9?utm_source=share_via&utm_content=profile&utm_medium=member_android)
- **Amira Hany:** [LinkedIn](https://www.linkedin.com/in/amira-hany-525265306?utm_source=share_via&utm_content=profile&utm_medium=member_android)
- **Youstina Khalil:** [LinkedIn](https://www.linkedin.com/in/youstina-khalil-7a7b17255?utm_source=share_via&utm_content=profile&utm_medium=member_android)

---

<p align="center">
  <b>7ares AI Team</b><br>
  Building AI Solutions for Safer Schools
</p>
