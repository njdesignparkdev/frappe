# Coolify Deployment Configuration Guide

## Overview
This repository has been configured for Coolify deployment. The main issue was that Coolify expects `docker-compose.yaml` but the repository uses `compose.yaml`. A combined `docker-compose.yaml` file has been created that includes all necessary services.

## What Was Changed

1. **Created `docker-compose.yaml`** - A combined compose file that includes:
   - Base Frappe/ERPNext services (backend, frontend, websocket, workers, scheduler)
   - MariaDB database service
   - Redis cache and queue services
   - Port exposure on 8080

## Coolify Configuration

### In Coolify Form:

1. **Repository URL**: `https://github.com/njdesignparkdev/frappe`
2. **Branch**: `main`
3. **Base Directory**: `/`
4. **Docker Compose Location**: `/docker-compose.yaml` ✅ (Now available)
5. **Build Pack**: `Docker Compose`

## Required Environment Variables

You need to set these environment variables in Coolify's environment variables section:

### Essential Variables:

```env
# ERPNext Version
ERPNEXT_VERSION=v15.96.0

# Database Password (CHANGE THIS!)
DB_PASSWORD=your_secure_password_here

# HTTP Port (optional, defaults to 8080)
HTTP_PUBLISH_PORT=8080
```

### Optional but Recommended:

```env
# Site Name Header (if you want to access by specific hostname)
FRAPPE_SITE_NAME_HEADER=

# Upstream Real IP (for proper IP forwarding through Coolify's proxy)
UPSTREAM_REAL_IP_ADDRESS=127.0.0.1
UPSTREAM_REAL_IP_HEADER=X-Forwarded-For
UPSTREAM_REAL_IP_RECURSIVE=off

# Timeouts and Limits
PROXY_READ_TIMEOUT=120
CLIENT_MAX_BODY_SIZE=50m
```

### Advanced Variables (if using custom images):

```env
# Custom Image (if you built a custom image)
CUSTOM_IMAGE=frappe/erpnext
CUSTOM_TAG=v15.96.0
PULL_POLICY=always
RESTART_POLICY=unless-stopped
```

## Important Notes

1. **Database Password**: Make sure to set a strong `DB_PASSWORD` in Coolify's environment variables. The default is `123` which is insecure.

2. **First Startup**: After deployment, you'll need to create a site. This typically requires:
   - Accessing the backend container
   - Running bench commands to create a site
   - Or using the development installer script

3. **Site Creation**: You may need to SSH into the backend container and run:
   ```bash
   bench new-site yoursite.com --no-mariadb-socket
   ```

4. **Port Configuration**: The frontend service exposes port 8080. Coolify should automatically handle the reverse proxy, but make sure your domain points to the correct port.

5. **Volumes**: The compose file creates persistent volumes for:
   - `sites` - Frappe sites data
   - `db-data` - MariaDB data
   - `redis-queue-data` - Redis queue persistence

## Troubleshooting

- If services fail to start, check the logs in Coolify
- Ensure all environment variables are set correctly
- Verify that the database password is set and matches
- Check that port 8080 is accessible

## Next Steps After Deployment

1. Wait for all containers to start (especially `db` health check)
2. Access the application via your Coolify domain
3. Create your first site using bench commands or the installer script
4. Configure your domain in Coolify's settings
