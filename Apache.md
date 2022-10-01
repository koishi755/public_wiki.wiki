# 1. Apacheのインストール<br>

```
yum install httpd
```

# 2. Apacheの起動

　起動<br>

```
systemctl start httpd
```

　状態確認<br>

```
systemctl status httpd
```

　停止<br>

```
systemctl stop httpd
```

# 3. Firewalld

```
firewall-cmd --list-all
```