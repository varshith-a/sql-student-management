# 🎓 Student Management System — SQL Project

## 📖 Overview
This project is a **relational database system built using SQL** to manage students, courses, and enrollments.  
It demonstrates core database concepts such as **schema design, relationships, joins, and data analysis queries**.

The project is designed to showcase **practical SQL skills** for academic, resume, and portfolio purposes.

---

## 🧰 Tech Stack
- SQL (MySQL / PostgreSQL / SQLite compatible)
- Git & GitHub

---

## 🏗️ Database Design

### Entities
- **Students** — stores student details
- **Courses** — stores course information
- **Enrollments** — manages student-course relationships and grades

### Relationships
- One student can enroll in multiple courses  
- One course can have multiple students  
- Implemented using **foreign keys**

---

## 🗄️ Schema Details

### Students
- `student_id` (Primary Key)
- `name`
- `email`
- `enrollment_date`

### Courses
- `course_id` (Primary Key)
- `course_name`
- `instructor`

### Enrollments
- `enrollment_id` (Primary Key)
- `student_id` (Foreign Key → Students)
- `course_id` (Foreign Key → Courses)
- `grade`

---

## 📁 Project Structure
