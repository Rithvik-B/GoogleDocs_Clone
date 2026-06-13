# 📝 Google Docs Clone

A real-time collaborative document editor built with **React**, **Quill.js**, **Socket.IO**, and **MongoDB** — inspired by Google Docs.

Multiple users can edit the same document simultaneously, with changes synced live across all connected clients and auto-saved to the database every 2 seconds.

---

## ✨ Features

- 📄 **Unique document URLs** — each visit to `/` auto-generates a new document with a UUID
- 🔗 **Shareable links** — share the document URL with others to collaborate in real time
- ✍️ **Rich text editing** — powered by [Quill.js](https://quilljs.com/) with a full toolbar:
  - Headings (H1–H6), fonts, font sizes
  - Bold, italic, underline
  - Ordered & bullet lists
  - Text color & background color
  - Subscript & superscript
  - Images, alignment, code blocks
- 🔄 **Real-time sync** — changes broadcast instantly to all users in the same document room via Socket.IO
- 💾 **Auto-save** — document content is persisted to MongoDB every 2 seconds
- 📂 **Persistent documents** — documents survive server restarts; reloading the same URL restores previous content

---

## 🛠️ Tech Stack

| Layer      | Technology                              |
|------------|-----------------------------------------|
| Frontend   | React 19, React Router v7, Quill.js 2   |
| Realtime   | Socket.IO (client + server)             |
| Backend    | Node.js, Socket.IO server               |
| Database   | MongoDB (via Mongoose)                  |
| Dev Tools  | Nodemon, Create React App               |

---

## 📁 Project Structure

```
google_doc_clone(react)/
├── client/                  # React frontend
│   ├── public/
│   └── src/
│       ├── App.js           # Routing — redirects / → /documents/:uuid
│       ├── textEditor.js    # Core editor component (Quill + Socket.IO)
│       ├── styles.css       # Editor styles
│       └── index.js         # React entry point
│
└── server/                  # Node.js backend
    ├── server.js            # Socket.IO server + MongoDB connection
    └── Document.js          # Mongoose Document schema
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v16+
- [MongoDB](https://www.mongodb.com/try/download/community) running locally on the default port (`27017`)

---

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd "google_doc_clone(react)"
```

---

### 2. Start the Server

```bash
cd server
npm install
npm run devStart
```

The server starts on **`http://localhost:3001`** and connects to MongoDB at `mongodb://localhost/google-docs-clone`.

---

### 3. Start the Client

Open a new terminal:

```bash
cd client
npm install
npm start
```

The React app starts on **`http://localhost:3000`**.

---

### 4. Collaborate!

1. Open `http://localhost:3000` in your browser — you'll be redirected to a unique document URL like `/documents/some-uuid`.
2. Copy that URL and open it in another browser window or share it with a friend.
3. Start typing — changes appear in real time for all connected users! 🎉

---

## ⚙️ How It Works

```
Browser A                  Server                  Browser B
   |                          |                         |
   |── get-document ─────────>|                         |
   |<─ load-document ─────────|                         |
   |                          |<──── get-document ──────|
   |                          |───── load-document ────>|
   |                          |                         |
   |── send-changes ─────────>|──── receive-changes ───>|
   |                          |                         |
   |── save-document ────────>| (writes to MongoDB)     |
```

1. **Joining a document**: Client emits `get-document` with the document ID. The server finds or creates the document in MongoDB, joins the socket to a room, and sends back the saved content via `load-document`.
2. **Syncing changes**: On every Quill `text-change` event (user-sourced), the client emits `send-changes` with the Quill delta. The server broadcasts it to all other clients in the same room via `receive-changes`.
3. **Auto-save**: Every 2 seconds, the client emits `save-document` with the full document contents; the server persists it to MongoDB.

---

## 🔧 Configuration

| Setting              | Location                        | Default                                   |
|----------------------|---------------------------------|-------------------------------------------|
| MongoDB URI          | `server/server.js`              | `mongodb://localhost/google-docs-clone`   |
| Server port          | `server/server.js`              | `3001`                                    |
| Client origin (CORS) | `server/server.js`              | `http://localhost:3000`                   |
| Socket server URL    | `client/src/textEditor.js`      | `http://localhost:3001`                   |
| Auto-save interval   | `client/src/textEditor.js`      | `2000` ms                                 |

---

## 📦 Scripts

### Client (`/client`)

| Command           | Description              |
|-------------------|--------------------------|
| `npm start`       | Start the dev server     |
| `npm run build`   | Build for production     |
| `npm test`        | Run tests                |

### Server (`/server`)

| Command              | Description                            |
|----------------------|----------------------------------------|
| `npm run devStart`   | Start server with Nodemon (hot reload) |

---

## 📄 License

This project is open source and available under the [ISC License](https://opensource.org/licenses/ISC).
