# 🎵 Pocketfy — Music Streaming Web App

<p align="center">
  <img src="https://img.shields.io/badge/stack-Node.js%20%2B%20Express%20%2B%20MongoDB-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/frontend-HTML%2FCSS%2FJS-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
</p>

**Pocketfy** is a full-stack music streaming web application built during coursework. It demonstrates a complete client–server architecture with authentication, playlist management, and search.

## ✨ Features

- 🔐 User **authentication** (register / login)
- 📃 **Playlist** creation & management
- 🔎 **Search** for songs and artists
- ⚡ Dynamic content via **AJAX**
- 🗄️ **MongoDB** persistence

## 🧱 Architecture

```
index.html / style.css / script.js   # frontend
server.js / fsmusiccrud.js           # Express backend + CRUD
register/                            # auth flows
data.json / songs.txt                # sample data
```

## 🚀 Getting Started

```bash
npm install
npm start                 # starts the Express server
# open http://localhost:3000 (or the configured port)
```

Requires a running MongoDB instance (local or Atlas).

## 📄 License

MIT.
