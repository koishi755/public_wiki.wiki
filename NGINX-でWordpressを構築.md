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

<br>


以下のリンクを参照<br>
[php.ini](https://github.com/koishi755/public_wiki/blob/main/wordpress/php.ini)


```
vim /etc/php-fpm.d/www.conf
```

以下は変更箇所<br>

```
user = nginx
group = nginx
listen = /run/php-fpm/www.sock
listen.owner = nginx
listen.group = nginx
```

<br>

詳細は以下を確認してください。<br>
[www.conf](https://github.com/koishi755/public_wiki/blob/main/wordpress/www.conf)

## php-fpmの起動

php-fpm所有者変更
```
chown nginx /var/log/php-fpm/
```

<br>

php-fpmの起動
```
systemctl start php-fpm
systemctl enable php-fpm
```

<br>

## PHPのテスト

テスト用ディレクトリ作成
```
mkdir /var/www/php
```

<br>

　NginxにPHPの設定ファイルを作成
```
vim /etc/nginx/conf.d/php.conf
```
<br>

　以下のように記載します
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

<br>

　PHPテスト用のプログラム作成
```
vim /var/www/php/index.php
```

```
<!DOCTYPE html>
<html lang="ja">
  <head>
    <title>htmlテストページ</title>
  </head>

  <body>
    ここはHTMLで書いた文です。
    <?php

        echo('ここはPHPで書いた文です。')

    ?>
  </body>
</html>
```


　PHP用のディレクトリの権限変更

```
cd /var/www
chmod 755 -R php/
```

<br>

 PHP用のディレクトリの所有者変更
```
chown -R nginx:nginx www/
```

<br>

　SElinuxを無効化
```
setenforce 0
```

<br>

# Wordpress

## インストール

　作業ディレクトリに移動
```
cd /var/www
```

<br>

　ワードプレスをダウンロード
```
curl -O https://ja.wordpress.org/latest-ja.tar.gz
```

<br>

　ダウンロードしたファイルを解凍
```
tar -xzvf latest-ja.tar.gz
```

## 各種設定

<br>

　所有者の変更
```
chown -R nginx:nginx /var/www/wordpress
```

　PHPテスト用の設定ファイルを無効化
```
mv /etc/nginx/conf.d/php.conf /etc/nginx/conf.d/php.conf_bk
```

<br>

　wordpress用の設定ファイルを作成
```
vim /etc/nginx/conf.d/wordpress.conf
```

<br>

詳細は以下のファイルを参照してください。<br>
[wordpress.conf](https://github.com/koishi755/public_wiki/blob/main/wordpress/wordpress.conf)

<br>

以下のようにブラウザから管理画面が見えればOK

```
http://172.16.0.16/wp-admin
```

![01_wp](https://github.com/koishi755/public_wiki/blob/main/wordpress/01_wp.png)


# MariaDBのインストール

```
yum install php php-fpm php-mysql
```

```
systemctl start mariadb.service
```



```
mysql_secure_installation
```

```
mysql -u root -p
```

# MySQLの設定

　Wordpress用のDBを作成
```
CREATE DATABASE wordpress;
```

<br>

　ユーザーの作成
```
CREATE USER wordpress_root IDENTIFIED BY 'Test123-';
```

<br>

　権限変更
```
GRANT ALL ON wordpress.* TO 'wordpress_root'@'%';
```

<br>


　ユーザーのパスワードのタイプを変更
```
ALTER USER 'wordpress_root'@'%' IDENTIFIED WITH mysql_native_password BY 'Test123-';
```

## データベースに接続

管理画面から設定していきます。<br>
![01_wp](https://github.com/koishi755/public_wiki/blob/main/wordpress/01_wp.png)
![01_wp](https://github.com/koishi755/public_wiki/blob/main/wordpress/02_wp.png)
![01_wp](https://github.com/koishi755/public_wiki/blob/main/wordpress/03_wp.png)
![01_wp](https://github.com/koishi755/public_wiki/blob/main/wordpress/04_wp.png)
![01_wp](https://github.com/koishi755/public_wiki/blob/main/wordpress/05_wp.png)


