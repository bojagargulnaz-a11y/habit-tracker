🔥 Habit Tracker (Full Stack App)

A lightweight full-stack habit tracking application designed to help users build consistency and track daily streaks. It features an Express backend powered by a local SQLite database and a responsive React frontend.

---

## 📁 Project Structure

```text
├── backend/
│   ├── index.js
│   └── data.db (Auto-generated)
├── frontend/
│   └── src/
│       ├── App.jsx
│       └── App.css
└── postman/
    ├── Habit-Tracker-API.postman_collection.json
    └── Habit-Tracker.postman_environment.json
✨ Features
Habit Management: Create new custom tracking items or permanently delete a habit along with its entire completion timeline.

Dynamic Streak Calculation: Built-in backend helper accurately calculates sequential daily checks without breaking a streak prematurely if the current calendar day hasn't concluded.

7-Day Rolling History: A compact, interactive history matrix showing completion blocks matching the last 7 calendar days.

Double Check Guard: Implements structural constraints ensuring a habit can only be logged once per calendar date.

Postman Ready: Includes a pre-configured environment and collection for testing API endpoints out of the bo
