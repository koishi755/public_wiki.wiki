# phpmyadmin

以下のサイトからダウンロードできます。<br>
[phpmyadmin](https://www.phpmyadmin.net/files/)

<br>


またはwgetコマンドでダウンロード
```
wget --no-check-certificate https://files.phpmyadmin.net/phpMyAdmin/5.2.0/phpMyAdmin-5.2.0-all-languages.zip
```

<br>

解凍
```
unzip phpMyAdmin-5.2.0-all-languages.zip
```
<br>

解凍したディレクトリの移動
```
mv phpMyAdmin-5.2.0-all-languages _pma
mv _pma /var/www/web1/
```
<br>

_pmaの所有者を変更
```
cd /var/www/web1/
chown -R apache _pma
```
<br>


Apacheの設定ファイルのVirtualHostを以下のように変更。Require ipには接続を許可するIPアドレスを記載します。<br>

```
vim /etc/httpd/conf/httpd.conf
```

```
<VirtualHost *:80>
    DocumentRoot /var/www/web1
    DirectoryIndex index.html index.php
    ServerName web1
    <Directory /var/www/web1/_pma>
        AddDefaultCharset UTF-8
        <IfModule mod_authz_core.c>
            <RequireAny>
                Require ip 127.0.0.1
                Require ip 172.16.0.30/16
            </RequireAny>
        </IfModule>
    </Directory>
</VirtualHost>
```

SElinuxの無効化<br>
```
setenforce 0
```
<br>

php-mysqli インストール
```
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php81 php-mysqli
```
<br>

httpdの再起動
```
systemctl restart httpd
```
<br>

ブラウザからアクセス
```
http://172.16.0.13/_pma/
```
<br>

接続先のDBサーバーを指定
```
cd /var/www/web1/_pma
cp -p config.sample.inc.php config.inc.php
vim /var/www/web1/_pma/config.inc.php
```
<br>

以下のパラメータに接続先のIPアドレスを記載する
```
/* Server parameters */
$cfg['Servers'][$i]['host'] = '172.16.0.14';
```