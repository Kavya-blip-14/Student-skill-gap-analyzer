# Student-skill-gap-analyzer
# 🎓 AI/ML Student Skill Gap Analyzer

A Python and Streamlit web application that helps students identify the skills they need for different technology careers.

## 🚀 Features

- Select a target career
- Select your existing skills
- Calculate skill-match percentage
- Identify missing skills
- Recommend the next skill to learn
- Display skill comparison charts
- Provide personalized learning recommendations

## 💼 Supported Roles

- AI/ML Engineer
- Data Scientist
- Data Analyst
- Python Developer

## 🛠️ Technologies

- Python
- Streamlit
- Pandas
- Matplotlib

## ▶️ Run Locally

Install the required packages:
# 🎓 AI/ML Student Skill Gap Analyzer

A simple and interactive **Python + Streamlit** web application that helps students analyze their technical skills against the skills required for different technology careers.

The application calculates a skill-match percentage, identifies missing skills, recommends the next skill to learn, and displays a visual comparison of required and existing skills.

---

## 🚀 Features

* 🎯 Select a target career role
* 🧑‍💻 Select your existing technical skills
* 📊 Calculate your skill-match percentage
* ✅ View skills you already have
* ❌ Identify missing skills
* 🎯 Get your recommended next skill
* 📚 Get learning recommendations
* 📈 View skill comparison charts
* 💡 Receive career-readiness advice
* 🌐 Can be deployed as a web application

---

## 💼 Supported Career Roles

The current version supports:

* AI/ML Engineer
* Data Scientist
* Data Analyst
* Python Developer

---

## 🛠️ Technologies Used

| Technology | Purpose            |
| ---------- | ------------------ |
| Python     | Application logic  |
| Streamlit  | Web interface      |
| Pandas     | Data handling      |
| Matplotlib | Data visualization |

---

# 📂 Project Structure

```text
MyStreamlitApp/
│
├── app.py
├── requirements.txt
└── README.md
```

### `app.py`

Contains the main Python application.

### `requirements.txt`

Contains the Python libraries required to run the project.

### `README.md`

Contains project documentation and instructions.

---

# 💻 How to Run the Project

Follow these steps if you want to run the project on your computer.

## Step 1 — Install Python

Make sure Python is installed on your computer.

Check your Python version by opening Command Prompt and running:

```bash
python --version
```

or:

```bash
py --version
```

---

## Step 2 — Download the Project

Clone the GitHub repository:

```bash
git clone https://github.com/YOUR-USERNAME/skill-gap-analyzer.git
```

Replace `YOUR-USERNAME` with the GitHub username of the repository owner.

Then enter the project folder:

```bash
cd skill-gap-analyzer
```

---

## Step 3 — Install Required Libraries

Install all required Python libraries using:

```bash
pip install -r requirements.txt
```

The required libraries are:

```text
streamlit
pandas
matplotlib
```

You can also install them manually:

```bash
pip install streamlit pandas matplotlib
```

---

## Step 4 — Start the Application

Run the Streamlit application using:

```bash
python -m streamlit run app.py
```

If you are using Windows, you can also use:

```bash
py -m streamlit run app.py
```

---

## Step 5 — Open the Application

After running the command, Streamlit will display a local URL similar to:

```text
Local URL: http://localhost:8501
```

Open this address in your web browser:

```text
http://localhost:8501
```

Your **AI/ML Student Skill Gap Analyzer** will now be running.

---

# 🧑‍💻 How to Use the Application

### Step 1

Enter your name.

### Step 2

Select your target career role.

For example:

```text
AI/ML Engineer
```

### Step 3

Select the technical skills you already know.

For example:

```text
Python
Pandas
SQL
Git
```

### Step 4

Click:

**🔍 Analyze My Skill Gap**

### Step 5

The application will show:

* Your skill-match percentage
* Number of skills you currently have
* Number of missing skills
* Career-readiness level
* Skills you already know
* Missing skills
* Recommended next skill
* Learning recommendations
* Skill comparison chart
* Suggested learning order

---

# 📊 Example

Suppose you select:

```text
Python
Pandas
SQL
Git
```

for:

```text
AI/ML Engineer
```

The application may produce a result such as:

```text
Skill Match: 45%

Skills You Have:
✓ Python
✓ Pandas
✓ SQL
✓ Git

Skills You Need:
✗ NumPy
✗ Scikit-learn
✗ Machine Learning
✗ Deep Learning
✗ PyTorch
✗ Docker
✗ FastAPI
✗ Statistics
```

The application then recommends the highest-priority skill to learn next.

---

# 🧮 How the Skill Score Works

Each career role has different skill importance levels.

For example:

```text
Python           → 10
Machine Learning → 10
PyTorch          → 8
Docker           → 7
Git              → 6
```

The application calculates a weighted skill-match percentage based on the skills selected by the user.

This provides a more meaningful result than simply counting the number of skills.

---

# 🌐 Deployment

The application can be deployed using **Streamlit Community Cloud**.

# 🎯 Project Purpose

This project was created as a beginner-friendly **Python and AIML portfolio project**.

It demonstrates:

* Python programming
* Data handling
* Conditional logic
* Weighted scoring
* Recommendation systems
* Data visualization
* Streamlit development
* Basic web application deployment

---

# 👩‍💻 Author

**Pavithra Peddi Reddy**
**R Kavya**

AIML Student

---
