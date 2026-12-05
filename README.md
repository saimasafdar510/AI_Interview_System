# AI Interview System

An AI and Machine Learning Based Voice Interview Practice System built with Python and Django.

## Project Overview

AI Interview System is a web-based platform designed to help candidates prepare for technical interviews through interactive interview simulations, answer evaluation, and structured feedback.

## Features

- Django-based web application
- Technical interview question bank
- Skill and difficulty-based question selection
- Interview session management
- Answer submission and evaluation
- Structured feedback and final assessment
- Experimental Machine Learning answer classifier
- Browser-based speech recognition and synthesis
- Experimental speaker verification
- Voice enrollment before interviews

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| SQLite | Development database |
| Scikit-learn | Experimental ML classifier |
| TF-IDF | Text feature extraction |
| Logistic Regression | Answer classification |
| SpeechBrain | Experimental speaker verification |
| HTML | Web page structure |
| CSS | Frontend styling |
| JavaScript | Browser interaction |
| JSON | Question bank |
| uv | Dependency management |

## Machine Learning Component

The project includes an experimental answer classifier using:

- TF-IDF Vectorization
- Word n-grams
- Logistic Regression
- Scikit-learn

It classifies answers into three categories:

- Poor
- Average
- Good

**Important:** The ML classifier is experimental and separate from the main rule-based evaluation engine. Its current performance is limited and should not be considered a reliable measure of candidate ability.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/saimasafdar510/AI_Interview_System.git
```

### 2. Open the Project Folder

```bash
cd AI_Interview_System
```

### 3. Install Dependencies

```bash
uv sync
```

### 4. Apply Database Migrations

```bash
uv run python manage.py migrate
```

### 5. Start the Development Server

```bash
uv run python manage.py runserver
```

Open the application in your browser:

`http://127.0.0.1:8000/`

## Project Status

The project is under development. Machine Learning classification and voice-related features are experimental and require further testing and improvement.

## Future Improvements

- Improve ML model accuracy with a larger labelled dataset.
- Enhance interview feedback and evaluation.
- Improve voice interaction and speech processing.
- Expand technical question categories.
- Improve user interface and user experience.
- Add detailed performance analytics.

## Developer & Project Credits

**Developed, Customized & Maintained by Saima Safdar**

GitHub: [@saimasafdar510](https://github.com/saimasafdar510)

---

Academic Final Year Project (FYP).