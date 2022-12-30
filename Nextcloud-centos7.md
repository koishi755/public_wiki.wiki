
```
yum install -y epel-release yum-utils unzip curl wget bash-completion policycoreutils-python-utils mlocate bzip2
```


```
yum update -y
```

```
yum install -y httpd
```

```
firewall-cmd --zone=public --add-service=http --permanent
```

```
firewall-cmd --reload
```

```
vim /etc/httpd/conf.d/nextcloud.conf
```

```
<VirtualHost *:80>
  DocumentRoot /var/www/html/nextcloud/
  ServerName  your.server.com

  <Directory /var/www/html/nextcloud/>
    Require all granted
    AllowOverride All
    Options FollowSymLinks MultiViews

    <IfModule mod_dav.c>
      Dav off
    </IfModule>

  </Directory>
</VirtualHost>
```

```
setenforce 0
```

```
systemctl enable httpd.service
```

```
systemctl start httpd.service
```




```
yum install https://rpms.remirepo.net/enterprise/remi-release-8.rpm
```


```
yum install yum-utils
```

```
yum module reset php
```

```
yum -y install libtcl8.5.so
```
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php74 php-fpm php74 php-gd php-mbstring php-intl php-pecl-apcu php-mysqlnd php-opcache php-json php-zip
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php74 php74


```
yum update -y
```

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
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php74 php-fpm php74 php-gd php-mbstring php-intl php-pecl-apcu php-mysqlnd php-opcache php-json php-zip
```



```
yum install -y mariadb mariadb-server
```

```
systemctl enable mariadb.service
```

```
systemctl start mariadb.service
```

```
mysql_secure_installation
```

```
vim /etc/mysql/my.cnf
```

```
[mysqld]
...
transaction_isolation = READ-COMMITTED
binlog_format = ROW
...

[server]
skip_name_resolve = 1
innodb_buffer_pool_size = 128M
innodb_buffer_pool_instances = 1
innodb_flush_log_at_trx_commit = 2
innodb_log_buffer_size = 32M
innodb_max_dirty_pages_pct = 90
query_cache_type = 1
query_cache_limit = 2M
query_cache_min_res_unit = 2k
query_cache_size = 64M
tmp_table_size= 64M
max_heap_table_size= 64M
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 1

[client-server]
!includedir /etc/mysql/conf.d/
!includedir /etc/mysql/mariadb.conf.d/

[client]
default-character-set = utf8mb4

[mysqld]
character_set_server = utf8mb4
collation_server = utf8mb4_general_ci
transaction_isolation = READ-COMMITTED
binlog_format = ROW
innodb_large_prefix=on
innodb_file_format=barracuda
innodb_file_per_table=1

```


```
wget https://download.nextcloud.com/server/releases/nextcloud-25.0.2.zip
```


```
[mysqld]
...
transaction_isolation = READ-COMMITTED
binlog_format = ROW
...

```


```

```


```

```


```

```


```

```

