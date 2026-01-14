# 🎓 Student Grade Tracker  
### Java Swing • JDBC • MySQL

A **desktop-based Student Grade Tracker application** developed using **Java Swing and JDBC** as part of the **CodeAlpha Java Internship Program**.  
The application provides a modern GUI to manage student records, calculate grades, and analyze academic performance using real-time database data.

---

## ✨ Highlights

✔ Modern dashboard-style UI  
✔ Full CRUD operations  
✔ Real-time grade calculation  
✔ Database-backed analytics  
✔ Clean MVC-style structure  
✔ Internship-ready project

---

## 📊 Application Modules

### 🏠 Dashboard
- Displays key statistics:
  - Total students
  - Average score
  - Highest score
- Live data fetched directly from MySQL
- Sidebar-based navigation with professional layout

---

### ➕ Add Student
- Add new student records with:
  - Name, Department, Year, Semester
  - Subject marks (3 subjects)
- Automatic calculation of:
  - Average score
  - Grade
- Real-time score preview before saving

---

### 👁 View Student
- Search student by **Student ID**
- Displays:
  - Personal details
  - Subject marks
  - Average score
  - Grade

---

### ✏ Edit Student
- Load student record using ID
- Update personal and academic information
- Changes saved instantly to the database

---

### ❌ Delete Student
- Search student by ID
- Displays full details before deletion
- Confirmation dialog to prevent accidental deletion

---

### 📈 Performance Summary
- Shows:
  - Total students
  - Average score
  - Highest score
  - Lowest score
- Auto-generated performance analysis
- Refresh button for live updates

---

## 🛠 Technologies Used

| Technology | Purpose |
|----------|--------|
| **Java** | Core application logic |
| **Swing** | GUI development |
| **JDBC** | Database connectivity |
| **MySQL** | Data storage |
| **Eclipse IDE** | Development |
| **Git & GitHub** | Version control |

---

## 🗂 Project Structure

src/
├── dao/
│ └── StudentDAO.java
├── model/
│ └── Student.java
├── ui/
│ ├── MainFrame.java
│ ├── SidebarPanel.java
│ ├── HeaderPanel.java
│ ├── HomePanel.java
│ ├── AddStudentPanel.java
│ ├── ViewStudentPanel.java
│ ├── EditStudentPanel.java
│ ├── DeleteStudentPanel.java
│ └── SummaryPanel.java
└── util/
└── DBConnection.java


---

## 📌 Concepts Covered (As per CodeAlpha Task PDF)

- Object-Oriented Programming (OOP)
- Java Swing GUI Design
- Event Handling
- JDBC & MySQL Integration
- CRUD Operations
- MVC-style separation
- Exception Handling
- Input Validation
- Git & GitHub workflow

---

## 🧪 Database Details

- **Database Name:** `codealpha_student`
- **Table:** `student`
- **Operations Supported:**
  - Insert
  - Fetch by ID
  - Update
  - Delete
  - Aggregate queries (AVG, MAX, MIN, COUNT)

---

## ▶ How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/Samprit74/codeAlpha-java.git

2. Open the project in Eclipse

3. Configure MySQL credentials in: util/DBConnection.java

4. Run: ui/MainFrame.java

👤 Author

Samprit Roy
Java Intern – CodeAlpha

🔗 GitHub: https://github.com/Samprit74


