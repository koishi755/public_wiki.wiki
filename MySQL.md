# インストール

以下のページからOSに合ったリポジトリを選択します。<br>
[MySQL Community Downloads](https://dev.mysql.com/downloads/repo/yum/)
<br>

以下のコマンドで取得することができます。
```
wget https://dev.mysql.com/get/mysql80-community-release-el7-7.noarch.rpm
```
<br>


リポジトリが追加されたことを確認します。
```
cd /etc/yum.repos.d/
```

```
ls | grep mysql-community
```

インストールコマンドの書式<br>

```
yum localinstall mysql-community-release-el7-{version-number}.noarch.rpm
```

実際のコマンド
```
yum localinstall mysql-community-release-el7-7.noarch.rpm
```
