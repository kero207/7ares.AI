
<p align="center">
  <img
    src="7ares_AI_Roadmap.png"
    alt="7ares AI Project Roadmap"
    width="100%"
  />
</p>

<h1 align="center">7ares AI Team</h1>

<p align="center">
  Building intelligent surveillance systems using computer vision and deep learning.
</p>

<h2>Team Members</h2>

<ul>
  <li>Kerolles Abo alnasr Kamal</li>
  <li>Pavly Wageh Gerges</li>
  <li>Peter Ehap</li>
  <li>Amira Hany</li>
  <li>Youstina Khalil</li>
</ul>

<p>
  <strong>Under the supervision of:</strong><br>
  Eng. Mohamed Abo Shosha
</p>

---

<h2>Project Overview</h2>

<p>
7ares AI is an AI-powered surveillance system designed to help schools identify potentially dangerous situations and improve student safety.
</p>

<p>
The system consists of three main computer vision modules:
</p>

<ul>
  <li><strong>Fire Detection:</strong> Detects fire and smoke in images and video streams.</li>
  <li><strong>Violence Detection:</strong> Identifies violent activities and potentially harmful incidents.</li>
  <li><strong>Falling Detection:</strong> Detects fall-related events using a person detection and tracking approach with virtual boundary analysis.</li>
</ul>

<p>
The web application accepts image and video uploads for analysis. The system is also connected to Telegram to deliver alerts when relevant events are detected.
</p>

<h2>System Modules</h2>

<h3>1. Fire and Smoke Detection</h3>

<p>
The fire detection module uses a YOLO-based object detection model to identify fire and smoke in visual data.
</p>

<h3>2. Violence Detection</h3>

<p>
The violence detection module analyzes visual data to identify violent activities and distinguish them from normal situations.
</p>

<h3>3. Falling Detection</h3>

<p>
The falling detection module uses YOLOv8m to detect people and analyze their movement near a virtual boundary. It tracks the person's position and evaluates movement patterns to identify potential fall events.
</p>

<h2>Model Performance</h2>

<h3>Fire and Smoke Detection</h3>

<table>
  <tr>
    <th>Metric</th>
    <th>Result</th>
  </tr>
  <tr>
    <td>Precision</td>
    <td>0.775</td>
  </tr>
  <tr>
    <td>Recall</td>
    <td>0.691</td>
  </tr>
  <tr>
    <td>mAP50</td>
    <td>0.759</td>
  </tr>
  <tr>
    <td>mAP50-95</td>
    <td>0.438</td>
  </tr>
</table>

<h3>Falling Detection - YOLOv8m</h3>

<table>
  <tr>
    <th>Metric</th>
    <th>Result</th>
  </tr>
  <tr>
    <td>Precision</td>
    <td>0.768</td>
  </tr>
  <tr>
    <td>Recall</td>
    <td>0.705</td>
  </tr>
  <tr>
    <td>mAP50</td>
    <td>0.710</td>
  </tr>
  <tr>
    <td>mAP50-95</td>
    <td>0.457</td>
  </tr>
</table>

<table>
  <tr>
    <th>Class</th>
    <th>mAP50</th>
    <th>mAP50-95</th>
  </tr>
  <tr>
    <td>Fall</td>
    <td>0.686</td>
    <td>0.430</td>
  </tr>
  <tr>
    <td>No-fall</td>
    <td>0.734</td>
    <td>0.483</td>
  </tr>
</table>

<h3>Violence Detection</h3>

<table>
  <tr>
    <th>Metric</th>
    <th>Result</th>
  </tr>
  <tr>
    <td>Recall</td>
    <td>0.949</td>
  </tr>
  <tr>
    <td>False Positive Rate</td>
    <td>0.101</td>
  </tr>
  <tr>
    <td>AUC</td>
    <td>0.977</td>
  </tr>
  <tr>
    <td>F1-score</td>
    <td>0.930</td>
  </tr>
</table>

<h2>Tools and Technologies</h2>

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img alt="YOLO" src="https://img.shields.io/badge/YOLO-111F68?style=for-the-badge"/>
  <img alt="Computer Vision" src="https://img.shields.io/badge/Computer_Vision-007ACC?style=for-the-badge"/>
  <img alt="Deep Learning" src="https://img.shields.io/badge/Deep_Learning-6A1B9A?style=for-the-badge"/>
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  <img alt="Telegram" src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/>
</p>

<h2>Development Methodology</h2>

<ol>
  <li><strong>Data Collection:</strong> Gathering image and video datasets for the three detection tasks.</li>
  <li><strong>Data Preparation:</strong> Organizing datasets and preparing them for the required computer vision tasks.</li>
  <li><strong>Data Analysis:</strong> Exploring the datasets and reviewing their labels and distributions.</li>
  <li><strong>Data Preprocessing:</strong> Preparing images and video data for model training and inference.</li>
  <li><strong>Model Development:</strong> Developing the fire, violence, and falling detection modules.</li>
  <li><strong>Model Training:</strong> Training the applicable models and monitoring their performance.</li>
  <li><strong>Model Evaluation:</strong> Measuring performance using suitable evaluation metrics.</li>
  <li><strong>System Integration:</strong> Connecting the detection modules with the web application and Telegram alerts.</li>
  <li><strong>Testing:</strong> Testing the system using image and video inputs.</li>
  <li><strong>Deployment Preparation:</strong> Preparing the system components for practical use.</li>
</ol>

<h2>How to Use</h2>

<h3>Explore the Repository</h3>

<p>
Browse the repository files to access the project documentation, source code, datasets, and model-related files.
</p>

<h3>Run the Project</h3>

<p>
Open the relevant project files and follow the setup instructions provided with each module.
</p>

<p>
Make sure the required Python packages and model files are available before running the application.
</p>

<h2>Project Outcomes</h2>

<ul>
  <li>Three computer vision detection modules.</li>
  <li>Fire and smoke detection model.</li>
  <li>Violence detection model.</li>
  <li>Falling detection model.</li>
  <li>Web application supporting image and video uploads.</li>
  <li>Telegram alert integration.</li>
  <li>Project source code and documentation.</li>
</ul>

<h2>Project Link</h2>

<ul>
  <li><a href="https://drive.google.com/drive/folders/1nJA8oBAAJ-Ir63alAvJKUeM3un5LP371?usp=drive_link">Google Drive Folder</a></li>
</ul>

<h2>LinkedIn Profiles</h2>

<ul>
  <li><a href="https://www.linkedin.com/in/kerolles-abo-alnasr">Kerolles Abo alnasr</a></li>
  <li><a href="https://www.linkedin.com/in/pavly-w-4841b5337">Pavly Wageh</a></li>
  <li><a href="https://www.linkedin.com/in/peter-ehab-2419282a9">Peter Ehap</a></li>
  <li><a href="https://www.linkedin.com/in/amira-hany-525265306">Amira Hany</a></li>
  <li><a href="https://www.linkedin.com/in/youstina-khalil-7a7b17255">Youstina Khalil</a></li>
</ul>
