# 01 PHPのインストール

[Apache](https://github.com/koishi755/public_wiki/wiki/Apache)を参照して、まずはWebサーバーを構築しましょう。それが完了したらPHPのインストールに進みます。<br>

<br>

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

<br>

リポジトリが追加されると、/etc/yum.repos.d/配下にリポジトリの情報が作成されます。

```
[root@localhost ~]# ls -l /etc/yum.repos.d/
合計 88
-rw-r--r--. 1 root root 1664  9月  5  2019 CentOS-Base.repo
-rw-r--r--. 1 root root 1309  9月  5  2019 CentOS-CR.repo
-rw-r--r--. 1 root root  649  9月  5  2019 CentOS-Debuginfo.repo
-rw-r--r--. 1 root root  630  9月  5  2019 CentOS-Media.repo
-rw-r--r--. 1 root root 1331  9月  5  2019 CentOS-Sources.repo
-rw-r--r--. 1 root root 6639  9月  5  2019 CentOS-Vault.repo
-rw-r--r--. 1 root root  314  9月  5  2019 CentOS-fasttrack.repo
-rw-r--r--. 1 root root 1050 10月  3  2017 epel-testing.repo
-rw-r--r--. 1 root root  951 10月  3  2017 epel.repo
-rw-r--r--. 1 root root  855  9月  2 18:05 remi-modular.repo
-rw-r--r--. 1 root root  456  9月  2 18:05 remi-php54.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php70.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php71.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php72.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php73.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php74.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php80.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php81.repo
-rw-r--r--. 1 root root 1314  9月  2 18:05 remi-php82.repo
-rw-r--r--. 1 root root  750  9月  2 18:05 remi-safe.repo
-rw-r--r--. 1 root root 2605  9月  2 18:05 remi.repo
```


PHP 8.1.XXのインストール
```
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php81 php
```

php-mysqli インストール
```
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php81 php-mysqli
```

<br>

ApacheのDocumentRootに以下のファイルを作成します。私の場合は/var/www/web1/info.phpに作成しています。
```
<?php phpinfo(); ?>
```

ブラウザから「http://<IPアドレス>/info.php」にアクセスするとインストールされているPHPの詳細を確認することができます。<br>


# 02 PHP基礎

PHPは以下のように<?php ?>の中に処理を記載します。
```
<?php 

echo('test');

?>
```

htmlの中にPHPを記載することができます。<body></body>の間にPHPを記載します。<br>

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

# 03 変数と定数

```
$test = 123;
$st_test = '変数のテスト';
```
<br>

型の確認と変数の中を表示<br>
```
var_dump($test);
```

<br>


変数の連結
```
$test1 = 123;
$test2 = 456;
$test3 = $test1 . $test2;
var_dump($test3);
```

<br>

定数
```
const MAX = 10;
const MAX = 20;
echo MAX;
```


# 04 配列

```
$array = [1, 2, 3];
echo $array;
echo $array[0];
echo('<br>');
echo '<pre>';
var_dump($array);
echo '</pre>';
```

<br>

複数行の配列
```
$array_color = [
    ['赤', '青', '黄'],
    ['緑', '紫']
];
echo '<pre>';
var_dump($array_color);
echo '</pre>';

//　配列の中を取り出すに以下のように記載
echo $array_color[1][0];
```

# 05 連想配列
```
$player_array = [
    'name' => 'Rojer',
    'grand slam title' => 20,
    'job' => 'tennis'
];

// 連想配列を取り出すにはキーを指定する
echo $player_array['name'];
```


```
$player_array = [
    'Rojer' => [
        'grand slam title' => 20,
        'job' => 'tennis'
    ],
    'Rafa' => [
        'grand slam title' => 22,
        'job' => 'tennis'               
    ]
];

// 連想配列を取り出すにはキーを指定する
echo $player_array['Rojer']['grand slam title'];
```