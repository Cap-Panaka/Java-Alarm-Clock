# ⏰ Java Alarm Clock

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Java Version](https://img.shields.io/badge/Java-11%2B-blue.svg)](https://www.oracle.com/java/technologies/downloads/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A professional, multi-threaded console-based alarm clock application built with Java. Track time in real-time and never miss a beat with customizable audio alerts.

---

## 📖 Table of Contents
- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [How to Run](#-how-to-run)
- [Configuration](#-configuration)
- [License](#-license)
- [Contributing](#-contributing)

---

## 🚀 Features

- **Live Console Clock**: Real-time, self-updating time display in the terminal.
- **Multi-threaded Core**: Concurrent execution ensures the clock never lags during input.
- **Customizable Audio**: High-fidelity `.wav` support for alarm notifications.
- **Robust CLI**: Intuitive input handling with validation.
- **Cross-Platform**: Runs on Windows, macOS, and Linux (anywhere Java is supported).

---

## 📋 Prerequisites

Ensure you have the following installed:
- **Java JDK 11 or higher**: [Download here](https://www.oracle.com/java/technologies/downloads/) or use OpenJDK.

---

## 🏃 How to Run

### Option 1: IntelliJ/IDE (Developer Setup)
1. Open the project root in your preferred IDE.
2. Run the `Main.java` file.

### Option 2: Terminal (Quick Start)
1. Navigate to the project root.
2. Compile and run:
   ```bash
   javac src/*.java -d out && java -cp out Main
   ```

### Option 3: Executable JAR (Portable)
1. Package the project:
   ```bash
   jar cfe AlarmClock.jar Main -C out .
   ```
2. Run from anywhere:
   ```bash
   java -jar AlarmClock.jar
   ```

---

## ⚙️ Configuration

Set your custom alarm sound by updating the `filePath` in `src/Main.java`:

```java
// Line 15 in src/Main.java
String filePath = "path/to/your/alarm.wav";
```

---

## 🖥️ Console Preview

```text
Enter an alarm time (HH:MM:SS): 08:00:00
Alarm set for 08:00:00

07:59:58
07:59:59
*ALARM NOISES*
Press *Enter* to stop the alarm: 
```

---

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! Please read the [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 👨‍💻 Author

Created by [Cap-Panaka](https://github.com/Cap-Panaka)
