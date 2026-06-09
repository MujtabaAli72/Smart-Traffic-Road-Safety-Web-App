# Smart City Traffic Control & Road Safety Application

A fully responsive, production-ready React Single Page Application (SPA) designed to serve as the unified frontend for a Smart City's traffic monitoring and road safety system. Built with **React 18**, **Vite**, **Tailwind CSS**, and **Framer Motion**.

## 🌟 Key Features

1. **Dashboard UI:** Displays an interactive live traffic UI simulation, complete with moving cars, smart signals, and responsive real-time layout animations.
2. **Live Traffic Map:** Animated map component showcasing route congestion, flow improvements, density metrics, and accident severity meters.
3. **Smart Route Planner:** Intelligent AI route navigation mock with automated SVG path computation, time estimations, and safety scores.
4. **Safety Tips:** Intersection-observer-powered smart scrolling road safety guidelines.
5. **Emergency Action Hub:** Central dispatch interface to immediately request Medical, Police, or Fire assistance, complete with response delay metrics.

## 🚀 Built With

- **Framework:** [React 18](https://react.dev/)
- **Build Tool:** [Vite](https://vitejs.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Animations:** [Framer Motion](https://www.framer.com/motion/)
- **Icons:** [Lucide React](https://lucide.dev/)
- **Routing:** [React Router](https://reactrouter.com/)

## 🛠️ Getting Started Locally

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. Install all dependencies:
```bash
npm install
```

2. **(Optional) TomTom API Configuration:**
To enable the true live traffic layers from TomTom API, you will need to get an API key:
- Get your free key at: [developer.tomtom.com](https://developer.tomtom.com/)
- Copy `.env.example` to `.env` and paste your newly generated TomTom API key.
```bash
cp .env.example .env
```

3. Start the development server:
```bash
npm run dev
```

The application will launch on your local host (typically `http://localhost:5173`).

## 🛡️ License

This project is intended as a smart city management interface solution. All rights reserved.
