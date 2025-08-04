# Beacons.ai Clone

A full-featured clone of the beacons.ai link-in-bio platform built with the MERN stack (MongoDB, Express, React, Node.js).

## Features

- User authentication (register, login, logout)
- Profile management
- Link management (create, read, update, delete)
- Drag and drop link reordering
- Public profile pages
- Link click tracking
- Analytics dashboard
- Responsive design

## Tech Stack

### Frontend
- React with TypeScript
- React Router for navigation
- CSS Modules for styling

### Backend
- Node.js with Express
- MongoDB with Mongoose
- JSON Web Tokens for authentication
- Bcrypt for password hashing

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)

### Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd beaconai_clone
   ```

2. Install server dependencies:
   ```
   cd server
   npm install
   ```

3. Install client dependencies:
   ```
   cd ../client
   npm install
   ```

4. Create a `.env` file in the `server` directory with the following variables:
   ```
   NODE_ENV=development
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/beaconai_clone
   JWT_SECRET=your_jwt_secret_key
   ```

5. Create a `.env` file in the `client` directory with the following variable:
   ```
   REACT_APP_API_BASE_URL=http://localhost:5000/api
   ```

### Running the Application

From the root directory, run:
```
npm run dev
```

This will start both the server and client concurrently.

## Project Structure

```
beaconai_clone/
├── client/              # React frontend
│   ├── public/
│   └── src/
│       ├── components/  # Reusable components
│       ├── pages/       # Page components
│       ├── services/    # API services
│       ├── hooks/       # Custom hooks
│       └── utils/       # Utility functions
├── server/              # Node.js backend
│   ├── controllers/     # Request handlers
│   ├── models/          # Database models
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   └── config/          # Configuration files
└── README.md
```

## API Endpoints

### Authentication
- `POST /api/users/register` - Register a new user
- `POST /api/users/login` - Login user
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile

### Links
- `GET /api/links` - Get all user links
- `POST /api/links` - Create a new link
- `PUT /api/links/:id` - Update a link
- `DELETE /api/links/:id` - Delete a link
- `PUT /api/links/reorder` - Reorder links

### Public
- `GET /api/:username` - Get user's public profile
- `GET /api/:username/:linkId` - Redirect to link and track click

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

## License

This project is licensed under the MIT License.