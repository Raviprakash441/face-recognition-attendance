# 👤 Face Recognition Attendance System

A web-based **Face Recognition Attendance System** built with **Python**, **Flask**, **OpenCV**, and **Machine Learning (KNN)**. It automatically marks attendance by recognizing faces through a webcam in real-time.

---

## 📸 Project Preview

> The system captures your face via webcam, identifies the person, and logs attendance with name, roll number, and time into a CSV file.

---

## 🗂️ Project Structure

```
face_recognition_flask-main/
│
├── app.py                          # Main Flask application
├── background.png                  # Background image for webcam window
├── haarcascade_frontalface_default.xml  # OpenCV face detector
│
├── static/
│   ├── face_recognition_model.pkl  # Trained KNN model (auto-generated)
│   └── faces/                      # Stored face images per user
│       └── username_rollno/
│           ├── img_0.jpg
│           └── ...
│
├── templates/
│   └── home.html                   # Frontend HTML page
│
├── Attendance/
│   └── Attendance-MM_DD_YY.csv     # Daily attendance records
│
└── README.md
```

---

## ✅ Features

- 📷 Real-time face detection using OpenCV
- 🧠 Face recognition using K-Nearest Neighbors (KNN) classifier
- 📋 Auto-generates daily attendance CSV files
- ➕ Add new users directly from the web interface
- 🌐 Simple and clean Flask web interface

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Core language |
| Flask | Web framework |
| OpenCV (cv2) | Face detection & webcam |
| scikit-learn | KNN face recognition model |
| NumPy | Array processing |
| Pandas | CSV attendance management |
| Joblib | Model saving/loading |

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/face_recognition_flask.git
cd face_recognition_flask
```

### Step 2: Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

- **Windows:**
  ```bash
  venv\Scripts\activate
  ```
- **Mac/Linux:**
  ```bash
  source venv/bin/activate
  ```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not present, install manually:

```bash
pip install flask opencv-python numpy scikit-learn pandas joblib
```

### Step 4: Run the Application

```bash
python app.py
```

### Step 5: Open in Browser

```
http://127.0.0.1:5000/
```

---

## 🚀 How to Use

### ➕ Register a New Face
1. Enter your **Name** and **Roll Number** on the home page
2. Click **"Add New User"**
3. A webcam window opens — look at the camera
4. It captures **10 face images** automatically
5. The model re-trains with your face included

### 📷 Mark Attendance
1. Click **"Take Attendance"** on the home page
2. A webcam window opens and scans for faces
3. When your face is recognized, your attendance is marked
4. Press **ESC** to close the webcam window
5. Attendance is saved to `Attendance/Attendance-MM_DD_YY.csv`

### 📄 View Attendance
- The home page displays today's attendance table automatically (Name, Roll, Time)

---

## 📦 requirements.txt

Create this file in your project root:

```
flask
opencv-python
numpy
scikit-learn
pandas
joblib
```

---

## 🔧 How It Works (Technical)

1. **Face Detection** — OpenCV's Haar Cascade detects faces in each webcam frame
2. **Face Storage** — Captured face images are saved under `static/faces/name_roll/`
3. **Model Training** — A KNN classifier is trained on all stored face images (resized to 50×50)
4. **Recognition** — Each detected face is flattened and passed to the KNN model for prediction
5. **Attendance Logging** — Recognized name and roll are written to a daily CSV file (once per day per person)

---

## ⚠️ Known Issues / Notes

- Make sure your **webcam is connected and accessible**
- Good **lighting** improves recognition accuracy
- Press **ESC** to close the webcam window manually
- At least **one registered user** must exist before taking attendance
- The model retrains every time a new user is added

---

## 📁 Uploading to GitHub (Step-by-Step)

### Step 1: Install Git
Download from [https://git-scm.com](https://git-scm.com) and install.

### Step 2: Create a New Repo on GitHub
- Go to [github.com](https://github.com) → Click **"+"** → **"New repository"**
- Name it: `face_recognition_flask`
- Do **NOT** check "Initialize with README"
- Click **"Create repository"**

### Step 3: Initialize Git in Your Project Folder

Open terminal inside your project folder and run:

```bash
git init
git add .
git commit -m "Initial commit - Face Recognition Flask App"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/face_recognition_flask.git
git push -u origin main
```

### Step 4: Verify
Visit `https://github.com/Raviprakash441/face-recognition-attendance` — your files should be there! ✅

---

## 🙋 Author & Contact

Name:Raviprakash Gupta
Email:raviprakashgupta2017@gmail.com
- GitHub: [Raviprakash441](https://github.com/Raviprakash441)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
