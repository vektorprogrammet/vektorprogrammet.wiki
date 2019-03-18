# Deploy instructions (Ubuntu, NGINX, PHP, MySQL)

### Prerequisites
Ubuntu 16.04 with NGINX, MySQL and Node

### Install stuff

#### Update package manager
```bash
sudo apt update
sudo apt upgrade
```

#### Install dependencies and php extensions
```bash
curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt install -y php7.2-gd php7.2-mbstring php7.2-dom php7.2-fpm php7.2-cli php7.2-curl acl git nodejs build-essential
```

#### Install and configure MySQL server and client
```bash
sudo apt install -y mysql-server mysql-server
```
Edit the file /etc/mysql/my.conf and add the following lines at the bottom
```
[client]
default-character-set = utf8mb4

[mysql]
default-character-set = utf8mb4

[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
```
### Create database user and database
We now enter the MySQL shell as root. By default the password for root is empty string so run the following command followed by an enter:
```
mysql -u root -p
```
Inside the shell that appears, type the following commands to create a MySQL user:
```
mysql> create user 'vektorprogrammet'@'%' IDENTIFIED BY 'password';
mysql> create database vektorprogrammet;
mysql> use vektorprogrammet;
mysql> grant all privileges on vektorprogrammet.* to 'vektorprogrammet'@'%' with grant option;
```

#### Old steps:
Follow Step 2 from https://www.digitalocean.com/community/tutorials/how-to-deploy-a-symfony-application-to-production-on-ubuntu-14-04

### Clone the git repository
`git clone https://github.com/vektorprogrammet/vektorprogrammet.git /var/www/vektorprogrammet`

### Set Folder Permissions
#### First make sure all folders exists:
```
cd /var/www/vektorprogrammet
mkdir signatures app/cache app/logs www/images
```

#### Give the webserver read, write and execute permissions:

```
cd /var/www/vektorprogrammet
sudo setfacl -R -m u:www-data:rwX app/cache app/logs www/images www/media signatures
sudo setfacl -dR -m u:www-data:rwX app/cache app/logs www/images www/media signatures
```

### Setting Up the Application
#### 1. Make sure a new (empty) database table has been created

#### 2. Set environment to production
`export SYMFONY_ENV=prod`

#### 3. Go to project directory
`cd /var/www/vektorprogrammet`

#### 4. Install project dependencies and configure database and mail server
`SYMFONY_ENV=prod php composer.phar install --no-dev --optimize-autoloader`

(If composer times out increase the timeout duration: `export COMPOSER_PROCESS_TIMEOUT=3600`)

#### 5. Create the database schema
`php app/console doctrine:schema:create --env=prod`

#### 6. Install node dependencies
`npm install`

#### 7. Build static files
`npm run build:prod`

#### 8. Clear cache
`php app/console cache:clear --env=prod --no-debug`

### Setting Up the Web Server

Follow Step 6 from (but change all php5 stuff with php7) https://www.digitalocean.com/community/tutorials/how-to-deploy-a-symfony-application-to-production-on-ubuntu-14-04#step-6-—-setting-up-the-web-server

Nginx config: [Nginx-config](https://github.com/vektorprogrammet/vektorprogrammet/wiki/Nginx-Config)

Restart webserver: `sudo service nginx restart`

### Done
The website should now be running.

### Problems?
See http://symfony.com/doc/current/deployment/tools.html

and https://www.digitalocean.com/community/tutorials/how-to-deploy-a-symfony-application-to-production-on-ubuntu-14-04

for more info
