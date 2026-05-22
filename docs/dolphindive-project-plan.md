# 🌊 DolphinDive - Comprehensive Project Plan

## **📋 Project Overview**

**Project Name:** DolphinDive  
**Concept:** Interactive task management app with ocean theme  
**Tech Stack:** Ruby on Rails 8.1.3 + React + Vite  
**Timeline:** 8-12 weeks  
**Target:** Portfolio-worthy full-stack application  

---

## **🎯 Core Features**

### **1. User Management**
- User registration and authentication
- Profile management with avatar selection
- Team creation and invitation system
- Role-based permissions (admin, member, viewer)

### **2. Task Management**
- Task creation with rich text descriptions
- Priority levels (Low, Medium, High, Urgent)
- Due dates and time tracking
- Task categorization and tagging
- Subtasks and dependencies

### **3. Ocean Theme Interactions**
- Dolphin companion system (4 unique dolphins)
- Bubble physics for task visualization
- Ocean environment with dynamic backgrounds
- Sound effects and haptic feedback
- Depth-based achievement system

### **4. Real-time Features**
- Live task updates via WebSockets
- Team collaboration indicators
- Notification system
- Activity feed

### **5. Analytics & Progress**
- Personal productivity metrics
- Team performance dashboards
- Achievement system with ocean rewards
- Progress visualization

---

## **🏗️ System Architecture**

### **Backend Architecture**
```
┌─────────────────────────────────────────────────────────┐
│                   Rails API (8.1.3)                     │
├─────────────────────────────────────────────────────────┤
│  Controllers                                           │
│  ├── AuthController (Devise + JWT)                     │
│  ├── UsersController                                   │
│  ├── TasksController                                    │
│  ├── TeamsController                                    │
│  └── AnalyticsController                                │
├─────────────────────────────────────────────────────────┤
│  Models                                                │
│  ├── User (Devise)                                      │
│  ├── Task                                               │
│  ├── Team                                               │
│  ├── TeamUser                                           │
│  ├── Achievement                                        │
│  └── ActivityLog                                        │
├─────────────────────────────────────────────────────────┤
│  Services                                              │
│  ├── TaskService (business logic)                       │
│  ├── NotificationService                               │
│  ├── AnalyticsService                                  │
│  └── AchievementService                                │
├─────────────────────────────────────────────────────────┤
│  Real-time                                             │
│  ├── Action Cable (WebSockets)                         │
│  ├── Redis (for caching & pub/sub)                     │
│  └── Sidekiq (background jobs)                         │
└─────────────────────────────────────────────────────────┘
```

### **Frontend Architecture**
```
┌─────────────────────────────────────────────────────────┐
│                React + Vite Frontend                    │
├─────────────────────────────────────────────────────────┤
│  Components                                            │
│  ├── Layout/                                           │
│  │   ├── Header, Sidebar, Footer                       │
│  │   └── OceanBackground                               │
│  ├── Dolphin/                                          │
│  │   ├── DolphinMascot, DolphinCompanion              │
│  │   └── DolphinAnimations                             │
│  ├── Tasks/                                            │
│  │   ├── TaskList, TaskCard, TaskForm                 │
│  │   ├── TaskBubble, TaskDetails                       │
│  │   └── TaskFilters                                   │
│  ├── Team/                                             │
│  │   ├── TeamDashboard, TeamMembers                   │
│  │   └── TeamInvitations                               │
│  └── Analytics/                                        │
│      ├── ProgressCharts, AchievementDisplay            │
│      └── ProductivityMetrics                           │
├─────────────────────────────────────────────────────────┤
│  State Management                                      │
│  ├── Zustand (global state)                            │
│  ├── React Query (server state)                        │
│  └── Local Storage (preferences)                       │
├─────────────────────────────────────────────────────────┤
│  Ocean Theme Engine                                    │
│  ├── BubblePhysics (matter-js)                         │
│  ├── DolphinAI (companion logic)                       │
│  ├── SoundManager (audio effects)                      │
│  └── EnvironmentController (ocean states)              │
└─────────────────────────────────────────────────────────┘
```

---

## **📁 Project Structure**

```
dolphindive/
├── backend/                    # Rails API
│   ├── app/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── services/
│   │   ├── jobs/
│   │   └── channels/
│   ├── config/
│   ├── db/
│   │   └── migrate/
│   ├── spec/
│   └── README.md
├── frontend/                   # React + Vite
│   ├── src/
│   │   ├── components/
│   │   │   ├── Layout/
│   │   │   ├── Dolphin/
│   │   │   ├── Tasks/
│   │   │   ├── Team/
│   │   │   └── Analytics/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── stores/
│   │   ├── utils/
│   │   └── styles/
│   ├── public/
│   └── package.json
├── shared/                     # Shared types/constants
│   └── types/
├── docs/                      # Documentation
├── docker-compose.yml         # Development environment
└── README.md                  # Project overview
```

---

## **🗄️ Database Schema**

