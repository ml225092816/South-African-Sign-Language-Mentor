# South-African-Sign-Language-Mentor
An interactive South African Sign Language (SASL) learning platform built with React, Python, TensorFlow, and MediaPipe. Features real-time webcam gesture detection, a video dictionary, and interactive quizzes to help users master SASL.

# South African Sign Language (SASL) Mentor 🤟🇿🇦

An interactive learning platform and AI mentor designed to help users learn, practice, and master South African Sign Language (SASL). Built with **React**, **Python**, **TensorFlow**, and **MediaPipe**, this application bridges the communication gap through real-time computer vision and structured lessons.

![Python](https://shields.io)
![React](https://shields.io)
![TensorFlow](https://shields.io)
![MediaPipe](https://shields.io)
![License](https://shields.io)

---

## ✨ Features

* **🎥 Real-Time Webcam Detection:** Uses MediaPipe hand/pose tracking and a custom TensorFlow model to recognize SASL signs live through your webcam and give instant feedback.
* **📖 Interactive Video Dictionary:** Browse and search a curated library of SASL signs with clear video demonstrations.
* **🧠 Practice Quizzes:** Test your knowledge and sign retention with interactive visual and webcam-based quizzes.
* **📈 Progress Tracking:** Keep track of mastered signs and quiz scores as you learn.

---

## 🛠️ Tech Stack

* **Frontend:** React, HTML5, CSS3 / Tailwind CSS
* **Backend:** Python (Flask / FastAPI)
* **Machine Learning & Computer Vision:** TensorFlow, MediaPipe, OpenCV, NumPy

---

## 🚀 Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites
* Node.js (v16 or higher)
* Python (v3.9 or higher)
* A working webcam

### 1. Clone the Repository
```bash
git clone https://github.com
cd South-Africa-sign-Language-Mentor
```

### 2. Backend Setup (Python & ML Model)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

### 3. Frontend Setup (React)
```bash
cd frontend
npm install
npm start
```
The application should now be running at `http://localhost:3000`.

---

## 📁 Project Structure

```text
South-Africa-sign-Language-Mentor/
├── backend/                # Python API, MediaPipe processing & TensorFlow models
│   ├── models/             # Trained SASL classification models
│   ├── app.py              # Main server entry point
│   └── requirements.txt    # Python dependencies
├── frontend/               # React web application
│   ├── public/             # Static assets & video dictionary files
│   ├── src/                # Components, pages, and webcam hooks
│   └── package.json        # Node dependencies
├── LICENSE                 # MIT Open Source License
└── README.md               # Project documentation
```

---

## 🤝 Contributing

Contributions are welcome! Whether you want to add more SASL signs to the dataset, improve model accuracy, or enhance the UI:
1. Fork the project.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.
