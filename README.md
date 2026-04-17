# MongoDB Atlas Web Application

A full-stack web application with Node.js/Express backend and React frontend, connected to MongoDB Atlas.

## Project Structure

```
Practical7/
├── backend/                    # Express.js server
│   ├── config/
│   │   └── db.js             # MongoDB connection config
│   ├── models/
│   │   └── User.js           # Mongoose User schema
│   ├── routes/
│   │   └── api.js            # API routes
│   ├── controllers/
│   │   └── userController.js # Business logic
│   ├── middleware/
│   │   └── errorHandler.js   # Error handling
│   ├── server.js             # Main server file
│   ├── package.json          # Backend dependencies
│   └── .env.example          # Environment variables template
│
└── frontend/                   # React app
    ├── src/
    │   ├── components/       # React components
    │   ├── pages/           # Page components
    │   ├── App.js           # Main app component
    │   ├── App.css          # App styles
    │   └── index.js         # Entry point
    ├── public/
    │   └── index.html       # HTML template
    ├── package.json         # Frontend dependencies
    └── .env.example         # Environment variables template
```

## Setup Instructions

### Backend Setup

1. Navigate to the backend folder:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

4. Update `.env` with your MongoDB Atlas URI:
   ```
   MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-name>.mongodb.net/<database-name>?retryWrites=true&w=majority
   PORT=5000
   NODE_ENV=development
   ```

5. Start the backend server:
   ```bash
   npm run dev
   ```
   The server will run on `http://localhost:5000`

### MongoDB Atlas Connection

To get your MongoDB URI:

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a cluster
3. Click "Connect" on your cluster
4. Choose "Drivers" and select Node.js
5. Copy the connection string
6. Replace `<username>`, `<password>`, `<cluster-name>`, and `<database-name>` with your actual values

### Frontend Setup

1. In a new terminal, navigate to the frontend folder:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

4. Start the React development server:
   ```bash
   npm start
   ```
   The app will open at `http://localhost:3000`

## API Endpoints

### Users API

- **GET** `/api/users` - Get all users
- **GET** `/api/users/:id` - Get user by ID
- **POST** `/api/users` - Create a new user
- **PUT** `/api/users/:id` - Update user
- **DELETE** `/api/users/:id` - Delete user

### Health Check

- **GET** `/health` - Server health check

## Features

- ✅ MongoDB Atlas database integration
- ✅ RESTful API with Express.js
- ✅ User CRUD operations
- ✅ React frontend with form validation
- ✅ Beautiful UI with responsive design
- ✅ Error handling
- ✅ CORS enabled

## Database Schema

### User Model

```javascript
{
  name: String (required),
  email: String (required, unique),
  phone: String,
  age: Number,
  address: String,
  createdAt: Date,
  updatedAt: Date
}
```

## Technologies Used

### Backend
- Node.js
- Express.js
- Mongoose
- MongoDB Atlas
- CORS
- dotenv

### Frontend
- React 18
- Axios
- React Router DOM
- CSS3

## Notes

- Make sure Node.js and npm are installed
- MongoDB Atlas account is required
- Backend server must be running before starting the frontend
- CORS is configured to allow requests from localhost:3000

## Troubleshooting

**Connection Error:**
- Verify your MongoDB URI is correct
- Check your IP is whitelisted in MongoDB Atlas
- Ensure the database name exists in your cluster

**Port Already in Use:**
- Change the PORT in `.env` file
- Or kill the process using the port

**CORS Error:**
- Backend is likely not running
- Check that both servers are on correct ports

## Future Enhancements

- Add authentication (JWT)
- Add email validation
- Add pagination
- Add search and filtering
- Add user role management
- Add file upload functionality
