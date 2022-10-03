```
yum install yum-utils
```

```
vim /etc/yum.repos.d/nginx.repo
```

```
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true

[nginx-mainline]
name=nginx mainline repo
baseurl=http://nginx.org/packages/mainline/centos/$releasever/$basearch/
gpgcheck=1
enabled=0
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
```

```
yum info nginx
```


```
yum install nginx
```

```
systemctl start nginx
systemctl enable nginx
systemctl status nginx
```

```
firewall-cmd --add-service=http --zone=public --permanent
firewall-cmd --add-service=https --zone=public --permanent
systemctl restart firewalld.service
```

```
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php81 php-fpm php-mysql php-mbstring php-pear php-gd
```

date.timezone = Asia/Tokyoを変更

```
vim /etc/php.ini
```
```
[Date]
; Defines the default timezone used by the date functions
; http://php.net/date.timezone
;date.timezone =
date.timezone = Asia/Tokyo
```


```
vim /etc/php-fpm.d/www.conf
```


```
; RPM: apache Choosed to be able to access some dir as httpd
user = nginx
; RPM: Keep a group allowed to write in log dir.
group = nginx
```

```
chown nginx /var/log/php-fpm/
```

```
systemctl start php-fpm
systemctl enable php-fpm
```

```
mkdir /var/www/php
```
```
vim /etc/nginx/conf.d/php.conf
```
```
server {
    listen       80;
    server_name  web;
    root   /var/www/php;
    index  index.html index.htm index.php;

    location ~ \.php$ {
        try_files      $uri =404;
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
}
```

```
cd /var/www
chmod 755 -R php/
```

