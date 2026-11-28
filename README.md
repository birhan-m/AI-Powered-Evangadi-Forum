# AI-Powered Evangadi Forum

A full-stack community Q&A web application built with React, Node.js/Express, MySQL, and AI-powered semantic search. Users can register, post technical questions, browse and search discussions, and contribute verified answers.

---

## Features

- **Authentication & Authorization:** Secure user registration and login using JWT authentication (`verifyUser` middleware).
- **Dashboard & Search:** Browse community questions with live reply counts, author metadata, keyword filtering, and AI semantic search.
- **Question Management:** Create new questions, view full discussion threads (`/question/:id`), and manage personal posts (`/my-questions`).
- **Answer API:** Authenticated answer submission (`POST /api/answers`) with request validation and self-answer prevention (`403 Forbidden`).
- **AI Assistance:** Integrated Gemini AI utilities for enhanced search and knowledge discovery.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, React Router, Axios, CSS |
| **Backend** | Node.js, Express.js, JWT, bcrypt |
| **Database** | MySQL |
| **AI Integration** | Google Gemini API |

---

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MySQL Server
- Google Gemini API Key

### 1. Clone the Repository
```bash
git clone https://github.com/birhan-m/AI-Powered-Evangadi-Forum.git
cd AI-Powered-Evangadi-Forum