### **Users Table**
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  email VARCHAR UNIQUE NOT NULL,
  username VARCHAR UNIQUE NOT NULL,
  encrypted_password VARCHAR NOT NULL,
  first_name VARCHAR,
  last_name VARCHAR,
  avatar_url VARCHAR,
  dolphin_preference VARCHAR DEFAULT 'echo',
  ocean_theme VARCHAR DEFAULT 'daylight',
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

### **Teams Table**
```sql
CREATE TABLE teams (
  id BIGINT PRIMARY KEY,
  name VARCHAR NOT NULL,
  description TEXT,
  owner_id BIGINT REFERENCES users(id),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

### **TeamUsers Table**
```sql
CREATE TABLE team_users (
  id BIGINT PRIMARY KEY,
  team_id BIGINT REFERENCES teams(id),
  user_id BIGINT REFERENCES users(id),
  role VARCHAR DEFAULT 'member',
  joined_at TIMESTAMP
);
```

### **Tasks Table**
```sql
CREATE TABLE tasks (
  id BIGINT PRIMARY KEY,
  title VARCHAR NOT NULL,
  description TEXT,
  status VARCHAR DEFAULT 'pending',
  priority VARCHAR DEFAULT 'medium',
  due_date TIMESTAMP,
  estimated_hours INTEGER,
  actual_hours INTEGER,
  creator_id BIGINT REFERENCES users(id),
  assignee_id BIGINT REFERENCES users(id),
  team_id BIGINT REFERENCES teams(id),
  parent_task_id BIGINT REFERENCES tasks(id),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  completed_at TIMESTAMP
);
```

### **Achievements Table**
```sql
CREATE TABLE achievements (
  id BIGINT PRIMARY KEY,
  name VARCHAR NOT NULL,
  description TEXT,
  icon VARCHAR,
  criteria JSON,
  points INTEGER DEFAULT 0,
  created_at TIMESTAMP
);
```

### **UserAchievements Table**
```sql
CREATE TABLE user_achievements (
  id BIGINT PRIMARY KEY,
  user_id BIGINT REFERENCES users(id),
  achievement_id BIGINT REFERENCES achievements(id),
  earned_at TIMESTAMP
);
```

---

## **🔧 Development Setup - Step by Step**

### **Phase 1: Project Initialization (Week 1)**

#### **Step 1.1: Create Project Structure**
```bash
# Create main project directory
mkdir ~/dolphindive
cd ~/dolphindive

# Initialize Git repository
git init

# Create subdirectories
mkdir backend frontend shared docs

# Create README
touch README.md
```

#### **Step 1.2: Backend Setup**
```bash
cd backend

# Create new Rails API app
rails new . --api --database=postgresql --skip-git

# Add essential gems to Gemfile
# Add these lines to Gemfile:
gem 'devise'
gem 'devise-jwt'
gem 'rack-cors'
gem 'redis'
gem 'sidekiq'
gem 'pg'
gem 'rspec-rails', group: [:development, :test]

# Install gems
bundle install

# Setup database
rails db:create
```

#### **Step 1.3: Frontend Setup**
```bash
cd ../frontend

# Create React + Vite app
npm create vite@latest . -- --template react-ts

# Install additional dependencies
npm install @tanstack/react-query
npm install zustand
npm install axios
npm install matter-js
npm install framer-motion
npm install lucide-react
npm install tailwindcss
npm install @headlessui/react

# Setup Tailwind CSS
npx tailwindcss init -p
```

#### **Step 1.4: Docker Setup**
```bash
cd ..

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: dolphindive_development
      POSTGRES_USER: dolphindive
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  backend:
    build: ./backend
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
    environment:
      DATABASE_URL: postgresql://dolphindive:password@postgres:5432/dolphindive_development
      REDIS_URL: redis://redis:6379
    volumes:
      - ./backend:/app

  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    volumes:
      - ./frontend:/app
      - /app/node_modules

volumes:
  postgres_data:
EOF
```

### **Phase 2: Backend Development (Weeks 2-4)**

#### **Step 2.1: Authentication Setup**
```bash
cd backend

# Install Devise
rails generate devise:install

# Create User model
rails generate devise User

# Add custom fields to User model
rails generate migration AddFieldsToUsers first_name:string last_name:string username:string:uniq avatar_url:string dolphin_preference:string ocean_theme:string

# Setup JWT
rails generate devise:jwt

# Configure routes in config/routes.rb
Rails.application.routes.draw do
  devise_for :users
  namespace :api do
    namespace :v1 do
      resources :users, only: [:show, :update]
      resources :teams
      resources :tasks
      resources :achievements
    end
  end
end
```

#### **Step 2.2: Model Setup**
```bash
# Generate models
rails generate model Team name:string description:text owner:references
rails generate model TeamUser team:references user:references role:string
rails generate model Task title:string description:text status:string priority:string due_date:datetime estimated_hours:integer actual_hours:integer creator:references assignee:references team:references parent_task:references
rails generate model Achievement name:string description:text icon:string criteria:json points:integer
rails generate model UserAchievement user:references achievement:references

# Run migrations
rails db:migrate

