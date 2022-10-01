# インストール

以下のページからOSに合ったリポジトリを選択します。<br>
[MySQL Community Downloads](https://dev.mysql.com/downloads/repo/yum/)
<br>

以下のコマンドで取得することができます。
```
wget https://dev.mysql.com/get/mysql80-community-release-el7-7.noarch.rpm
```
<br>

リポジトリの追加
```
yum localinstall mysql-community-release-el7-{version-number}.noarch.rpm
```

実際のコマンド
```
yum localinstall mysql80-community-release-el7-7.noarch.rpm
```

リポジトリが追加されたことを確認します。
```
cd /etc/yum.repos.d/
```

```
ls | grep mysql-community
```

```
yum repolist enabled | grep "mysql.*-community.*"
```
<br>

MySQL のインストール
```
yum install mysql-community-server
```

<br>


MySQLの起動
```
systemctl start mysqld
```

```
service mysqld start
```

<br>

初期画面パスワード確認
```
grep root /var/log/mysqld.log
```

<br>

MySQL インストールのセキュリティー設定
```
mysql_secure_installation
```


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

```
cd /var/www/web1/_pma
```

```
cp -p config.sample.inc.php config.inc.php
```

```
vim /var/www/web1/_pma/config.inc.php
```

```
/* Server parameters */
$cfg['Servers'][$i]['host'] = '172.16.0.14';
```



phpからの接続用ユーザーを作成
```
CREATE USER testUser IDENTIFIED BY 'Test123-';
```

```
GRANT ALL ON *.* TO 'testUser'@'%';
```

```
ALTER USER 'testUser'@'%'  IDENTIFIED WITH mysql_native_password BY 'Test123-';
```







