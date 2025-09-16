# E-Commerce Shopping Website - Setup Instructions

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn package manager

### Installation Steps

1. **Clone and Setup Project**
   ```bash
   cd "E-Commerce Project Directory"
   npm install
   ```

2. **Configure Environment Variables**
   - Copy the `.env` file and update the following variables:
   ```
   NODE_ENV=development
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/ecommerce_shopping
   JWT_SECRET=your_strong_jwt_secret_key_here
   JWT_EXPIRE=7d
   
   # Google OAuth (Get from Google Cloud Console)
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   
   # Cloudinary (Optional - for image uploads)
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   
   # Email Configuration (Optional)
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password
   
   CLIENT_URL=http://localhost:3000
   ```

3. **Install Client Dependencies**
   ```bash
   cd client
   npm install
   cd ..
   ```

4. **Start MongoDB**
   - Local MongoDB: `mongod`
   - Or use MongoDB Atlas connection string

5. **Run the Application**
   ```bash
   # Development mode (runs both server and client)
   npm run dev
   
   # Or run separately:
   # Backend only
   npm run server
   
   # Frontend only (in another terminal)
   npm run client
   ```

6. **Access the Application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000/api

## 📱 Features Implemented

### ✅ Backend (Complete)
- User authentication (JWT + Google OAuth)
- Product management with categories, images, reviews
- Shopping cart functionality
- Order management with status tracking
- Admin panel APIs
- Database models (MongoDB/Mongoose)
- Security middleware (helmet, CORS, rate limiting)
- Input validation
- Error handling

### ✅ Frontend (Basic Structure)
- React application with routing
- Authentication pages (Login/Register)
- Context API for state management
- Responsive navbar and footer
- Home page with hero section
- Authentication flow
- Protected routes for users and admin

### 🚧 To Be Completed (Next Phase)

#### Product Pages
- Product listing with search and filters
- Product detail pages with image gallery
- Product reviews and ratings
- Wishlist functionality

#### Shopping Cart & Checkout
- Cart management (add/remove/update items)
- Checkout process with address management
- UPI payment integration with QR code
- Order confirmation and tracking

#### Admin Panel
- Dashboard with analytics
- Product management (CRUD operations)
- User management
- Order management and status updates

#### Additional Features
- Image upload functionality
- Email notifications
- Advanced search and filtering
- Mobile responsive design optimization

## 🛠 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `POST /api/auth/logout` - Logout
- `GET /api/auth/google` - Google OAuth

### Products
- `GET /api/products` - Get products (with pagination, filters)
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)
- `POST /api/products/:id/reviews` - Add review

### Cart
- `GET /api/cart` - Get user cart
- `POST /api/cart` - Add to cart
- `PUT /api/cart/:itemId` - Update cart item
- `DELETE /api/cart/:itemId` - Remove from cart

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders` - Get user orders
- `GET /api/orders/:id` - Get single order
- `PUT /api/orders/:id/payment` - Update payment status

### Admin
- `GET /api/admin/dashboard` - Dashboard stats
- `GET /api/admin/users` - Get all users
- `GET /api/admin/orders` - Get all orders
- `PUT /api/admin/orders/:id/status` - Update order status

## 🔧 Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT + Passport.js (Google OAuth)
- **Security**: Helmet, CORS, Rate Limiting
- **Validation**: Express Validator
- **File Upload**: Multer (configured for Cloudinary)

### Frontend
- **Library**: React 18
- **Routing**: React Router DOM
- **State Management**: Context API + useReducer
- **HTTP Client**: Axios
- **Styling**: CSS3 (Flexbox/Grid)

## 📦 Project Structure

```
├── server.js              # Express server
├── package.json           # Backend dependencies
├── .env                   # Environment variables
├── models/                # MongoDB models
│   ├── User.js
│   ├── Product.js
│   ├── Cart.js
│   └── Order.js
├── routes/                # API routes
│   ├── auth.js
│   ├── products.js
│   ├── cart.js
│   ├── orders.js
│   ├── admin.js
│   └── users.js
├── controllers/           # Route controllers
├── middleware/            # Custom middleware
├── config/                # Configuration files
├── client/                # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── context/       # Context providers
│   │   └── utils/         # Utility functions
└── uploads/               # File uploads
```

## 🔐 Default Admin Account

To create an admin account, you can either:

1. **Register normally and update in database**:
   ```javascript
   // In MongoDB shell or Compass
   db.users.updateOne(
     { email: "admin@example.com" },
     { $set: { role: "admin" } }
   )
   ```

2. **Create directly in database**:
   ```javascript
   // Use the register API first, then update role
   ```

## 🚀 Deployment Notes

### Production Setup
1. Set `NODE_ENV=production`
2. Use MongoDB Atlas for database
3. Configure Cloudinary for image storage
4. Set up proper domain and SSL
5. Configure Google OAuth with production URLs

### Build for Production
```bash
npm run build
npm start
```

## 🐛 Troubleshooting

### Common Issues
1. **MongoDB Connection**: Ensure MongoDB is running
2. **Port Conflicts**: Check if ports 3000/5000 are available
3. **Google OAuth**: Verify credentials and callback URLs
4. **CORS Issues**: Check CLIENT_URL in .env

### Development Tips
1. Use MongoDB Compass for database visualization
2. Check browser console for frontend errors
3. Monitor server logs for backend issues
4. Use Postman for API testing

## 📄 License
MIT License - Feel free to use this project for learning and development purposes.