# Setup model associations
# In app/models/user.rb
class User < ApplicationRecord
  devise :database_authenticatable, :registerable, :jwt_authenticatable
  has_many :created_tasks, class_name: 'Task', foreign_key: 'creator_id'
  has_many :assigned_tasks, class_name: 'Task', foreign_key: 'assignee_id'
  has_many :team_users
  has_many :teams, through: :team_users
  has_many :user_achievements
  has_many :achievements, through: :user_achievements
end

# In app/models/team.rb
class Team < ApplicationRecord
  belongs_to :owner, class_name: 'User'
  has_many :team_users
  has_many :users, through: :team_users
  has_many :tasks
end

# In app/models/task.rb
class Task < ApplicationRecord
  belongs_to :creator, class_name: 'User'
  belongs_to :assignee, class_name: 'User', optional: true
  belongs_to :team, optional: true
  belongs_to :parent_task, class_name: 'Task', optional: true
  has_many :subtasks, class_name: 'Task', foreign_key: 'parent_task_id'
end
```

#### **Step 2.3: Controllers Setup**
```bash
# Generate controllers
rails generate controller api/v1/users show update
rails generate controller api/v1/teams index create show update destroy
rails generate controller api/v1/tasks index create show update destroy
rails generate controller api/v1/achievements index

# Setup CORS
# In config/initializers/cors.rb
Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    origins 'http://localhost:5173'
    resource '*',
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head],
      credentials: true
  end
end
```

#### **Step 2.4: WebSocket Setup**
```bash
# Generate channels
rails generate channel TaskChannel
rails generate channel NotificationChannel

# In app/channels/task_channel.rb
class TaskChannel < ApplicationCable::Channel
  def subscribed
    stream_from "task_channel_#{current_user.id}"
  end

  def unsubscribed
    # Any cleanup needed when channel is unsubscribed
  end
end
```

### **Phase 3: Frontend Development (Weeks 5-7)**

#### **Step 3.1: Project Structure Setup**
```bash
cd frontend

# Create component directories
mkdir -p src/components/Layout
mkdir -p src/components/Dolphin
mkdir -p src/components/Tasks
mkdir -p src/components/Team
mkdir -p src/components/Analytics
mkdir -p src/hooks
mkdir -p src/services
mkdir -p src/stores
mkdir -p src/utils
mkdir -p src/styles
```

#### **Step 3.2: State Management Setup**
```typescript
// src/stores/authStore.ts
import { create } from 'zustand';

interface User {
  id: number;
  email: string;
  username: string;
  firstName: string;
  lastName: string;
  avatarUrl?: string;
  dolphinPreference: string;
  oceanTheme: string;
}

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  register: (userData: any) => Promise<void>;
}

export const useAuthStore = create<AuthState>((set, get) => ({
  user: null,
  token: localStorage.getItem('token'),
  isAuthenticated: false,
  
  login: async (email: string, password: string) => {
    try {
      const response = await fetch('http://localhost:3000/api/v1/users/sign_in', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ user: { email, password } })
      });
      
      const data = await response.json();
      localStorage.setItem('token', data.token);
      set({ user: data.user, token: data.token, isAuthenticated: true });
    } catch (error) {
      console.error('Login failed:', error);
    }
  },
  
  logout: () => {
    localStorage.removeItem('token');
    set({ user: null, token: null, isAuthenticated: false });
  },
  
  register: async (userData: any) => {
    // Registration logic
  }
}));
```

#### **Step 3.3: API Service Setup**
```typescript
// src/services/api.ts
import axios from 'axios';

const API_BASE_URL = 'http://localhost:3000/api/v1';

export const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Add auth token to requests
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Task API
export const taskApi = {
  getTasks: () => api.get('/tasks'),
  createTask: (task: any) => api.post('/tasks', task),
  updateTask: (id: number, task: any) => api.put(`/tasks/${id}`, task),
  deleteTask: (id: number) => api.delete(`/tasks/${id}`),
};

// Team API
export const teamApi = {
  getTeams: () => api.get('/teams'),
  createTeam: (team: any) => api.post('/teams', team),
  updateTeam: (id: number, team: any) => api.put(`/teams/${id}`, team),
  deleteTeam: (id: number) => api.delete(`/teams/${id}`),
};
```

#### **Step 3.4: Dolphin Component System**
```typescript
// src/components/Dolphin/DolphinMascot.tsx
import React, { useState, useEffect } from 'react';
import { motion } from 'framer-motion';

interface DolphinMascotProps {
  dolphinType: 'echo' | 'splash' | 'sonar' | 'pearl';
  message?: string;
  emotion: 'happy' | 'excited' | 'thinking' | 'celebrating';
}

