## Docker PHP Dev Stack (PHP 7.4 + PHP 8, Nginx, MySQL)

A lightweight local development environment for PHP projects with two PHP-FPM versions (7.4 and 8.x), Nginx, and MySQL 5.7 using Docker Compose.

### Directory structure
```
docker-app/
  docker/
    nginx/
      default.conf
    php7/
      Dockerfile
      php.ini
      www.conf
    php8/
      Dockerfile
      php.ini
      www.conf
  projects/
    your_project/
  docker-compose.yml
```

### Prerequisites
- Docker Desktop
- Docker Compose v2 (bundled with recent Docker Desktop)

### Quick start
1) Optional: create a `.env` file next to `docker-compose.yml` with your DB credentials:
```
MYSQL_USER=app
MYSQL_PASSWORD=secret
```

2) Start the stack:
```
docker compose up -d
```

3) Put your PHP project(s) in `projects/` (they are mounted to `/var/www/html` in the containers). Visit `http://localhost/`.

### Services
- **nginx**: listens on port 80 → serves files from `projects/` and proxies to PHP-FPM
- **php8**: PHP-FPM 8.x exposed on host `9000`
- **php7**: PHP-FPM 7.4 exposed on host `9001` (container port 9000)
- **mysql**: MySQL 5.7 exposed on host `3306`

### Ports
- **HTTP**: `http://localhost:80`
- **PHP-FPM (8.x)**: `localhost:9000`
- **PHP-FPM (7.4)**: `localhost:9001`
- **MySQL**: `localhost:3306`

### Nginx and PHP versions
Nginx config lives in `docker/nginx/default.conf`. It can route requests to either PHP 8 or PHP 7 upstreams based on your configuration. Adjust upstreams there if you need to switch which PHP-FPM handles requests for certain locations.

### MySQL credentials
`docker-compose.yml` expects MySQL credentials via environment variables. Create a `.env` file with `MYSQL_USER` and `MYSQL_PASSWORD` values before starting. If you prefer, you can hardcode them in `docker-compose.yml`.

Connect from your app using:
```
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE= (create your own database after container starts)
DB_USERNAME=${MYSQL_USER}
DB_PASSWORD=${MYSQL_PASSWORD}
```

### Common commands
```
# Start in background
docker compose up -d

# View logs (all services)
docker compose logs -f

# View logs for a service (e.g., nginx)
docker compose logs -f nginx

# Stop and remove containers (keeps volumes)
docker compose down

# Rebuild images after changing Dockerfiles
docker compose build --no-cache
```

### Notes (Windows)
- This project works well with Git Bash or PowerShell. Ensure Docker Desktop is running.
- If files are not updating, verify volume mounts and line endings (use LF where possible).

### Troubleshooting
- Port in use: stop other local services occupying 80/3306/9000/9001.
- 502 Bad Gateway: check PHP-FPM containers are healthy and Nginx upstreams match exposed ports.
- Database auth errors: confirm `MYSQL_USER` and `MYSQL_PASSWORD` are set and consistent.


