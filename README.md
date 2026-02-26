# Attendance Prediction Web Application

## Tech Stack

- Frontend: React (Vite) + Tailwind CSS
- Backend: Node.js + Express
- Database: SQLite

## Project Structure

- `client/` React frontend
- `server/` Express API
- `database/` SQLite database file (`attendance.db`)

## API Endpoints

- `GET /attendance/current`
- `POST /attendance/update`
- `POST /attendance/calculate`
- `POST /attendance/target`

## Run Instructions

### 1) Install dependencies

From the project root:

```bash
npm install
```

### 2) Start the app (client + server)

```bash
npm run dev
```

- Client: http://localhost:5173
- Server: http://localhost:5174

### 3) Usage

- Use **Mark Present/Mark Absent** to persist daily attendance into SQLite.
- Use **Future attending** to forecast your new attendance percentage.
- Use **Target Attendance Predictor** to calculate the number of continuous lectures required to reach your target.
