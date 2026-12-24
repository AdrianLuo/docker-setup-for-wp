# Docker Local Dev Setup

Boiler plate for initializing WP in docker.
Package: https://github.com/AdrianLuo/docker-setup-for-wp

## Docs, References, Tutorial
- App: https://docs.docker.com/
- Docs: https://docs.docker.com/reference/cli/docker/
- Library: https://hub.docker.com/
- Docker Tutorial: https://docs.docker.com/learn/paths/
- WP Setup Tutorial: https://medium.com/@richardevcom/wordpress-development-environment-with-docker-ba52427bdd65

## Required Dependancies
- CLI: Terminal, PowerShell, Bash, etc.
- Code editor: VSC, Sublime, Note++, Vim, etc.
- Docker Desktop App: Mac, Windows, Linux (https://docs.docker.com/get-docker/)

## Optional Docker Apps
- Docker Engine (Linux only)
- Docker Sandboxes (Hardware dependant for VM)

## Local Dev Setup

### 1. Create project structure
```
wp-dev/
├─ wp-content/
├─ .env
├─ .gitignore
├─ docker-compose.yml
├─ dump.sql (optional)
```

### 2. Create required files
- docker-compose.yml
```
services:

  wordpress:
    image: wordpress:latest
    container_name: wordpress
    volumes:
      - ./wp-content:/var/www/html/wp-content
    environment:
      WORDPRESS_DB_NAME: ${MYSQL_DATABASE}
      WORDPRESS_TABLE_PREFIX: ${MYSQL_PREFIX}
      WORDPRESS_DB_HOST: ${MYSQL_HOST}
      WORDPRESS_DB_USER: ${MYSQL_USER}
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
      phpmyadmin:
        condition: service_started
    restart: always
    ports:
      - 8080:80

  db:
    image: mariadb:latest
    container_name: db
    volumes:
      - db_data:/var/lib/mysql
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 10
    restart: always

  phpmyadmin:
    depends_on:
      - db
    image: phpmyadmin/phpmyadmin:latest
    container_name: phpmyadmin
    restart: always
    ports:
      - 8180:80
    environment:
      PMA_HOST: db
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}

volumes:
  db_data:
```
- .env
```
MYSQL_DATABASE=innermost_db
MYSQL_PREFIX=wp_
MYSQL_HOST="db:3306"
MYSQL_USER=root
MYSQL_PASSWORD=password
MYSQL_ROOT_PASSWORD=password
```
- .gitignore
```
.env
```
- dump.sql - Optional, will automatically import your database dump file after MySQL server is installed.


### 3. Install WP images (if required)
- database: 
	- mysql (custom versions): https://hub.docker.com/_/mysql
	- mariadb (latest versions): https://hub.docker.com/_/mariadb
- phpmyadmin (custom or latest versions): https://hub.docker.com/_/phpmyadmin
- wordpress (custom or latest versions): https://hub.docker.com/_/wordpress

### 5. Run compose command
This command will create and start all the containers defined in your compose.yml file in detached mode, meaning they'll run in the background without interrupting your terminal session.

```
docker-compose up -d
```

### 6. Import SQL database
Each database container is its own entity within its sandbox. They do not share data nor logins.

Manually migrate via:
- phpmyadmin
- wp export/import tools
- WP Migrate DB Pro

### 7. Recursively grant write permissions
This command changes the file ownership of your wp-content folder on Linux or macOS so your local user account owns the files instead of Docker's internal user (root or www-data).

```
Mac: sudo chown -R $(whoami):staff wp-content
Window: sudo chown -R $USER:$USER wp-content
Linux: sudo chown -R $(whoami):$(id -gn) wp-content
```

Verify file write permissions
```
ls -ld wp-content
```

### 8. Accessing your local dev
- Access the site via Docker app's container ports url
- Check your pre-defined port in the compose yml
```
localhost:[your-port]
http://localhost:8080/
```


# Swapping out and testing different Wordpress, SQL and PHP versions
1. remove the designated website container
2. lookup and update the compose yml for the required Wordpress, SQL and PHP versions
3. download the version images from docker hub (optional). the compose yml will also download missing images.
4. navigate to the specific compose yml and enter the startup command


# Troubleshooting

### Docker container not starting up
	Issue: docker returns errors in terminal after entering the start up command.
	
	Check your docker-compose.yml for incorrect yml structure and params.

### Cannot establish database connection
	Issue: the database exists and phpmyadmin is running, but the wp cannot connect to it despite using the correct credentials and db name.

	1. check your db user/pass in the .env file
	2. test your db user/pass in phpmyadmin login
	3. if both solution does not work, delete both the container database images in the docker app

### User name and password denied on start up
	Issue: latest versions of SQL does not allow "root" for both user and password fields.

	Make sure the user and password are not the same.

### Upload & Plugin Installation Permission Errors
	Issue: "Unable to create directory wp-content/uploads" or WordPress prompting for FTP credentials when installing plugins/themes.
	
	Follow step 7. Recursively grant write permissions

### localhost vs. Container Hostname Confusion
	Issue: WordPress cannot reach the database when WORDPRESS_DB_HOST is set to localhost or 127.0.0.1, or imported production databases break local links.

	Always use the Docker Compose service name (db:3306) for WORDPRESS_DB_HOST.

	When importing a live database dump (dump.sql), update siteurl and home in the wp_options table to http://localhost:8080 (or run wp search-replace via WP-CLI), otherwise WordPress redirects you to the live site.

### File Upload Size & PHP Memory Limits
	Issue: "The uploaded file exceeds the upload_max_filesize directive in php.ini" when importing themes, plugins, or media backups.

	Create a custom uploads.ini file on your host and mount it into /usr/local/etc/php/conf.d/uploads.ini:

	Ini, TOML
	file_uploads = On
	memory_limit = 256M
	upload_max_filesize = 64M
	post_max_size = 64M
	max_execution_time = 300

	Then add - ./uploads.ini:/usr/local/etc/php/conf.d/uploads.ini under wordpress.volumes and restart the container.

### Port Conflicts (8080 or 3306 Already in Use)
	Issue: "Bind for 0.0.0.0:8080 failed: port is already allocated."

	Fix: Change the left side of the port mapping in docker-compose.yml (e.g., 8085:80) and avoid exposing 3306:3306 on the db service unless an external desktop SQL client needs direct host access.

### Outbound Email & Loopback / REST API Failures
	Issue: Password resets or contact forms fail silently, or Tools > Site Health reports "The REST API encountered an error" / cURL timeout.

	Add a lightweight mail catcher container like Mailpit (axllent/mailpit) to capture local emails on port 8025, and ensure any custom WP_HOME / WP_SITEURL settings match your mapped host port cleanly.