Protected Routes + JWT Authentication API

This is a simple Node.js + Express + MongoDB backend project that implements:

User Registration

User Login

Password Hashing (bcrypt)

JWT Authentication

Protected Route using Middleware

MongoDB Database Connection

Tech Stack

Node.js

Express.js

MongoDB (Mongoose)

jsonwebtoken

bcryptjs

dotenv

Project Setup
1. Install dependencies
npm install
2. Create .env file
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
3. Run the server
npm run dev

Server will run on:

http://localhost:5000
API Endpoints
Register

POST /api/users/register

Login

POST /api/users/login

Protected Profile

GET /api/users/profile
(Add Header: Authorization: Bearer <token>)

Purpose

This project demonstrates how to implement authentication and protected routes using JWT and middleware. It is useful for Machine Test and interview preparation.