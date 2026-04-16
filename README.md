# Agricultural E-Commerce Platform - Setup Guide

## Project Structure

```
SIR_LEO PROJECT/
├── DATABASE/
│   └── schema.sql              # PostgreSQL database schema
├── PYTHON/
│   ├── agr_ecommerce/          # Main project settings
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── users/                  # User authentication & management
│   ├── products/               # Products & categories
│   ├── orders/                 # Orders & transactions
│   ├── dashboard/              # 3 different dashboards
│   ├── manage.py
│   └── requirements.txt
├── HTML/
│   ├── CSS/
│   └── templates/              # Django templates
└── SECURITY/                   # Security-related files
```

## Installation & Setup

### 1. Database Setup
```powershell
# Create PostgreSQL database
psql -U postgres
CREATE DATABASE agr_db;
```

### 2. Python Environment Setup
```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# Install dependencies
pip install -r PYTHON/requirements.txt
```

### 3. Django Setup
```powershell
cd PYTHON

# Create .env file from template
copy .env.example .env

# Apply database migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Load database schema
psql -U postgres -d agr_db -f ../DATABASE/schema.sql

# Collect static files
python manage.py collectstatic --noinput
```

### 4. Run Development Server
```powershell
python manage.py runserver
```

Access at: http://localhost:8000

## Features

### User Roles (3 Dashboards)

#### 1. **SUPER_ADMIN Dashboard**
- Full system control
- User management (all roles)
- Product management & monitoring
- Revenue analytics
- Platform statistics
- System health monitoring
- Top performers analytics

#### 2. **ADMIN Dashboard**
- Product management
- Order management
- User management
- Sales analytics
- Inventory tracking
- Reports & statistics

#### 3. **USER/CUSTOMER Dashboard**
- View orders
- Track shipments
- Leave reviews
- Manage wishlist
- View purchase history
- Account settings

#### 4. **FARMER Dashboard**
- Add/edit products
- View sales
- Track orders
- Monitor inventory
- Sales analytics

## API Endpoints

### Users
- `POST   /users/register/`      - Register new user
- `POST   /users/login/`         - User login
- `GET    /users/profile/`       - View profile
- `POST   /users/profile/`       - Update profile
- `GET    /users/logout/`        - Logout

### Products
- `GET    /products/`            - List all products
- `GET    /products/<id>/`       - Product details
- `GET    /category/<slug>/`     - Category products
- `POST   /cart/add/<id>/`       - Add to cart
- `GET    /cart/`                - View cart
- `POST   /wishlist/add/<id>/`   - Add to wishlist

### Orders
- `POST   /orders/checkout/`     - Checkout
- `GET    /orders/list/`         - Order history
- `GET    /orders/<id>/`         - Order details
- `POST   /orders/<id>/cancel/`  - Cancel order

### Dashboard
- `GET    /dashboard/`           - Dashboard selector
- `GET    /dashboard/user/`      - User dashboard
- `GET    /dashboard/admin/`     - Admin dashboard
- `GET    /dashboard/super-admin/` - Super admin dashboard
- `GET    /dashboard/manage-users/` - Manage users
- `GET    /dashboard/manage-products/` - Manage products
- `GET    /dashboard/manage-orders/`  - Manage orders

## Database Models

### Core Models
- **User** - Django built-in user model
- **UserRole** - Extended user profile with role management
- **Category** - Product categories
- **Product** - Farm products (vegetables, fruits, etc.)
- **Review** - Product reviews & ratings
- **Order** - Customer orders
- **OrderItem** - Individual items in orders
- **Payment** - Payment transactions
- **Shipping** - Shipping information
- **Cart** - Shopping cart
- **CartItem** - Items in shopping cart
- **Wishlist** - User's wishlist

## Admin Interface

Access admin panel: http://localhost:8000/admin/
- Manage all users and roles
- Manage products and categories
- Manage orders and payments
- View analytics and reports
- Manage shipping information

## Security Features

- Password hashing with Django's built-in system
- CSRF protection
- SQL injection prevention
- User authentication & authorization
- Role-based access control
- Session management
- Email verification support

## Future Enhancements

- Payment gateway integration (Stripe, PayPal)
- Email notifications
- SMS notifications
- Inventory management system
- Advanced analytics & reports
- Mobile app
- REST API with DRF
- Search optimization
- Recommendation system
- Rating & review moderation

## File Structure Reference

```
manage.py          - Django management script
requirements.txt   - Python dependencies
.env.example      - Environment variables template

agr_ecommerce/     - Main project package
- settings.py     - Project settings
- urls.py         - URL routing
- wsgi.py         - WSGI application

users/             - User management app
- models.py       - User & role models
- views.py        - Authentication views
- forms.py        - Registration/login forms
- urls.py         - User URLs

products/          - Products app
- models.py       - Product, Category, Review models
- views.py        - Product display views
- forms.py        - Review form
- urls.py         - Product URLs

orders/            - Orders app
- models.py       - Order, Payment, Shipping models
- views.py        - Checkout & order views
- forms.py        - Checkout form
- urls.py         - Order URLs

dashboard/         - Dashboard app
- views.py        - Dashboard views for all 3 roles
- urls.py         - Dashboard URLs

templates/         - HTML templates (to be created)
static/            - CSS, JS, images (to be created)
```

## Database Schema Overview

The database includes 12 main tables:
1. auth_user (Django's user table)
2. users_userrole
3. products_category
4. products_product
5. products_review
6. products_cart
7. products_cartitem
8. products_wishlist
9. orders_order
10. orders_orderitem
11. orders_payment
12. orders_shipping

## Contact & Support

For issues or questions, refer to Django documentation:
- https://docs.djangoproject.com/
- https://www.postgresql.org/docs/
