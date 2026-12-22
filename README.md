<div align="center">

<br />

# 🚛 BDX Safety Assistant

### _Safety checks and damage reports for machine operators_

<br />

![React](https://img.shields.io/badge/React-19-1F2937?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-1F2937?style=flat-square&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-7-F5A623?style=flat-square&logo=reactrouter&logoColor=white)
![Speech](https://img.shields.io/badge/Speech-Browser%20API-F5A623?style=flat-square)

<br />

> The frontend of a safety assistant for people who drive heavy vehicles.
> Check the truck before you drive, and **report damage with your voice** instead of a form.

<br />

</div>

---

## ✨ Features

- **✅ Truck checks** — choose a part and get one question, clear steps and the reason why
- **⚠️ Risk levels** — high-risk parts are easy to see
- **🎙️ Voice report** — speak in English or Swedish, and it becomes a structured report
- **📷 Photo or video** — add a picture of the damage
- **🔁 Repeat alerts** — see how many times a hazard was reported and if it was escalated
- **🌦️ Live weather** — conditions on the route, from Open-Meteo
- **📴 Offline preview** — a sample report is shown when the backend is not available

---

## 🧰 Tools & Tech Stack

| Layer        | Tools                                     |
| ------------ | ----------------------------------------- |
| **Frontend** | React 19, Vite 8, React Router 7          |
| **Voice**    | Browser speech recognition                |
| **Weather**  | Open-Meteo API, no key needed             |
| **Icons**    | Lucide React                              |
| **Backend**  | Separate service, set with `VITE_API_URL` |

---

## 📁 Project Structure

```
hackathon-bdx-safety-assistant/
├── src/
│   ├── pages/
│   │   ├── Hero.jsx           # Start page
│   │   ├── Safety.jsx         # Truck checks and weather
│   │   ├── VoiceReport.jsx    # Voice report
│   │   └── Training.jsx       # Training page (placeholder)
│   ├── components/            # Weather card
│   ├── api.js                 # Backend client
│   └── weather.js             # Open-Meteo client
└── .env.example
```

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/KausarShangareeva/hackathon-bdx-safety-assistant.git
cd hackathon-bdx-safety-assistant
```

**2. Install dependencies**

```bash
npm install
```

**3. Configure environment variables**

Create a `.env` file:

```env
VITE_API_URL=http://localhost:8000
```

**4. Run the dev server**

```bash
npm run dev
```

Open **http://localhost:5173**

---

<div align="center">

<br />

Check first, then drive 🚛

</div>
