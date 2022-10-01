# 1 Apacheのインストール<br>

```
yum install httpd
```

# 2 Apacheの起動

　起動<br>

```
systemctl start httpd
```

　状態確認<br>

```
systemctl status httpd
```
<br>

　停止<br>

```
systemctl stop httpd
```
<br>

　自動起動の設定
```
systemctl enable httpd.service
```
<br>

# 3 Firewalld

　デフォルトゾーンの設定確認<br>
```
firewall-cmd --list-services --zone=public
```
<br>

　実行結果<br>
```
[root@localhost ~]# firewall-cmd --list-services --zone=public
dhcpv6-client ssh
```
<br>

 httpとhttpsのサービスの追加<br>

```
firewall-cmd --add-service=http --zone=public --permanent
```

```
firewall-cmd --add-service=https --zone=public --permanent
```
<br>

　fiewwalldの再起動

```
systemctl restart firewalld.service
```
<br>

　状態を確認するとhttpとhttpsが追加されていることが分かります。<br>
```
[root@localhost ~]# firewall-cmd --list-services --zone=public
dhcpv6-client http https ssh
```

# 4 SELinux

　以下の３つコマンドを実行し、状態を確認します。初期状態ではoffになっていると思います。
```
getsebool -a | grep httpd_can_network_connect
```

```
getsebool -a | grep httpd_dbus_avahi
```

```
getsebool -a | grep httpd_tty_comm
```

<br>

　以下のコマンドを実行し、onの状態にします。

```
setsebool -P httpd_can_network_connect on
```

```
setsebool -P httpd_dbus_avahi on
```

```
setsebool -P httpd_tty_comm on
```

<br>

　状態がonになったことを確認します。

```
getsebool -a | grep ' --> on' | grep ^httpd_
```


# 5 設定ファイル
* /etc/httpd/conf/httpd.conf
* /etc/httpd/conf.d 以下の拡張子が.confのファイル
* /etc/httpd/conf.modules.d 以下の拡張子が.confのファイル

　設定を変更する前に設定ファイルのバックアップを取得します。
```
cp -p /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf_bk
```

## 5-1 ディレクティブ
　httpd.confにはディレクティブと呼ばれるパラメータが記述されており、そのディレクティブに従ってApacheが設定されます。以下は主なディレクティブです。<br>


### DocumentRoot

　このディレクティブは、httpd がファイルを提供するディレクトリを設定します。<br>
```
grep ^DocumentRoot /etc/httpd/conf/httpd.conf
```
<br>


　以下のように/var/www/web1に変更しました。
```
[root@localhost www]# grep ^DocumentRoot /etc/httpd/conf/httpd.conf
DocumentRoot "/var/www/web1"
```

<br>

　設定したディレクトリがなかったら作成します。<br>
```
mkdir /var/www/web1
```

### Listen


 Listen ディレクティブは Apache が特定の IP アドレスやポート番号だけを listen するように指定します。初期設定は80となっていると思います。<br>

```
[root@localhost cgi-bin]# grep ^Listen /etc/httpd/conf/httpd.conf
Listen 80
```


### DirectoryIndex 

クライアントがディレクトリをリクエストしたときに調べる リソースのリスト。デフォルトは「index.html」<br>

```
grep DirectoryIndex /etc/httpd/conf/httpd.conf
```

<br>

DirectoryIndex を以下のように変更した時、「http://172.16.0.13」へアクセスするとApacheの初期画面が表示されます。「http://172.16.0.13/index.html」にアクセスしないとページが表示されません。<br>
<br>


■変更後<br>
DirectoryIndex test.html<br>

<br>

逆にDocumentRootは以下にtest.htmlがあれば「http://172.16.0.13」へアクセスするとそのファイルが表示されます。<br>

<br>



### VirtualHost

VirtualHostとは一つのApacheホスト上に複数のWebサイトを構築することができる機能です。設定がファイルに以下のディレクティブを入力します。<br>



```
<VirtualHost *:80>
    DocumentRoot /var/www/web1
    DirectoryIndex index.html
    ServerName web1
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot /var/www/web2
    DirectoryIndex index.html
    ServerName web2
</VirtualHost>
```

<br>

/etc/hostsに以下の通り、一つのIPアドレスに対して名前解決を２つします。<br>

```
172.16.0.13     web1 web2
```

　以下のようにweb1、web2用にhtmlファイルを作成します。

```
cat /var/www/web1/index.html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <title>htmlテストページ</title>
  </head>

  <body>
    <h1>Hello web1</h1>
  </body>
</html>
```

```
cat /var/www/web2/index.html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <title>htmlテストページ</title>
  </head>

  <body>
    <h1>Hello web2</h1>
  </body>
</html>
```


　ブラウザで開く際、web1とweb2で結果が違うことを確認することができます。<br>

```
http://web1
```

```
http://web2
```

