# Hello App

A minimal full-stack app that displays **"Hello"** — Flask backend + Expo (React Native) frontend.

---

## Project Structure

```
connect_to_google/
├── backend/          # Python Flask API
│   ├── app.py
│   └── requirements.txt
└── frontend/         # Expo React Native app
    └── App.js
```

---

## Running the Backend

```bash
cd backend
pip install -r requirements.txt
python app.py
```

The server starts at **http://localhost:5000**.  
Endpoint: `GET /hello` → `{ "message": "Hello" }`

---

## Running the Frontend

```bash
cd frontend
npx expo start
```

- Press **w** to open in the browser  
- Scan the QR code with the **Expo Go** app (iOS / Android) to run on your phone

> **Note:** If running on a physical device, replace `localhost` in `App.js` with your computer's local IP address (e.g. `192.168.1.x`).
