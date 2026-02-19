# Zoom Clone 🎥

A real-time video conferencing app inspired by Zoom. Join or create meetings with video, audio, chat, and screen sharing — all from your browser.

## Features

- 📹 Real-time video and audio calls using WebRTC
- 💬 In-call chat messaging
- 🖥️ Screen sharing
- 🔐 User authentication (signup/login)
- 📜 Meeting history
- 🔗 Join meetings via shareable link
- 👥 Multi-participant support

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Material UI, Socket.IO Client |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB (Mongoose) |
| Real-time | WebRTC for media, Socket.IO for signaling |
| Auth | bcrypt for password hashing |

## Architecture

```
Frontend (React, port 3000)
    ↕ Socket.IO + REST API
Backend (Express, port 7200)
    ↕ Mongoose
MongoDB Atlas
```

The frontend establishes a WebRTC peer connection for video/audio streams. Socket.IO handles the signaling layer — exchanging offers, answers, and ICE candidates between peers. The Express backend manages user accounts and meeting history via MongoDB.