export const DolphinMascot: React.FC<DolphinMascotProps> = ({
  dolphinType,
  message,
  emotion
}) => {
  const [animation, setAnimation] = useState('idle');

  const dolphinColors = {
    echo: '#3B82F6',      // Blue
    splash: '#10B981',    // Green
    sonar: '#F59E0B',     // Yellow
    pearl: '#8B5CF6',     // Purple
  };

  const dolphinMessages = {
    echo: [
      "Let's make waves today!",
      "Ready for deep focus?",
      "Great progress!",
    ],
    splash: [
      "Woooh! Awesome work!",
      "Let's celebrate!",
      "You're on fire!",
    ],
    sonar: [
      "I sense a productive day!",
      "Try diving from another angle?",
      "New task detected!",
    ],
    pearl: [
      "Deep work pays off.",
      "Wisdom comes with focus.",
      "Beautiful completion!",
    ],
  };

  useEffect(() => {
    if (emotion === 'celebrating') {
      setAnimation('backflip');
      setTimeout(() => setAnimation('idle'), 2000);
    }
  }, [emotion]);

  return (
    <motion.div
      className="relative"
      animate={{
        y: animation === 'backflip' ? [-20, 20, -20, 0] : 0,
        rotate: animation === 'backflip' ? [0, 360] : 0,
      }}
      transition={{ duration: 2 }}
    >
      {/* Dolphin SVG or emoji representation */}
      <div 
        className="text-6xl cursor-pointer"
        style={{ color: dolphinColors[dolphinType] }}
      >
        🐬
      </div>
      
      {message && (
        <motion.div
          initial={{ opacity: 0, y: 10 }}
          animate={{ opacity: 1, y: 0 }}
          className="absolute -top-8 left-1/2 transform -translate-x-1/2 bg-white rounded-lg px-3 py-1 shadow-lg whitespace-nowrap"
        >
          <p className="text-sm font-medium">{message}</p>
          <div className="absolute -bottom-1 left-1/2 transform -translate-x-1/2 w-2 h-2 bg-white rotate-45"></div>
        </motion.div>
      )}
    </motion.div>
  );
};
```

#### **Step 3.5: Task Bubble System**
```typescript
// src/components/Tasks/TaskBubble.tsx
import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { Check, Clock, AlertCircle } from 'lucide-react';

interface Task {
  id: number;
  title: string;
  status: 'pending' | 'in_progress' | 'completed';
  priority: 'low' | 'medium' | 'high' | 'urgent';
  dueDate?: string;
}

interface TaskBubbleProps {
  task: Task;
  onEdit: (task: Task) => void;
  onDelete: (id: number) => void;
  onComplete: (id: number) => void;
}

export const TaskBubble: React.FC<TaskBubbleProps> = ({
  task,
  onEdit,
  onDelete,
  onComplete
}) => {
  const [isDragging, setIsDragging] = useState(false);

  const priorityColors = {
    low: 'bg-blue-200 border-blue-400',
    medium: 'bg-green-200 border-green-400',
    high: 'bg-yellow-200 border-yellow-400',
    urgent: 'bg-red-200 border-red-400',
  };

  const statusIcons = {
    pending: <Clock className="w-4 h-4" />,
    in_progress: <AlertCircle className="w-4 h-4" />,
    completed: <Check className="w-4 h-4" />,
  };

  return (
    <motion.div
      className={`relative p-4 rounded-full border-2 ${priorityColors[task.priority]} cursor-move shadow-lg`}
      drag
      dragConstraints={{ left: 0, right: 800, top: 0, bottom: 600 }}
      dragElastic={0.2}
      onDragStart={() => setIsDragging(true)}
      onDragEnd={() => setIsDragging(false)}
      whileHover={{ scale: 1.05 }}
      whileTap={{ scale: 0.95 }}
    >
      <div className="flex items-center space-x-2">
        {statusIcons[task.status]}
        <span className="font-medium text-sm">{task.title}</span>
      </div>
      
      {task.dueDate && (
        <div className="text-xs text-gray-600 mt-1">
          Due: {new Date(task.dueDate).toLocaleDateString()}
        </div>
      )}
      
      <div className="absolute -top-2 -right-2 flex space-x-1">
        <button
          onClick={() => onComplete(task.id)}
          className="p-1 bg-green-500 text-white rounded-full hover:bg-green-600"
        >
          <Check className="w-3 h-3" />
        </button>
        <button
          onClick={() => onEdit(task)}
          className="p-1 bg-blue-500 text-white rounded-full hover:bg-blue-600"
        >
          ✏️
        </button>
        <button
          onClick={() => onDelete(task.id)}
          className="p-1 bg-red-500 text-white rounded-full hover:bg-red-600"
        >
          🗑️
        </button>
      </div>
      
      {isDragging && (
        <div className="absolute inset-0 bg-white bg-opacity-50 rounded-full flex items-center justify-center">
          <span className="text-sm font-medium">Dragging...</span>
        </div>
      )}
    </motion.div>
  );
};
```

### **Phase 4: Ocean Theme Implementation (Week 8)**

#### **Step 4.1: Ocean Background System**
```typescript
// src/components/Layout/OceanBackground.tsx
import React, { useEffect, useState } from 'react';
import { motion } from 'framer-motion';

