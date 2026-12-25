# EcoFind

EcoFind is a community-focused web app for requesting help repairing items and offering reusable items for free. Users can browse listings, create an account, post an item with photos, and discuss listings through comments.

## Features

- Browse item listings and view item details
- Register and sign in
- Post repair requests or free offers
- Upload up to five images per listing
- Add comments to listings
- View a protected user profile

## Tech stack

- **Frontend:** React, Vite, React Router, Redux Toolkit
- **Backend:** Node.js, Express, Mongoose
- **Database:** MongoDB
- **Authentication:** JSON Web Tokens (JWT)

## Project structure

```text
project_hk/
├── backend/    # Express API, MongoDB models, and image uploads
└── frontend/   # React application
```

## Requirements

- Node.js and npm
- MongoDB running locally or a MongoDB Atlas connection string

## Run locally

### 1. Configure the backend

In a terminal, go to the backend folder and install its dependencies:

```bash
cd backend
npm install
```

Create `backend/.env` with your MongoDB connection string and a private JWT signing key:

```env
MONGO_URI=mongodb://127.0.0.1:27017/ecofind
JWT_SECRET=replace-with-a-long-random-secret
PORT=5000
```

Use your MongoDB Atlas connection string for `MONGO_URI` if you are not running MongoDB locally. Do not commit `.env` or share your JWT secret.

Start the API:

```bash
npm run dev
```

The API runs on `http://localhost:5000`. Visiting that address should return a backend-running message.

### 2. Start the frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). The frontend currently connects to the API at `http://localhost:5000/api`.

## Backend API

All routes are served by the backend at `http://localhost:5000`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register an account |
| `POST` | `/api/auth/login` | Sign in and receive a JWT |
| `GET` | `/api/items` | List items; optional filters: `category`, `mode`, `status`, `city` |
| `GET` | `/api/items/:id` | Get an item |
| `POST` | `/api/items` | Create an item (JWT required; accepts up to five images) |
| `PUT` | `/api/items/:id` | Update an item you own (JWT required) |
| `GET` | `/api/items/:id/comments` | List an item's comments |
| `POST` | `/api/items/:id/comments` | Add a comment (JWT required) |

For protected routes, send the token in the `Authorization` header as `Bearer <token>`.

## Available scripts

Run these from the relevant folder:

| Folder | Command | Purpose |
| --- | --- | --- |
| `backend` | `npm run dev` | Start the API with nodemon |
| `backend` | `npm start` | Start the API |
| `frontend` | `npm run dev` | Start the Vite development server |
| `frontend` | `npm run build` | Build the frontend for production |
| `frontend` | `npm run lint` | Run ESLint |