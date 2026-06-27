[README.md](https://github.com/user-attachments/files/29408829/README.md)
# FlowMind – AI Productivity Companion

An AI-powered productivity companion that proactively helps users plan, prioritize, and complete tasks before deadlines are missed.

## Live Demo

🔗 https://this-is-the-end-80c4b.web.app

## Problem Statement

Students, professionals, and entrepreneurs frequently miss deadlines, assignments, meetings, bill payments, and important commitments. Existing productivity tools rely on passive reminders that are easy to ignore and do little to help users actually complete their tasks.

## Solution Overview

FlowMind is an AI-powered productivity companion that goes beyond traditional reminders. It actively helps users make better decisions about their time and tasks using an integrated AI assistant powered by Claude (Anthropic). The app runs entirely in the browser with no installation required.

## Key Features

- **Intelligent Task Prioritization** — Tasks are automatically sorted by urgency, priority level, and due date
- **AI Chat Assistant** — Powered by Claude AI, gives personalized advice based on your actual task list
- **AI Prioritize Button** — One click sends all your tasks to the AI for instant prioritization advice
- **Context-Aware Reminders** — Overdue tasks are highlighted with a banner alert
- **Deadline Tracking** — Visual due date labels (Due today, Yesterday, Tomorrow)
- **Goal & Habit Tracking** — Weekly progress bars for tasks, deep work, habits, and inbox
- **Quick Add Tasks** — Add tasks instantly by typing and pressing Enter
- **Priority Tags** — Color-coded urgent / high / medium / low priority labels
- **Category System** — Organize tasks by Work, Personal, Learning, Health, Finance
- **Completion Tracking** — Live stats showing total, completed, and overdue tasks

## Technologies Used

- HTML5, CSS3, JavaScript (vanilla — no framework needed)
- Claude AI API by Anthropic (claude-sonnet-4-6 model)
- Google Firebase Hosting (deployment)

## Google Technologies Utilized

- **Firebase Hosting** — Used to deploy and serve the application publicly
- **Google Cloud** — Firebase runs on Google Cloud infrastructure

## How to Run Locally

1. Download `index.html`
2. Double-click it — it opens directly in your browser
3. No server or installation needed

## How to Deploy (Firebase)

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

## Project Structure

```
flowmind-app/
├── public/
│   └── index.html    # entire app in one file
└── README.md
```

## Screenshots

The app includes:
- A sidebar with navigation
- Stats dashboard (total, completed, overdue tasks)
- Task list with priority tags and AI tips
- AI chat assistant panel
- Weekly goals progress tracker

## Built For

Google Cloud x AI Hackathon — Productivity Companion Challenge
