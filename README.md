# 📚 StudyFlow – Study Hours Tracker

**StudyFlow** is a personal study productivity dashboard built with React. It helps students track their daily study hours, organize learning activities by subject, monitor study targets, and visualize their progress.

## 🎯 Project Objective

The goal of StudyFlow is to make it easier for students to maintain consistent study habits, manage their time effectively, and track their academic progress.

## ✨ Features

- **Dashboard:** View total study hours, daily targets, and study progress.
- **Subject Tracking:** Organize study sessions by DSA, React, Operating Systems, and Mathematics.
- **Add Study Sessions:** Record subjects, study duration, and dates.
- **Subject Filters:** Filter study entries based on subjects.
- **Study Target:** Set and monitor daily study-hour goals.
- **Analytics:** Visualize study hours using interactive charts.
- **Local Storage:** Automatically save study records in the browser.
- **Reusable Components:** Maintain a clean and organized component structure.

## 🛠️ Tech Stack

| Technology       | Purpose                 |
| ---------------- | ----------------------- |
| React            | Frontend development    |
| JavaScript (JSX) | Application logic       |
| Tailwind CSS v4  | Styling                 |
| React Router     | Navigation              |
| Recharts         | Data visualization      |
| Context API      | State management        |
| Local Storage    | Data persistence        |
| Vite             | Development environment |

## 📁 Project Structure

```text
src/
├── components/
│   ├── Navbar.jsx
│   ├── StatCard.jsx
│   ├── Badge.jsx
│   ├── Button.jsx
│   └── EmptyState.jsx
├── context/
│   └── StudyContext.jsx
├── pages/
│   ├── DashboardPage.jsx
│   ├── AnalyticsPage.jsx
│   └── NotFoundPage.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate into the project

```bash
cd studyflow
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal to access StudyFlow.

## 📊 Learning Outcomes

Through this project, I aim to gain practical experience with:

- React functional components and hooks.
- Context API for global state management.
- Reusable component architecture.
- React Router and lazy loading.
- Data visualization using Recharts.
- Tailwind CSS for responsive UI development.
- Browser Local Storage for data persistence.

## 🔮 Future Improvements

- Weekly and monthly study reports.
- Subject-wise study goals.
- Study streak tracking.
- Pomodoro timer integration.
- Exportable study reports.

---

**StudyFlow – Track your time. Build consistency. Make progress.**
