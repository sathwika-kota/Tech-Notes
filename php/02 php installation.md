```
sudo pacman -S apache php php-apache
```

```
sudo nano /etc/httpd/conf/httpd.conf
```

```
ServerName localhost
```
set this at the top 

---

```
#LoadModule mpm_event_module modules/mod_mpm_event.so
```
comment the above line
```
LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
```
enabled the above
```
LoadModule php_module modules/libphp.so
Include conf/extra/php_module.conf
```
add these
```
ls /usr/lib/httpd/modules/ | grep php
```
conforming this whether the system is  `libphp.so`

---

```
sudo apachectl configtest
```
test the above
```
Syntax OK
```

---
---

enabling & starting must be remembered!! and 
if u install something search them like this :
```
arch wiki apache  
arch wiki php  
arch wiki mariadb
```

Every command has manual pages , so these can be used 
```
man systemctl
man httpd
man pacman
```

```
command --help
```

```
systemctl --help
```

---
---

### Start and enable apache
```
sudo systemctl start httpd
sudo systemctl enable httpd
```
### Test php
```
sudo nano /srv/http/test.php
```

```
<?php phpinfo(); ?>
```

```
http://localhost/test.php
```

---

### If something fails how to debug
#### If Apache fails to start:
```
sudo apachectl configtest
```
#### If module error appears:
```
ls /usr/lib/httpd/modules/ | grep php
```

#### If unsure what package installed:
```
pacman -Ql php-apache
```

---
#### run this in oss code
run this in the terminal (oss code)
```
php -S localhost:8000
```

then this in  the web browser
```
http://localhost:8000
```