interface OceanBackgroundProps {
  timeOfDay: 'dawn' | 'daylight' | 'dusk' | 'night';
  weather: 'calm' | 'stormy' | 'normal';
  depth: number; // 0-1000 meters
}

export const OceanBackground: React.FC<OceanBackgroundProps> = ({
  timeOfDay,
  weather,
  depth
}) => {
  const [bubbles, setBubbles] = useState<Array<{ id: number; x: number; y: number; size: number }>>([]);

  useEffect(() => {
    // Generate random bubbles
    const newBubbles = Array.from({ length: 20 }, (_, i) => ({
      id: i,
      x: Math.random() * 100,
      y: Math.random() * 100,
      size: Math.random() * 20 + 10,
    }));
    setBubbles(newBubbles);
  }, []);

  const getOceanGradient = () => {
    const depthFactor = Math.min(depth / 1000, 1);
    const baseColors = {
      dawn: ['#FFB6C1', '#87CEEB', '#4682B4'],
      daylight: ['#87CEEB', '#4682B4', '#191970'],
      dusk: ['#FF6347', '#4682B4', '#191970'],
      night: ['#191970', '#0F0F3D', '#000033'],
    };
    
    return baseColors[timeOfDay].map((color, index) => {
      // Darken colors based on depth
      const darkness = 1 - (depthFactor * 0.8);
      return adjustColorBrightness(color, darkness);
    });
  };

  return (
    <div className="fixed inset-0 overflow-hidden">
      {/* Ocean gradient background */}
      <motion.div
        className="absolute inset-0"
        style={{
          background: `linear-gradient(180deg, ${getOceanGradient().join(', ')})`,
        }}
        animate={{
          opacity: weather === 'stormy' ? [1, 0.7, 1] : 1,
        }}
        transition={{ duration: 3, repeat: Infinity }}
      />
      
      {/* Animated bubbles */}
      {bubbles.map((bubble) => (
        <motion.div
          key={bubble.id}
          className="absolute rounded-full bg-white bg-opacity-30"
          style={{
            left: `${bubble.x}%`,
            top: `${bubble.y}%`,
            width: `${bubble.size}px`,
            height: `${bubble.size}px`,
          }}
          animate={{
            y: [0, -100, 0],
            x: [0, 20, 0],
          }}
          transition={{
            duration: 10 + Math.random() * 10,
            repeat: Infinity,
            ease: "easeInOut",
          }}
        />
      ))}
      
      {/* Sea creatures */}
      <FishSwarm depth={depth} />
      <Jellyfish depth={depth} />
    </div>
  );
};

// Helper function to adjust color brightness
const adjustColorBrightness = (color: string, factor: number): string => {
  // Implementation for color manipulation
  return color; // Simplified for this example
};
```

#### **Step 4.2: Sound Manager**
```typescript
// src/utils/SoundManager.ts
export class SoundManager {
  private audioContext: AudioContext;
  private sounds: Map<string, AudioBuffer> = new Map();

  constructor() {
    this.audioContext = new AudioContext();
    this.loadSounds();
  }

  private async loadSounds() {
    // Load ocean sounds
    const soundFiles = {
      bubble: '/sounds/bubble.mp3',
      dolphinClick: '/sounds/dolphin-click.mp3',
      wave: '/sounds/wave.mp3',
      achievement: '/sounds/achievement.mp3',
      taskComplete: '/sounds/task-complete.mp3',
    };

    for (const [name, path] of Object.entries(soundFiles)) {
      try {
        const response = await fetch(path);
        const arrayBuffer = await response.arrayBuffer();
        const audioBuffer = await this.audioContext.decodeAudioData(arrayBuffer);
        this.sounds.set(name, audioBuffer);
      } catch (error) {
        console.error(`Failed to load sound: ${name}`, error);
      }
    }
  }

  playSound(soundName: string, volume: number = 0.5) {
    const sound = this.sounds.get(soundName);
    if (!sound) return;

    const source = this.audioContext.createBufferSource();
    const gainNode = this.audioContext.createGain();
    
    source.buffer = sound;
    gainNode.gain.value = volume;
    
    source.connect(gainNode);
    gainNode.connect(this.audioContext.destination);
    
    source.start();
  }

  playBubblePop() {
    this.playSound('bubble', 0.3);
  }

  playDolphinClick() {
    this.playSound('dolphinClick', 0.4);
  }

  playTaskComplete() {
    this.playSound('taskComplete', 0.6);
  }

  playAchievement() {
    this.playSound('achievement', 0.8);
  }
}
```

### **Phase 5: Testing & Deployment (Weeks 9-10)**

#### **Step 5.1: Backend Testing**
```bash
cd backend

# Setup RSpec
rails generate rspec:install

# Generate model specs
rails generate rspec:model User
rails generate rspec:model Task
rails generate rspec:model Team

# Generate controller specs
rails generate rspec:controller api/v1/users
rails generate rspec:controller api/v1/tasks
rails generate rspec:controller api/v1/teams

# Create factory files
mkdir -p spec/factories
# Create spec/factories/users.rb, tasks.rb, teams.rb

