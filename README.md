# 📋 Task Manager Application

> A modern, full-stack task management solution powered by .NET 8 and React with TypeScript

---

## What's Inside

This application combines a robust .NET 8 backend API with an elegant React frontend to deliver a seamless task management experience. Built with modern web technologies and best practices, it features intelligent offline support and a beautiful, responsive interface.

**Backend Stack:** .NET 8 Core • ASP.NET Web API • In-Memory Storage • Swagger Documentation  
**Frontend Stack:** React 18 • TypeScript • Axios • CSS3 • LocalStorage API

---

## ✨ Capabilities

**Task Operations**
- View your complete task list at a glance
- Create new tasks with custom descriptions
- Toggle completion status with a single click
- Remove unwanted tasks permanently

**Smart Features**
- Filter tasks by status (show all, active only, or completed)
- Automatic offline mode when backend is unreachable
- Data persistence through browser storage
- Real-time synchronization with backend API

**User Experience**
- Responsive design that works on any device
- Smooth animations and hover effects
- Intuitive interface requiring no learning curve
- Error handling with clear user feedback

---

## 🏗️ Architecture

```
TaskManager/
│
├─ Backend/
│  └─ TaskManagerAPI/
│     ├─ Program.cs                 → API endpoints & configuration
│     └─ TaskManagerAPI.csproj      → Project dependencies
│
└─ frontend/
   ├─ src/
   │  ├─ App.tsx                    → Core application logic
   │  ├─ App.css                    → Visual styling
   │  └─ index.tsx                  → Application entry point
   └─ package.json                  → Node dependencies
```

---

## 🎯 Getting Started

### System Requirements
- .NET 8 SDK installed on your machine
- Node.js version 18 or later

### Launch the Backend

Open your terminal and execute:

```bash
cd TaskManager/Backend/TaskManagerAPI
dotnet run
```

Your API server will be available at **http://localhost:5089**  
Explore the API documentation at **http://localhost:5089/swagger**

### Launch the Frontend

In a separate terminal window:

```bash
cd TaskManager/frontend
npm install  # Only needed on first run
npm start
```

Your browser will automatically open to **http://localhost:3000**

> **Note:** If your backend runs on a different port, update the `API_URL` constant in `src/App.tsx`

---

## 🔌 API Reference

| Method | Endpoint | Purpose | Request Body |
|--------|----------|---------|--------------|
| GET | `/api/tasks` | Retrieve all tasks | None |
| GET | `/api/tasks/{id}` | Retrieve specific task | None |
| POST | `/api/tasks` | Create new task | `{ "description": "string" }` |
| PUT | `/api/tasks/{id}` | Update existing task | `{ "description": "string", "isCompleted": boolean }` |
| DELETE | `/api/tasks/{id}` | Remove task | None |

**Example Request:**
```json
POST /api/tasks
{
  "description": "Complete project documentation"
}
```

---

## 🎮 User Guide

**Adding Tasks**  
Type your task description in the input field and press "Add Task" or hit Enter

**Managing Tasks**  
- Check the box to mark tasks complete
- Click the Delete button to remove tasks
- Use filter buttons to focus on specific task types

**Offline Support**  
The app automatically detects when the backend is unavailable and switches to local browser storage. Your data syncs back when connectivity is restored.

---

## 🎨 Design Highlights

The interface features a modern dark theme with glassmorphism effects, smooth animations, and a carefully chosen cyan color palette. Every interaction is designed to feel responsive and delightful.

- Fluid animations on task creation and completion
- Gradient backgrounds with subtle motion effects
- Hover states that provide clear visual feedback
- Mobile-optimized layout for on-the-go access

---

## 💾 Data Storage Strategy

The application intelligently manages your data across two storage systems:

**Connected Mode:** Tasks are stored in the backend's in-memory database, allowing real-time collaboration (note: data clears on server restart)

**Offline Mode:** Tasks are persisted in your browser's localStorage, ensuring you can work even without internet connectivity

The system automatically switches between modes based on backend availability, providing a seamless experience regardless of connection status.

---

## 🔧 Technical Notes

- CORS is configured to allow frontend-backend communication
- State management uses React Hooks for optimal performance
- All API responses are properly typed with TypeScript interfaces
- Error boundaries prevent crashes from propagating to users
- The backend provides Swagger UI for easy API exploration

---

## 📄 License & Usage

This project is an educational assignment demonstrating full-stack development patterns. Feel free to use it as a reference for learning modern web application architecture.

---

Built with ❤️ using .NET 8 and React