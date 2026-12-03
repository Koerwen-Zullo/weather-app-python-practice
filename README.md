<div align="center">

<!-- Animated Neon Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,50:6a00f4,100:00f5d4&height=200&section=header&text=WEATHER%20APP%20PY&fontSize=48&fontColor=00f5d4&fontAlignY=38&desc=PyQt5%20and%20OpenWeatherMap%20Desktop%20App&descAlignY=58&descColor=ff007f" width="100%" />

<!-- Neon Typing Tagline -->
<a href="https://github.com/Koerwen-Zullo/weather-app-python-practice">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00F5D4&center=true&vCenter=true&width=680&lines=Python+and+PyQt5+Fixed+600x600+GUI;Live+OpenWeatherMap+Current+Weather+API;Kelvin+to+Celsius+Conversion+and+Icons;HTTP+Status+and+Network+Error+Handling" alt="Typing SVG" />
</a>

<br/>

<!-- Neon Shields.io Badges -->
![Python](https://img.shields.io/badge/LANG-PYTHON%203-090d16?style=for-the-badge&logo=python&logoColor=00f5d4&labelColor=141b2d&color=00f5d4)
![PyQt5](https://img.shields.io/badge/GUI-PYQT5-090d16?style=for-the-badge&logo=qt&logoColor=ff007f&labelColor=141b2d&color=ff007f)
![Requests](https://img.shields.io/badge/HTTP-REQUESTS-090d16?style=for-the-badge&logo=python&logoColor=9b5de5&labelColor=141b2d&color=9b5de5)
![OpenWeatherMap](https://img.shields.io/badge/API-OPENWEATHERMAP-090d16?style=for-the-badge&logo=icloud&logoColor=00bbf9&labelColor=141b2d&color=00bbf9)

</div>

---

## `⚡` Overview

**weather-app-python-practice** is a compact Python desktop GUI application built with **PyQt5** and **requests** that fetches real-time weather data from the **OpenWeatherMap** Current Weather API (`data/2.5/weather`) inside a fixed `600×600` window[cite: 6].

> [!NOTE]
> **Security Note:** An OpenWeatherMap API key is currently written inline inside `get_weather()` in `weather-app.py`—move it to an environment variable (`os.getenv("OPENWEATHER_API_KEY")`) and rotate the key before keeping it in a public repository[cite: 6].

---

## `✦` Core Features & UI Components

| Component / Method | Role | Behavior |
| :--- | :--- | :--- |
| **`🖥️` `WeatherApp` UI** | `initUI()` | Builds a vertical `QVBoxLayout` (`600×600` fixed window) with city input, action button, temperature readout, weather icon label, and condition description. |
| **`🌐` API Client** | `get_weather()` | Uppercases city input, queries OpenWeatherMap via `requests.get()`, converts Kelvin to Celsius (`- 273.15`), and updates the UI. |
| **`🎭` Condition Mapper** | `get_weather_emoji()` | Maps OpenWeatherMap condition IDs (`200–804`) to weather symbols (`⛈`, `🌦`, `🌧`, `❄`, `🌫`, `🌋`, `💨`, `🌪`, `☀`, `☁`). |
| **`🛡️` Error Handling** | `display_error()` & `except` blocks | Handles HTTP status codes (`400`, `401`, `403`, `404`, `500`, `502`, `503`, `504`) in the UI and logs connection/timeout/redirect/request exceptions. |[cite: 6]

---

## `🧬` Execution Flow

```mermaid
flowchart LR
    Input([City Name Input<br/>QLineEdit]) -->|Click Button| Fetch[get_weather<br/>requests.get]
    Fetch -->|200 OK| Parse[Kelvin to Celsius<br/>& Weather ID]
    Parse --> UI[display_weather<br/>Temp, Symbol, Desc]
    Fetch -->|HTTPError| Match[HTTP Status Switch<br/>400–504]
    Match --> ErrUI[display_error<br/>30px Alert Text]
    Fetch -->|Network Error| NetErr[Connection / Timeout<br/>Console Log]
```[cite: 6]

---

## `📂` Directory Structure

```text
weather-app-python-practice/
└── weather-app.py          # PyQt5 GUI widget, OpenWeatherMap API client, & error handlers
```[cite: 6]

---

## `🚀` Getting Started

### Prerequisites
* **Python 3.10+** (uses structural `match / case` in `get_weather()`)
* **PyQt5** and **requests**

### Install & Run

```bash
pip install PyQt5 requests
python weather-app.py
```[cite: 6]
