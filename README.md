# Virtual Whiteboard & Video Chat

A real-time video conferencing, live chat, and collaborative whiteboard web application built with **Node.js**, **Express**, **Socket.IO**, **PeerJS (WebRTC)**, **Passport Google OAuth 2.0**, and **EJS**.

Users can sign in with Google, create or join UUID-based video rooms, exchange live text messages, and draw together in real time on a shared HTML5 Canvas whiteboard.

---

## Features

- **Google OAuth 2.0 Authentication** – Secure login flow powered by Passport (`passport-google-oauth`) and `express-session`.
- **Real-Time Video & Audio Calling** – Peer-to-peer WebRTC media streaming handled via PeerJS (`/peerjs`).
- **Dynamic UUID Rooms** – Instant generation of unique room URLs using `uuid`.
- **Live Room Chat** – Real-time text messaging scoped to individual rooms via Socket.IO.
- **Collaborative Whiteboard** – Shared HTML5 Canvas supporting synchronized drawing, erasing, clearing, and mouse stroke tracking across connected clients.
- **Server-Side Templating** – Lightweight frontend rendered with EJS templates and Bootstrap.

---

## Tech Stack

- **Backend:** Node.js, Express.js
- **Real-Time Communication:** Socket.IO, PeerJS (WebRTC)
- **Authentication:** Passport.js (`passport-google-oauth`), `express-session`
- **Frontend:** EJS, HTML5 Canvas, CSS, JavaScript
- **Utilities:** `uuid`, `dotenv`

---

## Project Structure

```text
Video-chat-application-main/
├── public/
│   ├── script.js             # Client-side WebRTC/PeerJS, room join, and chat logic
│   ├── style.css             # Application styling
│   └── whiteBoardScript.js   # HTML5 Canvas drawing & Socket.IO sync logic
├── views/
│   ├── pages/
│   │   ├── auth.ejs          # Google Sign-In landing page (/)
│   │   └── success.ejs       # Legacy OAuth success template
│   ├── home.ejs              # Post-login home page (create/join rooms)
│   ├── logout.ejs            # Logout page (/logout)
│   ├── room.ejs              # Video call & chat room UI (/:room)
│   └── whiteBoard.ejs        # Collaborative whiteboard UI (/board/:room)
├── .env                      # Environment variables (not committed)
├── .gitignore                # Git ignore rules
├── package.json              # Dependencies and scripts
├── package-lock.json
└── server.js                 # Express, Socket.IO, PeerJS, and OAuth backend
```

---

## Getting Started

### Prerequisites

- **Node.js** (v14+ recommended) and **npm**
- A **Google Cloud Console** project with OAuth 2.0 credentials

### 1. Install Dependencies

Navigate into the project folder containing `package.json` and `server.js`:

```bash
cd Video-chat-application-main
npm install
npm install dotenv
```

*(Note: Ensure `require('dotenv').config();` is at line 1 of `server.js` so environment variables are loaded on startup.)*

### 2. Configure Google OAuth Credentials

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select a project.
3. Configure the **OAuth consent screen** (set User Type to **External** and add your Gmail under **Test users**).
4. Go to **Credentials** / **Google Auth Platform → Clients** → **Create OAuth client ID** (**Web application**).
5. Add the following URIs:
   - **Authorized JavaScript origins:** `http://localhost:3030`
   - **Authorized redirect URIs:** `http://localhost:3030/auth/google/callback`
6. Copy the generated **Client ID** and **Client Secret**.

### 3. Create the `.env` File

Create a `.env` file in the same directory as `server.js`:

```env
PORT=3030
GOOGLE_CLIENT_ID=your_google_client_id_here
GOOGLE_CLIENT_SECRET=your_google_client_secret_here
```

### 4. Run the Application

```bash
npm start
```

Open your browser and go to:

```text
http://localhost:3030
```

---

## Routes Overview

| Route | Description |
| --- | --- |
| `GET /` | Renders the Google Sign-In landing page (`views/pages/auth.ejs`) |
| `GET /auth/google` | Initiates Google OAuth 2.0 authentication |
| `GET /auth/google/callback` | Handles Google OAuth callback and renders `home.ejs` |
| `GET /room` | Generates a new UUID room and redirects to `/:room` |
| `GET /:room` | Renders the video chat room (`views/room.ejs`) |
| `GET /board/:room` | Renders the collaborative whiteboard (`views/whiteBoard.ejs`) |
| `GET /logout` | Renders the logout view (`views/logout.ejs`) |
| `GET /success` | Sends the stored `userProfile` response |
| `GET /error` | Displays an authentication error message |
| `/peerjs` | PeerJS signaling server endpoint |

---

## Socket.IO Events

| Event | Direction | Purpose |
| --- | --- | --- |
| `join-room` | Client → Server | Joins a Socket.IO room and notifies peers (`user-connected`) |
| `message` / `createMessage` | Bidirectional | Broadcasts chat messages within the room |
| `openBoard` / `boardOpen` | Bidirectional | Triggers opening the whiteboard window |
| `mouseDown` / `onDown` | Bidirectional | Syncs starting coordinates for a canvas stroke |
| `draw` / `onDraw` | Bidirectional | Broadcasts drawing coordinates across connected sockets |
| `erase` / `onErase` | Bidirectional | Broadcasts eraser coordinates across connected sockets |
| `clear` / `onClear` | Bidirectional | Clears the canvas for connected clients |
| `disconnect` / `user-disconnected` | Bidirectional | Cleans up disconnected sockets and notifies room peers |

---



