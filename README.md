# Pure React Time Display

A simple demonstration of using **pure React** (without any build tools, bundlers, or complex setup) to create a real-time clock application.

## 🚀 What This Project Shows

This project demonstrates:

- **Pure React** implementation without Create React App, Vite, or any build tools
- **React Hooks** (`useState` and `useEffect`) for state management and side effects
- **Real-time updates** using `setInterval` to display the current time
- **React.createElement** API for creating React elements without JSX
- **CDN-based React** loading directly from unpkg

## 📁 Project Structure

```
01-pure-react/
├── index.html          # Main application file
├── final/
│   └── index.html      # Final reference implementation
└── README.md           # This file
```

## 🛠 Features

- ✅ Displays "Hello React!" header
- ✅ Shows current time that updates every second
- ✅ Uses React 18 with modern hooks
- ✅ No build process required - just open in browser
- ✅ Pure HTML + JavaScript implementation

## 🎯 How It Works

The application uses:

1. **React.createElement()** to create DOM elements
2. **React.useState()** to manage the current time state
3. **React.useEffect()** to set up a timer that updates every second
4. **ReactDOM.createRoot()** to render the app to the DOM

## 🚀 How to Run

1. Simply open `index.html` in any modern web browser
2. No installation or build process required!
3. The time will automatically start updating every second

## 💻 Code Highlights

```javascript
function App() {
  // State to hold current time
  const [time, setTime] = React.useState(new Date().toLocaleTimeString());

  // Effect to update time every second
  React.useEffect(() => {
    setInterval(() => {
      setTime(new Date().toLocaleTimeString());
    }, 1000);
  }, []);

  // Render header with time display
  return React.createElement(
    "header",
    null,
    "Hello React!",
    React.createElement("div", null, time)
  );
}
```

## 🎓 Learning Objectives

This project is perfect for understanding:

- React fundamentals without the complexity of modern tooling
- How React hooks work (`useState`, `useEffect`)
- React's createElement API
- Component lifecycle and state management
- Real-time data updates in React

## 🌐 Technologies Used

- **React 18** (loaded via CDN)
- **ReactDOM 18** (loaded via CDN)
- **Vanilla JavaScript**
- **HTML5**

## 📝 Notes

- This is a learning project focused on pure React concepts
- No JSX transpilation needed
- No bundlers or build tools required
- Perfect for beginners learning React fundamentals

---

_Created as a demonstration of pure React implementation for educational purposes._
