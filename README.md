
# 🏋️‍♂️ PR-Bot — AI-Powered Personal Record Predictor

**PR-Bot** is a machine learning–based tool that analyzes your workout logs and predicts your **next personal record (PR)** for each exercise.  
By learning from your lifting patterns using **Gradient Boosting Regression**, PR-Bot estimates when you’re likely to hit a new milestone — and visualizes your progress with clean, data-driven charts.

---

## 🚀 Overview

Tracking workout progress manually can be tedious and inconsistent. PR-Bot automates this by:

- 🧠 Learning from your **past performance trends**  
- 📈 Predicting your **next personal best (max weight)** for each exercise  
- 🎨 Plotting **clear visualizations** of your progression and forecast  
- 💪 Helping you **set realistic short-term strength goals**

---

## 🧩 How It Works

1. You provide a CSV file of your workouts, including timestamps, exercise names, and weights.  
2. PR-Bot groups sessions by day and extracts the **maximum weight** lifted per exercise per day.  
3. Using **Gradient Boosting Regression**, it learns your improvement curve.  
4. It then predicts your **next likely max weight** and shows it visually alongside your actual data.

---

## 📊 Example Dataset

| start_time          | exercise_title | weight_kg |
|---------------------|----------------|-----------|
| 2025-10-12 18:00:00 | Bench Press    | 80        |
| 2025-10-15 18:00:00 | Bench Press    | 82.5      |
| 2025-10-18 18:00:00 | Bench Press    | 85        |
| 2025-10-21 18:00:00 | Bench Press    | 87.5      |

> 📝 *The `start_time` must be in a valid datetime format.*

---

## 🗂️ Project Structure

PR-Bot/
│
├── data/
│ └── workout_data.csv # User's workout data file
│
├── src/
│ └── pr_bot.py # Main prediction script
│
├── requirements.txt # Dependencies
│
└── README.md # Documentation

## ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/samadrehan02/Personal_Record_prediction_gym.git
   cd PR-Bot
Create a virtual environment (optional but recommended):

bash
Copy code
python -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate
Install dependencies:

bash
Copy code
pip install -r requirements.txt
▶️ Usage
Place your workout_data.csv inside the data/ folder.

Run the bot:

bash
Copy code
python src/pr_bot.py
The script will:

Print your current daily maxes

Predict your next PR per exercise

Display progress plots (recorded vs predicted)

📈 Output Example
After running, you’ll see terminal outputs like:

sql
Copy code
Current personal bests per exercise (max weight per day):
     exercise_title          day  weight_kg
0       Bench Press  2025-10-12       80.0
1       Bench Press  2025-10-15       82.5
2       Bench Press  2025-10-18       85.0

Predicted next personal best for Bench Press: 87.4 kg
And a chart showing your weight progression curve, with the predicted PR marked in red.

🧠 Model Details
Algorithm: Gradient Boosting Regressor

Features Used: Days since first recorded session

Target Variable: Next session’s max weight (next_max)

Requirement: At least 4+ data points per exercise for prediction

The model was chosen for its ability to handle non-linear trends and gradual improvement patterns, which fit strength progression data well.

🧾 Requirements

pandas
numpy
scikit-learn
matplotlib
Install them with:

pip install -r requirements.txt

🧪 Example Visualization
Each exercise produces a chart like this:

Blue line → Actual recorded max weights

Red cross → Predicted next PR

This helps you see how consistent your gains are and where you’re heading next.

🔮 Future Improvements
Add multi-feature models (reps, RPE, duration)

Integrate real-time logging via a fitness tracker API

Deploy as a Streamlit dashboard for interactive PR tracking

Enable automatic PR alerts via email or Discord bot

🤝 Contributing
Pull requests and feature suggestions are welcome!
If you’d like to contribute:

Fork the repo

Create a feature branch

Commit your changes

Open a pull request

🧑‍💻 Author
Samad Rehan
B.Tech in Artificial Intelligence & Machine Learning
Passionate about AI-driven fitness analytics and predictive modeling.

📜 License
This project is licensed under the MIT License — feel free to use and modify it for personal or academic purposes.

⭐ If you like this project, give it a star on GitHub!
