![windows](https://media.wired.com/photos/5954960ebe605811a2fdd741/master/pass/windows_10-3840x2160.jpg)
# Windows 
- **1**. XAMPP
***
## 1.XAMPP
```php
Change in : xampp > apache > conf > extra > httpd-vhosts.conf
```
```conf
<VirtualHost *:88>
    ##ServerAdmin webmaster@dummy-host2.example.com
    DocumentRoot "C:/xampp/htdocs/netpower/magento/Magento_CE_1_9_Salgvest"
    ServerName salgvest.local
    ##ErrorLog "logs/netpower/magento/Magento_CE_1_9_Salgvest-error.log"
    ##CustomLog "logs/netpower/magento/Magento_CE_1_9_Salgvest-access.log" common
</VirtualHost>
```
```php
Change in : xampp > apache > conf > httpd.conf : chang port to 88
```