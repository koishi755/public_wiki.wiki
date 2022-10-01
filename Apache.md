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

　デフォルトゾーンの設定確認<br>
```
firewall-cmd --list-services --zone=public
```

　実行結果<br>
```
[root@localhost ~]# firewall-cmd --list-services --zone=public
dhcpv6-client ssh
```

 httpとhttpsのサービスの追加<br>
```
firewall-cmd --add-service=http --zone=public --permanent
```

```
firewall-cmd --add-service=https --zone=public --permanent
```