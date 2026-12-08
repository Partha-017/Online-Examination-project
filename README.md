# Online Examination System (Java)

## 📌 Project Overview

The **Online Examination System** is a console-based application developed using Java. It allows students to register, log in, manage their profiles, update passwords, and participate in online examinations.

The system provides multiple-choice questions (MCQs), a 5-minute examination timer, automatic answer evaluation, and instant score calculation.

## ✨ Features

- **User Registration:** Create a new student account.
- **User Login:** Authenticate users with a username and password.
- **Profile Management:** Update student names.
- **Password Management:** Change account passwords.
- **Online Examination:** Attempt multiple-choice questions.
- **Time Limit:** Complete the examination within 5 minutes.
- **Automatic Evaluation:** Automatically check submitted answers.
- **Instant Results:** Display the final score after the examination.
- **Dynamic Greetings:** Display greetings according to the current time.
- **Logout:** Securely return to the main menu.

## 🛠️ Technologies Used

- **Programming Language:** Java
- **Concepts:** Object-Oriented Programming (OOP)
- **Data Structures:** ArrayList, HashMap
- **Java Packages:** java.util.*
- **Input Handling:** Scanner
- **Time Management:** System.currentTimeMillis() and Calendar

## 📂 Project Structure

```text
Online-Examination-project/
│
├── index.java
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK 8 or above)
- Any Java IDE (VS Code, IntelliJ IDEA, Eclipse) or terminal.

### Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/Partha-017/Online-Examination-project.git
```

**Step 2: Navigate to the project directory**

```bash
cd Online-Examination-project
```

**Step 3: Compile and run**

The public Java class is named `OnlineExamination`. Rename `index.java` to `OnlineExamination.java` before compiling.

```bash
javac OnlineExamination.java
java OnlineExamination
```

## 🔑 Demo Login Credentials

The application includes two predefined student accounts.

| Username | Password |
|---|---|
| student1 | 1234 |
| student2 | 5678 |

You can also register a new account through the registration menu.

## 📖 How to Use

1. Run the Java application.
2. Select **Login** or **Register**.
3. Enter your username and password.
4. Access the main menu.
5. Update your profile or password if required.
6. Select **Start Exam** to begin the examination.
7. Answer the multiple-choice questions.
8. View your final examination score.
9. Select **Logout** to exit your account.

## 🧠 Main Modules

| Class / Method | Description |
|---|---|
| `User` | Stores user information and handles authentication. |
| `Question` | Stores and displays examination questions. |
| `login()` | Handles student login. |
| `register()` | Registers new students. |
| `mainMenu()` | Displays student options. |
| `startExam()` | Conducts the examination and calculates scores. |
| `getGreeting()` | Generates time-based greetings. |

## ⚠️ Limitations

- User accounts are stored in memory and are not permanently saved.
- Passwords are stored as plain text in memory.
- The application currently contains 10 predefined Java MCQs.
- The examination timer is checked between questions rather than continuously interrupting input.

## 🔮 Future Improvements

- Database integration for permanent data storage.
- Administrator dashboard.
- Add, edit, and delete examination questions.
- Support for multiple subjects.
- Secure password encryption.
- Examination history and result reports.
- Graphical User Interface (GUI).

## 👨‍💻 Author

**Partha-017**

GitHub: https://github.com/Partha-017

## 📄 License

This project is available for educational and learning purposes.