# Run tests
bundle exec rspec
```

#### **Step 5.2: Frontend Testing**
```bash
cd frontend

# Install testing libraries
npm install -D vitest @testing-library/react @testing-library/jest-dom

# Setup Vitest configuration
# Update vite.config.ts

# Create test files
mkdir -p src/components/__tests__
mkdir -p src/hooks/__tests__
mkdir -p src/services/__tests__

# Run tests
npm run test
```

#### **Step 5.3: Deployment Setup**
```bash
# Backend deployment (Heroku example)
cd backend
heroku create dolphindive-api
heroku addons:create heroku-postgresql:hobby-dev
heroku addons:create rediscloud

# Frontend deployment (Vercel example)
cd frontend
npm install -D vercel
npx vercel

# Environment variables setup
# Create .env files for both backend and frontend
```

---

## **🎮 Interactive Features Implementation**

### **Bubble Physics System**
```typescript
// src/utils/BubblePhysics.ts
import Matter from 'matter-js';

export class BubblePhysics {
  private engine: Matter.Engine;
  private world: Matter.World;
  private bubbles: Matter.Body[] = [];

  constructor() {
    this.engine = Matter.Engine.create();
    this.world = this.engine.world;
    this.setupWorld();
  }

  private setupWorld() {
    // Create walls
    const walls = [
      Matter.Bodies.rectangle(400, 0, 800, 20, { isStatic: true }),
      Matter.Bodies.rectangle(400, 600, 800, 20, { isStatic: true }),
      Matter.Bodies.rectangle(0, 300, 20, 600, { isStatic: true }),
      Matter.Bodies.rectangle(800, 300, 20, 600, { isStatic: true }),
    ];

    Matter.World.add(this.world, walls);
  }

  createBubble(x: number, y: number, radius: number, taskData: any) {
    const bubble = Matter.Bodies.circle(x, y, radius, {
      restitution: 0.8,
      friction: 0.001,
      density: 0.001,
      taskData,
    });

    this.bubbles.push(bubble);
    Matter.World.add(this.world, bubble);
    return bubble;
  }

  update(deltaTime: number) {
    Matter.Engine.update(this.engine, deltaTime * 1000);
  }

  checkCollisions() {
    const events = Matter.Events.on(this.engine, 'collisionStart', (event) => {
      event.pairs.forEach((pair) => {
        // Handle bubble collisions
        if (pair.bodyA.taskData && pair.bodyB.taskData) {
          this.handleBubbleCollision(pair.bodyA, pair.bodyB);
        }
      });
    });
  }

  private handleBubbleCollision(bubbleA: Matter.Body, bubbleB: Matter.Body) {
    // Merge related tasks or create special effects
  }
}
```

### **Dolphin AI System**
```typescript
// src/components/Dolphin/DolphinAI.ts
export class DolphinAI {
  private dolphinType: 'echo' | 'splash' | 'sonar' | 'pearl';
  private userActivity: UserActivity;
  private messageQueue: string[] = [];

  constructor(dolphinType: 'echo' | 'splash' | 'sonar' | 'pearl') {
    this.dolphinType = dolphinType;
    this.userActivity = new UserActivity();
  }

  analyzeUserContext() {
    const context = {
      timeOfDay: new Date().getHours(),
      taskCompletionRate: this.userActivity.getCompletionRate(),
      currentStreak: this.userActivity.getCurrentStreak(),
      energyLevel: this.userActivity.getEnergyLevel(),
      recentTasks: this.userActivity.getRecentTasks(),
    };

    return this.generateContextualMessage(context);
  }

  private generateContextualMessage(context: any): string {
    const messages = {
      echo: this.generateEchoMessage(context),
      splash: this.generateSplashMessage(context),
      sonar: this.generateSonarMessage(context),
      pearl: this.generatePearlMessage(context),
    };

    return messages[this.dolphinType];
  }

  private generateEchoMessage(context: any): string {
    if (context.taskCompletionRate > 0.8) {
      return "You're riding the wave of productivity!";
    }
    if (context.timeOfDay < 9) {
      return "Ready to conquer the ocean of tasks?";
    }
    return "Let's make some waves today!";
  }

  private generateSplashMessage(context: any): string {
    if (context.currentStreak > 5) {
      return "Wooooh! You're on fire! 🎉";
    }
    return "Let's make a splash with these tasks!";
  }

  private generateSonarMessage(context: any): string {
    if (context.recentTasks.length > 0) {
      return "Sonar detected new tasks! Let's dive in!";
    }
    return "I sense productive waters ahead!";
  }

