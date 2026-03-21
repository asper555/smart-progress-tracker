# Smart Progress — Project Plan

## 1. Project Overview

Smart Progress is a gamified productivity and study tracker web application.

It helps students:
- stay consistent in daily habits
- track progress in tasks and goals
- stay motivated using XP, levels, and streaks
- learn concepts using an AI assistant
- compare performance with friends

---

## 2. Core Idea

The system is based on two types of goals:

### Habit Goals (Repeating Tasks)

Examples:
- Study daily
- Exercise
- Read

Tracks:
- streak
- consistency
- daily completion

---

### Side Goals (One-time Tasks)

Examples:
- Finish assignment
- Build project

Tracks:
- completion
- difficulty
- XP

---

## 3. Main Features

### Authentication
- Signup
- Login
- Logout

---

### Habit Tracking
- Create habit
- Mark daily completion
- Track streak
- Track consistency

---

### Side Goals
- Add goals
- Set difficulty
- Mark complete

---

### XP & Level System

- Habit completion gives XP
- Side goals give XP

Formula:
Level = XP / 100

---

### Coin & Grace System

- 7-day streak gives 1 coin
- Coin can be used to skip one day
- Streak does not break when coin is used

---

### Dashboard

Displays:
- XP
- Level
- Streak
- Active goals

---

### Progress Analytics

- Daily progress
- Weekly progress
- Monthly progress
- Habit consistency graphs

---

### AI Assistant

- Answer questions
- Explain concepts
- Generate quizzes

---

### Buddy System

- Add friends
- View their progress
- Compare stats

---

## 4. Tech Stack

Frontend:
- React
- CSS
- Chart.js

Backend:
- FastAPI (Python)

Database:
- MySQL

AI:
- OpenAI API

---

## 5. System Flow

User → Frontend (React)
     → Backend (FastAPI)
     → Database (MySQL)
     → AI API

---

## 6. What We Will NOT Build

We are intentionally NOT building:

- Multiple AI models
- AI knowledge detection
- Messaging system
- Complex social network

Reason:
To keep the project simple, understandable, and finishable.

---

## 7. Development Plan

We will build in this order:

1. Authentication
2. Goal system
3. Habit tracking
4. XP system
5. Dashboard
6. AI assistant
7. Buddy system

---

## 8. Team Roles

Zoro:
- Database
- XP system
- System logic

Luffy:
- Backend
- API
- AI integration

Sanji:
- Frontend
- UI
- Charts

---

## 9. Goal of the Project

To build a complete full-stack application and understand:

- Frontend development
- Backend development
- Database design
- AI integration
- Team collaboration