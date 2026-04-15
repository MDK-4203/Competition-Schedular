# readme

# 🏆 Competition Scheduler for Cyber Security Hackathons

> A dedicated desktop application for managing 16-team, single-elimination cybersecurity tournaments with structural integrity, real-time bracket updates, and user-controlled simulation.
> 

---

## 📋 Project Overview

Managing knockout-style cybersecurity hackathons and Capture The Flag (CTF) competitions presents significant logistical challenges. Traditional manual tracking or generic spreadsheet applications are error-prone, lack real-time updates, and can compromise competition integrity.

This project introduces a **Competition Scheduler** designed specifically for 16-team single-elimination tournaments. Built on a robust backend utilizing a **binary tree data structure** for bracket enforcement and coupled with an intuitive **Graphical User Interface (GUI)**, the system automates scheduling, tracks progression across four rounds (Playoffs, Quarter Finals, Semi-Finals, Finals), and provides event-driven, user-controlled match simulation with full error recovery capabilities.

## ✨ Key Features

- 🌳 **Binary Tree Bracket Logic**: Structurally enforces single-elimination progression, eliminating manual pairing errors
- 🖥️ **Intuitive GUI**: Clean Windows Forms interface designed for non-technical tournament organizers
- 📂 **Dynamic Team Loading**: Validates and imports exactly 16 teams from external configuration files
- ⏯️ **User-Controlled Simulation**: Event-driven match execution allowing organizers to pause, verify, and proceed at their own pace
- 🔄 **Automatic Progression**: Winners are automatically promoted and paired for subsequent rounds
- ↩︎️ **Mid-Tournament Reset**: Full error recovery mechanism to revert the bracket to its initial state with confirmation prompts
- 📊 **Real-Time Schedule Updates**: Live visual bracket mapping across all four tournament rounds

## 🏗️ System Architecture

The application follows a modular, three-tier architecture ensuring separation of concerns, maintainability, and testability:

### Core Classes

| Class | Responsibility |
| --- | --- |
| `Team` | Handles data loading, validation (16 unique teams), and initial rank-based seeding (e.g., 1v16, 8v9) |
| `Match` | Manages individual match state and executes controlled, event-driven winner determination |
| `Tournament` | Central control hub utilizing a binary tree for bracket management and queues for sequential round processing |

## 🎓 Academic Context

- **Course**: Data Structures
- **Focus**: Practical application of binary trees, queues, and object-oriented design in event-driven desktop applications
- **Target Audience**: Educational institutions, cybersecurity clubs, and corporate training departments organizing technical competitions

## Author

**Daniyal Aftab Mirza**

## ⚠️ Disclaimer & License

This project was developed for **academic and educational purposes** to demonstrate efficient tournament management algorithms and data structure implementation. The code may be reused or modified for educational projects with proper attribution. Not intended for production-grade event management without further security and scalability enhancements.