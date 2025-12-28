# 🎓 Scholarship Fit Scoring System (Classical AI)

## 📌 Project Description
This project implements a classical rule-based artificial intelligence system to assist students in identifying and ranking suitable scholarships based on their academic and personal information. The system uses transparent IF–ELSE rules and a simple weighted scoring mechanism to ensure explainability.

This project is developed as part of the Artificial Intelligence Project Management course.

---

## 🧠 AI Approach
- Type: Classical AI (Rule-Based System)
- Techniques Used:
  - IF–ELSE decision rules
  - Eligibility filtering
  - Weighted fit score ranking
- No machine learning or deep learning is used

---

## 📂 Dataset
The dataset is a synthetic scholarship dataset created for academic demonstration purposes.

### Dataset Fields:
- Scholarship_Name
- Min_GPA
- Level
- Field
- Nationality
- Financial_Need

File: `final_scholarship_dataset.csv`

---

## ⚙️ How the System Works

### Step 1: Student Input
The user provides:
- GPA
- Education level
- Field of study
- Financial need

### Step 2: Eligibility Filtering
Each scholarship is evaluated using rule-based conditions:
- Student GPA ≥ minimum GPA
- Education level matches
- Field matches or is set to “Any”

Non-eligible scholarships are rejected.

### Step 3: Fit Score Calculation
Eligible scholarships are ranked using a weighted score:
- GPA: 50%
- Field match: 30%
- Financial need: 20%

### Step 4: Output
The system displays the top-ranked scholarships for the student.

---

## ▶️ How to Run
1. Open the notebook in Google Colab
2. Upload `final_scholarship_dataset.csv`
3. Run cells in order to view results

---

## 🧪 Tools Used
- Python
- Pandas
- Google Colab
- GitHub

---

## 👨‍💻 Author
Group Project – AI Developer (Person 2)
