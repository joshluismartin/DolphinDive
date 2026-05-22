# 🌊 DolphinDive

An interactive task management application with an ocean theme, featuring dolphin companions and bubble physics.

## 🎯 Project Overview

**DolphinDive** is a full-stack web application that transforms task management into an engaging ocean adventure. Users can manage tasks with the help of dolphin companions, visualize their work as floating bubbles, and collaborate with team members in real-time.

## 🏗️ Tech Stack

- **Backend:** Ruby on Rails 8.1.3 (API-only)
- **Frontend:** React + Vite + TypeScript
- **Database:** PostgreSQL
- **Real-time:** Action Cable (WebSockets) + Redis
- **Styling:** Tailwind CSS
- **State Management:** Zustand + React Query
- **Physics:** Matter.js (bubble interactions)
- **Animations:** Framer Motion

## 🚀 Getting Started

### Prerequisites
- Ruby 3.x
- Rails 8.1.3
- Node.js 18+
- PostgreSQL
- Redis

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd dolphindive
```

2. Backend setup
```bash
cd backend
bundle install
rails db:create db:migrate
rails s
```

3. Frontend setup
```bash
cd frontend
npm install
npm run dev
```

4. Docker setup (optional)
```bash
docker-compose up
```

## 📁 Project Structure

```
dolphindive/
├── backend/          # Rails API
├── frontend/         # React + Vite app
├── shared/           # Shared types and utilities
├── docs/             # Project documentation
└── docker-compose.yml
```

## 🎮 Features

- 🐬 **Dolphin Companions** - 4 unique dolphin mascots with personalities
- 🫧 **Bubble Physics** - Interactive task bubbles with realistic physics
- 👥 **Team Collaboration** - Real-time updates and team management
- 🌊 **Ocean Themes** - Dynamic ocean environments with day/night cycles
- 🏆 **Achievement System** - Gamified productivity tracking
- 📊 **Analytics Dashboard** - Personal and team productivity metrics

## 📖 Documentation

- [Project Plan](docs/dolphindive-project-plan.md) - Comprehensive development plan
- [Current Steps](docs/dolphindive-current-steps.md) - Current development progress
- [Portfolio Ideas](docs/portfolio-project-ideas.md) - Feature inspiration

## 🛣️ Roadmap

- **Phase 1:** Project Initialization ✅
- **Phase 2:** Backend Development (Weeks 2-4)
- **Phase 3:** Frontend Development (Weeks 5-7)
- **Phase 4:** Ocean Theme Implementation (Week 8)
- **Phase 5:** Testing & Deployment (Weeks 9-10)

## 🤝 Contributing

This is a portfolio project demonstrating full-stack development skills with modern web technologies.

## 📄 License

MIT License - see LICENSE file for details

---

*Built with ❤️ and ocean waves*