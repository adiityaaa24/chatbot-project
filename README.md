# Chatbot Project 🤖

A responsive chatbot web application built with **React and Vite**. The application provides an interactive chat interface with custom responses, persistent chat history, and reusable React components.

## Features

* 💬 Interactive chatbot interface
* ⚛️ Built with React functional components
* 💾 Persists chat messages using `localStorage`
* 🤖 Custom chatbot responses
* 🆔 Generates unique IDs using `crypto.randomUUID()`
* ⏳ Loading state for chatbot responses
* 🧩 Component-based architecture
* 📱 Responsive user interface
* 🎨 Custom CSS styling

## Tech Stack

* **React** — UI development
* **Vite** — Development server and build tool
* **JavaScript (ES6+)**
* **CSS** — Styling
* **LocalStorage** — Client-side chat persistence
* **SuperSimpleDev Chatbot** — Chatbot response handling

## Project Structure

```text
chatbot-project/
│
├── public/
│
├── src/
│   ├── assets/
│   │   ├── loading-spinner.gif
│   │   ├── profile-1.jpg
│   │   ├── robot.png
│   │   └── user.png
│   │
│   ├── components/
│   │   ├── ChatInput.jsx
│   │   ├── ChatInput.css
│   │   ├── ChatMessage.jsx
│   │   ├── ChatMessage.css
│   │   ├── ChatMessages.jsx
│   │   └── ChatMessages.css
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/adiityaaa24/chatbot-project.git
cd chatbot-project
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

The application will be available at the local URL provided by Vite, usually:

```text
http://localhost:5173/
```

## How It Works

The application is divided into reusable React components.

### App Component

`App.jsx` manages the main application state and stores the chat messages.

```text
User Input
    ↓
ChatInput
    ↓
Chat Messages State
    ↓
ChatMessages
    ↓
ChatMessage
```

### State Management

React's `useState` hook manages the conversation:

```javascript
const [chatMessages, setChatMessages] = useState(...)
```

### Persistent Chat History

Chat messages are stored in the browser's `localStorage`, allowing the conversation to remain available after refreshing the page.

```javascript
localStorage.setItem(
  'messages',
  JSON.stringify(chatMessages)
);
```

### Custom Responses

Custom chatbot responses can be registered using the chatbot library.

For example:

```javascript
Chatbot.addResponses({
  'kya kar raha hai': 'kuchh nahi',
  'goodbye': 'Goodbye. Have a great day!'
});
```

The application also demonstrates dynamic responses by generating unique IDs with:

```javascript
crypto.randomUUID()
```

## Future Improvements

* 🔐 Add user authentication
* 🗄️ Store conversations in a backend database
* 🤖 Integrate an AI/LLM API
* 💬 Support multiple conversations
* 🗑️ Add chat deletion functionality
* 📝 Add Markdown and code formatting
* ⚡ Add streaming responses
* 🌙 Add dark/light mode
* 📱 Further improve mobile responsiveness

## Learning Outcomes

This project helped practice:

* React component architecture
* React hooks (`useState`, `useEffect`)
* State management
* Browser local storage
* Event handling
* Reusable components
* API/library integration
* Modern JavaScript
* Vite development workflow

## Author

**Aditya Raj**

Built as a React project to practice component-based frontend development and interactive application design.
