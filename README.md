Live Polling System – Complete Solution Overview
This document provides a detailed explanation of the Live Polling System solution for the SDE Intern assignment. It covers the system design, technology stack, implementation details, and step-by-step instructions to set up and run the code.

1. Objective
The goal is to build a real-time Live Polling System with two user roles:
• Teacher – Creates and manages live polls.
• Student – Joins polls, submits answers, and views live results.

2. Technology Stack
• Frontend: React (with socket.io-client for real-time communication).
• Backend: Node.js with Express and Socket.io.
• Data Storage: JSON file (can be replaced with MongoDB for production).
• Deployment: Backend can be hosted on Render/Heroku/EC2 and Frontend on Vercel/Netlify.

3. Key Features
• Teacher can create new polls with a question, multiple options, and a time limit.
• Students join by entering a unique name and can vote once per poll.
• Real-time updates using Socket.io show live voting results.
• Automatic poll closure after the timer expires or when all students have voted.
• Past poll results stored on the backend and viewable by the teacher.

4. Project Structure
Live_Polling_System_Solution/
│
├─ backend/      # Express + Socket.io server
│  ├─ server.js  # Main backend server code
│  ├─ data/      # Stores polls.json for past polls
│  └─ package.json
│
├─ frontend/     # React application
│  ├─ src/       # React source code
│  ├─ public/    # Static files
│  └─ package.json
│
└─ README.md     # Quick start instructions

5. How to Set Up and Run
Follow these steps after extracting the ZIP file:
A. Backend Setup
1. Open a terminal and navigate to the backend folder:
   cd backend
2. Install dependencies:
   npm install
3. Start the server:
   npm start
The backend runs on http://localhost:5000 by default.

B. Frontend Setup
1. Open a new terminal and navigate to the frontend folder:
   cd frontend
2. Install dependencies:
   npm install
3. Start the React application:
   npm start
The frontend runs on http://localhost:3000 and connects to the backend.
Make sure both frontend and backend are running simultaneously.

6. Using the Application
1. Open the frontend URL (http://localhost:3000) in a browser.
2. Choose your role:
   • Teacher – Create a poll with a question, options, and time limit. Monitor live results as students vote.
   • Student – Enter a unique name to join the poll, select an option, and submit your vote.
3. Results are updated in real-time and displayed automatically when the poll ends.

7. Customization & Deployment
• You can modify the backend to use MongoDB instead of a JSON file for persistent data.
• Deploy the backend on platforms like Render or Heroku, and the frontend on Vercel or Netlify.
• Ensure correct environment variables are set for the frontend to point to the deployed backend URL.

8. Additional Enhancements
• Add Redux for state management on the frontend.
• Improve UI styling to match the provided Figma design.
• Implement a chat feature between teacher and students.
• Allow teachers to remove students or adjust poll durations dynamically.
This document serves as a complete guide to understanding, setting up, and running the Live Polling System solution.
