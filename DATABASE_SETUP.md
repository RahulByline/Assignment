# Database Setup Guide

## Quick Setup

### Step 1: Create Database and Tables

Run the SQL schema file to create the database and all tables:

**Option A: Command Line**
```bash
mysql -u root -p < server/database/schema.sql
```

**Option B: MySQL Workbench**
1. Open MySQL Workbench
2. Connect to your MySQL server
3. File → Open SQL Script → Select `server/database/schema.sql`
4. Execute the script

**Option C: phpMyAdmin**
1. Login to phpMyAdmin
2. Go to SQL tab
3. Copy and paste contents of `server/database/schema.sql`
4. Click "Go"

### Step 2: Configure Environment Variables

Create a `.env` file in the `server` directory:

```env
# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password_here
DB_NAME=visitor_management
```

### Step 3: Test Connection

**Method 1: Command Line Script**
```bash
cd server
npm run test-db
```

**Method 2: Start Server**
```bash
cd server
npm run dev
```

The server will automatically test the connection and display:
- ✅ Connection status
- 📊 Database name
- 🖥️ Host and port
- 👤 Username

**Method 3: API Endpoint (After Login)**
1. Login as Admin
2. Visit: `http://localhost:5000/api/database/test`
3. Or use the Admin Dashboard → Database Test page

## Database Schema

The schema includes 4 main tables:

### 1. `users`
- Stores user accounts with roles (Admin, Security, Manager, HR)
- Fields: id, role, username, password, timestamps

### 2. `visitor_form_template`
- Stores form field configurations
- Fields: id, field_name, enabled_flag, display_order, timestamps

### 3. `visitors`
- Stores all visitor entries
- Fields: id, visitor_number, name, mobile, contact_person, purpose, persons_count, vehicle_number, in_time, out_time, total_time, photo_path, created_by, timestamps

### 4. `manager_hr_updates`
- Stores meeting status updates
- Fields: id, visitor_id, meeting_status, time_out, assigned_to, timestamps

## Viewing Database Connection Info

### In Backend Console
When you start the server, you'll see:
```
✅ Database connection established successfully.
📊 Database: visitor_management
🖥️  Host: localhost:3306
👤 User: root
```

### Via API (Admin Only)
```bash
GET /api/database/test
```

Response includes:
- Database name
- Host and port
- Username
- Password (hidden for security)
- MySQL version
- Current database
- Connection status

### Via Admin Dashboard
1. Login as Admin
2. Navigate to "Database Test" in sidebar
3. Click "Test Connection" button
4. View all connection details and statistics

## Creating Admin User

After database setup, create your first admin:

```bash
cd server
npm run create-admin admin admin123
```

This creates:
- Username: `admin`
- Password: `admin123`
- Role: `Admin`

**⚠️ Change password after first login!**

## Troubleshooting

### Connection Refused
- **Check:** Is MySQL server running?
- **Solution:** Start MySQL service

### Access Denied
- **Check:** Username/password in `.env`
- **Solution:** Verify credentials and user permissions

### Database Doesn't Exist
- **Check:** Database name in `.env`
- **Solution:** Run `schema.sql` to create database

### Can't Connect to Server
- **Check:** Host and port in `.env`
- **Solution:** Verify MySQL is listening on correct host/port

### Tables Not Found
- **Check:** Did you run `schema.sql`?
- **Solution:** Sequelize will auto-create tables, or run schema manually

## Database Statistics

View table statistics via API:
```bash
GET /api/database/stats
```

Shows:
- Table names
- Row counts
- Table sizes (MB)

## Security Notes

- Password is never exposed in API responses (shown as `***hidden***`)
- Database credentials should be kept secure in `.env` file
- Never commit `.env` file to version control
- Use strong passwords in production


