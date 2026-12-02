# Spacely

**Know which classrooms are empty, before you walk there.**

Spacely is a live classroom-availability system for a university campus. Faculty check a room in and out by scanning their ID card at the classroom, and every student's screen updates instantly, so nobody has to roam the corridors looking for a free room.

---

## The problem

At my university (Galgotias University, Greater Noida) the campus gets crowded. Between lectures and at lunch time, students crowd the corridors, canteens and common areas looking for somewhere to sit, study or eat.

Meanwhile, plenty of classrooms are sitting **empty**. Nobody knows which ones, so students walk from block to block, peek into rooms, and usually give up.

## The idea

Every faculty member and student already carries a **university ID card** with a unique ID (and an NFC chip). That card can double as the key to a live room-status system:

1. A faculty member arrives at a classroom and **scans their ID card** at the room's terminal: the room becomes **Occupied**.
2. When the class ends, they **scan again**: the room becomes **Free**.
3. Students open Spacely on their phone and see, **live**, which rooms are free right now, filtered by block, floor and capacity.

No new hardware for people to carry. No guessing. No roaming.

---

## Features

- **Live availability:** every open screen updates the moment a room changes, using Server-Sent Events (no refresh needed)
- **Find a free room fast:** search by room number and filter by block, floor and capacity
- **Free / Occupied / Total** counters at a glance
- **Classroom terminal:** select a room, scan the faculty ID card with the device camera to check in or out
- **Rules enforced on the server:**
  - only registered faculty IDs can change a room's status
  - only the faculty member who checked a room in can check it out
  - every check-in and check-out is logged as a session
- **Forgiving ID matching:** `24 SCSE 1010531`, `24-scse-1010531` and `24SCSE1010531` are treated as the same ID
- **Admin panel:** add, edit and remove classrooms and faculty
- **Safe writes:** data is stored in JSON files with locked, atomic writes, so two scans at the same moment can't corrupt it

## Screens

| Route | Who uses it | What it does |
|-------|-------------|--------------|
| `/` | Students | Live list of classrooms with filters and free/occupied counts |
| `/terminal` | At the classroom | Pick a room, scan the faculty ID card, check in or out |
| `/admin` | Admin | Manage classrooms and registered faculty |

---

## Tech Stack

| Part | Tech |
|------|------|
| Frontend | React 19, Vite, Tailwind CSS |
| ID scanning | html5-qrcode (device camera) |
| Backend | Node.js, Express 5 |
| Realtime | Server-Sent Events |
| Storage | JSON files (atomic writes, per-file lock) |

## API

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/classrooms` | List classrooms |
| POST / PUT / DELETE | `/api/classrooms/:id` | Manage classrooms |
| GET | `/api/faculty` | List registered faculty |
| POST / PUT / DELETE | `/api/faculty/:id` | Manage faculty |
| POST | `/api/scan` | Scan a faculty ID at a room: check in or check out |
| GET | `/api/events` | Live updates stream (Server-Sent Events) |
| GET | `/api/health` | Health check |

## Project Structure

```
server/
  routes/      classrooms, faculty, scan
  services/    JSON store, realtime broadcast, seed data, ID normalisation
  server.js    Express app, SSE endpoint, serves the built frontend
src/
  pages/       Home, ClassroomTerminal, Admin
  components/  ClassroomCard, FilterBar, QrScanner, ...
  hooks/       useClassrooms (live data)
  api/         API client
```

---

## Run it locally

```bash
npm install
npm run dev
```

- App: http://localhost:5173
- API: http://localhost:5000

The server seeds demo classrooms and a demo faculty member on first start (saved in `server/data/`).

**Testing the scanner on a phone:** both servers listen on your network, so a phone on the same Wi-Fi can open the app. Phone cameras only work on HTTPS, so expose the dev server through a tunnel (for example `cloudflared tunnel --url http://localhost:5173`) and open that link on the phone.

**Production build:**

```bash
npm run build
npm start      # Express serves the API and the built frontend on port 5000
```

---

## Status and what's next

Spacely is a **working prototype**. Next steps I'd like to take:

- **NFC tap-in:** use the NFC chip in the ID card instead of scanning its QR code
- **Admin login:** the admin panel is open in the prototype
- **A real database** in place of JSON files, to run across many campus terminals
- **Timetable sync:** show when an occupied room will be free next
- **Student check-in** for self-study use of free rooms

---

Built by [Devansh Ojha](https://github.com/Ojhaholic)
