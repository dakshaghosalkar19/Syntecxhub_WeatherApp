# 🌤️ Weather App

A clean and responsive weather application built with **React** and **Vite** that fetches real-time weather data using the **OpenWeatherMap API**.

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-API-orange?style=for-the-badge&logo=openstreetmap&logoColor=white)

---

## ✨ Features

- 🔍 Search weather by any city name
- 🌡️ Displays current temperature in Celsius
- 💧 Shows humidity percentage
- 💨 Shows wind speed (km/h)
- 🖼️ Dynamic weather icons (Clear, Cloud, Drizzle, Rain, Snow)
- 📍 Defaults to **Mumbai** on load
- 🎨 Stylish gradient UI with the Poppins font

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | UI Library |
| Vite 8 | Build Tool & Dev Server |
| OpenWeatherMap API | Real-time Weather Data |
| CSS3 | Styling & Gradients |

---

## 📦 Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or above recommended)
- npm or yarn
- A free [OpenWeatherMap API key](https://openweathermap.org/api)

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/weather-app.git
cd weather-app
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the root of the project:

```env
VITE_APP_ID="your_openweathermap_api_key_here"
```

> ⚠️ **Never commit your `.env` file.** Make sure `.env` is listed in your `.gitignore`.

### 4. Start the development server

```bash
npm run dev
```

The app will be running at `http://localhost:5173`.

---

## 🔧 Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the development server with HMR |
| `npm run build` | Build the app for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint checks |

---

## 🗂️ Project Structure

```
weather-app/
├── public/
├── src/
│   ├── assets/              # Icons (search, clear, cloud, rain, etc.)
│   ├── components/
│   │   ├── Weather.jsx      # Main weather component
│   │   └── Weather.css      # Component styles
│   ├── App.jsx              # Root component
│   ├── main.jsx             # Entry point
│   └── index.css            # Global styles
├── .env                     # Environment variables (not committed)
├── index.html
├── package.json
└── vite.config.js
```

---

## 🌐 API Reference

This app uses the [OpenWeatherMap Current Weather API](https://openweathermap.org/current).

**Endpoint:**

```
GET https://api.openweathermap.org/data/2.5/weather?q={city}&units=metric&appid={API_KEY}
```

**Data used from the response:**

| Field | Description |
|---|---|
| `main.temp` | Temperature in Celsius |
| `main.humidity` | Humidity percentage |
| `wind.speed` | Wind speed in m/s |
| `weather[0].icon` | Icon code for weather condition |
| `name` | City name |

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> Built with ❤️ using React + Vite
