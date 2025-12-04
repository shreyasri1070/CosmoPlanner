Cosmo Planner is a beautifully designed weekly scheduling app built using the MERN Stack
Tech Stack:-
Frontend	:-React.js, TypeScript, Day.js, TailwindCSS
Backend	    :-Node.js, Express.js
Database	:-MongoDB

To Setup Project:-
Create a .env inside server:
MONGO_URI=your_mongodb_connection_url
PORT=7000
JWT_SECRET
Run the App

Start backend:

cd server
npm start

The frontend uses a .env file to define the API base URL
REACT_APP_API_URL=http://localhost:7000/api
Start frontend:

cd client
npm  start