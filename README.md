# Web-Shop - Buy and Sell Marketplace

A full-stack web application for buying and selling items, built with React and Django.

---

## 📋 Project Information

### Developer Details
- **Name:** Ali Haider
- **Email:** ali.x.haider@abo.fi

---

## ✅ Implemented Requirements

### Backend (Django REST Framework)
1. **User Authentication**
   - User registration (signup) with email and password
   - User login with JWT token authentication
   - Password confirmation validation
   - Duplicate username/email prevention

2. **Item Management**
   - Create new items for sale (authenticated users)
   - View all available items (public)
   - Edit own items (authenticated sellers)
   - Delete own items (authenticated sellers)
   - Filter items by status (available/sold)
   - Track seller and buyer information

3. **Shopping Cart**
   - Add items to cart (authenticated users)
   - View cart items
   - Remove items from cart
   - Purchase items from cart
   - Prevent adding own items to cart

4. **User Profile**
   - View user account information
   - View purchase history
   - View items listed for sale
   - Delete user account

### Frontend (React)
1. **Routing & Navigation**
   - Multi-page application with React Router
   - Protected routes for authenticated users
   - Dynamic navigation bar based on auth status

2. **Authentication Pages**
   - Landing page with project overview
   - User login page
   - User signup/registration page
   - Persistent authentication with localStorage

3. **Shopping Features**
   - Shop page displaying all available items
   - Item cards with details (title, description, price, seller)
   - Add to cart functionality
   - Cart page with checkout
   - Purchase confirmation

4. **Item Management**
   - Add new item page for sellers
   - My Items page showing user's listed items
   - Edit item modal for updating item details
   - Delete item functionality

5. **User Interface**
   - Responsive design
   - Theme switching (light/dark mode)
   - User account page
   - Error handling and user feedback
   - 404 Not Found page

### Database Models
1. **User Model** (Django built-in)
   - Username, email, password fields
   - Authentication support

2. **Item Model**
   - Title, description, price
   - Seller and buyer relationships
   - Status tracking (for sale/sold)
   - Timestamp for date added

3. **Cart Model**
   - User-item relationship
   - Timestamp for when added
   - Unique constraint per user-item pair

### API Endpoints
- `POST /api/signup/` - User registration
- `POST /api/login/` - User authentication
- `GET /api/items/` - List all items
- `POST /api/items/` - Create new item
- `PUT /api/items/<id>/` - Update item
- `DELETE /api/items/<id>/` - Delete item
- `GET /api/cart/` - View cart items
- `POST /api/cart/` - Add item to cart
- `DELETE /api/cart/<id>/` - Remove from cart
- `POST /api/cart/purchase/` - Purchase cart items
- `GET /api/user/` - Get user details
- `DELETE /api/user/` - Delete user account

---

## 🚀 How to Run the Project

### Prerequisites
- Python 3.8 or higher
- Node.js 14 or higher
- npm package manager

### Backend Setup (Django)

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment:**
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run database migrations:**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser (optional, for admin access):**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the Django development server:**
   ```bash
   python manage.py runserver
   ```
   
   The backend API will be available at `http://localhost:8000`

### Frontend Setup (React)

1. **Open a new terminal and navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the React development server:**
   ```bash
   npm start
   ```
   
   The frontend application will open automatically at `http://localhost:3000`

### Running Both Servers
- Keep both terminal windows open
- Backend runs on port 8000
- Frontend runs on port 3000
- The frontend is configured to communicate with the backend API

---

## 📦 Dependencies

### Backend (`backend/requirements.txt`)
```
asgiref==3.11.0
Django==5.2.9
django-cors-headers==4.9.0
djangorestframework==3.16.1
djangorestframework_simplejwt==5.5.1
PyJWT==2.10.1
sqlparse==0.5.4
typing_extensions==4.15.0
tzdata==2025.2
```

**Key Packages:**
- **Django 5.2.9** - Python web framework
- **Django REST Framework** - API development toolkit
- **django-cors-headers** - Cross-Origin Resource Sharing support
- **djangorestframework-simplejwt** - JWT authentication

### Frontend (`frontend/package.json`)
```json
{
  "dependencies": {
    "axios": "^1.13.2",
    "react": "^19.2.1",
    "react-dom": "^19.2.1",
    "react-router-dom": "^7.10.1",
    "react-scripts": "5.0.1",
    "web-vitals": "^2.1.4"
  }
}
```

**Key Packages:**
- **React 19.2.1** - JavaScript library for building user interfaces
- **react-router-dom** - Routing library for React
- **axios** - HTTP client for API requests
- **react-scripts** - Create React App scripts and configuration

---

## 📁 Project Structure

```
web-shop/
├── backend/                    # Django backend
│   ├── api/                   # Main API application
│   │   ├── models.py         # Database models (Item, Cart)
│   │   ├── views.py          # API endpoints
│   │   ├── urls.py           # URL routing
│   │   └── migrations/       # Database migrations
│   ├── backend/              # Project settings
│   │   ├── settings.py       # Django configuration
│   │   └── urls.py           # Root URL configuration
│   ├── db.sqlite3            # SQLite database
│   ├── manage.py             # Django management script
│   └── requirements.txt      # Python dependencies
│
└── frontend/                  # React frontend
    ├── public/               # Static files
    ├── src/
    │   ├── components/       # Reusable components
    │   │   ├── Navbar.js
    │   │   ├── ItemCard.js
    │   │   ├── EditItemModal.js
    │   │   └── PrivateRoute.js
    │   ├── pages/            # Page components
    │   │   ├── Landing.js
    │   │   ├── Shop.js
    │   │   ├── Login.js
    │   │   ├── Signup.js
    │   │   ├── AddItem.js
    │   │   ├── Cart.js
    │   │   ├── MyItems.js
    │   │   └── Account.js
    │   ├── context/          # React Context providers
    │   │   ├── AuthContext.js
    │   │   └── ThemeContext.js
    │   ├── services/         # API service functions
    │   │   ├── api.js
    │   │   ├── authService.js
    │   │   ├── cartService.js
    │   │   └── itemService.js
    │   └── utils/            # Utility functions
    │       └── formatDate.js
    └── package.json          # Node.js dependencies
```

---

## 🔐 Features Overview

### For Buyers
- Browse all available items
- Search and filter items
- Add items to cart
- Purchase multiple items at once
- View purchase history

### For Sellers
- List items for sale
- Edit item details
- Remove listings
- Track sold items
- Manage inventory

### General Features
- Secure JWT authentication
- Responsive design for mobile and desktop
- Dark/Light theme toggle
- Real-time updates
- User-friendly interface

---

## 📝 Notes

- The SQLite database (`db.sqlite3`) is included for development purposes
- CORS is configured to allow frontend-backend communication
- JWT tokens are stored in localStorage for authentication persistence
- The application uses Django's built-in User model for authentication

---

## 📄 License

This project is licensed under the terms specified in the LICENSE file.

---
