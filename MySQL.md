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


```
cd /var/www/web1/_pma
```

```
cp -p config.sample.inc.php config.inc.php
```


setenforce 0





