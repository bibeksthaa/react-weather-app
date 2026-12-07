# SkyCast – Multi-Page React Weather App

A responsive, client-side weather app built with **React 18**, **React Router 6** and **Vite**.
It shows live temperature, humidity and conditions for major world cities, and remembers your
temperature unit and theme using `localStorage`.

**Author:** Bibek Shrestha

## Features
- **Three routes** with a shared navbar and no full-page reloads: Home (`/`), About (`/about`), Contact (`/contact`), plus a 404 page
- **Live weather** for a default city (Kathmandu) as soon as the app loads (`useEffect` on mount)
- **Controlled `<select>`** with 7 cities; changing it fetches new data automatically
- **Temperature, humidity, conditions**, plus “feels like” and wind speed
- **°C / °F toggle** and **light / dark theme**, both saved in `localStorage`
- **Accessible contact form** with paired `<label htmlFor>` / `id`, validation and error messages
- Request cancellation with `AbortController` (no race conditions, no infinite renders)
- Responsive layout down to mobile widths

## Why Open-Meteo?
[Open-Meteo](https://open-meteo.com/) is a free, open-source weather REST API that:
- **needs no API key or sign-up**, so the app works immediately after cloning;
- returns current temperature, humidity and a WMO weather code in one request;
- converts to Fahrenheit on the server (`temperature_unit=fahrenheit`);
- is free for non-commercial use.

Example request made by the app:
```
https://api.open-meteo.com/v1/forecast?latitude=27.7172&longitude=85.324&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,wind_speed_10m&temperature_unit=celsius&timezone=auto
```

## Local setup
Requires **Node.js 18+**.
```bash
git clone https://github.com/<your-username>/react-weather-app.git
cd react-weather-app
npm install
npm run dev          # open the URL shown, e.g. http://localhost:5173
```
Production build:
```bash
npm run build
npm run preview
```

## Environment variables / API keys
**No API key is required.** One optional variable is supported:

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `VITE_WEATHER_BASE_URL` | No | `https://api.open-meteo.com/v1/forecast` | Point the app to another Open-Meteo host |

To use it, copy `.env.example` to `.env` and edit the value. `.env` is git-ignored.

## Project structure
```
src/
├── main.jsx                    # BrowserRouter + SettingsProvider
├── App.jsx                     # Navbar + <Routes>
├── components/
│   ├── Navbar.jsx              # shared navigation (NavLink) + theme toggle
│   ├── CitySelect.jsx          # controlled <select>
│   ├── UnitToggle.jsx          # °C / °F switch
│   └── WeatherCard.jsx         # weather display
├── pages/
│   ├── Home.jsx                # dashboard, data fetching with useEffect
│   ├── About.jsx               # build stack
│   ├── Contact.jsx             # accessible form
│   └── NotFound.jsx            # 404
├── context/SettingsContext.jsx # global unit + theme state
├── hooks/useLocalStorage.js    # state synced to localStorage
├── services/weatherApi.js      # Open-Meteo requests + weather codes
├── data/cities.js              # city list with coordinates
└── styles/App.css              # light/dark themes, responsive layout
```

## Deployment note
Because routing happens in the browser, a static host must serve `index.html` for every path
(e.g. Netlify `_redirects`: `/* /index.html 200`). `npm run dev` and `npm run preview` already do this.
