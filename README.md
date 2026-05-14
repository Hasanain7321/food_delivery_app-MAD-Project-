# Food Delivery Mobile Application

A comprehensive food delivery application consisting of a mobile frontend built with React Native (Expo) and a backend API built with Node.js, Express, and MongoDB.

## Project Overview

This is a semester project developed by:
- **Hussnain Ali** (7321)
- **Raja Muhammad Nauman** (7298)

The application allows users to browse food items, add them to cart, place orders, and manage their profiles through an intuitive mobile interface. The backend provides secure authentication, food management, and order processing capabilities.

## Project Structure

```
food-delivery-app/
├── food-delivery-backend/     # Backend API server
│   ├── api/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── package.json
│   └── README.md
└── food-delivery-frontend/    # Mobile application
    ├── app/
    ├── components/
    ├── context/
    ├── screens/
    ├── assets/
    ├── package.json
    └── README.md
```

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

### Frontend
- **React Native** - Mobile framework
- **Expo** - Development platform
- **TypeScript** - Type safety
- **Axios** - HTTP client
- **React Navigation** - Navigation
- **Expo Router** - File-based routing

## Features

### User Features
- User registration and login
- Browse food items by category
- Add items to cart
- Place orders
- View order history
- Profile management

### Admin Features (Backend API)
- Food item management
- Order management
- User management
- Image serving

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB database
- Expo CLI (for mobile development)

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd food-delivery-backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file with the following variables:
   ```
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   PORT=5000
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

The backend will be running on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd food-delivery-frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the Expo development server:
   ```bash
   npx expo start
   ```

4. Follow the Expo CLI instructions to run on:
   - Android emulator
   - iOS simulator
   - Physical device (with Expo Go app)
   - Web browser

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Food Management
- `GET /api/food` - Get all food items
- `POST /api/food` - Add new food item (admin)
- `PUT /api/food/:id` - Update food item (admin)
- `DELETE /api/food/:id` - Delete food item (admin)

### Order Management
- `POST /api/orders` - Create new order
- `GET /api/orders/:userId` - Get user orders
- `PUT /api/orders/:id` - Update order status (admin)

## Deployment

### Backend Deployment (Vercel)
1. Install Vercel CLI: `npm i -g vercel`
2. Login: `vercel login`
3. Deploy: `vercel`

### Mobile App Deployment
- Use Expo Application Services (EAS) for building and deploying
- Refer to `BUILD_APK.md` in the frontend directory for detailed instructions

## Contributing

This project was developed as a semester project by Hussnain Ali (7321) and Raja Muhammad Nauman (7298). For any questions or contributions, please contact the developers.

## License

This project is developed for educational purposes as part of a mobile application semester project.