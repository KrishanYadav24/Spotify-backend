# Spotify Backend

A scalable music streaming backend inspired by Spotify, built using Node.js, Express.js, MongoDB, and JWT Authentication.

The platform supports user and artist accounts, secure authentication, music uploads, album creation, and music discovery through RESTful APIs.

## Features

### Authentication & Authorization

* User Registration
* User Login
* User Logout
* JWT-based Authentication
* Cookie-based Session Management
* Role-Based Access Control

### Artist Features

* Upload Music Files
* Create Albums
* Manage Music Catalog

### User Features

* Browse Songs
* Browse Albums
* View Album Details
* Access Music Library

### Storage Integration

* Cloud File Uploads using ImageKit
* Secure Media Storage
* Optimized File Management

---

## Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JWT (JSON Web Tokens)
* bcrypt.js
* Cookie Parser

### File Handling

* Multer
* ImageKit

---

## Architecture

```text
Client
   │
   ▼
Express API Server
   │
   ├── Authentication Layer
   ├── Authorization Middleware
   ├── Music Management
   ├── Album Management
   │
   ▼
MongoDB Database

   │
   ▼
ImageKit Cloud Storage
```

---

## User Roles

### User

* Browse songs
* Browse albums
* View album details

### Artist

* Upload music
* Create albums
* Manage content

---

## API Endpoints

### Authentication

#### Register User

```http
POST /api/auth/register
```

#### Login User

```http
POST /api/auth/login
```

#### Logout User

```http
POST /api/auth/logout
```

---

### Music APIs

#### Upload Music (Artist Only)

```http
POST /api/music/upload
```

#### Create Album (Artist Only)

```http
POST /api/music/album
```

#### Get All Music

```http
GET /api/music
```

#### Get All Albums

```http
GET /api/music/albums
```

#### Get Album By ID

```http
GET /api/music/albums/:albumId
```

---

## Environment Variables

Create a `.env` file in the root directory.

```env
PORT=3000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/KrishanYadav24/Spotify-backend.git

cd Spotify-backend
```

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

### Run Production Server

```bash
npm start
```

Server runs at:

```bash
http://localhost:3000
```

---

## Database Models

### User

```javascript
{
  username,
  email,
  password,
  role
}
```

### Music

```javascript
{
  title,
  uri,
  artist
}
```

### Album

```javascript
{
  title,
  musics,
  artist
}
```

---

## Security Features

* Password Hashing using bcrypt
* JWT Authentication
* Role-Based Authorization
* Protected Routes
* Cookie-based Authentication

---

## What I Learned

* Designing RESTful APIs
* JWT Authentication & Authorization
* Role-Based Access Control
* MongoDB Data Modeling
* Cloud Media Storage Integration
* File Upload Handling
* Backend Architecture Design
* Secure User Management

---

## Future Improvements

* Music Streaming Support
* Search Functionality
* Playlists
* Favorites & Likes
* Recently Played History
* Artist Dashboard
* Audio Metadata Extraction
* Docker Deployment
* AWS Deployment
* API Documentation with Swagger