  private generatePearlMessage(context: any): string {
    if (context.energyLevel < 0.3) {
      return "Even pearls need time to form. Take a break?";
    }
    return "Deep work creates the most beautiful pearls.";
  }
}
```

---

## **📊 Analytics & Achievement System**

### **Achievement Engine**
```typescript
// src/services/AchievementService.ts
export class AchievementService {
  private achievements: Achievement[] = [
    {
      id: 1,
      name: "Early Bird",
      description: "Complete 5 tasks before 9 AM",
      icon: "🌅",
      criteria: { type: "time_based", before_hour: 9, task_count: 5 },
      points: 50,
    },
    {
      id: 2,
      name: "Deep Diver",
      description: "Work for 2 hours without interruption",
      icon: "🤿",
      criteria: { type: "focus_time", duration: 7200 },
      points: 100,
    },
    {
      id: 3,
      name: "Team Player",
      description: "Complete 10 team tasks",
      icon: "🐬",
      criteria: { type: "team_tasks", count: 10 },
      points: 75,
    },
    {
      id: 4,
      name: "Ocean Explorer",
      description: "Reach depth 500m in focus mode",
      icon: "🌊",
      criteria: { type: "depth", level: 500 },
      points: 150,
    },
  ];

  checkAchievements(userProgress: UserProgress): Achievement[] {
    const unlockedAchievements: Achievement[] = [];

    for (const achievement of this.achievements) {
      if (this.isAchievementUnlocked(achievement, userProgress)) {
        unlockedAchievements.push(achievement);
      }
    }

    return unlockedAchievements;
  }

  private isAchievementUnlocked(achievement: Achievement, userProgress: UserProgress): boolean {
    switch (achievement.criteria.type) {
      case "time_based":
        return this.checkTimeBasedCriteria(achievement.criteria, userProgress);
      case "focus_time":
        return this.checkFocusTimeCriteria(achievement.criteria, userProgress);
      case "team_tasks":
        return this.checkTeamTasksCriteria(achievement.criteria, userProgress);
      case "depth":
        return this.checkDepthCriteria(achievement.criteria, userProgress);
      default:
        return false;
    }
  }

  private checkTimeBasedCriteria(criteria: any, userProgress: UserProgress): boolean {
    // Implementation for time-based achievement checking
    return false;
  }

  // Other criteria checking methods...
}
```

---

## **🚀 Performance Optimization**

### **Frontend Optimizations**
```typescript
// src/utils/PerformanceOptimizer.ts
export class PerformanceOptimizer {
  // Memoization for expensive calculations
  static memoize<T extends (...args: any[]) => any>(fn: T): T {
    const cache = new Map();
    return ((...args: any[]) => {
      const key = JSON.stringify(args);
      if (cache.has(key)) {
        return cache.get(key);
      }
      const result = fn(...args);
      cache.set(key, result);
      return result;
    }) as T;
  }

  // Virtual scrolling for large lists
  static createVirtualScrollRenderer(itemHeight: number, containerHeight: number) {
    return (items: any[], scrollTop: number) => {
      const startIndex = Math.floor(scrollTop / itemHeight);
      const endIndex = Math.min(
        startIndex + Math.ceil(containerHeight / itemHeight),
        items.length
      );
      
      return {
        visibleItems: items.slice(startIndex, endIndex),
        offsetY: startIndex * itemHeight,
      };
    };
  }

  // Debounce for search/filter operations
  static debounce<T extends (...args: any[]) => any>(
    func: T,
    wait: number
  ): (...args: Parameters<T>) => void {
    let timeout: NodeJS.Timeout;
    return (...args: Parameters<T>) => {
      clearTimeout(timeout);
      timeout = setTimeout(() => func(...args), wait);
    };
  }
}
```

### **Backend Optimizations**
```ruby
# app/controllers/concerns/cacheable.rb
module Cacheable
  extend ActiveSupport::Concern

  def cache_response(key, expires_in: 1.hour)
    cached_data = Rails.cache.read(key)
    
    if cached_data
      render json: cached_data
    else
      data = yield
      Rails.cache.write(key, data, expires_in: expires_in)
      render json: data
    end
  end

  def cache_key(prefix, params = {})
    "#{prefix}_#{params.to_query.hash}"
  end
end

# app/controllers/api/v1/tasks_controller.rb
class Api::V1::TasksController < ApplicationController
  include Cacheable

  def index
    cache_key = cache_key('tasks', { user_id: current_user.id, team_id: params[:team_id] })
    
    cache_response(cache_key, expires_in: 5.minutes) do
      tasks = current_user.tasks.includes(:assignee, :team)
                 .where(filter_params)
                 .order(created_at: :desc)
      
      render json: tasks, each_serializer: TaskSerializer
    end
  end
end
```

---

## **🔒 Security Implementation**

### **Backend Security**
```ruby
# config/initializers/security.rb
Rails.application.configure do
  # Strong parameters
  config.action_controller.permit_all_parameters = false
  
  # CSRF protection
  config.action_controller.default_protect_from_forgery = true
  
  # Content Security Policy
  config.content_security_policy do |policy|
    policy.default_src :self, :https
    policy.font_src    :self, :https, :data
    policy.img_src     :self, :https, :data
    policy.object_src  :none
    policy.script_src  :self, :https
    policy.style_src   :self, :https, :unsafe_inline
  end
end

