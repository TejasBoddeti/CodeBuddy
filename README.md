# Code Buddy — AI-Assisted Coding Support System

## Abstract

**Code Buddy** is an AI-powered system designed to assist programmers in solving coding problems efficiently. It generates structured hints for competitive programming problems across multiple platforms, including **LeetCode** and **CodeChef**.

Unlike traditional solutions, Code Buddy dynamically extracts problem statements from active tabs—even in full-screen mode—using automated scraping pipelines, providing hints and guidance in a structured and easy-to-understand format.

---

## 🚀 Use Cases

Code Buddy is useful in many scenarios, such as:

-  Understanding complex coding problems quickly by getting structured hints.  
-  Reducing time spent parsing problem statements manually.  
-  Supporting learning and practice for competitive programming.  
-  Generating hints dynamically across multiple platforms, without manually switching pages.

**How it works:**  
Simply run the executable, choose from the options such as typing speed and platform, and finally run it so the chrome window automatically opens.

---

## 🎉 Features

-  AI-powered hint generation for coding problems.  
-  Automated scraping pipelines using Selenium for dynamic web content.  
-  Works across multiple competitive programming platforms (LeetCode, CodeChef, etc.).  
-  Fully modular architecture for future adaptability to new platforms.  
-  Supports active and full-screen tabs, ensuring hints are generated without interruption.  
-  Ready-to-use executable for easy deployment—no setup required.  

---

## ⭐ Installation

Since Code Buddy is distributed as a ready-to-use executable, installation is simple:

### Method 1 — Executable

1. Download the `CodeBuddy.exe` from the repository or release page.  
2. Place it in any directory of your choice along with _internal.  
3. Double-click `CodeBuddy.exe` to launch the program.  
4. Select your preferred options, and in the specific website use Shift + A to scrape the question, and Shift + T to start typing it.

> **Note:** Python and Selenium dependencies are prepackaged in the `.exe`. No manual installation is required.

---

## 📑 How it Works

Code Buddy leverages **Python** and **Selenium** to dynamically interact with web pages.

### Core Components

#### 🕸 Selenium Scraping Engine
- Detects the active browser tab containing a coding problem.  
- Handles full-screen modes and dynamic page content.  
- Extracts problem statements cleanly, stripping unnecessary elements.

#### 🤖 AI Hint Generator
- Processes the extracted problem statement.  
- Generates structured, step-by-step hints for solving the problem.  
- Presents hints in a clear, concise format.

#### 🧩 Modular Architecture
- The scraping and AI modules are fully decoupled.  
- Easy to extend to new competitive programming platforms.  
- Supports multiple platforms simultaneously in future versions.


## ⚙️ Future Enhancements

-  Web interface for multi-platform support without launching the executable.  
-  User-customizable hint levels (basic → advanced).  
-  Integration with IDEs for real-time in-editor hints.  
-  Support for additional competitive programming platforms on release.