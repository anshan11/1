# E-Commerce Shopping Website

A full-stack e-commerce shopping website with admin panel, built with React, Node.js, Express, and MongoDB.

## Features

### User Features
- 🔐 User Authentication (Email/Password + Google Sign-In)
- 🛍️ Product Browsing with Search & Filters
- 🛒 Shopping Cart Management
- 💳 Secure Checkout with UPI Payment
- 📱 Responsive Design (Mobile, Tablet, Desktop)
- 🖼️ Product Image Gallery
- 📦 Order History & Tracking

### Admin Features
- 🔒 Admin Authentication
- 📊 Dashboard with Analytics
- 📦 Product Management (Add/Edit/Delete)
- 👥 User Management
- 📋 Order Management
- 📈 Sales Reports

## Tech Stack

### Frontend
- React.js
- React Router
- Context API
- CSS3 (Flexbox/Grid)
- Responsive Design

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Google OAuth 2.0
- Cloudinary (Image Storage)

### Security Features
- Password Hashing (bcrypt)
- JWT Token Authentication
- Input Validation
- Rate Limiting
- CORS Protection
- Helmet Security Headers

## Installation

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- npm or yarn

### Setup

1. Clone the repository
```bash
git clone <repository-url>
cd ecommerce-shopping-website
```

2. Install dependencies
```bash
npm run install-all
```

3. Configure environment variables
- Copy `.env` file and update with your values
- Setup MongoDB connection
- Configure Google OAuth credentials
- Setup Cloudinary for image uploads

4. Start the development servers
```bash
npm run dev
```

This will start:
- Backend server on http://localhost:5000
- Frontend React app on http://localhost:3000

## Project Structure

```
├── client/                 # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── context/        # Context providers
│   │   ├── utils/          # Utility functions
│   │   └── styles/         # CSS files
├── models/                 # MongoDB models
├── routes/                 # Express routes
├── middleware/             # Custom middleware
├── controllers/            # Route controllers
├── config/                 # Configuration files
├── uploads/                # File uploads
└── server.js              # Express server
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/google` - Google OAuth login
- `POST /api/auth/logout` - User logout

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Cart & Orders
- `GET /api/cart` - Get user cart
- `POST /api/cart` - Add to cart
- `PUT /api/cart/:id` - Update cart item
- `DELETE /api/cart/:id` - Remove from cart
- `POST /api/orders` - Create order
- `GET /api/orders` - Get user orders

### Admin
- `GET /api/admin/dashboard` - Get dashboard stats
- `GET /api/admin/users` - Get all users
- `GET /api/admin/orders` - Get all orders

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.