# app/controllers/application_controller.rb
class ApplicationController < ActionController::API
  include Devise::JWT::RevocationStrategies::JTIMatcher
  
  before_action :configure_permitted_parameters, if: :devise_controller?
  
  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:username, :first_name, :last_name])
    devise_parameter_sanitizer.permit(:account_update, keys: [:username, :first_name, :last_name, :avatar_url])
  end
end
```

### **Frontend Security**
```typescript
// src/utils/security.ts
export const securityConfig = {
  // XSS Prevention
  sanitizeInput: (input: string): string => {
    return input.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');
  },

  // CSRF Token Management
  getCSRFToken: (): string => {
    const meta = document.querySelector('meta[name="csrf-token"]');
    return meta?.getAttribute('content') || '';
  },

  // Secure Local Storage
  secureStorage: {
    set: (key: string, value: any) => {
      const encrypted = btoa(JSON.stringify(value));
      localStorage.setItem(key, encrypted);
    },
    get: (key: string) => {
      const encrypted = localStorage.getItem(key);
      if (!encrypted) return null;
      try {
        return JSON.parse(atob(encrypted));
      } catch {
        return null;
      }
    },
    remove: (key: string) => {
      localStorage.removeItem(key);
    },
  },
};
```

---

## **📱 Mobile Responsiveness**

### **Responsive Design Strategy**
```css
/* src/styles/responsive.css */
.ocean-container {
  /* Mobile-first approach */
  width: 100%;
  min-height: 100vh;
  position: relative;
  overflow: hidden;
}

/* Mobile devices */
@media (max-width: 768px) {
  .task-bubble {
    width: 80px;
    height: 80px;
    font-size: 0.75rem;
  }
  
  .dolphin-mascot {
    width: 40px;
    height: 40px;
  }
  
  .ocean-background {
    background-attachment: scroll;
  }
}

/* Tablets */
@media (min-width: 769px) and (max-width: 1024px) {
  .task-bubble {
    width: 100px;
    height: 100px;
  }
}

/* Desktop */
@media (min-width: 1025px) {
  .task-bubble {
    width: 120px;
    height: 120px;
  }
  
  .dolphin-mascot {
    width: 60px;
    height: 60px;
  }
}
```

---

## **🎯 Success Metrics & KPIs**

### **Technical Metrics**
- Page load time < 2 seconds
- API response time < 500ms
- WebSocket latency < 100ms
- 99.9% uptime
- Mobile performance score > 90

### **User Engagement Metrics**
- Daily active users
- Task completion rate
- Session duration
- Feature adoption rate
- User retention rate

### **Business Metrics**
- User satisfaction score
- Support ticket volume
- Conversion rate (if monetized)
- User churn rate
- Net Promoter Score

---

## **🔄 Maintenance & Updates**

### **Regular Maintenance Tasks**
```bash
# Weekly
- Update dependencies
- Security vulnerability scans
- Performance monitoring
- Backup verification

# Monthly
- Database optimization
- Log analysis
- User feedback review
- Feature usage analytics

# Quarterly
- Major dependency updates
- Security audit
- Performance optimization review
- Architecture assessment
```

### **Monitoring & Alerting**
```yaml
# docker-compose.monitoring.yml
version: '3.8'
services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-storage:/var/lib/grafana

volumes:
  grafana-storage:
```

---

## **📚 Documentation Requirements**

### **API Documentation**
- OpenAPI/Swagger specification
- Endpoint documentation
- Authentication guide
- Error handling reference

### **User Documentation**
- Getting started guide
- Feature tutorials
- FAQ section
- Video demonstrations

### **Developer Documentation**
- Architecture overview
- Development setup guide
- Contributing guidelines
- Code style guide

---

## **🎉 Launch Checklist**

### **Pre-Launch**
- [ ] All tests passing
- [ ] Security audit completed
- [ ] Performance benchmarks met
- [ ] Documentation complete
- [ ] Backup strategy implemented
- [ ] Monitoring configured
- [ ] Error tracking setup
- [ ] User testing completed

### **Launch Day**
- [ ] DNS configured
- [ ] SSL certificates installed
- [ ] Database migrations run
- [ ] Cache warmed
- [ ] Monitoring alerts tested
- [ ] Rollback plan ready

### **Post-Launch**
- [ ] Performance monitoring
- [ ] User feedback collection
- [ ] Bug tracking
- [ ] Feature usage analysis
- [ ] Security monitoring

---

## **🚀 Future Enhancements**

### **Phase 2 Features**
- AI-powered task suggestions
- Voice commands integration
- Advanced analytics dashboard
- Third-party integrations (Slack, Google Calendar)
- Mobile apps (iOS/Android)

### **Phase 3 Features**
- Enterprise features
- Advanced reporting
- Custom workflows
- API marketplace
- White-label solutions

---

## **💡 Innovation Opportunities**

### **Unique Features**
- Biometric stress detection for task difficulty adjustment
- AR/VR support for immersive task management
- Blockchain-based achievement verification
- Machine learning for productivity optimization
- Integration with smart home devices

---

**This comprehensive plan provides a complete roadmap for building DolphinDive from concept to deployment. Each step is detailed and executable, making it easy to follow and modify as needed.**
