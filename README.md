# 🎓 Student Database Analysis Using SQLite and Pandas

A simple Python project that demonstrates how to create and manage a student database using SQLite and perform data analysis using Pandas.

---

## 📌 Project Overview

This project connects to an SQLite database, stores student records, retrieves data into a Pandas DataFrame, performs basic analysis, and exports the results to a CSV file.

The project is ideal for beginners learning:

* SQLite Database Operations
* Python Database Connectivity
* Data Analysis with Pandas
* Data Export to CSV

---

## 🛠 Technologies Used

* Python
* SQLite3
* Pandas

---

## 📂 Project Structure

```text
Student-Database-Analysis/
│
├── college.db          # SQLite database
├── student_analysis.py # Main Python script
├── output1.csv         # Exported student data
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Information

The database contains student information such as:

| Column     | Description              |
| ---------- | ------------------------ |
| student_id | Unique Student ID        |
| name       | Student Name             |
| department | Department (CSE, IT, AI) |
| marks      | Student Marks            |
| gender     | Gender                   |
| city       | City                     |

---

## ⚙️ Features

### Database Operations

* Create SQLite database
* Create Students table
* Insert student records
* Retrieve data using SQL queries

### Data Analysis

* View complete dataset
* Display first and last records
* Check dataset shape
* View column names
* Generate summary statistics
* Calculate average marks
* Group data by department
* Group data by gender
* Filter students based on marks
* Count students by gender

### Data Export

* Export dataset to CSV format

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/manjari2000/student-database-analysis.git
cd student-database-analysis
```

### Install Dependencies

```bash
pip install pandas
```

---

## ▶️ Run the Project

```bash
python student_analysis.py
```

---

## 📈 Sample Analysis

### Average Marks

```python
df['marks'].mean()
```

### Department-wise Average Marks

```python
df.groupby('department')['marks'].mean()
```

### Gender-wise Average Marks

```python
df.groupby('gender')['marks'].mean()
```

### Students Scoring Above 80

```python
df[df['marks'] > 80]
```

---

## 📤 CSV Export

The following command exports all student records to a CSV file:

```python
df.to_csv("output1.csv", index=False)
```

Generated Output:

```text
output1.csv
```

---

## 📚 Learning Outcomes

Through this project, you will learn:

* SQLite database creation and management
* SQL queries in Python
* Pandas DataFrame operations
* Data filtering and grouping
* Data export techniques
* Basic data analysis workflows

---

## 🔮 Future Enhancements

* Add CRUD operations (Create, Read, Update, Delete)
* Build a Streamlit dashboard
* Add data visualizations using Matplotlib
* Integrate with MySQL or PostgreSQL
* Create student performance reports

---

## 👩‍💻 Author

**Madhumanjari M**

Aspiring Data Analyst | Python | SQL | Power BI | Machine Learning

---

## 📄 License

This project is created for educational and learning purposes.
Feel free to use, modify, and enhance it.
