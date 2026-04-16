# AgroHub - Agricultural E-Commerce Platform
# Complete Setup Guide

## 📋 Project Overview

AgroHub is a comprehensive web-based e-commerce platform specifically designed for selling farm products (vegetables, fruits, herbs, etc.). It includes:

- **3 User Role Dashboards**: SUPER_ADMIN, ADMIN, and USER/CUSTOMER
- **Product Management**: Farmers can upload and manage their products
- **Shopping Cart & Checkout**: Full e-commerce functionality
- **Order Management**: Track orders, payments, and shipping
- **Analytics & Reports**: Dashboard metrics and statistics
- **Responsive Design**: Bootstrap 5 with professional styling

## 🛠️ Technology Stack

- **Backend**: Django 4.2 + Python 3.10+
- **Database**: PostgreSQL
- **Frontend**: HTML5, CSS3, Bootstrap 5, JavaScript
- **Additional**: Django REST Framework, Celery (optional)

## 📁 Folder Structure

```
SIR_LEO PROJECT/
│
├── DATABASE/
│   └── schema.sql              # PostgreSQL database schema (12 tables)
│
├── PYTHON/
│   ├── agr_ecommerce/          # Main Django project
│   │   ├── settings.py         # Project settings
│   │   ├── urls.py             # URL routing
│   │   └── wsgi.py             # WSGI application
│   │
│   ├── users/                  # User authentication app
│   │   ├── models.py           # UserRole model with SUPER_ADMIN, ADMIN, FARMER, USER
│   │   ├── views.py            # Registration, login, profile
│   │   ├── forms.py            # User forms
│   │   └── urls.py
│   │
│   ├── products/               # Products app
│   │   ├── models.py           # Product, Category, Review, Cart, Wishlist
│   │   ├── views.py            # Product listing, details, cart
│   │   ├── forms.py            # Review form
│   │   └── urls.py
│   │
│   ├── orders/                 # Orders app
│   │   ├── models.py           # Order, OrderItem, Payment, Shipping
│   │   ├── views.py            # Checkout, order management
│   │   ├── forms.py            # Checkout form
│   │   └── urls.py
│   │
│   ├── dashboard/              # Dashboard app (3 roles)
│   │   ├── views.py            # User, Admin, Farmer, SuperAdmin dashboards
│   │   └── urls.py
│   │
│   ├── manage.py               # Django management script
│   ├── requirements.txt         # Python dependencies
│   ├── .env.example            # Environment variables template
│   ├── setup.bat               # Windows setup script
│   └── setup.sh                # Linux/Mac setup script
│
├── HTML/
│   ├── templates/              # Django templates
│   │   ├── base/               # Base template with navigation
│   │   ├── dashboard/          # Dashboard templates (3 roles)
│   │   ├── products/           # Product listing, details, cart
│   │   ├── users/              # Login, register, profile
│   │   └── orders/             # Checkout, order details
│   │
│   ├── CSS/
│   │   └── style.css           # Main styling + Bootstrap 5
│   │       └── cart.css        # Cart-specific styles
│   │
│   └── main.js                 # JavaScript functionality
│
├── SECURITY/                   # Security-related files (optional)
│
└── README.md                   # Project documentation
```

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- PostgreSQL 12+
- pip (Python package manager)

### Step 1: Database Setup

```powershell
# Create PostgreSQL database
psql -U postgres
CREATE DATABASE agr_db;
\q

# Apply schema
psql -U postgres -d agr_db -f DATABASE/schema.sql
```

### Step 2: Python Environment (Windows)

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# If you get execution policy error:
# Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Install dependencies
pip install -r PYTHON/requirements.txt
```

### Step 3: Django Configuration

```powershell
cd PYTHON

# Copy environment template
Copy-Item .env.example .env

# Edit .env with your settings
# nano .env  (or use your preferred editor)

# Run migrations
python manage.py migrate

# Create superuser (admin account)
python manage.py createsuperuser

