# 🏃 FieldInsight

**FieldInsight** is a computer vision project for **football match analysis**.  
It uses YOLO for object detection, KMeans for team assignment, optical flow for camera motion estimation, and perspective transformation for realistic speed & distance calculations.

---

## 🚀 Features
- 🎯 Detect players, referees, and the ball with **YOLO**  
- 👕 Assign players to teams using **KMeans clustering** (jersey colors)  
- 🎥 Estimate **camera movement** with optical flow  
- 📏 Apply perspective transformation to measure **real-world distances**  
- 📊 Track **ball possession percentages** per team  
- 🏃 Calculate **player speed and distance covered**  

---

## 🖼 Example Screenshot
![Screenshot](output_videos/screenshot.png)

---

## 🎥 Demo Videos
- 📂 [Sample input video](https://drive.google.com/file/d/1t6agoqggZKx6thamUuPAIdN_1zR9v9S_/view?usp=sharing)  
- 🎯 [Trained YOLOv5 Model](https://drive.google.com/file/d/1DC2kCygbBWUKheQ_9cFziCsYVSRw6axK/view?usp=sharing)  

---

## 🛠 Installation
```bash
# Clone repository
git clone https://github.com/abhimanyuskv/fieldinsight.git
cd fieldinsight

# Install dependencies
pip install -r requirements.txt

# Run analysis on a sample video
python main.py
