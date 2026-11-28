# SkillSwap

SkillSwap is a full-stack web application for exchanging skills with other learners. Users can create profiles, list skills they can teach and want to learn, discover other users, send connection requests, chat in real time, create swap proposals, and manage learning sessions.


**Screenshots:**
Below are key interface views of SkillSwap showcasing the core user experience, including discovery, profile interaction, connection flow, and session management

Landing page
![Dashboard Empty](./docs/ss/landing%20page.png)

View profile page
![Dashboard Empty](./docs/ss/profile.png)

Dicsover & find new people
![Dashboard Empty](./docs/ss/discover.png)

Dashboard
![Dashboard Empty](./docs/ss/dashboard.png)

Sending a proposal
![Dashboard Empty](./docs/ss/send-propsal.png)

Connection Requests
![Dashboard Empty](./docs/ss/send-req.png)

Conversation (messges, proposals & sessions)
![Dashboard Empty](./docs/ss/conversation.png)

Manage Sessions
![Dashboard Empty](./docs/ss/session-page.png)
---
## Features

- User signup, login, logout, and authenticated profile access
- Profile management with skills, location, bio, and profile picture support
- Skill discovery and user matching
- Connection requests, accepted connections, and blocked users
- Swap proposals with time slots, status tracking, and payment type metadata
- Real-time conversations using Socket.IO
- Session management for accepted learning exchanges
- Responsive React frontend with protected routes and Redux state management

## Tech Stack

### Frontend

- React 19
- Vite
- React Router
- Redux Toolkit
- Axios
- Tailwind CSS
- Socket.IO Client
- Lucide React

### Backend

- Node.js
- Express
- MongoDB with Mongoose
- JWT authentication with cookies
- Socket.IO
- Multer and Cloudinary for profile uploads
- bcrypt for password hashing

## Project Structure

```text
SkillSwap/
|-- backend/
|   |-- controllers/
|   |-- db/
|   |-- middlewares/
|   |-- models/
|   |-- routes/
|   |-- utils/
|   |-- package.json
|   `-- server.js
|-- frontend/
|   |-- public/
|   |-- src/
|   |   |-- api/
|   |   |-- components/
|   |   |-- hooks/
|   |   |-- pages/
|   |   |-- Routing/
|   |   `-- utils/
|   |-- store/
|   |-- package.json
|   `-- vite.config.js
`-- README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB database, local or hosted
- Cloudinary account for image uploads

## Environment Variables

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

## Installation

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

## Running the App

Start the backend server:

```bash
cd backend
npm run dev
```

If the backend dev script does not start correctly on your system, run:

```bash
npx nodemon server.js
```

The backend runs on `http://localhost:5000` by default.

Start the frontend development server:

```bash
cd frontend
npm run dev
```

The frontend runs on `http://localhost:5173` by default.

## Available Scripts

### Backend

```bash
npm run dev
npm test
```

### Frontend

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

## API Overview

The backend exposes these main route groups:

- `POST /api/auth/signup` - create a new account
- `POST /api/auth/login` - log in
- `GET /api/auth/me` - fetch the authenticated user
- `POST /api/auth/logout` - log out
- `/api/user` - profile, account, upload, and block actions
- `/api/requests` - connection request actions
- `/api/proposals` - swap proposal actions
- `/api/conversations` - conversation access
- `/api/messages` - chat messages
- `/api/sessions` - learning session actions

## Frontend Routes

- `/` - landing page
- `/login` - login
- `/signup` - signup
- `/dashboard` - user dashboard
- `/discover` - discover users
- `/connections` - current connections
- `/requests/sent` and `/requests/received` - connection requests
- `/profile` and `/profile/:userId` - profile views
- `/edit-profile` - edit profile
- `/send-proposal/:receiverId` - send a swap proposal
- `/proposals` and `/proposals/:tab` - proposal management
- `/conversations` and `/conversations/:userId/:tab` - chat, proposal, and session tabs
- `/sessions` - sessions
- `/account` - account settings

## Notes

- The frontend API client is configured to call `http://localhost:5000/api`.
- The backend CORS configuration allows requests from `http://localhost:5173`.
- Authentication uses an HTTP cookie named `token`.
- Swap proposals expire automatically after 30 days through a MongoDB TTL index.