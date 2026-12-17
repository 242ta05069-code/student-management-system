# 🎓 Student Management System

A command-line Student Management System built in Core Java. It streamlines student record administration with full CRUD operations, automatic grade evaluation, and persistent file storage.

## ✨ Features

* **Add Student Records:** Register students with a unique Roll Number, Name, Course, and Percentage Marks.
* **Automatic Grade Calculation:** Automatically computes letter grades (`A+` to `F`) based on marks.
* **View & Search Records:** Display all enrolled students in a formatted table or search instantly by Roll Number.
* **Update & Delete:** Modify existing student details or remove outdated records.
* **Persistent Storage:** Automatically serializes and saves student records locally to `students.dat` across sessions.

## 🛠️ Tech Stack

* **Language:** Java (JDK 8 or higher)
* **Storage:** Java Object Serialization (`java.io`) & Collections Framework (`LinkedHashMap`)

## 🚀 Getting Started

### Prerequisites
* Java Development Kit (JDK 8+) installed on your system.

### Compilation & Execution

1. **Clone the repository**
   ```bash
   git clone https://github.com<your-username>/student-management-system.git
   cd student-management-system
   ```

2. **Compile the program**
   ```bash
   javac StudentManagementSystem.java
   ```

3. **Run the application**
   ```bash
   java StudentManagementSystem
   ```

## 📂 Project Structure

```text
student-management-system/
├── StudentManagementSystem.java   # Main application & Student model
├── students.dat                   # Auto-generated binary storage file
└── README.md                      # Project documentation
```

## 📄 License

This project is licensed under the MIT License.
