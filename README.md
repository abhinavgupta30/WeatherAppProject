# 🌤️ Weather App

A clean, responsive weather application that displays real-time weather data based on your current location or any searched city — powered by the OpenWeatherMap API.

🔗 **Live Demo:** [https://snazzy-treacle-a32d1e.netlify.app/](https://snazzy-treacle-a32d1e.netlify.app/)

---

## 📸 Preview

> Search weather by city or allow location access to get your local weather instantly.

---

## ✨ Features

- 📍 **Location-based weather** — detects your current location via browser geolocation
- 🔍 **City search** — search weather for any city worldwide
- 🌡️ **Live weather data** — temperature, weather description, and condition icon
- 💨 **Weather parameters** — wind speed, humidity, and cloud coverage
- 🏳️ **Country flag** — displays the flag of the city's country
- 💾 **Session storage** — remembers your location during the session so it doesn't ask every time
- 📱 **Responsive design** — works on mobile and desktop

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| Styling | CSS3 (Custom Properties, Flexbox) |
| Logic | Vanilla JavaScript (ES6+) |
| API | [OpenWeatherMap API](https://openweathermap.org/api) |
| Fonts | Google Fonts — Merriweather Sans |
| Flags | [FlagCDN](https://flagcdn.com/) |
| Deployment | Netlify |

> No frameworks. No build tools. No dependencies.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/abhinavgupta30/WeatherAppProject.git
cd WeatherAppProject
```

### 2. Get an API Key

1. Sign up at [openweathermap.org](https://openweathermap.org/api)
2. Go to your profile → **API Keys**
3. Copy your key

### 3. Add your API Key

Open `index.js` and replace the API key on line 13:

```js
const API_KEY = "your_api_key_here";
```

### 4. Run the project

Open `index.html` directly in your browser, **or** use VS Code's Live Server extension for full geolocation support:

```
Right-click index.html → Open with Live Server
```

> ⚠️ Geolocation may not work on `file://` URLs. Use Live Server or deploy to a server.

---

## 📁 Project Structure

```
WeatherAppProject/
├── index.html        # Main HTML file (entry point)
├── styles.css        # All styling
├── index.js          # App logic — tabs, API calls, geolocation
└── assets/
    ├── favicon.ico
    ├── loading.gif
    ├── search.png
    ├── location.png
    ├── wind.png
    ├── humidity.png
    ├── cloud.png
    └── not-found.png
```

---

## 🌐 API Reference

This project uses the [OpenWeatherMap Current Weather API](https://openweathermap.org/current):

```
GET https://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric
GET https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={API_KEY}&units=metric
```

---

## ⚠️ Known Limitations

- API key is stored in client-side JS — not suitable for production without a backend proxy
- No error UI shown when city is not found (console-only handling)
- Geolocation requires HTTPS or localhost

---

## 🙋‍♂️ Author

**Abhinav Gupta**
- GitHub: [@abhinavgupta30](https://github.com/abhinavgupta30)
- LinkedIn: [linkedin.com/in/abhinavgupta30](https://linkedin.com/in/abhinavgupta30)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
