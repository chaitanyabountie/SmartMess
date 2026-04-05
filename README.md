# SmartMess 🍽️

A full-stack university canteen management system. Students check in for meals, managers view live analytics and AI-driven forecasts, and admins manage users and announcements — all backed by a real server with persistent SQLite storage.

## Architecture

```
smartmess/
├── client/          # React + TypeScript + Vite + Tailwind frontend
│   └── src/
│       ├── components/
│       ├── services/
│       │   ├── canteenService.ts   # All API calls (replaces localStorage)
│       │   └── geminiService.ts    # Gemini AI (attendance forecast + menu)
│       ├── App.tsx
│       └── types.ts
└── server/          # Express + SQLite backend
    └── server.js    # Full REST API + DB seeding
```

## Default Credentials

| Role    | ID / Login       | Password     |
|---------|-----------------|--------------|
| Student | `25BCE1234`     | `password123`|
| Student | `24BME2024`     | `password123`|
| Manager | `MGR-101`       | `manager123` |
| Admin   | *(any username)*| `ABCDE`      |

## Local Development

### Prerequisites
- Node.js 18+

### 1. Install dependencies
```bash
cd server && npm install
cd ../client && npm install
```

### 2. Set your Gemini API key
Edit `client/.env.local`:
```
GEMINI_API_KEY=your_actual_key_here
```
Get a free key at https://aistudio.google.com/app/apikey

### 3. Run both servers
In one terminal (API server on port 3001):
```bash
cd server && npm run dev
```

In another terminal (Vite dev server on port 3000, proxies /api → 3001):
```bash
cd client && npm run dev
```

Open http://localhost:3000

---

## Production Deployment

### Option A — Railway (Recommended, free tier available)

1. Push this repo to GitHub
2. Go to https://railway.app → New Project → Deploy from GitHub
3. Add environment variables in Railway dashboard:
   - `GEMINI_API_KEY` = your key
   - `PORT` = 3001
4. In Railway, add a **Volume** mounted at `/app/server/data` to persist the SQLite DB
5. Deploy! Railway uses `railway.toml` automatically.

### Option B — Render

1. Push to GitHub
2. Go to https://render.com → New → Blueprint
3. Connect your repo — Render reads `render.yaml` automatically
4. Set `GEMINI_API_KEY` in the Render dashboard (marked `sync: false`)
5. Deploy

### Option C — Docker (any VPS / cloud)

```bash
# Build (pass your Gemini key at build time for the React bundle)
docker build --build-arg GEMINI_API_KEY=your_key -t smartmess .

# Run with persistent data volume
docker run -d \
  -p 3001:3001 \
  -v smartmess_data:/app/server/data \
  --name smartmess \
  smartmess
```

Or with Docker Compose:
```bash
GEMINI_API_KEY=your_key docker-compose up -d
```

Access at http://your-server:3001

### Option D — Manual VPS (Ubuntu/Debian)

```bash
# 1. Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 2. Clone your repo
git clone https://github.com/you/smartmess.git && cd smartmess

# 3. Build client
cd client
echo "GEMINI_API_KEY=your_key" > .env.local
npm install && npm run build
cd ..

# 4. Install server deps
cd server && npm install && cd ..

# 5. Run with PM2 (auto-restart on crash/reboot)
npm install -g pm2
pm2 start server/server.js --name smartmess
pm2 save && pm2 startup

# App runs on http://your-vps-ip:3001
```

#### Add Nginx reverse proxy (port 80/443)
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Then get a free SSL cert:
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```

---

## API Reference

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/students/login` | Student login |
| `POST` | `/api/students/register` | Register new student |
| `POST` | `/api/managers/login` | Manager login |
| `GET`  | `/api/dishes` | Get all dishes |
| `POST` | `/api/checkins` | Create check-in (deducts credits) |
| `DELETE` | `/api/checkins/:id` | Cancel check-in (refunds credits) |
| `GET`  | `/api/analytics` | Meal count analytics |
| `GET`  | `/api/analytics/weekly-trends` | 7-day breakdown |
| `GET`  | `/api/announcements` | Get all announcements |

---

## Data Persistence

- SQLite database stored at `server/data/smartmess.db`
- Automatically seeded with default users and dishes on first run
- In Docker/cloud: mount a persistent volume at `/app/server/data`
