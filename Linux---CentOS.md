![CentOS](https://theta.vn/sites/theta.vn/files/user/LangPham/Centos-logo.png)
# Linux Server
### [Go Footer](#footer)
- **[1.Change user](#1-change-user)**
- **[2.Multiple site](#2-multiple-site)**
- **[3.Command support](#3-command-support)**
- **[4.Patch Security Upgrade Version](#4-patch-security-upgrade-version)**
- **[5.Multiple PHP version](#5-multiple-php-version)**
- **[6.Upgrade Magento Version](#6-upgrade-magento-version)**
- **[7.Setup Server Staging](#7-setup-server-staging)**
- **[8.Upgrade php7 for magento 1](#8-upgrade-php7-for-magento-1)**
- **[9.Deploy on server](#9-deploy-on-server)**
- **[10.Base URL](#10-base-url)**
- **[11.Build site on other server (Holteindustri)](#11-build-site-on-other-server)**
***

## **1**. Change user 
### [Go Header](#linux-server)
* **chown -R [username].[groupname] /[path]** : chown -R hieunetpower.hieunetpower /var/www/

* Mode to nginx user : **su -s /bin/bash nginx**
## **2**. Multiple site 
### [Go Header](#linux-server)
* create file in : **/etc/nginx/sites-enabled/[name].conf**
```conf
server {
     listen 80;
     server_name  scanholm.local www.scanholm.local;

     set $MAGE_ROOT /var/www/scanholm; [path of source]
     set $MAGE_MODE developer;
     set $MAGE_RUN_TYPE website;
     include /var/www/scanholm/nginx.conf.sample;
}
```
* **setup env.php** : app/code/etc
```php
Copy from env.php.local 
```
 * **setup upgrade**
 * **enable cache**
* **setup config.php** : app/code/etc
```php
Copy from config.php.sample
```
## **3**. Command support 
### [Go Header](#linux-server)
 ```bash
 1. Find in folder
$ grep -rn "Word_to_need_find" [Folder]/
 ```
 
## **4**. Patch Security Upgrade Version
### [Go Header](#linux-server)
 ```txt
 . _______________________________________________________________________
├── app
|    ├── etc
│    │ 	  ├── local.xml ---------------	[Create new file]	
│    │ 	  └── local.xml.staging -------	[Copy and Paste to local.xml]	
|    └── Mage.php ---------------------	[Check version patch security]
├── var
|    └── cache ------------------------ [Clean cache]
._________________________________________________________________________
 
 1. Download newest version patch security

 2. app > etc > local.xml.staging [Copy]

 3. [Paste] Create new file local.xml in etc.

 4. Check version of Patch Security : Go to file Mage.php 

 5. Copy file patch downloaded to root of source.

 6. Run sh [file].sh

 7. Delete folder cache : Clear cache

 8. Testing Code : Show diff 

 9. Testing Page : Order, Payment, Login, ...

 ```
 ```php
 Mage.php 
 
 PATCH IN HERE : 1901--
 public static function getVersionInfo()
    {
        return array(
            'major'     => '1',
            'minor'     => '9',
            'revision'  => '0',
            'patch'     => '1',
            'stability' => '',
            'number'    => '',
        );
    }
 ```

## **5**. Multiple PHP version
### [Go Header](#linux-server)
```php
1. Download composer.phar : https://getcomposer.org/composer.phar

2. php72 composer.phar install = composer install (In single php version) **[composer = php composer.phar]**

3. Run php  
	- php72 setup upgrade (On php 7.2) ; php setup:upgrade (On php 7.0)
	- php72 setup:di:compile 
	...
```

## **6**. Upgrade Magento Version
### [Go Header](#linux-server)

## [Link Download](https://magento.com/tech-resources/download)
```php
1. Clone file **local.xml** similar Upgrade Patch Security.

2. Go to Admin site saving Theme to load css. : system/configuration/theme

3. Download Magento version that you want to upgrade.

4. Copy all folder downloaded above Paste into Source. 

5. Check code.

6. Change email sender on : 
	- system/configuration/Store email addresses 
	- system/configuration/general/contact

7. Change email in SMTP pro : netpowerdev@gmail.com - webPower2010

8. Go to : system/Configuration/Payment methods/Klarna 
	- Eid : 3568
	- Shared secret : Bg7YmXRmAHkxzd8
	- Server : Testdrive
 
9. Go to system > configuration > google API : Create google API and add key

10. Test on site.

11. If login -> redirect to login page [Duplicate cookie problem]
	- System > Configuration -> Cookie -> Cookie Domain : Add subdomain
	EXAMPLE : makestyle.no.staging.netpower.cloud
	- Clear cookies and Login -> OK

12. If block doesn't exist on page. 
	- Check permission : system > permission > block
	- Check page : CMS > page 
```
# [LINK CREATE CAPTCHA](https://www.google.com/recaptcha/admin#list)
# [LINK FIX LOGIN ISSUE](https://www.sitepoint.com/fix-magento-login-issues-cookies-sessions/)
# [LINK CONFIG SMTP](https://thachpham.com/wordpress/wordpress-tutorials/smtp-gmail-wordpress.html)

## **7**. Setup Server Staging
### [Go Header](#linux-server)
```php
EXAMPLE : Bridgestone

1. Create source folder : /var/www/html/bridgestone/public_html
 
2. cd /var/www/html/bridgestone git clone ... public_html 

3. Create Database 
	* mysql -u netpower -p
	* CREATE DATABASE bridgestone; 

4. Export database on http://sql.vn-php.netpower.lan to file SQL

5. Use WinSCP to connect to server and copy file SQL to this place 
[Or we can use (6. Get file from server to local) in section 8.Upgrade php version]


6. Import sql 
	* mysql -u netpower -p 'bridgestone' < 'file_database'.sql

7. Go to root folder : php composer.phar install

8. If composer fail : Remove composer.lock and then php composer.phar install

9. vim /etc/nginx/site_enabled/bridgestone.conf 

10. php bin/magento module:enable --all

11. php bin/magento setup:upgrade

12. php bin/magento deploy:mode:set developer

13. php bin/magento setup:store-config:set --base-url ='http://bridgestone.staging.netpower.cloud/'

14. change fastcgi_pass : 127.0.0.1:9002 [nginx.conf] on root folder

15. change include in /etc/nginx/site-enabled/bridgestone.conf : nginx.conf.example -> nginx.conf [else don't change]

16. Restart nginx : systemctl restart nginx

17. Copy folder media in /pub/media from local -> to server

```

```conf
bridgestone.conf 

server {
     listen 80;
     server_name <domain>;
 
     access_log  /var/www/html/bridgestone/logs/access.log;
     error_log   /var/www/html/bridgestone/logs/error.log  error;
 
     set $MAGE_ROOT /var/www/html/bridgestone/public_html;
     include /var/www/html/bridgestone/public_html/nginx.conf;
}
```

## 8. Upgrade php7 for magento 1 
### [Go Header](#linux-server)

[SCP](http://www.hypexr.org/linux_scp_help.php)
```php
FLOW NGINX : Example for makestyle [1, 2, 3]

1. /etc/nginx/site-enabled/makestyle.conf 

2. <MAGE_ROOT>/public_html/nginx.sample.conf

3. /etc/php/7.2/fpm/pool.d/www.conf

SETUP SITE : 

4. Connect to server with host, user and password get in LastPast Extention.

5. After connect, We dump Database. 

6. Go to local site get file sql dumped from server.

7. Create Database and import file sql above.

8. Go to /app/etc/ cp local.xml.<environment> local.xml

9. Change url in database. Table core_config_table
```
### 1. /etc/nginx/site-enabled/makestyle.conf 
```conf 
makestyle.conf 

server {

     listen 80;

     server_name makestyle.no.staging.netpower.cloud;


     access_log  /var/www/html/makestyle/logs/access.log;
     error_log   /var/www/html/makestyle/logs/error.log  error;

     set $MAGE_ROOT /var/www/html/makestyle/public_html;
     root /var/www/html/makestyle/public_html;
     include /var/www/html/makestyle/public_html/nginx.conf.sample;

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/lillemaja.no.staging.netpower.cloud/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/lillemaja.no.staging.netpower.cloud/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
```

```conf
Then,     include /var/www/html/makestyle/public_html/nginx.conf.sample;
```
### 2. <MAGE_ROOT>/public_html/nginx.sample.conf
```conf
location / {
        index index.html index.php; ## Allow a static html file to be shown first
        try_files $uri $uri/ @handler; ## If missing pass the URI to Magento's front handler
        expires 30d; ## Assume all files are cachable
    }

    ## These locations would be hidden by .htaccess normally
    location ^~ /app/                { deny all; }
    location ^~ /includes/           { deny all; }
    location ^~ /lib/                { deny all; }
    location ^~ /media/downloadable/ { deny all; }
    location ^~ /pkginfo/            { deny all; }
    location ^~ /report/config.xml   { deny all; }
    location ^~ /var/                { deny all; }

    location /var/export/ { ## Allow admins only to view export folder
        auth_basic           "Restricted"; ## Message shown in login window
        auth_basic_user_file htpasswd; ## See /etc/nginx/htpassword
        autoindex            on;
    }

    location  /. { ## Disable .htaccess and other hidden files
        return 404;
    }

    location @handler { ## Magento uses a common front handler
        rewrite / /index.php;
    }

    location ~ .php/ { ## Forward paths like /js/index.php/x.js to relevant handler
        rewrite ^(.*.php)/ $1 last;
    }

    location ~ .php$ { ## Execute PHP scripts
        if (!-e $request_filename) { rewrite / /index.php last; } ## Catch 404s that try_files miss
        expires        off; ## Do not cache dynamic content

        fastcgi_pass   127.0.0.1:9002;

        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;

#        fastcgi_param  MAGE_RUN_CODE default; ## Store code is defined in administration > Configuration > Manage Stores

#        fastcgi_param  MAGE_RUN_TYPE store;

        fastcgi_read_timeout 300;

        include        fastcgi_params; ## See /etc/nginx/fastcgi_params
    }

```
```txt
nginx.conf.sample : To config nginx variable environment for Magento
```
### 3. /etc/php/7.2/fpm/pool.d/www.conf
```conf
...
...
; The address on which to accept FastCGI requests.
; Valid syntaxes are:
;   'ip.add.re.ss:port'    - to listen on a TCP socket to a specific IPv4 address on
;                            a specific port;
;   '[ip:6:addr:ess]:port' - to listen on a TCP socket to a specific IPv6 address on
;                            a specific port;
;   'port'                 - to listen on a TCP socket to all addresses
;                            (IPv6 and IPv4-mapped) on a specific port;
;   '/path/to/unix/socket' - to listen on a unix socket.
; Note: This value is mandatory.
;listen = /run/php/php7.2-fpm.sock
listen = 127.0.0.1:9002
...
...
```
```txt
TO CHECK PORT LISTEN OF PHP 7.2
```

### 4. Connect to server with host, user and password get in LastPass Extention.

### 5. Dump Database 
```php
1. Go to folder private

2. $ History | grep "mysqldump"  	: To check history with command dump database

3. Put Name is name_yyyy_mm_dd.sql  : $ mysqldump -u makestylepro -p makestylepro > makestylepro_2019_01_04.sql [Get information of database in LastPass extension].
```

### 6. Get file from server to local
```bash
$ scp <your_username>@<removehost.com> : <path/file.sql> <folder container>

$ scp netpower@45.255.....:/var/www/file.sql ./
```

### 7. Create Database and import file sql above
```bash
1. $ mysql -u <username> -p 

2. $ SHOW DATABASES;

3. $ CREATE DATABASE <name>;

4. $ mysql -u <username> -p <new_database> < <data-dump>.sql
```

### 8. Go to /app/etc/ cp local.xml.<environment> local.xml (MAGENTO 1) || app/etc/env.php
```txt
MAGENTO 1
fix connection information
host
username
password
database
base url 
admin = desktop
```

### 9. Change url in database. Table core_config_table
### [Go Header](#linux-server)
```txt
WAY 1 : 
- Use HeidiSQL to change url in core_config_table 

WAY 2 : 
- Command line 
	$ mysql -u netpower -p
	$ use <database name>;
	$ use <table name>;
	$ select * from core_config_table where %base_url% limit 5; [NOT EXACTLY]
	$ update url.



- Clear Cache : rm -rf var/cache/*
```

## 9. Deploy on server
### [Go Header](#linux-server)
```bash
$ php bin/magento maintenance:enable --ip= <server-ip>
$ git pull origin master
  
$ php bin/magento setup:upgrade
$ php bin/magento setup:di:compile
$ php bin/magento setup:static-content:deploy nb_NO en_US
 
$ php bin/flushFpm [I haven't use it yet]
 
$ php bin/magento maintenance:disable
```

```txt
- We can create deploy.sh and add codes above inside it. 

- And then run : sh deploy.sh
```

## 10. Base URL
### [Go Header](#linux-server)
```bash 
$ php bin/magento setup:store-config:set --base-url="http://localhost:8080/"

$ php bin/magento setup:store-config:set --base-url-secure="https://localhost:8080/"

$ php bin/magento cache:flush
```

## 11. Build site on other server
### [Go Header](#linux-server)
```php
1. Dump database from staging (or Production)
2. Import database into new server
3. Download media folder (in /pub/media)
4. Import into new server
5. 
6.
7.
8.
```
### 1. Dump database from staging (or Production) 
```bash 
$ mysqldump -u [user_name_database] -p [database_name] > ProjectName_yyyy_mm_dd.sql

Go to new server
GET file from other server.
$ scp [user_name]@[host_name]:[path/to/file/ProjectName_yyyy_mm_dd.sql] [path/to/folder/you/want/to/save]

OR

use WinSCP to get file and push file.
```
### 2. Import database into new server
```bash
IN NEW SERVER
$ mysql -u [user_name_database] -p [database_name] < ProjectName_yyyy_mm_dd.sql
```

### 3. Download media folder (in /pub/media)
```bash 
Open WinSCP to Connect to Staging (or Production) to
GET media.
- Go to /Project_Name/pub/media : Download this folder
```

### 4. Import into new server
```txt
- Copy folder into /pub/media on server
```


# Footer
### [Go Header](#linux-server)