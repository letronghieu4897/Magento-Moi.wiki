![CentOS](https://theta.vn/sites/theta.vn/files/user/LangPham/Centos-logo.png)
# Linux Server
### [Go Footer](#footer)
- **[1.Setup Server](#1-setup-server)**
*****

## 1. Setup Server
### [Go Header](#linux-server)
### 1. Boot firmware 

### 2. Virtual Machine

### 3. Network and Setup Tools
```php
1. $ **nmtui** 
	- active network
	- config ip 
	- watch Ethernet

2. install net-tools : to show ifconfig 

3. turn off sound 
	- modprobe -r pespkr
	- add blacklist pespkr into /etc/modprobe.d/blacklist.conf

4. On boot network 
	- Check Ethernet in nmtui

5. Use SSH to connect server : ssh <user-name>@<ip>

6. Install zsh : yum install zsh

7. install git : yum install git
```
### 4. Install nginx
```php
1. yum -y install epel-release
2. yum -y install nginx 
3. start nginx : systemctl start nginx
4. ON BOOT : systemctl enable nginx
```

### 5. Install php72
```php
In document

1. 

```
### 6. Install Magento 
```php
1. install composer : yum install composer 
2. install magento by composer 
3. set permission or change user for folder place to install source magento 
	- chown -R <user>.<group> <path_source>
4. Install missing extension for php
	- sudo yum install php-<extension>
	- sudo yum install php72-php-<extension>
	- Support 
		- yum search php-<extension>
```

### 7. Install Mysql 
```php
Link in document
1. Change validate for password
	- SHOW VARIABLES LIKE 'validate_password%'; [In mysql]
	- SET GLOBAL validate_pa...... = 0; [disbale]

2. Create account for database 
	- ALTER USER 'hieu'@'localhost' IDENTIFIED WITH mysql_native_password by '<password>';
	- GRANT ALL PRIVILEGES ON <'database'>.<'table'> TO 'hieu'@'localhost';

3. CREATE DATABASE <name_database>;
```

### 8. Config Ngix 
```php
1. as Document 

2. Set permission for folder /var/log/nginx to user 'hieu' 
```

### 9.Disable 
```php
1. SElinux : /var/selinux/config
	- change enforcing -> disable 
	- check : sestatus

2. Firewall : systemctl stop firewall 
``` 
### 10. Fix 403 
```php
- In nginx.conf.sample : INSERT <fastcgi_split_path_info ^(/update/index.php)(/.+)$;>

- In www.conf of nginx add upstream fastcgi_backend { server 127.0.0.1:9000;}

- In nginx.conf.sample [In root of source magento]
	- change fast_pass fastcgi_backend=
```

### 11. Fix Session 
```php
Exception #0 (Exception): Warning: SessionHandler::read(): open(/var/lib/php/session/sess_c1qi0gaoj25njvfbt92lee4ao6, O_RDWR) failed: No such file or directory (2) in /var/www/magento2/vendor/magento/framework/Session/SaveHandler/Native.php on line 22

-  session.save_path = "/var/lib/php/session" [In php.ini]


-  'session' => [
        'save' => 'files',
        'save_path' => '/var/lib/php/session',
    ],
[In app/etc/env.php]
```

# Footer
### [Go Header](#linux-server)