# Collect static files
python manage.py collectstatic --noinput
```

### Step 4: Run Development Server

```powershell
python manage.py runserver
```

Access the application:
- **Frontend**: http://localhost:8000
- **Admin Panel**: http://localhost:8000/admin
- **Dashboard**: http://localhost:8000/dashboard/

## 🔐 User Roles & Dashboards

### 1. SUPER_ADMIN Dashboard (`/dashboard/super-admin/`)
- **Access**: Full system control
- **Features**:
  - User management (all roles)
  - Product monitoring
  - Revenue analytics (today, monthly, total)
  - Top farmers & categories
  - Order statistics
  - Inventory alerts

### 2. ADMIN Dashboard (`/dashboard/admin/`)
- **Access**: Product & order management
- **Features**:
  - Product management
  - Order handling
  - User management
  - Sales statistics
  - Inventory tracking
  - Reports

### 3. FARMER Dashboard (`/dashboard/farmer/`)
- **Access**: Own product management
- **Features**:
  - Add/edit products
  - View sales
  - Track inventory
  - Sales analytics
  - Customer reviews

### 4. USER/CUSTOMER Dashboard (`/dashboard/user/`)
- **Access**: Shopping & order history
- **Features**:
  - View orders
  - Track shipments
  - Leave reviews
  - Manage wishlist
  - Account settings

## 📊 Database Models

### Core Models:
1. **UserRole** - Extended user profile with roles (SUPER_ADMIN, ADMIN, FARMER, USER)
2. **Category** - Product categories (Vegetables, Fruits, Dairy, etc.)
3. **Product** - Farm products with pricing, images, inventory
4. **Review** - Product reviews and ratings
5. **Cart/CartItem** - Shopping cart functionality
6. **Wishlist** - User wishlists
7. **Order/OrderItem** - Order management
8. **Payment** - Payment transactions
9. **Shipping** - Shipping information

## 🛣️ Main URL Routes

### Users
```
/users/register/          - User registration
/users/login/            - User login
/users/logout/           - User logout
/users/profile/          - User profile
/users/addresses/        - Manage addresses
```

### Products
```
/products/               - Product listing
/products/<slug>/        - Product details
/category/<slug>/        - Category products
/cart/                   - View shopping cart
/cart/add/<id>/         - Add to cart
/cart/remove/<id>/      - Remove from cart
/cart/update/<id>/      - Update cart item
/wishlist/add/<id>/     - Add to wishlist
```

### Orders
```
/orders/checkout/       - Checkout page
/orders/list/          - Order history
/orders/<id>/          - Order details
/orders/<id>/cancel/   - Cancel order
```

### Dashboard
```
/dashboard/            - Dashboard selector
/dashboard/user/       - Customer dashboard
/dashboard/admin/      - Admin dashboard
/dashboard/super-admin/ - Super admin dashboard
/dashboard/manage-users/     - User management
/dashboard/manage-products/  - Product management
/dashboard/manage-orders/    - Order management
```

## 🎨 Frontend Features

### Pages Included:
1. **Homepage** - Featured products & categories
2. **Product Listing** - Filterable product grid
3. **Product Details** - Full product info with reviews
4. **Shopping Cart** - Cart management with quantities
5. **Checkout** - Order summary and payment method selection
6. **Order Tracking** - Order history and status
7. **User Dashboards** - 4 role-based dashboards
8. **Authentication** - Login/Register pages

### Design:
- Bootstrap 5 responsive framework
- Professional green color scheme
- Mobile-friendly interface
- Intuitive navigation
- Form validation
- Error handling

## 📝 Environment Variables (.env)

```ini
# Secret Key (change in production!)
SECRET_KEY=django-insecure-your-key-here

# Debug mode (False in production)
DEBUG=True

# Database
DB_NAME=agr_db
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432

# Email (optional)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_app_password

# Stripe (optional for payments)
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
```

## 🔐 Security Checklist

For production deployment:
- [ ] Change SECRET_KEY in settings.py
- [ ] Set DEBUG = False
- [ ] Configure ALLOWED_HOSTS
- [ ] Set up HTTPS/SSL
- [ ] Configure CSRF_TRUSTED_ORIGINS
- [ ] Use environment variables for sensitive data
- [ ] Enable SECURE_SSL_REDIRECT
- [ ] Set SESSION_COOKIE_SECURE = True
- [ ] Implement proper password hashing
- [ ] Set up rate limiting
- [ ] Enable CORS properly

## 📦 Key Dependencies

```
Django==4.2.11              # Web framework
psycopg2-binary==2.9.9     # PostgreSQL adapter
djangorestframework==3.14.0 # REST API
django-crispy-forms==2.1    # Form styling
Pillow==10.1.0             # Image handling
python-decouple==3.8       # Environment variable management
```

## 🛠️ Common Commands

```powershell
# Activate environment
.\venv\Scripts\Activate.ps1

# Run migrations
python manage.py migrate

# Create migrations for changes
python manage.py makemigrations

# Run specific migration
python manage.py migrate app_name

# Create superuser
python manage.py createsuperuser

# Collect static files
python manage.py collectstatic

# Run tests
python manage.py test

# Access Django shell
python manage.py shell

# Start development server
python manage.py runserver

# Create initial data/fixtures
python manage.py loaddata fixture_name

# Export data
python manage.py dumpdata > backup.json
```

## 📚 API Endpoints (Optional)

With Django REST Framework, you can add API endpoints:

```
GET    /api/products/              - List all products
POST   /api/products/              - Create product
GET    /api/products/<id>/         - Product details
PUT    /api/products/<id>/         - Update product
DELETE /api/products/<id>/         - Delete product

GET    /api/categories/            - List categories
GET    /api/orders/                - User orders
POST   /api/orders/                - Create order
GET    /api/reviews/               - Product reviews
```

## 🐛 Troubleshooting

### Port Already in Use
```powershell
# Change port
python manage.py runserver 8001
```

### Migration Errors
```powershell
# Reset migrations (development only!)
python manage.py migrate products zero
python manage.py migrate
```

### Static Files Not Found
```powershell
python manage.py collectstatic --noinput --clear
```

### Database Connection Error
- Check PostgreSQL is running
- Verify .env database credentials
- Ensure database exists

### Permission Denied
```powershell
# Windows PowerShell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## 📞 Support & Next Steps

### To Add Features:
1. **Payment Gateway**: Integrate Stripe or PayPal
2. **Email Notifications**: Set up email backend
3. **SMS Notifications**: Add Twilio integration
4. **Advanced Search**: Implement Elasticsearch
5. **Recommendation System**: Add ML recommendations
6. **Mobile App**: Create React Native app
7. **REST API**: Expand DRF implementation

### File Locations:
- Settings: `PYTHON/agr_ecommerce/settings.py`
- URLs: `PYTHON/agr_ecommerce/urls.py`
- Models: `PYTHON/*/models.py`
- Views: `PYTHON/*/views.py`
- Templates: `HTML/templates/`
- Styling: `HTML/CSS/`

## 📄 License

This project is provided as-is for educational and commercial purposes.

## 🎓 Learning Resources

- Django Documentation: https://docs.djangoproject.com/
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- Bootstrap 5: https://getbootstrap.com/docs/5.0/
- Django REST Framework: https://www.django-rest-framework.org/

---

**Created**: 2024
**Version**: 1.0
**Last Updated**: April 2024
