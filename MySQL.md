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
<br>

実際のコマンド
```
yum localinstall mysql80-community-release-el7-7.noarch.rpm
```
<br>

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
<br>

MySQLへ接続
```
mysql -u root -p
```
<br>

phpからの接続用ユーザーを作成（PHPからのアクセスではmysql_native_password が必要）
```
CREATE USER testUser IDENTIFIED BY 'Test123-';
```

```
GRANT ALL ON *.* TO 'testUser'@'%';
```

```
ALTER USER 'testUser'@'%'  IDENTIFIED WITH mysql_native_password BY 'Test123-';
```

firewalld の設定
```
firewall-cmd --add-service=mysql --zone=public --permanent
firewall-cmd --list-services --zone=public --permanent
firewall-cmd --reload
```






