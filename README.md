# 🎬 Netflix Clone

A Netflix-like movie streaming UI clone built with **React**, **Firebase**, and **TMDB API**. Users can **log in**, **search for movies**, **watch trailers via YouTube**, and enjoy a clean and responsive interface.

---

## 📸 Screenshots

> Store your screenshots in a `/screenshots` folder and link them here.

![Home Page](screenshots/home.png)
![Movie Row](screenshots/listing.png)
![Trailer Popup](screenshots/youtube_playback.png)
![Login](screenshots/login.png)

---

## 🚀 Features

- 🔐 **User Authentication** – Sign up / Log in with Firebase Auth
- 🎥 **Movie Listings** – Browse trending, top-rated, upcoming movies
- 🔍 **Search Functionality** – Search for movies using TMDB API
- ▶️ **Watch Trailers** – Trailers open in a YouTube popup/player
- 💻 **Responsive UI** – Looks good on mobile, tablet, and desktop
- 🌙 **Dark Theme Netflix-Like Design**

---

## 🛠️ Tech Stack

- **Frontend**: React.js
- **Movie API**: [TMDB (The Movie Database)](https://www.themoviedb.org/documentation/api)
- **Authentication**: Firebase Auth
- **Storage (if used)**: Firebase Firestore or Realtime DB
- **Video Playback**: Embedded YouTube trailers
- **Styling**: Tailwind CSS / CSS Modules / Styled Components *(mention your choice)*

---

## 📂 Folder Structure

```bash
src/
├── components/        # Reusable UI components (Navbar, MovieRow, etc.)
├── pages/             # Main pages (Home, Login, Search)
├── firebase/          # Firebase configuration
├── services/          # TMDB API functions
├── assets/            # Static images/icons
├── App.js
└── index.js
