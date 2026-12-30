# 📊 Project: Expectation Decider

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview
**Expectation Decider** is a statistical and probability analysis project built on a dataset of **200 students**. The goal of this project is to analyze historical student performance patterns—including study hours, lecture attendance, group discussion participation, and previous test scores—to uncover meaningful insights into what factors most influence passing a competitive mathematics exam.

---

## 🎥 Video Explanation
Watch the complete walkthrough and step-by-step explanation of all tasks and Python implementations below:

[![Watch Video Explanation](https://img.shields.io/badge/Watch%20Video%20Explanation-Click%20Here-red?style=for-the-badge&logo=youtube&logoColor=white)](https://drive.google.com/file/d/1C-SzddiUbPKK0wpfZHYTXj4EK6m11mk8/view?usp=sharing)

* **Direct Link:** [Paste your Google Drive or YouTube Unlisted link here](https://drive.google.com/file/d/1C-SzddiUbPKK0wpfZHYTXj4EK6m11mk8/view?usp=sharing)

---

## 📂 Repository Structure

```text
Math-PR1/
├── Practical/
│   ├── Math-Project.ipynb      # Complete Jupyter Notebook with code, outputs & charts
│   └── student_data.csv        # Dataset of 200 students
├── Theory/
│   └── Theory project-1.pdf    # Handwritten notebook theory & step-by-step solutions
└── README.md                   # Project documentation
```

---

## 📋 Dataset Description (`student_data.csv`)

| Field | Description |
| :--- | :--- |
| `study_hours` | Number of hours a student studied per week |
| `attendance` | Percentage attendance in lectures |
| `group_discussion` | Participation in group discussions (`Yes` / `No`) |
| `previous_test_score` | Marks out of 100 from the last internal test |
| `final_exam_pass` | Whether the student passed the competitive exam (`Pass` / `Fail`) |

---

## ✅ Tasks Covered

1. **Understanding the Basics:** Core probability concepts, terminology, and dataset event examples.
2. **Types of Events:** Calculation of Empirical vs. Theoretical probability.
3. **Random Variable & Probability Distribution:** Discrete random variable definition ($n = 3$ students), Binomial distribution table, Mean ($\mu$), and Variance ($\sigma^2$).
4. **Venn Diagram in Probability:** Visual overlap of students studying `> 10 hours/week` and having `> 80% attendance`.
5. **Contingency Table & Probability Calculations:** Cross-tabulation of `group_discussion` vs. `final_exam_pass` with Joint, Marginal, and Conditional probabilities.
6. **Understanding Relationships:** Plain-language interpretation of conditional probability and testing for independence, dependence, and mutual exclusivity.
7. **Bayes' Theorem Application:** Calculating the posterior probability of passing given high attendance (`> 80%`) from historical data.

---

## 🛠️ Technologies Used
* **Python 3**
* **Pandas & NumPy** (Data manipulation & numerical calculations)
* **Matplotlib & matplotlib-venn** (Charts, probability distribution plots & Venn diagram)
* **Jupyter Notebook** (Interactive analysis & documentation)

---

## 🚀 How to Run the Project Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/Math-PR1.git](https://github.com/YOUR_USERNAME/Math-PR1.git)
   cd Math-PR1/Practical
   ```

2. **Install required libraries:**
   ```bash
   pip install pandas numpy matplotlib matplotlib-venn jupyter
   ```

3. **Launch the Jupyter Notebook:**
   ```bash
   jupyter notebook Math-Project.ipynb
   ```

---

## 💡 Key Takeaways
* Regular lecture attendance (`> 80%`), consistent weekly study hours (`> 10 hrs`), and active participation in group discussions are strongly associated with passing the exam.
* Group discussion participation and exam pass results are **dependent** events (not mutually exclusive).
* Using Bayes' Theorem on the historical data, high attendance increases the posterior probability of passing to **77.78%**.

---

## 👤 Author
* **Kush Bhatt** — [GitHub](https://github.com/Kush0319)
