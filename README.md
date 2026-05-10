 # AI Interview Prep

 A full-stack interview preparation application with AI-powered question generation, user authentication, session management, and a React frontend.

 ## Overview

 This repository contains two main parts:

 - `Backend/` - Express.js server with MongoDB, JWT auth, file upload support, and Google Gemini AI integration.
 - `Frontend/interview-prep/` - React + Vite application for candidate interactions, session creation, and AI-assisted practice.

 ## Key Features

 - User registration and login with JWT authentication
 - Profile management and image upload
 - Interview session creation and management
 - AI-generated interview questions
 - AI-generated explanations for questions
 - Real Time feedback of body posture 
 - MongoDB data persistence
 - Frontend built with React, Vite, and Tailwind CSS

 ## Technologies

 - Backend: Node.js, Express, MongoDB, Mongoose, JWT, Multer
 - AI: Google Gemini via `@google/generative-ai`
 - Frontend: React, Vite, Tailwind CSS, React Router DOM

 ## Folder Structure

 - `Backend/`
   - `controllers/` - API controllers
   - `middleware/` - authentication and upload middleware
   - `models/` - MongoDB data models
   - `routes/` - API route definitions
   - `uploads/` - uploaded images served statically
   - `server.js` - application entrypoint
   - `package.json`

 - `Frontend/interview-prep/`
   - `src/` - React application source
   - `package.json`
   - `vite.config.js`
   - `tailwind.config.js`

 ## Backend Setup

 1. Open a terminal and navigate to the backend folder:

 ```bash
 cd Backend
 ```

 2. Install dependencies:

 ```bash
 npm install
 ```

 3. Create a `.env` file in `Backend/` with the following variables:

 ```dotenv
 MONGO_URI=your_mongodb_connection_string
 JWT_SECRET=your_jwt_secret
 GEMINI_API_KEY=your_google_gemini_api_key
 PORT=5000
 ```

 4. Start the backend server:

 ```bash
 npm run dev
 ```

 The backend will run on `http://localhost:5000` by default.

 ## Frontend Setup

 1. Open a terminal and navigate to the frontend folder:

 ```bash
 cd Frontend/interview-prep
 ```

 2. Install dependencies:

 ```bash
 npm install
 ```

 3. Start the frontend development server:

 ```bash
 npm run dev
 ```

 The frontend will typically run on `http://localhost:5173`.

 ## API Endpoints

 - `POST /api/auth/register` - register a new user
 - `POST /api/auth/login` - login and receive JWT token
 - `GET /api/auth/profile` - get current user profile
 - `POST /api/auth/upload-image` - upload a profile image

 - `POST /api/sessions/create` - create a new interview session
 - `GET /api/sessions/my-sessions` - list user sessions
 - `GET /api/sessions/:id` - get session details
 - `DELETE /api/sessions/:id` - delete a session

 - `POST /api/ai/generate-question` - generate interview questions via AI
 - `POST /api/ai/generate-explanation` - get AI explanation for a question

 ## Notes

 - The backend serves uploaded images from the `/uploads` directory.
 - The AI endpoints require a valid `GEMINI_API_KEY`.
 - JWT authentication is required for protected routes.

 ## Contributing

 Contributions are welcome. Suggested workflow:

 1. Fork the repository.
 2. Create a new branch: `git checkout -b feature/your-feature`
 3. Commit your changes.
 4. Push to your branch.
 5. Open a pull request.

 # AI-Interview-Prep-master
