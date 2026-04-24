Since you are hosting it directly on GitHub Pages, we can streamline the README to focus on the live link and the "No-Install" nature of the project.

Here is the updated version:

---

# ⌨️ Kiro AI Type Tester

A high-performance typing speed and accuracy tool built to benchmark typing metrics. This project was developed as a technical test to evaluate the capabilities of the **Kiro IDE AI**, resulting in a sleek, serverless, and highly responsive user experience.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![VanillaJS](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat&logo=javascript&logoColor=black)

## 🎯 Project Purpose
This application was created to test the code generation and logic reasoning of the **Kiro IDE AI**. The goal was to see how efficiently the AI could handle real-time event listeners, accuracy calculations, and local data persistence in a single-page environment.

## ✨ Key Features

* **Real-time Metrics:** Calculates **WPM** (Words Per Minute) and **Accuracy Percentage** as you type.
* **Time-Trial Mode:** Standardized testing intervals to keep benchmarks consistent.
* **Live Feedback:** Visual cues to indicate correct or incorrect keystrokes instantly.
* **Personal Leaderboard:** A historical tracking table that stores your best runs.
* **Persistent History:** Uses browser `localStorage` to keep your leaderboard data intact—your history stays with you without needing an account.
* **Minimalist UI:** A clean, focused interface designed with Tailwind CSS to prevent distractions.

## 🛠️ Tech Stack

* **Logic:** Vanilla JavaScript for real-time string comparison and timer management.
* **Styling:** Tailwind CSS for a modern, responsive "Dark Mode" aesthetic.
* **Data:** LocalStorage API for client-side data persistence.

## 📊 Leaderboard Format
Your progress is tracked in an organized HTML table:
| Rank | Date | WPM | Accuracy |
| :--- | :--- | :--- | :--- |
| 1 | 2026-04-25 | 85 | 98% |
| 2 | 2026-04-25 | 72 | 95% |

## 📜 License
This project is open-source and available under the [MIT License](LICENSE).

---
*Developed during a technical exploration of Kiro IDE AI.*
