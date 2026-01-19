# Task Board - N-Tier Architecture (Week 6)

A production-ready Task Board application demonstrating N-Tier (3-Tier) architecture with Nginx reverse proxy, Node.js backend, and PostgreSQL database.

## Architecture Overview

```
Client Tier (Browser)
        |
        | HTTPS
        |
Application Tier (Nginx - Reverse Proxy)
        |
        | HTTP (Internal)
        |
Server Tier (Node.js + Express)
        |
        | TCP
        |
Data Tier (PostgreSQL)
```

## Quick Start

### Prerequisites
- Ubuntu 20.04+
- Node.js v14+
- PostgreSQL 12+
- Nginx 1.18+
- sudo access

### Installation

```bash
# Navigate to project directory
cd week6-ntier

# Install Node.js dependencies
npm install

# Setup PostgreSQL database
sudo -u postgres psql < database/init.sql

# Start all services
./scripts/start-all.sh

# Access the application
https://taskboard.local
```

## Project Structure

```
week6-ntier/
├── src/
│   ├── config/
│   │   └── database.js         # PostgreSQL connection config
│   ├── controllers/
│   │   └── taskController.js   # Request handlers
│   ├── middleware/
│   │   ├── errorHandler.js     # Error handling middleware
│   │   └── validator.js        # Input validation
│   ├── models/
│   │   └── Task.js             # Data model
│   ├── repositories/
│   │   └── taskRepository.js   # Database queries
│   ├── routes/
│   │   └── taskRoutes.js       # API endpoint definitions
│   └── services/
│       └── taskService.js      # Business logic layer
├── public/
│   ├── index.html              # Frontend HTML
│   ├── css/
│   │   └── style.css           # Styling
│   └── js/
│       └── app.js              # Frontend JavaScript
├── database/
│   └── init.sql                # Database schema and initialization
├── nginx/
│   └── taskboard.conf          # Nginx reverse proxy configuration
├── scripts/
│   ├── start-all.sh            # Start all services script
│   └── test-api.sh             # API testing script
├── package.json                # Node.js dependencies
├── server.js                   # Express server entry point
└── README.md                   # This file
```

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Client | HTML5, CSS3, JavaScript | User interface |
| Web Server | Nginx | Reverse proxy, SSL/TLS, static file serving |
| Application | Node.js + Express | RESTful API server |
| Database | PostgreSQL | Relational database management |

## API Endpoints

### Get All Tasks
```bash
curl -k https://taskboard.local/api/tasks
```

### Get Specific Task
```bash
curl -k https://taskboard.local/api/tasks/:id
```

### Create Task
```bash
curl -k -X POST https://taskboard.local/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "New Task",
    "description": "Task description",
    "status": "pending"
  }'
```

### Update Task
```bash
curl -k -X PUT https://taskboard.local/api/tasks/:id \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated Title",
    "status": "done"
  }'
```

### Delete Task
```bash
curl -k -X DELETE https://taskboard.local/api/tasks/:id
```

## Service Management

### PostgreSQL

```bash
# Check status
sudo systemctl status postgresql

# Start service
sudo systemctl start postgresql

# Stop service
sudo systemctl stop postgresql

# View logs
sudo tail -f /var/log/postgresql/postgresql-*-main.log

# Connect to database
sudo -u postgres psql -d taskboard_db

# List tables
\dt

# View task data
SELECT * FROM tasks;
```

### Nginx

```bash
# Check status
sudo systemctl status nginx

# Test configuration
sudo nginx -t

# Reload configuration
sudo systemctl reload nginx

# Restart service
sudo systemctl restart nginx

# View error logs
sudo tail -f /var/log/nginx/taskboard_error.log

# View access logs
sudo tail -f /var/log/nginx/taskboard_access.log
```

### Node.js (PM2)

