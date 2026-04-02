# Restaurant POS System

A comprehensive Point of Sale (POS) system for restaurants with a modern React frontend and Python backend. This system provides complete restaurant management capabilities including order management, table management, inventory tracking, and sales reporting.

## 🚀 Features

### Backend (Python/Flask)
- **User Authentication**: JWT-based authentication with role-based access
- **Menu Management**: Full CRUD operations for menu items and categories
- **Order Management**: Complete order lifecycle from creation to payment
- **Table Management**: Real-time table status and assignment
- **Inventory Tracking**: Stock management with low stock alerts
- **Sales Reporting**: Daily and monthly sales analytics
- **Database**: SQLite with SQLAlchemy ORM

### Frontend (React/Vite)
- **Modern UI**: Neumorphism and glassmorphism design system
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Animations**: Smooth transitions with Framer Motion
- **State Management**: Zustand for global state
- **Real-time Updates**: Live table status and order tracking
- **Protected Routes**: JWT-based route protection

## 🛠 Tech Stack

### Backend
- **Python 3.10+**
- **Flask** - Web framework
- **Flask-JWT-Extended** - Authentication
- **Flask-SQLAlchemy** - ORM
- **Flask-Migrate** - Database migrations
- **SQLite** - Database
- **Werkzeug** - WSGI utility library

### Frontend
- **React 18** - Frontend framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Zustand** - State management
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client

## 📦 Installation

### Prerequisites
- Python 3.10 or higher
- Node.js 16 or higher
- npm or yarn

### Backend Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Restaurantpos
   ```

2. **Set up Python environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up the database:**
   ```bash
   python setup_database.py
   python seed_database.py
   ```

5. **Start the backend server:**
   ```bash
   python app.py
   ```
   The API will be available at `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd pos-frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   The frontend will be available at `http://localhost:5173`

## 🔧 Configuration

### Environment Variables

#### Backend (.env)
```env
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///restaurant_pos.db
JWT_SECRET_KEY=your-jwt-secret-key
```

#### Frontend (.env)
```env
VITE_API_BASE_URL=http://localhost:5000
```

### Database Configuration

The system uses SQLite by default. To use a different database:

1. Update the `DATABASE_URL` in `.env`
2. Install the appropriate database driver
3. Run migrations: `flask db upgrade`

## 🏗 Project Structure

```
Restaurantpos/
├── app.py                    # Main Flask application
├── config.py                 # Configuration settings
├── requirements.txt          # Python dependencies
├── models/                   # Database models
│   └── models.py
├── routes/                   # API endpoints
│   ├── auth.py
│   ├── inventory.py
│   ├── menu.py
│   ├── orders.py
│   ├── payments.py
│   ├── reports.py
│   └── tables.py
├── pos-frontend/             # React frontend
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API services
│   │   ├── store/           # Zustand stores
│   │   ├── App.jsx          # Main app component
│   │   └── main.jsx         # App entry point
│   ├── package.json
│   └── README.md
├── README.md                 # This file
└── docker-compose.yml        # Docker setup
```

## 🎯 Usage

### Default Credentials
- **Username**: `admin`
- **Password**: `admin123`
- **Role**: `admin`

### Available Roles
- **Admin**: Full system access
- **Cashier**: POS and order management
- **Waiter**: Table and order management

### API Endpoints

#### Authentication
- `POST /api/auth/login` - User login

#### Menu Management
- `GET /api/menu` - Get all menu items
- `POST /api/menu` - Create new menu item
- `PUT /api/menu/<id>` - Update menu item
- `DELETE /api/menu/<id>` - Delete menu item

#### Order Management
- `GET /api/orders` - Get all orders
- `POST /api/orders` - Create new order
- `PUT /api/orders/<id>` - Update order status

#### Table Management
- `GET /api/tables` - Get all tables
- `PUT /api/tables/<id>` - Update table status

#### Reports
- `GET /api/reports` - Get sales reports

### Frontend Pages

1. **Login** (`/login`) - User authentication
2. **Dashboard** (`/dashboard`) - System overview and quick actions
3. **POS** (`/pos`) - Point of Sale interface for taking orders
4. **Tables** (`/tables`) - Table management and status
5. **Reports** (`/reports`) - Sales analytics and reports

## 🐳 Docker Deployment

### Using Docker Compose

1. **Build and start services:**
   ```bash
   docker-compose up --build
   ```

2. **Access the application:**
   - Frontend: `http://localhost:5173`
   - Backend API: `http://localhost:5000`

### Individual Docker Containers

#### Backend
```bash
docker build -t restaurant-pos-backend .
docker run -p 5000:5000 restaurant-pos-backend
```

#### Frontend
```bash
cd pos-frontend
docker build -t restaurant-pos-frontend .
docker run -p 5173:5173 restaurant-pos-frontend
```

## 🧪 Testing

### Backend Tests
```bash
python -m pytest tests/
```

### Frontend Tests
```bash
cd pos-frontend
npm test
```

## 📊 Database Schema

The system uses the following main entities:

- **Users**: Staff members with roles and permissions
- **MenuItems**: Restaurant menu with categories
- **Tables**: Restaurant tables with capacity and status
- **Orders**: Customer orders with items and status
- **OrderItems**: Individual items within orders
- **Inventory**: Stock levels for ingredients
- **Payments**: Payment records for orders

## 🔒 Security

- JWT token-based authentication
- Password hashing with bcrypt
- Role-based access control
- Input validation and sanitization
- CORS configuration for frontend-backend communication

## 🚀 Production Deployment

### Backend
1. Set production environment variables
2. Use a production WSGI server (Gunicorn, uWSGI)
3. Configure reverse proxy (Nginx)
4. Set up SSL/TLS certificates

### Frontend
1. Build for production: `npm run build`
2. Serve static files with a web server
3. Configure environment variables
4. Set up CDN for static assets

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run the test suite
6. Submit a pull request

## 📋 TODO

- [ ] Kitchen display system
- [ ] Customer display interface
- [ ] Mobile app for customers
- [ ] Integration with payment gateways
- [ ] Advanced inventory management
- [ ] Employee time tracking
- [ ] Customer relationship management (CRM)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Flask community for the excellent web framework
- React team for the powerful frontend library
- All contributors and testers

## 📞 Support

For support and questions:
- Create an issue on GitHub
- Check the documentation
- Join our community forum

---

**Made with ❤️ for the restaurant industry**#   p o s  
 #   r e s t a u r a n t p o s  
 #   r e s t a u r a n t p o s  
 #   r e s t p o s  
 