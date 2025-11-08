# Book2Resell - PostgreSQL Setup Complete ✅

## Database Connection

Successfully connected to Supabase PostgreSQL database using Session Pooler (IPv4 compatible).

**Connection Details:**
- Database: Supabase PostgreSQL 17.6
- Connection Type: Session Pooler (Port 6543)
- Host: aws-1-ap-southeast-2.pooler.supabase.com
- Status: ✅ Connected and operational

## Database Schema

Created the following tables:
- **users** - User accounts (admin and regular users)
- **books** - Book listings for the marketplace

## Seeded Data

### Users (4 total)
1. **Admin User**
   - Email: admin@book2resell.com
   - Password: admin123
   - Role: Administrator

2. **Regular Users**
   - john@example.com (Password: password123) - MIT
   - jane@example.com (Password: password123) - Stanford University
   - bob@example.com (Password: password123) - Harvard University

### Books (10 total)
Sample books across various categories:
- Computer Science: Introduction to Algorithms, Clean Code, Design Patterns
- Mathematics: Calculus, Linear Algebra
- Sciences: Physics, Organic Chemistry, Campbell Biology
- Literature: The Great Gatsby
- Economics: Principles of Economics

## Service Status

### Backend (Port 8001)
- Framework: FastAPI with SQLAlchemy ORM
- Status: ✅ Running
- Health Check: http://localhost:8001/api/health

### Frontend (Port 3000)
- Framework: React (TypeScript) + Vite + Tailwind CSS
- Status: ✅ Running
- Access: http://localhost:3000

## API Endpoints

All endpoints are prefixed with `/api`:

### Authentication
- POST `/api/auth/register` - Register new user
- POST `/api/auth/login` - User login
- GET `/api/auth/me` - Get current user

### Books
- GET `/api/books/` - List all books
- POST `/api/books/` - Create new book listing
- GET `/api/books/{id}` - Get book details
- PUT `/api/books/{id}` - Update book
- DELETE `/api/books/{id}` - Delete book

### Admin
- GET `/api/admin/users` - List all users (admin only)
- GET `/api/admin/stats` - Get statistics (admin only)

## Configuration Files

### Backend (.env)
```
DATABASE_URL=postgresql://postgres.jelloiizczaxugxaxavr:12ka442ka1AS@aws-1-ap-southeast-2.pooler.supabase.com:6543/postgres
SECRET_KEY=your-secret-key-change-in-production-book2resell-2024
ACCESS_TOKEN_EXPIRE_MINUTES=1440
ALGORITHM=HS256
ADMIN_EMAIL=admin@book2resell.com
ADMIN_PASSWORD=admin123
APP_NAME=Book2Resell API
```

### Frontend (.env)
```
VITE_API_URL=http://localhost:8000
```

Note: The frontend uses a proxy in vite.config.ts that redirects `/api` requests to port 8001.

## Testing

### Backend API Test
```bash
# Health check
curl http://localhost:8001/api/health

# Get books
curl http://localhost:8001/api/books/

# Login as admin
curl -X POST http://localhost:8001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@book2resell.com","password":"admin123"}'
```

### Database Query
```bash
cd /app/backend
python3 -c "from app.db import SessionLocal; from app.models import User, Book; db = SessionLocal(); print(f'Users: {db.query(User).count()}'); print(f'Books: {db.query(Book).count()}')"
```

## Key Changes Made

1. ✅ Created `.env` file in backend with PostgreSQL connection string (URL-encoded password)
2. ✅ Created `.env` file in frontend with backend API URL
3. ✅ Updated vite.config.ts to use port 3000 and proxy to port 8001
4. ✅ Created server.py entry point for uvicorn
5. ✅ Connected to Supabase PostgreSQL via Session Pooler (IPv4)
6. ✅ Created database tables (users, books)
7. ✅ Seeded database with 4 users and 10 books
8. ✅ Started backend service (port 8001)
9. ✅ Started frontend service (port 3000)
10. ✅ Verified all API endpoints are working

## Next Steps

The application is now fully functional and ready to use! You can:
- Access the frontend at http://localhost:3000
- Login with any of the test accounts
- Browse and manage book listings
- Use the admin account for administrative features

## Important Notes

- The PostgreSQL database is persistent in Supabase
- All user passwords are properly hashed using bcrypt
- JWT tokens are used for authentication
- CORS is configured for local development
- The application supports hot reload for both frontend and backend
