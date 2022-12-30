
```
yum install -y epel-release yum-utils unzip curl wget bash-completion policycoreutils-python-utils mlocate bzip2
```


```
yum update -y
```

```
vim /etc/httpd/conf.d/nextcloud.conf
```

```
<VirtualHost *:80>
  DocumentRoot /var/www/html/nextcloud/
  ServerName  your.server.com

  <Directory /var/www/html/nextcloud/>
    Require all granted
    AllowOverride All
    Options FollowSymLinks MultiViews

    <IfModule mod_dav.c>
      Dav off
    </IfModule>

  </Directory>
</VirtualHost>
```


```
systemctl enable httpd.service
```

```
systemctl start httpd.service
```




```
yum install https://rpms.remirepo.net/enterprise/remi-release-8.rpm
```


```
yum install yum-utils
```

```
yum module reset php
```

```
yum module install php:remi-7.4
```


```
yum update -y
```

```
yum install -y php php-gd php-mbstring php-intl php-pecl-apcu php-mysqlnd php-opcache php-json php-zip
```

```
yum install -y mariadb mariadb-server
```

```
systemctl enable mariadb.service
```

```
systemctl start mariadb.service
```

```
mysql_secure_installation
```


```

```


```

```


```

```


```

```


```

```


```

```

