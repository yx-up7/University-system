# 🎓 JUST University Management System

<p align="center">
  <img src="images/image.png" alt="JUST University Management System" width="850">
</p>

<p align="center">
  <b>A C++ University Management System for Students, Instructors, and Administrators.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge&logo=cplusplus" alt="C++">
  <img src="https://img.shields.io/badge/Concepts-OOP-orange?style=for-the-badge" alt="OOP">
  <img src="https://img.shields.io/badge/Storage-File%20Handling-green?style=for-the-badge" alt="File Handling">
  <img src="https://img.shields.io/badge/Project-University%20System-purple?style=for-the-badge" alt="University System">
</p>

---

## 📌 Table of Contents

- [Overview](#-project-overview)
- [Demo Video](#-demo-video)
- [Key Features](#-key-features)
  - [Student Portal](#-student-portal)
  - [Instructor Portal](#-instructor-portal)
  - [Admin Panel](#-admin-panel)
- [Screenshots](#-screenshots)
- [Technical Concepts](#-technical-concepts)
- [Installation & Usage](#-installation--usage)
- [Project Documentation](#-project-documentation)
- [Team Members](#-team-members)
- [Future Improvements](#-future-improvements)
- [Conclusion](#-conclusion)

---

## 📖 Project Overview

The **JUST University Management System** is a C++ application developed to simulate the academic and administrative operations of a university.

The system provides a centralized environment where students, instructors, and administrators can interact with academic information and perform their respective tasks through role-based menus.

It aims to simplify common university operations, including course registration, grade management, student records, academic progress tracking, and communication with the administration.

Built using **Object-Oriented Programming (OOP)** principles, the project demonstrates concepts such as inheritance, encapsulation, and templates. It also uses file handling to store information persistently, allowing data to remain available after the application is closed.

### 🎯 Project Goals

- Provide separate functionality for students, instructors, and administrators.
- Organize student information and academic records.
- Simplify course registration and withdrawal.
- Manage course grades and academic progress.
- Support communication through reports and complaints.
- Practice object-oriented design and persistent data storage in C++.

---

## 🎥 Demo Video

Watch the system in action:

<p align="center">
  <a href="https://youtu.be/EupT7OqhwVM">
    <img src="https://img.youtube.com/vi/EupT7OqhwVM/0.jpg" alt="JUST University Management System Demo" width="800">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/EupT7OqhwVM"><b>▶ Watch the Full Demo on YouTube</b></a>
</p>

---

## ✨ Key Features

The application provides three main user roles, each with its own set of features and responsibilities.

### 🎓 Student Portal

The Student Portal allows students to manage their academic information and perform common university tasks.

| Feature | Description |
|---|---|
| **Login** | Access the system using personal credentials. |
| **Personal Information** | View personal details, university ID, major, and academic level. |
| **Registered Courses** | View enrolled courses, course codes, instructors, and credit hours. |
| **View Grades** | Check midterm, final, and total grades, along with course status. |
| **Course Withdrawal** | Unregister from currently registered courses. |
| **Course Registration** | Register for available courses. |
| **Reports & Complaints** | Submit written reports or complaints to the administration. |
| **Edit Profile** | Update personal information and password. |
| **Academic Summary** | View passed courses, completed credit hours, final grades, and GPA. |

#### Student Screenshots

<p align="center">
  <img src="images/image-1.png" alt="Student Portal" width="800">
</p>

**Personal Information**

<p align="center">
  <img src="images/image-9.png" alt="Student Personal Information" width="800">
</p>

**Registered Courses & Grades**

<p align="center">
  <img src="images/image-10.png" alt="Registered Courses" width="800">
  <br>
  <img src="images/image-11.png" alt="Student Grades" width="800">
</p>

**Course Registration & Withdrawal**

<p align="center">
  <img src="images/image-12.png" alt="Course Registration" width="800">
  <br>
  <img src="images/image-13.png" alt="Course Selection" width="800">
  <br>
  <img src="images/image-17.png" alt="Course Registration Interface" width="800">
  <br>
  <img src="images/image-18.png" alt="Course Withdrawal Interface" width="800">
</p>

**Reports, Profile & Academic Summary**

<p align="center">
  <img src="images/image-14.png" alt="Student Report" width="800">
  <br>
  <img src="images/image-15.png" alt="Student Complaint" width="800">
  <br>
  <img src="images/image-16.png" alt="Edit Student Profile" width="800">
  <br>
  <img src="images/image-19.png" alt="Academic Summary" width="800">
</p>

---

### 👨‍🏫 Instructor Portal

The Instructor Portal provides instructors with tools to manage their teaching information and communicate with the administration.

| Feature | Description |
|---|---|
| **View My Courses** | Display courses currently assigned to the instructor. |
| **View Enrolled Students** | View students registered in the instructor's courses, including names and university IDs. |
| **Submit Complaints** | Send reports or complaints to the administration. |
| **Edit Profile** | Update account information, including name, university ID, and password. |

#### Instructor Screenshots

<p align="center">
  <img src="images/image-2.png" alt="Instructor Portal" width="800">
  <br>
  <img src="images/image-21.png" alt="Students Enrolled in Instructor Courses" width="800">
  <br>
  <img src="images/image-20.png" alt="Instructor Complaint" width="800">
  <br>
  <img src="images/image-22.png" alt="Instructor Complaint Details" width="800">
  <br>
  <img src="images/image-23.png" alt="Instructor Profile" width="800">
</p>

---

### 🛡️ Admin Panel

The Admin role provides centralized access to the system's academic and administrative operations.

Administrators can manage students, courses, registrations, grades, reports, and system-wide statistics.

#### 1. Student Management

Administrators can:

- Add new student accounts.
- Automatically generate unique student IDs.
- Edit existing student information.
- Delete student records.
- Search for students using their IDs.
- Display all registered students.

<p align="center">
  <img src="images/image-3.png" alt="Add Student" width="800">
  <br>
  <img src="images/image-4.png" alt="Edit Student" width="800">
  <br>
  <img src="images/image-5.png" alt="Update Student Information" width="800">
  <br>
  <img src="images/image-6.png" alt="Delete Student" width="800">
  <br>
  <img src="images/image-7.png" alt="Search Student" width="800">
  <br>
  <img src="images/image-8.png" alt="Student Search Results" width="800">
</p>

#### 2. Course Management

Administrators can manage the university's available courses.

- Add new courses.
- Edit existing course information.
- Delete courses.
- Display all available courses.
- Manage course details such as course code, name, credit hours, department, instructor, schedule, location, and capacity.

<p align="center">
  <img src="images/image-9.png" alt="Course Management" width="800">
  <br>
  <img src="images/image-12.png" alt="Add Course" width="800">
  <br>
  <img src="images/image-13.png" alt="Edit Course" width="800">
  <br>
  <img src="images/image-14.png" alt="Course Information" width="800">
</p>

#### 3. Registration Management

Administrators can manage the relationship between students and courses.

- Register students in courses.
- Unregister students from courses.
- Display all courses registered by a specific student.
- Display all students enrolled in a specific course.

<p align="center">
  <img src="images/image-15.png" alt="Register Student in Course" width="800">
  <br>
  <img src="images/image-16.png" alt="Unregister Student" width="800">
  <br>
  <img src="images/image-17.png" alt="Student Course List" width="800">
  <br>
  <img src="images/image-18.png" alt="Course Registration Details" width="800">
  <br>
  <img src="images/image-19.png" alt="Course Students" width="800">
</p>

#### 4. Grades Management

Administrators can manage student grades and review academic performance.

- Add or update student grades.
- Manage assessment results, including First Exam, Second Exam, Midterm, and Final.
- Display a student's grades across registered courses.
- View individual assessment marks and total grades.

<p align="center">
  <img src="images/image-23.png" alt="Grades Management" width="800">
  <br>
  <img src="images/image-22.png" alt="Student Grade Details" width="800">
</p>

#### 5. Reports & Statistics

The Reports Management section provides administrative tools for reviewing submitted complaints and monitoring academic information.

- **Complaints Box:** Review reports and complaints submitted by students and instructors.
- **Complete Statistics:** View system-wide statistics related to students, instructors, and courses.
- **Skipped Subjects Marks:** Review information and marks related to skipped subjects.

---

## 🖼️ Screenshots

The screenshots above demonstrate the main interfaces and workflows of the application, covering the Student, Instructor, and Admin roles.

They illustrate how users interact with the system and access the available academic and administrative features.

---

## 🧠 Technical Concepts

This project was developed in **C++** and applies several important programming concepts.

| Concept | How It Is Used |
|---|---|
| **Object-Oriented Programming** | Organizing the system into classes and related responsibilities. |
| **Encapsulation** | Structuring data and operations within classes. |
| **Inheritance** | Reusing common functionality across related user roles. |
| **Templates** | Providing reusable and flexible data-handling components. |
| **File Handling** | Reading and writing information to text files. |
| **Data Management** | Organizing student, instructor, course, registration, and grade information. |
| **Input Handling** | Processing user choices through interactive menus. |

### Data Persistence

The application uses text files for persistent data storage.

This allows the system to save information and retrieve it when the application runs again, instead of relying only on temporary runtime data.

---

## ⚙️ Installation & Usage

### Requirements

- A C++ compiler such as `g++`.
- A terminal or command-line environment.
- GNU Make is not required for the compilation command below.

### 1. Clone the Repository

```bash
git clone https://github.com/yx-up/University-system.git
```

### 2. Navigate to the Project Directory

```bash
cd University-system
```

### 3. Compile the Project

If all `.cpp` source files are located in the same directory, compile them using:

```bash
g++ *.cpp -o university_system
```

### 4. Run the Application

On Linux or macOS:

```bash
./university_system
```

On Windows:

```bash
university_system.exe
```

Follow the displayed menus to navigate through the available roles and features.

---

## 📄 Project Documentation

For a more detailed explanation of the project, its design, and implementation, check the full project report:

<p align="center">
  <a href="https://drive.google.com/file/d/1YnTryV2wD49HmWCfngDJXf2G0OO8REt-/view?usp=sharing">
    <img src="https://img.shields.io/badge/Google%20Drive-View%20Project%20Report-4285F4?style=for-the-badge&logo=googledrive&logoColor=white" alt="View Project Report">
  </a>
</p>

---

## 👨‍💻 Team Members

This project was developed collaboratively by the **JUST Logic Team**, a group of first-year students at Jordan University of Science and Technology.

### Team

| Name | Major | GitHub |
|---|---|---|
| **Omar Abu Jalboush** | Computer Science | [@omarabujalbosh](https://github.com/omarabujalbosh) |
| **Yanal Abed** | Computer Science | [@yx-up7](https://github.com/yx-up7) |
| **Mohammad Hanandeh** | Software Engineering | [@mohanandeh](https://github.com/mohanandeh) |

### Collaboration

Working as a team allowed us to practice:

- Dividing project responsibilities.
- Coordinating development tasks.
- Integrating different parts of a shared C++ application.
- Planning and implementing a larger software project.
- Collaborating to solve programming and design challenges.

---

## 🚀 Future Improvements

Possible directions for extending the project include:

- Developing a graphical user interface (GUI).
- Adding database integration instead of text-file storage.
- Introducing network-based access for multiple users.
- Improving authentication and account security.
- Adding more academic reports and analytics.
- Expanding course scheduling and registration capabilities.

---

## 🔚 Conclusion

The **JUST University Management System** was an opportunity to apply C++ programming concepts to a practical, real-world-inspired application.

Through this project, we explored object-oriented design, inheritance, encapsulation, templates, file handling, and collaborative software development.

More importantly, we experienced how different components can work together to build a system that serves multiple user roles and handles interconnected academic information.

This project represents an important step in our journey as software developers and provides a foundation for further learning and improvement.

---

<p align="center">
  <b>JUST Logic Team</b>
  <br>
  Jordan University of Science and Technology
  <br><br>
  <i>Built with C++, teamwork, and a passion for problem solving.</i>
</p>
