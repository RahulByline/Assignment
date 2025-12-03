# Visitor Management System

A full-stack MERN application (React + Node.js/Express + MySQL) for managing visitors with role-based access control.

## Features

- **Role-based Access Control**: Admin, Security, Manager, and HR roles
- **Visitor Management**: Complete visitor in/out tracking system
- **Form Template Configuration**: Admin can customize visitor form fields
- **Photo Upload**: Security can upload visitor photos
- **Reports**: Export visitor data to PDF and Excel
- **Auto-generated Visitor Numbers**: Sequential visitor numbers (VN101, VN102, etc.)
- **Time Calculation**: Automatic calculation of total time spent

## Tech Stack

### Backend
- Node.js + Express
- MySQL with Sequelize ORM
- JWT Authentication
- bcrypt for password hashing
- Multer for file uploads
- PDFKit and XLSX for exports

### Frontend
- React 18
- Vite
- React Router v6
- TailwindCSS
- Axios for API calls

## Project Structure

```
/
├── frontend/          # React application
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── context/       # Auth context
│   │   ├── pages/         # Page components
│   │   └── App.jsx
│   └── package.json
│
├── server/            # Node.js API
│   ├── config/        # Database configuration
│   ├── models/        # Sequelize models
│   ├── routes/        # API routes
│   ├── middleware/    # Auth middleware
│   ├── uploads/       # Uploaded files
│   └── server.js
│
└── README.md
```

## Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- MySQL (v8 or higher)
- npm or yarn

### Database Setup

1. **Create the database and tables:**
   
   Option A: Using MySQL command line:
   ```bash
   mysql -u root -p < server/database/schema.sql
   ```
   
   Option B: Using MySQL Workbench or phpMyAdmin:
   - Open `server/database/schema.sql`
   - Execute the entire script
   
   Option C: Manual creation:
   ```sql
   CREATE DATABASE visitor_management;
   USE visitor_management;
   -- Then run the CREATE TABLE statements from schema.sql
   ```

2. The application will automatically sync models using Sequelize (if tables don't exist).

3. **Create your first admin user:**
   ```bash
   cd server
   npm run create-admin admin admin123
   ```
   This creates an admin user with username `admin` and password `admin123`.
   **⚠️ Change the password after first login!**

### Backend Setup

1. Navigate to the server directory:
```bash
cd server
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the server directory (copy from `.env.example`):
```env
PORT=5000

# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=visitor_management

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRES_IN=7d

# Environment
NODE_ENV=development
```

4. Test database connection (optional):
```bash
npm run test-db
```

5. Create the uploads directory (if not exists):
```bash
mkdir uploads
```

6. Start the server:
```bash
npm run dev
```

The server will run on `http://localhost:5000` and automatically test the database connection on startup, displaying connection details including database name, host, and username.

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## Default Login

After setting up the database, create your first admin user using the provided script:

```bash
cd server
npm run create-admin admin admin123
```

This will create:
- **Username:** `admin`
- **Password:** `admin123`
- **Role:** `Admin`

**⚠️ Important:** Change the password immediately after first login!

Alternatively, you can create users through the Admin Dashboard after logging in.

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login

### Users (Admin only)
- `GET /api/users` - Get all users
- `GET /api/users/by-role/:role` - Get users by role
- `POST /api/users` - Create user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Visitor Template (Admin only)
- `GET /api/visitor-template` - Get all template fields
- `GET /api/visitor-template/enabled` - Get enabled fields only
- `POST /api/visitor-template` - Create field
- `PUT /api/visitor-template/:id` - Update field
- `DELETE /api/visitor-template/:id` - Delete field

### Visitors (Security)
- `GET /api/visitors` - Get all visitors (with filters)
- `GET /api/visitors/:id` - Get visitor by ID
- `POST /api/visitors` - Create visitor (with photo upload)
- `PUT /api/visitors/:id` - Update visitor (check out)
- `GET /api/visitors/export/excel` - Export to Excel
- `GET /api/visitors/export/pdf` - Export to PDF

### Manager/HR
- `GET /api/manager-hr` - Get assigned visitors
- `GET /api/manager-hr/visitors` - Get visitor list
- `GET /api/manager-hr/all-visitors` - Get all visitors for dropdown
- `POST /api/manager-hr` - Create/update assignment
- `PUT /api/manager-hr/:id` - Update assignment

### Database (Admin only)
- `GET /api/database/test` - Test database connection and show config
- `GET /api/database/stats` - Get database statistics (table counts, sizes)

## Role-Based Access

### Admin
- Dashboard
- Role Creation (CRUD users)
- Visitor Form Template Configuration
- View all Visitor Details

### Security
- Visitor In Form (with photo upload)
- Visitor Out Form
- Export Reports (PDF/Excel)

### Manager
- Visitor Form (assign visitors, update meeting status)
- Visitor List (view assigned visitors)

### HR
- Visitor Form (assign visitors, update meeting status)
- Visitor List (view assigned visitors)

## Features

### Auto-generated Visitor Numbers
Visitor numbers are automatically generated in the format VN101, VN102, etc., based on the last visitor number.

### Time Calculation
Total time spent is automatically calculated when a visitor checks out, displayed as "Xh Ym" format.

### Form Template System
Admin can enable/disable form fields that Security sees when creating visitor entries. Default fields include:
- Visitor Number (auto-generated)
- Visitor Name
- Mobile Number
- Contact Persons
- Purpose
- Number of Persons
- Vehicle Number
- Visit In Time
- Visitor Out Time
- Total Time Spent

### Photo Upload
Security can upload visitor photos during check-in. Photos are stored in `server/uploads/` directory.

## Development

### Backend Development
```bash
cd server
npm run dev  # Uses nodemon for auto-reload
```

### Frontend Development
```bash
cd frontend
npm run dev  # Vite dev server with hot reload
```

## Production Build

### Frontend
```bash
cd frontend
npm run build
```

The build output will be in `frontend/dist/`

### Backend
```bash
cd server
npm start
```

## Environment Variables

### Server (.env)
- `PORT` - Server port (default: 5000)
- `DB_HOST` - MySQL host
- `DB_USER` - MySQL username
- `DB_PASSWORD` - MySQL password
- `DB_NAME` - Database name
- `JWT_SECRET` - Secret key for JWT tokens
- `JWT_EXPIRES_IN` - Token expiration (default: 7d)

## Troubleshooting

### Database Connection Issues
- Ensure MySQL is running
- Check database credentials in `.env`
- Verify database exists (run `schema.sql` if needed)
- Test connection using: `GET /api/database/test` (requires Admin login)
- Check server console on startup for connection details

### Testing Database Connection
1. Start the server - it will automatically test and display connection info
2. Login as Admin and visit: `http://localhost:5000/api/database/test`
3. Check the response for database name, host, username, and connection status

### Port Already in Use
- Change `PORT` in `.env` (backend)
- Change `port` in `vite.config.js` (frontend)

### File Upload Issues
- Ensure `server/uploads/` directory exists
- Check file permissions
- Verify multer configuration

## License

This project is open source and available under the MIT License.

