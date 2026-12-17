# SyncMeet — Video Conferencing App

SyncMeet is a real-time video-conferencing web application built with React and Node.js. It lets users register or sign in, join a meeting using a meeting code, communicate with other participants through browser-based audio/video, share their screen, exchange in-meeting chat messages, and review meeting activity.

## Features

- **User accounts:** Register and sign in with a username and password.
- **Meeting rooms:** Join a meeting by entering a meeting code or use the guest entry from the landing page.
- **Real-time audio and video:** Uses browser media devices and WebRTC peer connections for participant streams.
- **Signaling and participant events:** Socket.IO relays WebRTC signaling and room membership events through the backend.
- **Screen sharing:** Uses the browser's Screen Capture API when supported and permission is granted.
- **In-call chat:** Send chat messages to participants in the same room.
- **Meeting history:** Save meeting codes for signed-in users and view previously joined meetings.
- **UI and navigation:** React Router handles page navigation and Material UI provides interface components.

> Camera, microphone, and screen capture require browser permission. WebRTC calls can also depend on network and firewall conditions.

## Technologies Used

**Frontend**
- React 18
- React Router
- Material UI and Material UI Icons
- Axios
- Socket.IO Client
- WebRTC and browser MediaDevices APIs

**Backend**
- Node.js
- Express
- Socket.IO
- MongoDB with Mongoose
- bcrypt for password hashing
- dotenv for environment configuration
- CORS

## Application Architecture

```text
SyncMeet---Video-Conferencing-App/
├── frontend/                 # React web client
│   └── src/
│       ├── contexts/          # Authentication and user activity state
│       ├── pages/             # Landing, authentication, home, history, meeting
│       ├── styles/            # Meeting UI styles
│       └── utils/              # Route/auth helpers
└── backend/                  # Node.js API and realtime server
    └── src/
        ├── controllers/       # User and Socket.IO logic
        ├── models/            # Mongoose data models
        ├── routes/             # User API routes
        └── app.js              # Express, MongoDB, HTTP and Socket.IO setup
```

The React frontend calls the Express API for registration, login, and meeting-history operations. The backend stores user accounts and meeting activity in MongoDB. Socket.IO handles room events, chat, and signaling messages. WebRTC establishes peer-to-peer media connections between browsers; Socket.IO is used for signaling rather than carrying the media stream itself.

## Prerequisites

- Node.js and npm (a current LTS release is recommended)
- A MongoDB database (local MongoDB or MongoDB Atlas)
- A modern browser with camera/microphone support
- Camera/microphone permissions for audio-video and screen-capture permission for screen sharing

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/Jagdish-Sirvi02/SyncMeet---Video-Conferencing-App.git
cd SyncMeet---Video-Conferencing-App
```

### 2. Configure the backend

Create `backend/.env` locally (do not commit it) and add your MongoDB connection string and port:

```env
MONGO_URI=mongodb://127.0.0.1:27017/syncmeet
PORT=8000
```

For MongoDB Atlas, use your own Atlas connection URI. Keep credentials private.

Install dependencies and start the backend:

```bash
cd backend
npm install
npm run dev
```

The backend defaults to port `8000` and connects to MongoDB before starting the HTTP server.

### 3. Configure and start the frontend

Open a second terminal at the repository root:

```bash
cd frontend
npm install
```

Set the backend URL in `frontend/src/environment.js`. For local development, the file should export the backend URL, for example:

```js
const server = "http://localhost:8000";
export default server;
```

Then start the React development server:

```bash
npm start
```

The React app normally opens at `http://localhost:3000`. Keep both terminals running. If using a hosted backend, replace the local URL with its reachable HTTPS URL.

## How to Run the Application

1. Start MongoDB and the backend server.
2. Start the React frontend in a second terminal.
3. Open the frontend in your browser.
4. Register a user or sign in.
5. From the home page, enter a meeting code and select **Join**. Give the same meeting code/URL to another participant.
6. Allow camera and microphone access when prompted.
7. Use in-meeting controls for audio/video, screen sharing (where supported), and chat.
8. Open **History** to review saved meeting activity.

For use across devices, the backend must be reachable by all participants. A public deployment should use HTTPS, an appropriate CORS allowlist, and suitable network configuration. Camera and screen capture generally require a secure context (HTTPS outside localhost).

## Screenshots and Demonstration

![signup page](image-1.png)
![signin page](image-2.png)
![home page](image-3.png)
![meeting code](image-4.png)
![live chat](image-5.png)
## AI Development Experience — Code0

During development, I attempted to set up/use the Code0 extension, but I could not complete the login/setup flow. As a result, I cannot truthfully attribute the existing implementation to Code0 or claim that Code0 completed development tasks for this version.

The original application includes React pages, Express API routes, MongoDB/Mongoose models, Socket.IO room events, and WebRTC media handling. I should be able to explain these parts and demonstrate their behavior independently.

**Code0 task record:** No completed Code0-assisted implementation tasks are claimed for this version. To satisfy an evaluation that explicitly requires 3–5 Code0 tasks, I need to successfully access Code0, use it on real tasks, review and test its suggestions, then document the exact prompts and accepted changes. Useful tasks to perform and record once access works include:

1. Ask Code0 to review the frontend route structure and explain the page/component flow; verify any suggested changes.
2. Ask Code0 to inspect the frontend/backend configuration and help fix the missing backend URL export; test local startup afterward.
3. Ask Code0 to review Socket.IO join/leave and chat event handling; verify behavior with two browser sessions.
4. Ask Code0 to review WebRTC signaling and camera/microphone permission handling; manually test the meeting flow.
5. Ask Code0 to review registration/login and meeting-history API behavior; test valid and invalid inputs.

These are **planned tasks, not completed Code0 usage**. After performing them, replace this note with the actual prompts, what Code0 suggested, what you accepted or rejected, and how you tested the result. Do not claim a task was done by Code0 unless it really was.

## Manual Testing Checklist

Use this checklist and mark items complete only after testing them:

- [ ] Backend starts and connects to the configured MongoDB database.
- [ ] A new user can register and an existing user can sign in.
- [ ] A signed-in user can join a meeting using a meeting code.
- [ ] Two separate browser sessions can join the same meeting.
- [ ] Camera and microphone controls work as expected.
- [ ] Chat messages are received by other users in the same room.
- [ ] Screen sharing starts and stops on a supported browser.
- [ ] Meeting history is stored and displayed for the signed-in user.
- [ ] Setup errors are understandable when environment variables are missing or incorrect.

This checklist is a proposed validation plan and does not imply the tests have already passed.

## Security Notes

- Never commit `.env` files, database credentials, tokens, or private keys.
- If a credential was pushed to GitHub, rotate it; deleting the file in a later commit does not invalidate the exposed credential.
- Use HTTPS and restrict CORS appropriately in production.
- Do not reuse development secrets in production.

## Author

**Jagdish Sirvi**

- GitHub: [Jagdish-Sirvi02](https://github.com/Jagdish-Sirvi02)
- Repository: [SyncMeet — Video Conferencing App](https://github.com/Jagdish-Sirvi02/SyncMeet---Video-Conferencing-App)
