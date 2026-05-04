# Facial Landmarks Based Drowsy Driver Detection

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![OpenCV](https://img.shields.io/badge/OpenCV-enabled-orange)
![DLib](https://img.shields.io/badge/DLib-Facial_Landmarks-lightgrey)
![GitHub stars](https://img.shields.io/github/stars/Aaditya-Jain-01/facial-landmarks-drowsy-driver?style=social)
![GitHub forks](https://img.shields.io/github/forks/Aaditya-Jain-01/facial-landmarks-drowsy-driver?style=social)

## 🧠 Overview
This project implements a **real-time driver drowsiness detection system** using **OpenCV** and **DLib**. By analyzing facial landmarks, the model calculates the **Eye Aspect Ratio (EAR)**, **Mouth Aspect Ratio (MAR)**, and **head tilt** to detect signs of fatigue. When drowsiness is detected, the system triggers an alarm and can send alerts to registered contacts for enhanced safety.

This repository is based on the research paper presented at **IEEE ICERCS'23**:  
*Facial Landmarks Based Drowsy Driver Detection Model with OpenCV and DLib.*


## ⚙️ Features
- **Facial landmark detection** using 68 coordinates from DLib.  
- **Eye closure detection** with EAR thresholding (0.2).  
- **Yawn detection** via MAR calculation (threshold 0.43).  
- **Head tilt monitoring** for posture-based drowsiness cues.  
- **Alarm + messaging system** using buzzer and Twilio SMS/WhatsApp alerts.  


## 📸 Demo
*(Add screenshots here for maximum recruiter impact)*  
Example placeholders:
![Active Driver Example](active.png)
![Drowsy Driver Example](drowsy.png)



## 🛠 Installation
Requires **Python 3.8+**.  
Make sure you have **CMake** installed if DLib fails to build.

Clone the repository:
```bash
git clone https://github.com/Aaditya-Jain-01/facial-landmarks-drowsy-driver.git
cd facial-landmarks-drowsy-driver
```

Install dependencies:
```bash
pip install opencv-python dlib numpy pygame twilio
```


## ▶️ Usage
Run the detection script:
```bash
python detection_model.py
```

Expected output example:

EAR: 0.18 | MAR: 0.45 | Status: Drowsy

The system will:
- Capture live video using OpenCV.  
- Detect facial landmarks with DLib.  
- Calculate EAR, MAR, and head tilt.  
- Trigger an alarm and send alerts if drowsiness is detected.  


## 📊 Results
| Condition              | Accuracy |
|------------------------|----------|
| Active (2 eyes open)   | 100%     |
| Active (1 eye open)    | 95%      |
| Sleeping (2 eyes shut) | 85%      |
| Yawning (drowsy)       | 96%      |

The system successfully alerts drivers and sends notifications to family members when drowsiness is detected.


## 📚 References
This project is based on the paper:  
**Facial Landmarks Based Drowsy Driver Detection Model with OpenCV and DLib**  
Presented at *IEEE International Conference on Emerging Research in Computational Science (ICERCS'23)*.  
DOI: 10.1109/ICERCS57948.2023.10434003  


## 🪪 License
Licensed under the **MIT License**. See `[Looks like the result wasn't safe to show. Let's switch things up and try something else!]` for details.
