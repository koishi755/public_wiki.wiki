# Nginx
## インストール

　yum-utilsをインストール
```
yum install yum-utils
```
<br>

　リポジトリの追加
```
vim /etc/yum.repos.d/nginx.repo
```
<br>
　
以下のように設定します。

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

<br>

　Nginxが検索できるか確認

```
yum info nginx
```
<br>

　Nginxのインストール
```
yum install nginx
```

<br>

Nginxの起動等
```
systemctl enable nginx
systemctl start nginx
systemctl status nginx
```
<br>

## firewalld

```
firewall-cmd --add-service=http --zone=public --permanent
firewall-cmd --add-service=https --zone=public --permanent
systemctl restart firewalld.service
```
<br>


# PHP

## インストール

PHPがインストールされているか確認
```
rpm -qa | grep php
```

<br>

epelリポジトリの追加
```
yum -y install epel-release
```

remiリポジトリの追加
```
yum -y install http://rpms.famillecollet.com/enterprise/remi-release-7.rpm
```

PHPのインストール
```
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php81 php-fpm php-mysql php-mbstring php-pear php-gd
```

<br>

## 設定ファイルの変更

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

以下のリンクを参照<br>
[php.ini](https://github.com/koishi755/public_wiki/blob/main/wordpress/php.ini)


```
vim /etc/php-fpm.d/www.conf
```


```
; RPM: apache Choosed to be able to access some dir as httpd
**user = nginx**
; RPM: Keep a group allowed to write in log dir.
group = nginx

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
listen = /run/php-fpm/www.sock


;listen.owner = nobody
;listen.group = nobody
;listen.mode = 0660
listen.owner = nginx
listen.group = nginx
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
    root   /var/www/php;
    index  index.html index.php;

    location ~ \.php$ {
        fastcgi_pass    unix:/run/php-fpm/www.sock;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root/$fastcgi_script_name;
        include        fastcgi_params;
    }
}
```

```
cd /var/www
chmod 755 -R php/
```


```
cd /var/www
```
```
curl -O https://ja.wordpress.org/latest-ja.tar.gz
```
```
tar -xzvf latest-ja.tar.gz
```
```
chown -R nginx:nginx /var/www/wordpress
mv /etc/nginx/conf.d/php.conf /etc/nginx/conf.d/php.conf_bk
```
```
vim /etc/nginx/conf.d/wordpress.conf
```

```
http://172.16.0.16/wp-admin
```


```
CREATE DATABASE wordpress;
```
```
CREATE USER wordpress_root IDENTIFIED BY 'Test123-';
```

```
GRANT ALL ON wordpress.* TO 'wordpress_root'@'%';
```

```
ALTER USER 'wordpress_root'@'%' IDENTIFIED WITH mysql_native_password BY 'Test123-';
```




