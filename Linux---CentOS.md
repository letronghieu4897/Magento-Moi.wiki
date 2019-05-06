![CentOS](https://theta.vn/sites/theta.vn/files/user/LangPham/Centos-logo.png)
# Linux Server
### [Go Footer](#footer)

- **[1.Setup Server](#1-setup-server)**
	- **[1.Boot firmware](#1-boot-firmware)**
	- **[2.Virtual Machine](#2-virtual-machine)**
	- **[3.Network and Setup Tools](#3-network-and-setup-tools)**
	- **[4.Install nginx](#4-install-nginx)**
	- **[5.Install php72](#5-install-php72)**
	- **[6.Install Magento](#6-install-magento)**
	- **[7.Install Mysql](#7-install-mysql)**
	- **[8.Config Ngix](#8-config-ngix)**
	- **[9.Disable](#9-disable)**
	- **[10.Fix 403](#10-fix-403)**
	- **[11.Fix Session](#11-fix-session)**
	- **[12.Install Sample Data](#12-install-sample-data)**
	- **[13.Magento access key](#13-magento-access-key)**
	- **[14.Code](#14-code)**
	- **[15.Error](#15-error-invalid-security-or-form-key-please-refresh-the-page)** 
	- **[16.Install Samba](#16-install-samba)**
	- **[17.Base Url](#17-base-url)**


- **[2.Permission](#2-permission)**
*****

## 1. Setup Server
### [Go Header](#linux-server)
### 1. Boot firmware 
- Legacy BIOS (Basic Input Output System)
	- System software 
	- Check hardwares before power on 
	- Support only MBR

- UEFI (Unified Extensible Firmware Inter)
	- Be used to connect software and OS
	- Similar Legacy BIOS 
	- Faster than Legacy BIOS
	- Support 
		- MBR : old (Master Boot Record)
		- GDT : new (GUID Partition Table)

- MBR and GDT can be convert each others but BIOS and UEFI is not.
### 2. Virtual Machine
- CD/DVD 
	- Bus type : Transport between hardware of computer to other computer
		- SCSI : small computer system interface 
		- IDE
		- SATA
	- That are card interface is used to connect hardware.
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

$ sudo vim /etc/nginx/conf.d/<name>.conf

	INSERT
<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
 upstream fastcgi_backend {
     server  127.0.0.1:9000;
 }

 server {

     listen 80;
     server_name <www.caomoi.local>;
     set $MAGE_ROOT /usr/share/nginx/html/<caomoi>;
     include /usr/share/nginx/html/<caomoi>/nginx.conf.sample;
 }
<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
```

### 5. Install php72
```php
PREREQUISITES=============================================================

1. yum update

2. yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

3. yum install yum-utils

4. yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

5. yum-config-manager --enable remi-php72

INSTALL PHP72=============================================================

1. yum install php72 php72-php-fpm php72-php-mysqlnd php72-php-opcache php72-php-xml php72-php-xmlrpc php72-php-gd php72-php-mbstring php72-php-json

2. php72 -v

3. /etc/opt/remi/php72/php.ini : Check file.

4. open /etc/opt/remi/php72/php.ini
	- Uncomment the cgi.fix_pathinfo line and change the value to 0.
	- memory_limit = 2G
 	- max_execution_time = 1800
 	- zlib.output_compression = On
	- session.save_path = "/var/lib/php/session"

5. open /etc/opt/remi/php72/php-fpm.d/www.conf
	-  user = nginx
 	- group = nginx
 	- listen = /run/php-fpm/php-fpm.sock
	- listen.owner = nginx
 	- listen.group = nginx
	- listen.mode = 0660
	- env[HOSTNAME] = $HOSTNAME
 	- env[PATH] = /usr/local/bin:/usr/bin:/bin
 	- env[TMP] = /tmp
 	- env[TMPDIR] = /tmp
 	- env[TEMP] = /tmp

6. 
	- mkdir -p /var/lib/php/session/
	- chown -R nginx:nginx /var/lib/php/

7. 
	- mkdir -p /run/php-fpm/
	- chown -R nginx:nginx /run/php-fpm/

8. 
	- systemctl start php-fpm
	- systemctl enable php-fpm

AFTER INSTALL=============================================================

1. Install missing extension 
	- $ sudo yum search php-<extension>
	- $ sudo yum install php-<extension>
Or	- $ sudo yum install php72-php-<extension>


2. Some extension you need on Magento 2.3

	- $ sudo yum install php72-php-bcmath
	- $ sudo yum install php72-php-intl
	- $ sudo yum install php72-php-zip

3. Set permission

	- $ sudo chown -R hieu.hieu /var/opt/remi/php72/lib/php
```
### 6. Install Magento 
```php
1. install composer : $ yum install composer 

2. $ composer create-project --repository=https://repo.magento.com/ magento/project-community-edition </usr/share/nginx/html>
3. set permission or change user for folder place to install source magento 
	- $ chown -R <user>.<group> <path_source>
4. Install missing extension for php
	- $ sudo yum install php-<extension>
	- $ sudo yum install php72-php-<extension>
	- Support 
		- $ yum search php-<extension>
```

### [7. Install Mysql](https://www.tecmint.com/install-latest-mysql-on-rhel-centos-and-fedora/)
```bash
- $ wget http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm

- $ yum -y localinstall mysql57-community-release-el7-7.noarch.rpm
	IF your server is having other mysql community cause conflic. 
	RUN 
	$ yum list installed | grep mysql 	: TO show list <name>, remove all list.

	$ sudo yum remove <name>

- $ yum -y install mysql-community-server 

- $ service mysqld start

- $ mysql --version

- $ grep 'temporary password' /var/log/mysqld.log 		: Check password default of Root

- $ mysql -u root -p 				: Login into mysql by Root password got above.

- mysql> SHOW VARIABLES LIKE 'validate_password%';	

- mysql> SET GLOBAL <name column>= <value> 	: Change value you want apply. 

	EXAMPLE 
	+--------------------------------------+--------+
	| Variable_name                        | Value  |
	+--------------------------------------+--------+
	| validate_password_check_user_name    | OFF    |
	| validate_password_dictionary_file    |        |
	| validate_password_length             | 8      |
	| validate_password_mixed_case_count   | 1      |
	| validate_password_number_count       | 1      |
	| validate_password_policy             | MEDIUM |
	| validate_password_special_char_count | 1      |
	+--------------------------------------+--------+

	mysql> SET GLOBAL validate_password_length = 4;
	mysql> SET GLOBAL validate_password_special_char_count = 0;
	mysql> SET GLOBAL validate_password_policy = 0;
	mysql > ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass'; (Change default password of Root) 

- $ mysql_secure_installation 	: Change password of Root default.

- $ mysql -u root -p 
	<password>

- mysql> CREATE USER '<USER>'@'localhost' IDENTIFIED BY 'password';

- mysql> CREATE DATABASE <name>; (Not qoute)

- mysql> GRANT ALL PRIVILEGES ON <database>.<table> TO '<USER>'@'localhost';
	 GRANT ALL PRIVILEGES ON hieu.* TO '<USER>'@'localhost';

- mysql> exit;

- DUMP DATABASE YOU NEED AND PASTE FILE INTO SERVER.
	Go to folder contain file .sql you dumpped

- IF you DUMP on server 
- $ mysqldump -u username -p database_name > data-dump.sql
	EXAMPLE
	$ mysqldump -u hieu -p hieu > Magento_CE_2_Hieu_Training.sql 

- AND IMPORT
- $ mysql -u username -p new_database < data-dump.sql
	EXAMPLE
	$ mysql -u hieu -p hieu < Magento_CE_2_Hieu_Training.sql

DONE
====================================================================================================
```

### 8. Config Ngix 
```php
1. as Document 

2. Set permission for folder /var/log/nginx to user 'hieu' 
```

### 9. Disable 
```php
1. SElinux : /etc/selinux/config
	- change enforcing -> disable 
	- check : sestatus

2. Firewall : systemctl stop firewall 
``` 
### 10. Fix 403 
```php
- In nginx.conf.sample :  (Navigation, side-menu ...) access denied
	INSERT  
		fastcgi_split_path_info ^(/update/index.php)(/.+)$;
			Or
		fastcgi_split_path_info ^(.+?\.php)(/.*)$;

- In www.conf of nginx add upstream fastcgi_backend { server 127.0.0.1:9000;}

- In nginx.conf.sample [In root of source magento]
	- change fast_pass fastcgi_backend=

- $ sudo chmod -R 755 /usr/share/nginx/html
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
### 12. Install Sample Data 
```bash
$ php72 <your Magento install dir>/bin/magento sampledata:deploy
```
### 13. Magento access key
```php
Username : 1679529cc737a958c2152053c5c66532 
Password : bd0805bdf13e4dabc2d595f23fb800d8
```
### 14. Code 
```php 
$PATH : /etc/nginx/conf.d/<caomoi>.conf

upstream fastcgi_backend {
    # socket
    # server unix:/var/run/php5-fpm.sock;
    # server   unix:/var/run/php/php7.0-fpm.sock;
    # use tcp connection
    server  127.0.0.1:9000;
}
server {

     listen 80;
     server_name caomoi.local www.caomoi.local;
     set $MAGE_ROOT /usr/share/nginx/html/caomoi;
     include /usr/share/nginx/html/caomoi/nginx.conf.sample;
 }    
```

```php
nginx.conf.sample

location ~ ^/setup/index.php {
        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        fastcgi_pass   127.0.0.1:9000;

        fastcgi_param  PHP_FLAG  "session.auto_start=off \n suhosin.session.cryptua=off";
        fastcgi_param  PHP_VALUE "memory_limit=756M \n max_execution_time=600";
        fastcgi_read_timeout 600s;
        fastcgi_connect_timeout 600s;

        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }

```

### 15. Error : Invalid security or form key. Please refresh the page.
```php
$ sudo vim /etc/opt/remi/php72/php.ini

INSERT max_input_vars = 5000
```

### 16. Install Samba
```php
$ yum install samba samba-client samba-common

$ groupadd smbgrp

$ usermod hieu -aG smbgrp

$ smbpasswd -a hieu

$ mkdir -p /srv/samba/secure
$ chmod -R 0770 /srv/samba/secure
$ chown -R root:smbgrp /srv/samba/secure
$ chcon -t samba_share_t /srv/samba/secure

$ vim etc/samba/smb.conf

	INSERT 
<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
[Secure]
	comment = Secure File Server Share
	path =  /usr/share/nginx/html 			 : FOLDER SHARE ON SERVER
	valid users = @smbgrp
	guest ok = no
	writable = yes
	browsable = yes
<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>

$ testparm

$ systemctl restart smb.service
$ systemctl restart nmb.service

$ systemctl enable smb.service
$ systemctl enable nmb.service
```

## 17. Base Url
```php
- $ php bin/magento setup:store-config:set --base-url="http://localhost:8080/"

- $ php bin/magento setup:store-config:set --base-url-secure="https://localhost:8080/"

- $ php bin/magento cache:flush

```

## 2. Permission
### 1. Read permission 

```php
-rw-r--r-- : - rw- r-- r-- 

-	: type file 
rw- : user
r-- : group
r-e : other

r : 4 
w : 2
e : 1
- : 0
```

### 2. Command line set permission
```php
$ chmod -R 755 ./  
[755 is 
user  	: 7		= 	4 + 2 + 1 	= rwe
group 	: 5		= 	4 + 1		= r-e
other 	: 5		=	4 + 1		= r-e
```




# Footer
### [Go Header](#linux-server)