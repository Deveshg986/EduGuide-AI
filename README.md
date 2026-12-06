# EduGuide AI – AI-Powered Learning Assistant

An AI-powered educational chatbot developed as part of the **Lenovo LEAP Internship – Final Project**, aligned with **United Nations Sustainable Development Goal 4 (Quality Education)**.

EduGuide AI helps students understand academic concepts, practice quizzes, receive personalized study guidance, and discover useful learning resources through an interactive chatbot.

## 🌍 Sustainable Development Goal

**SDG 4 – Quality Education**

### Problem Statement

Students often face difficulties understanding academic concepts, finding reliable learning resources, preparing for examinations, and creating effective study schedules.

Access to personalized academic support may also be limited due to time, availability, and resource constraints.

EduGuide AI aims to make learning support more accessible through an AI-powered chatbot that students can interact with whenever they need assistance.

## 💡 Proposed Solution

EduGuide AI is an AI-powered learning assistant built using Botpress. It provides students with four main learning services through a conversational interface.

The chatbot uses separate AI agents for different educational tasks, making it easier for students to access the assistance they need.

## ✨ Features

### 1. Learn a Topic – Tutor Agent
- Explains academic concepts in simple language.
- Provides examples to improve understanding.
- Helps students understand programming and computer science topics.

### 2. Practice Quiz – Quiz Agent
- Generates multiple-choice questions.
- Supports different difficulty levels.
- Evaluates student answers.
- Provides explanations and final scores.

### 3. Study Guidance – Study Coach Agent
- Creates personalized study timetables.
- Helps students organize their study sessions.
- Adapts study plans according to available study time.

### 4. Find Learning Resources – Resource Agent
- Recommends educational resources.
- Suggests documentation, courses, tutorials, and practice platforms.
- Helps students discover learning opportunities.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Botpress Cloud | Chatbot development and hosting |
| AI Agents / LLM | Understanding user queries and generating responses |
| Botpress Visual Workflow Builder | Designing chatbot workflows and navigation |
| Botpress Webchat | User interaction interface |
| Git & GitHub | Project version control and documentation |

## 🏗️ Project Architecture

EduGuide AI uses a modular conversational architecture.

- **Welcome Node:** Introduces the chatbot.
- **Main Menu Node:** Displays available learning services.
- **Tutor Agent:** Handles academic concept explanations.
- **Quiz Agent:** Generates and evaluates quizzes.
- **Study Coach Agent:** Provides study plans and guidance.
- **Resource Agent:** Recommends learning resources.
- **Navigation:** Allows users to return to the main menu and select another service.

## 🚀 Live Chatbot

**Platform:** Botpress Cloud

**Live Webchat:** [https://cdn.botpress.cloud/webchat/v3.7/shareable.html?configUrl=https://files.bpcontent.cloud/2026/12/04/14/20261204141137-6HIMUDHK.json]

The chatbot is hosted on Botpress Cloud and can be accessed through its published Webchat link.

## 📂 Repository Structure

```text
EduGuide-AI/
│
├── README.md
├── LICENSE
│
├── Botpress/
│   └── EduGuide_AI.bpz
│
├── Documentation/
│   ├── Project_Report.pdf
│   └── Workflow_Architecture.png
│
└── Screenshots/
    ├── 01_Welcome_Screen.png
    ├── 02_Main_Menu.png
    ├── 03_Tutor_Agent.png
    ├── 04_Quiz_Agent.png
    ├── 05_Study_Coach.png
    ├── 06_Resource_Agent.png
    └── 07_Live_Webchat.png
```

## ⚙️ Accessing the Project

1. Clone or download this repository.
2. Locate the exported `.bpz` archive inside the `Botpress` folder.
3. Import the archive into Botpress, subject to Botpress's current import options and requirements.
4. Review the bot workflows and configuration.
5. Publish the bot through Botpress Cloud to make the Webchat accessible.

**Note:** The `.bpz` file is an exported Botpress project archive. Re-importing it may require checking or reconnecting knowledge bases, integrations, and other environment-specific settings.

## 🔮 Future Scope

- Support for additional academic subjects.
- Multilingual learning assistance.
- Student performance tracking.
- Personalized learning recommendations.
- Integration with educational platforms.
- Improved quiz analytics and progress reports.

## 🎓 Project Information

**Project Name:** EduGuide AI  
**Internship:** Lenovo LEAP Internship  
**SDG:** SDG 4 – Quality Education  
**Domain:** Artificial Intelligence and Education  
**Platform:** Botpress Cloud  

## 👨‍💻 Author

**Devesh Gawas**  
BE/B.Tech – Computer Science and Engineering

---

*EduGuide AI – Making learning more accessible, interactive, and personalized.*
