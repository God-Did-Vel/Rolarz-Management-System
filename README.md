# Luxury Hotel Management System


<img src="https://res.cloudinary.com/duweg8kpv/image/upload/v1796747584/Screenshot_932_z1m90z.png" alt="Home page" width="800">

A production-grade, modern luxury hotel management system featuring a stunning and elegant visual design with dynamic animations. This project consists of a full-stack architecture with a Next.js frontend and an Express/MongoDB backend.

## Features

- **Modern & Premium UI:** Stunning frontend built with Next.js, Tailwind CSS, and Framer Motion for smooth animations and transitions.
- **Booking System:** Allow clients to seamlessly browse rooms and make bookings.
- **Admin Dashboard:** Secure dashboard for administrators to review and manage client bookings, rooms, and hotel events.
- **Dynamic Content Management:** Manage rooms, galleries, food & beverage offerings, and other hotel features.
- **Client Dashboard:** Personalized dashboard for clients to view booking status (e.g., pending, accepted by admin).
- **Custom Aesthetic:** Includes a refined aesthetic with custom typography (Geist Mono), dark theme consistency, and interactive loading screens.

## Tech Stack

### Frontend
- **Framework:** Next.js (React)
- **Styling:** Tailwind CSS, clsx, tailwind-merge
- **Animations:** Framer Motion
- **Data Fetching/State:** React Query (`@tanstack/react-query`), Axios
- **Icons & UI:** Lucide React, Swiper, React Hot Toast

### Backend
- **Framework:** Express.js (Node.js) with TypeScript
- **Database:** MongoDB (via Mongoose)
- **Authentication & Security:** JSON Web Tokens (JWT), bcrypt/bcryptjs, CORS
- **Validation:** express-validator
- **Logging:** Morgan

## Getting Started

### Prerequisites
- Node.js (v18 or higher recommended)
- MongoDB Database (Local or MongoDB Atlas)

### Backend Setup

1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:  
   Create a `.env` file in the `backend` directory. You will need variables such as:
   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
   The backend runs on the specified `PORT` (e.g., `http://localhost:5000`).

### Frontend Setup

1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   The frontend will typically run on `http://localhost:3000`. Open this URL in your browser to view the application.

## Development Scripts

**Backend:**
- `npm run dev`: Runs the server with `nodemon` and `tsx` for hot-reloading.
- `npm run build`: Compiles TypeScript down to JavaScript.
- `npm start`: Runs the compiled `dist/server.js` for production.

**Frontend:**
- `npm run dev`: Starts the Next.js development server.
- `npm run build`: Creates a production-ready build.
- `npm start`: Starts the Next.js production server.
- `npm run lint`: Runs ESLint to check for code issues.

## License
ISC
