# Sapthagiri NPS University - Backend

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)

### Installation

1. Install dependencies:
```bash
cd backend
npm install
```

2. Configure environment variables:
Create a `.env` file in the backend directory with:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/sapthagiri_nps
JWT_SECRET=your_jwt_secret_key_change_this_in_production
NODE_ENV=development
```

3. Start MongoDB:
```bash
# If using local MongoDB
mongod
```

4. Seed the database with test users:
```bash
node seeder.js
```

5. Start the server:
```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
```

The server will run on `http://localhost:5000`

## Test Credentials

After seeding, you can login with:

- **Admin**: admin@snpsu.edu.in / admin123
- **Faculty**: faculty@snpsu.edu.in / faculty123
- **Student**: student@snpsu.edu.in / student123
- **Parent**: parent@snpsu.edu.in / parent123

## API Endpoints

### Authentication
- `POST /api/auth/login` - Login
- `POST /api/auth/register` - Register (Admin only)
- `GET /api/auth/me` - Get current user (Protected)

### Lost & Found
- `GET /api/lostfound` - Get all items
- `GET /api/lostfound/:id` - Get single item
- `POST /api/lostfound` - Create item (Protected)
- `PUT /api/lostfound/:id` - Update item (Protected)
- `DELETE /api/lostfound/:id` - Delete item (Admin only)

## Project Structure

```
backend/
├── config/
│   └── db.js              # MongoDB connection
├── controllers/
│   ├── authController.js  # Auth logic
│   └── lostFoundController.js
├── middleware/
│   └── authMiddleware.js  # JWT verification
├── models/
│   ├── User.js           # User schema
│   └── LostFound.js      # Lost & Found schema
├── routes/
│   ├── authRoutes.js
│   └── lostFoundRoutes.js
├── utils/
│   └── generateToken.js  # JWT helper
├── .env                  # Environment variables
├── server.js            # Entry point
└── seeder.js           # Database seeder
```