```bash
# Start application
pm2 start server.js --name taskboard-api

# View logs
pm2 logs taskboard-api

# Monitor processes
pm2 monit

# Restart application
pm2 restart taskboard-api

# Stop application
pm2 stop taskboard-api

# Delete from PM2
pm2 delete taskboard-api

# Show process details
pm2 show taskboard-api

# List all processes
pm2 list
```

## Troubleshooting

### PostgreSQL Issues

**Problem:** Connection refused
```bash
# Solution: Start PostgreSQL
sudo systemctl start postgresql
```

**Problem:** Authentication failed
```bash
# Check/reset password
sudo -u postgres psql -c "ALTER USER taskboard PASSWORD 'taskboard123';"
```

**Problem:** Database not found
```bash
# Run initialization script
sudo -u postgres psql < database/init.sql
```

### Nginx Issues

**Problem:** Address already in use
```bash
# Find what's using the port
sudo lsof -i :80
sudo lsof -i :443
```

**Problem:** SSL certificate error
```bash
# Verify certificate path in nginx/taskboard.conf
# and that files exist and have correct permissions
```

**Problem:** 502 Bad Gateway
```bash
# Check if Node.js is running
pm2 status

# Check Node.js logs
pm2 logs taskboard-api

# Restart Node.js
pm2 restart taskboard-api
```

### Node.js Issues

**Problem:** Port 3000 already in use
```bash
# Find process using port 3000
lsof -i :3000

# Kill process
kill -9 <PID>
```

**Problem:** Module not found
```bash
# Reinstall dependencies
npm install
```

**Problem:** Database connection error
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Verify connection string in src/config/database.js
```

## Database Schema

```sql
CREATE TABLE tasks (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  status VARCHAR(50) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Security Features

- **HTTPS/TLS**: All traffic encrypted with SSL certificates
- **Reverse Proxy**: Nginx masks backend server identity
- **Database Isolation**: PostgreSQL not exposed to external network
- **Input Validation**: All API inputs validated and sanitized
- **Error Handling**: Generic error messages prevent information leakage
- **CORS**: Configured to restrict cross-origin requests

## Performance Optimizations

- Nginx caches static content (HTML, CSS, JavaScript)
- Database connection pooling
- PM2 cluster mode support for horizontal scaling
- Database indexes on frequently queried columns
- Gzip compression for HTTP responses

## Testing

### Run Automated Tests
```bash
./scripts/test-api.sh
```

### Manual Browser Testing
1. Open https://taskboard.local in your browser
2. You should see the Task Board UI with a lock icon (HTTPS)
3. Create, edit, and delete tasks
4. Verify HTTPS in browser address bar

### API Testing with curl
```bash
# Test API connectivity
curl -k https://taskboard.local/api/tasks

# Test with verbose output
curl -k -v https://taskboard.local/api/tasks
```

### Database Testing
```bash
# Connect to database
sudo -u postgres psql -d taskboard_db

# View all tasks
SELECT * FROM tasks;

# Count tasks
SELECT COUNT(*) FROM tasks;
```

## Deployment Checklist

- [ ] PostgreSQL installed and running
- [ ] PostgreSQL database initialized
- [ ] Node.js and npm installed
- [ ] npm dependencies installed
- [ ] SSL certificate generated
- [ ] Nginx configuration verified
- [ ] Nginx running and listening on ports 80/443
- [ ] Node.js application running via PM2
- [ ] HTTPS working in browser
- [ ] All API endpoints responding correctly
- [ ] Database operations working (CREATE, READ, UPDATE, DELETE)

## References

- [Express.js Documentation](https://expressjs.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [N-Tier Architecture Pattern](https://docs.microsoft.com/en-us/dotnet/architecture/n-tier/)

## Author

**นายวรรธนะ คำมาลัย**  
Student ID: 67543210023-7  
ENGSE207 - Software Architecture - Week 6  
Rajamangala University of Technology Lanna

---

**Last Updated:** January 19, 2026
