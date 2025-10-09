# Car Sales Web Application

## Overview
This project is a **Car Sales Web Application** that allows users to browse, add, and manage car listings online.  
It includes a **frontend built with HTML, CSS, and JavaScript**, and a **backend built with Node.js, Express, and MongoDB**.  

The project was created as part of a learning exercise to understand **RESTful API development**, **user authentication**, and **frontend-backend integration**.

---

## Features
### Frontend
- Responsive pages for car listings, cart, and profile  
- Login and registration forms with validation  
- Interactive shopping cart  
- Contact form and product details page  

### Backend
- User authentication with JWT  
- REST API for managing cars, users, carts, and orders  
- Secure routes with middleware  
- MongoDB database integration  

---

## Technologies Used
| Category | Technologies |
|-----------|--------------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT (JSON Web Token) |
| Development Tools | Visual Studio Code, Postman, Git, GitHub |

---

## Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/car-sales.git

2. Navigate to the backend directory
cd CAR-SALES/backend

3. Install dependencies
npm install

4. Set up environment variables

Create a .env file in the backend folder:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret


5. Run the server
npm start

Server will run on:
http://localhost:5000

6. Open frontend

Open the frontend/index.html file in your browser or serve it using Live Server.

API Endpoints
Method	Endpoint	Description
POST	/api/auth/register	Register new user
POST	/api/auth/login	User login
GET	/api/cars	Get all car listings
POST	/api/cars	Add new car (Admin only)
GET	/api/cart	View user cart
POST	/api/orders	Place an order

