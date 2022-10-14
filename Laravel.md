# Nginx
## インストール

　yum-utilsをインストール
```
yum install yum-utils
```
<br>

　リポジトリの追加
```
vim /etc/yum.repos.d/nginx.repo
```
<br>
　
以下のように設定します。

```
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true

[nginx-mainline]
name=nginx mainline repo
baseurl=http://nginx.org/packages/mainline/centos/$releasever/$basearch/
gpgcheck=1
enabled=0
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
```

<br>

　Nginxが検索できるか確認

```
yum info nginx
```
<br>

　Nginxのインストール
```
yum install nginx
```

<br>

Nginxの起動等
```
systemctl enable nginx
```

```
systemctl start nginx
```

```
systemctl status nginx
```
<br>

## firewalld

```
firewall-cmd --add-service=http --zone=public --permanent
```

```
firewall-cmd --add-service=https --zone=public --permanent
```

```
systemctl restart firewalld.service
```
<br>


# PHP

## インストール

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

PHPのインストール
```
yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php81 php-fpm php-cli php-xml php-mysql php-mbstring php-pdo
```

<br>

## 設定ファイルの変更

date.timezone = Asia/Tokyoを変更

```
vim /etc/php.ini
```
```
[Date]
; Defines the default timezone used by the date functions
; http://php.net/date.timezone
;date.timezone =
date.timezone = Asia/Tokyo
```

<br>


以下のリンクを参照<br>
[php.ini](https://github.com/koishi755/public_wiki/blob/main/wordpress/php.ini)


```
vim /etc/php-fpm.d/www.conf
```

以下は変更箇所<br>

```
user = nginx
group = nginx
listen = /run/php-fpm/www.sock
listen.owner = nginx
listen.group = nginx
```

<br>

詳細は以下を確認してください。<br>
[www.conf](https://github.com/koishi755/public_wiki/blob/main/wordpress/www.conf)

## php-fpmの起動

php-fpm所有者変更
```
chown nginx /var/log/php-fpm/
```

<br>

php-fpmの起動
```
systemctl start php-fpm
```

```
systemctl enable php-fpm
```

<br>

## PHPのテスト

　テスト用ディレクトリ作成
```
mkdir -p /var/www/php
```

<br>

　NginxにPHPの設定ファイルを作成
```
vim /etc/nginx/conf.d/php.conf
```
<br>

　以下のように記載します
```
server {
    listen       80;
    root   /var/www/php;
    index  index.html index.php;

    location ~ \.php$ {
        fastcgi_pass    unix:/run/php-fpm/www.sock;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root/$fastcgi_script_name;
        include        fastcgi_params;
    }
}
```

<br>

　default.confを読み込む必要がないので名前を変えておきます。
```
mv /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf_bk
```


<br>

　PHPテスト用のプログラム作成
```
vim /var/www/php/index.php
```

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


　PHP用のディレクトリの権限変更

```
cd /var/www
chmod 755 -R php/
```

<br>

 PHP用のディレクトリの所有者変更
```
chown -R nginx:nginx www/
```

<br>

　SElinuxを無効化
```
setenforce 0
```

```
systemctl restart nginx
```

<br>


# Composer
　LaravelはComposerを使用してインストールします。なのでまずはComposerをインストールします。<br>
[Composer](https://getcomposer.org/)

```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```

```
php -r "if (hash_file('sha384', 'composer-setup.php') === '55ce33d7678c5a611085589f1f3ddf8b3c52d662cd01d4ba75c0ee0459970c2200a51f492d557530c71c15d8dba01eae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```

```
php composer-setup.php
```


```
php -r "unlink('composer-setup.php');"
```

```
mv composer.phar /usr/local/bin/composer
```

## 名前空間
　composerを使って名前空間テスト用プログラムを作成します。早くLaravelをインストールしたいという方は飛ばしてください。<br><br>
　テスト用のディレクトリを作成します。
```
mkdir -p /var/www/composer_test
cd /var/www/composer_test
```

```
composer init
```

「composer init」を実行したディレクトリ内に「composer.json」「src」「vendor」が作成されます。<br>
![image](https://user-images.githubusercontent.com/46124641/194402523-1cc4af9c-aebd-4fd8-a0e9-2ec41cb64a0d.png)

<br>

　composer.jsonを以下のように編集します。<br>
```
/var/www/composer_test/composer.json
```
```
{
    "autoload": {
        "psr-4": {
            "App\\" : "app/"
        }
    }
}
```

<br>

　composer_test配下に「app」と「Models」ディレクトリを作成します。
```
mkdir -p /var/www/composer_test/app/Models
```

　test_model.phpを作成し、編集します。
```
vim /var/www/composer_test/app/Models/test_model.php
```

```
<?php
namespace App\Models;

class test_model
{
    private $text = 'Hello';
    public function get_hello(){
        return $this->text;
    }
}
```


　Controllersディレクトリを作成します。
```
mkdir -p /var/www/composer_test/app/Controllers
```

　test_controller.phpを作成し編集します。
```
vim /var/www/composer_test/app/Controllers/test_controller.php
```

```
<?php
namespace App\test_controller;

use App\Models\test_model;

class test_controller{
    public function run(){
        $model = new test_model;
        echo $model->get_hello();
    }
}
```

　composer_test　配下にindex.phpを作成し編集します。
```
vim /var/www/composer_test/index.php
```

```
<?php

require_once __DIR__ . '/vendor/autoload.php';

use App\Controllers\test_controller;

$app = new test_controller;
$app->run();
```


# Laravel

[Laravel公式ページ](https://readouble.com/)

[Laravelインストール](https://readouble.com/laravel/9.x/ja/installation.html)

Laravel　インストール用のディレクトリを作成<br>

```
mkdir -p /var/www/laravel
cd /var/www/laravel
```

<br>


以下のコマンドでLaravelをインストールします。コマンド内の「:^9」バージョン９を指定しています。<br>
```
composer create-project laravel/laravel:^9 laravel-project --prefer-dist
```

<br>

　laravelの簡易サーバー起動
```
php artisan serve
```

<br>

　以下のようにURLが表示されるので、ブラウザでアクセスします。
```
[root@localhost laravel-project]# php artisan serve

   INFO  Server running on [http://127.0.0.1:8000].  
```

　laravelの初期画面がインストールOKです。
![image](https://user-images.githubusercontent.com/46124641/194417280-59084de1-ca36-4eb6-86a2-bc02fd975dc1.png)

<br>

## laravel用のNginxの設定

　laravel-projectの所有者をnginxに変更します。
```
cd /var/www/laravel ; chown -R nginx:nginx laravel-project/
```

<br>

　laravel用のnginxのconfを設定します。nginxの設定が完了したら、サーバーIPアドレスにブラウザからアクセスするとLaravelの初期画面が表示されます。
```
vim /etc/nginx/conf.d/laravel.conf
```

```
upstream php {
    server unix:/run/php-fpm/www.sock;
    #server 127.0.0.1:9000;
}

server {
    listen       80;
    root   /var/www/laravel/laravel-project/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass    unix:/run/php-fpm/www.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

## laravelの初期設定

　タイムゾーンと言語の設定
```
vim /var/www/laravel/laravel-project/config/app.php
```

　以下のように修正します。
```
'timezone' => 'Asia/Tokyo',
'locale' => 'ja',
```

<br>

　laravel-projectに配下で以下のコマンドを実行し、デバックバーをインストールします。<br>
```
cd /var/www/laravel/laravel-project
```

```
composer require barryvdh/laravel-debugbar:^3.7
```

<br>

　デバックバーを表示させるには.env内のAPP_DEBUGをtrueにします。
```
vim /var/www/laravel/laravel-project/.env
```
```
APP_DEBUG=true
```

<br>

## Laravel用のDBの作成
```
CREATE DATABASE laravelDB;
```

```
CREATE USER laravel_user IDENTIFIED BY 'Test123-';
```

```
GRANT ALL ON laravelDB.* TO 'laravel_user'@'%';
```

<br>

　.envのDBの接続情報を設定していきます。
```
vim /var/www/laravel/laravel-project/.env
```

```
DB_CONNECTION=mysql
DB_HOST=172.16.0.14
DB_PORT=3306
DB_DATABASE=laravelDB
DB_USERNAME=laravel_user
DB_PASSWORD=Test123-
```

<br>

　以下のコマンドを実行しテーブルを作成します。
```
cd /var/www/laravel/laravel-project
php artisan migrate
```
<br>


　laravelDB内にいくつかテーブルが作成されています。
```
use laravelDB;
```

```
SHOW tables;
```

## ルート



```
vim /var/www/laravel/laravel-project/routes/web.php
```

　中は以下のようになっています。「use Illuminate\Support\Facades\Route;」の部分でルーティングする機能を読み込んでいます。また「return view('welcome');」はviewの中のwelcomeを表示するという意味です。
```
<?php

use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});
```

<br>

Viewは以下のディレクトリにあります。views配下の「welcome.blade.php」を変更するとLaravelの初期画面も変更されます。
```
/var/www/laravel/laravel-project/resources/views
```

## Modelファイルの作成

　以下のコマンドを実行するとModelファイルが作成されます。<br>
```
php artisan make:model Test
```

<br>

　Modelファイルが作成されたか確認します。<br>
```
ls -l /var/www/laravel/laravel-project/app/Models/Test.php
```

<br>

　以下のコマンドはcreate_test**s**_tableがtestの複数系になっていることに注目してください。このコマンドでは先程作成したModelファイルtestが対象ということを示しています。
```
php artisan make:migration create_tests_table
```

<br>

以下のフォルダにマイグレーションファイルが作成されています。<br>
```
ls -l /var/www/laravel/laravel-project/database/migrations/
```

<br>

　初期状態ですと以下のようになっています。<br>
![image](https://user-images.githubusercontent.com/46124641/194480364-1b2bd8b3-05e5-440e-aa3f-2afae6d72ffd.png)

<br>

　今回は以下を追記します。<br>
```
$table->string('text');
```

<br>

　以下のコマンドでデータベースに反映します。<br>
```
php artisan migrate
```
```
[root@localhost laravel-project]# php artisan migrate

   INFO  Running migrations.

  2022_10_07_150634_create_tests_table ................................................................................................... 77ms DONE
```

```
SHOW tables;
```

```
mysql> SHOW tables;
+------------------------+
| Tables_in_laravelDB    |
+------------------------+
| failed_jobs            |
| migrations             |
| password_resets        |
| personal_access_tokens |
| tests                  |
| users                  |
+------------------------+
6 rows in set (0.01 sec)
```

```
DESCRIBE tests;
```

```
+------------+-----------------+------+-----+---------+----------------+
| Field      | Type            | Null | Key | Default | Extra          |
+------------+-----------------+------+-----+---------+----------------+
| id         | bigint unsigned | NO   | PRI | NULL    | auto_increment |
| text       | varchar(255)    | NO   |     | NULL    |                |
| created_at | timestamp       | YES  |     | NULL    |                |
| updated_at | timestamp       | YES  |     | NULL    |                |
+------------+-----------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)
```

　今あるテーブルを一度削除して作成しなおす。
```
php artisan migrate:fresh
```

　
## テーブルの操作
### インサート

　以下のコマンドで対話型でテーブルを操作することができます。
```
php artisan tinker
```
```
$test = new App\Models\Test;
```
```
$test->text = "text-test";
```
```
$test->save();
```
```
App\Models\Test::all();
```
![image](https://user-images.githubusercontent.com/46124641/194483194-2a9a52aa-45ef-4b2a-a47d-9ea5bc5efe93.png)

<br>

## コントローラー
　コントローラーを作成します。
```
php artisan make:controller TestController
```

<br>

　以下のディレクトリにコントローラーが作成されています。
```
ls -l /var/www/laravel/laravel-project/app/Http/Controllers/
```

## ルーティング　→　コントローラー　→　ビューの流れを実装

routes/web.phpを編集します。<br>


1. 使用するコントローラーを指定
1. tests/testのURLにアクセスすると、TestControllerのindexを呼び出します。
![01_web.php](https://github.com/koishi755/public_wiki/blob/main/laravel/01_web.php.png)

```
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\TestController;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::get('/tests/test', [TestController::class, 'index']);
```

<br>

　次にapp/Http/Controllers/TestController.phpを編集します。（下図の右）Classにはweb.phpにも記載しているTestControllerとします。funcitonもweb.phpと同じindexと記載します。return view('tests.test');はresources/views配下のtest/test.blade.phpを参照することを意味しています。<br>
![image](https://github.com/koishi755/public_wiki/blob/main/laravel/02_web.php.png)

<br>　


```
vim /var/www/laravel/laravel-project/app/Http/Controllers/TestController.php
```
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class TestController extends Controller
{
    public function index(){
        return view('tests/test');
    }
}
```
　
　viewに記載したディレクトリとファイルを作成します。
```
mkdir -p resources/views/tests
```
```
touch resources/views/tests/test.blade.php
```

　コントローラーを以下のように変更します。追記した箇所について説明します。<br>
1. Testモデルを使用するために宣言
1. Testsテーブルからデータを全件取得し、変数に格納
1. 処理を止めて変数の中を確認することができる関数<br>

![03_web](https://github.com/koishi755/public_wiki/blob/main/laravel/03_web.php.png)

<br>


　
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Test;

class TestController extends Controller
{
    public function index(){
        $values = Test::all();

        dd($values);

        return view('tests/test');
    }
}
```

　app/Http/Controllers/TestController.phpを以下のように変更します。compact('values')は変数$valuesをviewに引き渡しています。<br>

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Test;

class TestController extends Controller
{
    public function index(){
        $values = Test::all();

        // dd($values);

        return view('tests/test', compact('values'));
    }
}
```

　resources/views/tests/test.blade.phpは以下のように記載し、変数$valuesの内容を全て取り出し表示させます。
```
@foreach($values as $value)
{{ $value->id }}<br>
{{ $value->text }}<br>
@endforeach
```

<br>

### よく使うメソッド

```
$count = Test::count();        // レコード数を取得
$first = Test::findOrFail(1);  // クエリの結果を取得
$where = Test::where('text', '=', 'text-test')->get();  // Where

dd($count, $first, $where);
```


### クエリビルダ

　use Illuminate\Support\Facades\DB;を追記します。$values変数に代入しているものがクエリビルダの書き方です。このように直感的にSQLを書くことができます。<br>

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Test;
use Illuminate\Support\Facades\DB;

class TestController extends Controller
{
    public function index(){

        $values = DB::table('tests')->where('text', '=', 'text-test')
        ->select('id', 'text')
        ->get();

        // dd($values);

        return view('tests/test', compact('values'));
    }
}
```

## Blade

[bladeマニュアル](https://readouble.com/laravel/9.x/ja/blade.html)

### Laravel Breeze
[Laravel Breeze](https://readouble.com/laravel/9.x/ja/starter-kits.html)

　インストール
```
composer require laravel/breeze:^1.13 --dev
```
　
　インストールするとcomposer.jsonが以下のように更新されます。
```
[root@localhost laravel-project]# grep "laravel/breeze" composer.json
        "laravel/breeze": "^1.13",
```

```
php artisan breeze:install
```

<br>

　インストール後各設定ファイルが更新されているので見ていきましょう。<br>
```
[root@localhost laravel-project]# cat package.json 
{
    "private": true,
    "scripts": {
        "dev": "vite",
        "build": "vite build"
    },
    "devDependencies": {
        "@tailwindcss/forms": "^0.5.2",　//追記された箇所
        "alpinejs": "^3.4.2",            //追記された箇所
        "autoprefixer": "^10.4.2",
        "axios": "^0.27",
        "laravel-vite-plugin": "^0.6.0",
        "lodash": "^4.17.19",
        "postcss": "^8.4.6",
        "tailwindcss": "^3.1.0",        //追記された箇所
        "vite": "^3.0.0"
    }
}
```


　app/Models/User.phpではAuthenticatableなどが追記されています。<br>
![image](https://user-images.githubusercontent.com/46124641/194750304-dda924e7-77e6-4c80-81d5-1b80ab2d355b.png)

<br>

　app配下にViewというディレクトリが作成されています。<br>
```
[root@localhost laravel-project]# ll app/View/
合計 0
drwxr-xr-x. 2 root root 50 10月  9 18:39 Components
```

　他にも以下のファイルやフォルダが更新されています。<br>
```
[root@localhost laravel-project]# ll resources/views/auth
合計 24
-rw-r--r--. 1 root root 1177 10月  9 18:47 confirm-password.blade.php
-rw-r--r--. 1 root root 1270 10月  9 18:47 forgot-password.blade.php
-rw-r--r--. 1 root root 2272 10月  9 18:47 login.blade.php
-rw-r--r--. 1 root root 2401 10月  9 18:47 register.blade.php
-rw-r--r--. 1 root root 1902 10月  9 18:47 reset-password.blade.php
-rw-r--r--. 1 root root 1468 10月  9 18:47 verify-email.blade.php


[root@localhost laravel-project]# ll resources/css/
合計 4
-rw-r--r--. 1 nginx nginx 59 10月  9 18:47 app.css
[root@localhost laravel-project]# 
[root@localhost laravel-project]# ll resources/js/
合計 8
-rw-r--r--. 1 nginx nginx   96 10月  9 18:47 app.js
-rw-r--r--. 1 nginx nginx 1187  9月 20 22:19 bootstrap.js
[root@localhost laravel-project]# 
[root@localhost laravel-project]# 
[root@localhost laravel-project]# ll resources/views/components/
合計 44
-rw-r--r--. 1 root root 3045 10月  9 18:47 application-logo.blade.php
-rw-r--r--. 1 root root  278 10月  9 18:47 auth-card.blade.php
-rw-r--r--. 1 root root  160 10月  9 18:47 auth-session-status.blade.php
-rw-r--r--. 1 root root  199 10月  9 18:47 dropdown-link.blade.php
-rw-r--r--. 1 root root 1370 10月  9 18:47 dropdown.blade.php
-rw-r--r--. 1 root root  241 10月  9 18:47 input-error.blade.php
-rw-r--r--. 1 root root  143 10月  9 18:47 input-label.blade.php
-rw-r--r--. 1 root root  605 10月  9 18:47 nav-link.blade.php
-rw-r--r--. 1 root root  398 10月  9 18:47 primary-button.blade.php
-rw-r--r--. 1 root root  652 10月  9 18:47 responsive-nav-link.blade.php
-rw-r--r--. 1 root root  232 10月  9 18:47 text-input.blade.php
```


　開発サーバーの起動
```
npm run dev
```


![image](https://user-images.githubusercontent.com/46124641/194754177-876a68b1-2f34-42ba-a181-565aca77ea47.png)

　ルーティング一覧を取得。loginなどが増えていることを確認することができると思います。<br>
```
php artisan route:list
```

　routes/web.php の内容が更新されています。「require __DIR__.'/auth.php';」はこのディレクトリのauth.phpを読み込むことを意味しています。<br>
```
<?php

use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware(['auth', 'verified'])->name('dashboard');

require __DIR__.'/auth.php';
```

<br>


<br>

　本番用にファイル出力
```
npm run dev
```

　<br>

　public配下に新しく作成されたファイルの所有者の変更します。<br>
```
chown nginx:nginx -R public/
```

## エラーメッセージの日本語化

　新しくディレクトリを作成し、以下のファイルを編集します。<br>

　
```
mkdir -p lang/ja
vim lang/ja/auth.php
vim lang/ja/pagination.php
vim lang/ja/passwords.php
vim lang/ja/validation.php
```

　ファイルの内容は以下のリンクからそれぞれコピーして編集します。<br>
[Laravel  言語ファイル](https://readouble.com/laravel/9.x/ja/)<br>
![image](https://user-images.githubusercontent.com/46124641/194758712-620429d4-c698-4f7f-9226-5799c4572278.png)

<br>

　以下のファイルにパスワードという文字を日本語で表示するよう設定します。<br>

```
vim lang/ja/validation.php
```
```
    'attributes' => [
        'password' => 'パスワード'
    ],
```


```
vim lang/ja.json
```



# Node.jsのインストール

```
yum -y install nodejs npm
```

```
node -v
```
　
<br>
別のインストール方法

```
https://nodejs.org/dist/v16.17.1/node-v16.17.1-linux-x64.tar.xz
```
```
xz -dv node-v16.17.1-linux-x64.tar.xz
```
```
tar xfv node-v16.17.1-linux-x64.tar
```

　PATHが通っているディレクトリにシンボリックリンクを作成
```
ln -s /root/node-v16.17.1-linux-x64/bin/npm /usr/bin/npm
```

```
npm -v
```
```
ln -s /root/node-v16.17.1-linux-x64/bin/node /usr/bin/node
```

# エラー
npm run devを実行時以下のエラーが出た場合の対処<br>

```
Error: ENOSPC: System limit for number of file watchers reached, watch
```

```
cat /proc/sys/fs/inotify/max_user_watches
```
```
sysctl fs.inotify.max_user_watches=524288
```
```
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sysctl -p
```


## 簡易的なWebアプリの作成
　
　モデルとマイグレーションファイルを同時に作成<br>
```
php artisan make:model ContactForm -m
```

```
ls -l app/Models/ContactForm.php 
```

```
ls -l database/migrations/
```

　以下のファイル配下にあるcontact_forms_table.phpを以下のように編集します。<br>
```
database/migrations/
```

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('contact_forms', function (Blueprint $table) {
            $table->id();
            $table->string('name', 20); // 氏名
            $table->string('email', 255); // メールアドレス
            $table->longText('url')->nullable(); // url null可
            $table->boolean('gender'); // 性別
            $table->tinyInteger('age'); // 年齢
            $table->string('contact', 200); // お問い合わせ内容
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('contact_forms');
    }
};
```

### よく使うマイグレーションコマンド
```
php artisan migrate // マイグレーション実施
php artisan migrate:status // 状態表示
php artisan migrate:rollback // 1つ戻す
php artisan migrate:rollback --step=2 // 2つ戻す
php artisan migrate:refresh // ロールバックして再実行
php artisan migrate:fresh // テーブル削除して再実行
```
<br>
<br>

　新しくカラムを追加します。以下のコマンドを実行し、マイグレーションファイルを作成します。<br>
```
php artisan make:migration add_title_to_contact_forms_table
```

<br>
<br>

　ファイルが作成されたことを確認します。
```
ls -l database/migrations/ | grep add_title_to_contact_forms_table
```

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::table('contact_forms', function (Blueprint $table) {
            $table->string('title', 50)->after('name');
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::table('contact_forms', function (Blueprint $table) {
            $table->dropColumn('title');
        });
    }
};
```


　laravel/breezeをインストールした後はコントローラーが初期状態になってしまうのでtests/testへのルーティングを追記します。<br>
```
vim routes/web.php
```

```
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\TestController;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware(['auth', 'verified'])->name('dashboard');

Route::get('/tests/test', [TestController::class, 'index']);

require __DIR__.'/auth.php';
```

## リソースコントローラ

[リソースコントローラ　マニュアル](https://readouble.com/laravel/9.x/ja/controllers.html#resource-controllers)

　以下のコマンドを実行するとＣＲＵＤに必要なコントローラーが作成されます。<br>
```
php artisan make:controller ContactFormController --resource 
```

　コントローラーが作成されたことを確認します。<br>
```
ls -l app/Http/Controllers/ContactFormController.php
```


<br>
　
　作成したコントローラーをroutes/web.phpに追加します。以下の2行を追記しています。<br>
* 　use App\Http\Controllers\ContactFormController;
* 　Route::resource('contacts', ContactFormController::class);

```
vim routes/web.php
```

```
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\TestController;
use App\Http\Controllers\ContactFormController;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware(['auth', 'verified'])->name('dashboard');

Route::get('/tests/test', [TestController::class, 'index']);

require __DIR__.'/auth.php';


Route::resource('contacts', ContactFormController::class);
```

<br>

　contactsへのルートが追加されたか確認します。
```
php artisan route:list | grep contacts
```
<br>


　ルート情報に名前を付ける（[リソースルートの命名](https://readouble.com/laravel/9.x/ja/controllers.html#restful-naming-resource-routes)）<br>
　最終行に「Route::get('contacts', [ ContactFormController::class, 'index'])->name('contacts.index');」と記載しています。<br>
　->name('contacts.index');が名前を表しています。<br>
```
vim routes/web.php
```
```
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\TestController;
use App\Http\Controllers\ContactFormController;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware(['auth', 'verified'])->name('dashboard');

Route::get('/tests/test', [TestController::class, 'index']);


require __DIR__.'/auth.php';

// Route::resource('contacts', ContactFormController::class);
Route::get('contacts', [ ContactFormController::class, 'index'])->name('contacts.index');
```

<br>

　indexメソッドにreturnを追記します。<br>「return view('contacts.index');」<br>
```
vim app/Http/Controllers/ContactFormController.php 
```

[ContactFormController.php](https://github.com/koishi755/public_wiki/blob/main/laravel/01_ContactFormController.php)

　viewで表示するファイルを作成します。<br>
```
mkdir -p resources/views/contacts ; touch resources/views/contacts/index.blade.php
```


　ブラウザから「http://IPアドレス/contacts」にアクセスします。そうすると認証画面にリダイレクトされます。<br>
![image](https://user-images.githubusercontent.com/46124641/194957472-6fdd7f2e-7e5f-4a92-a61d-8b32ff244130.png)


<br>
　登録画面からユーザー登録をします。<br>
![image](https://user-images.githubusercontent.com/46124641/194957630-403f4917-54d1-4021-a33f-ce032ee9afe5.png)
　
　<br>

　再度「http://IPアドレス/contacts」にアクセスすると「resources/views/contacts/index.blade.php」の内容が表示されます。<br>

## ログイン画面について

　ログイン画面を表示しているviewは以下になります。<br>

```
vim resources/views/auth/login.blade.php 
```

　「<x-auth-card>」や「<x-auth-session-status」などxから始まるタグがあります。これはbladeのコンポーネントを使用することを意味しています。<br>

![image](https://user-images.githubusercontent.com/46124641/194959978-61449cc7-de57-4ab3-958b-a7d13723f798.png)


　<br>

　コンポーネントは以下のフォルダに格納されています。<br>
```
ls -l resources/views/components/auth-card.blade.php ; ls -l resources/views/components/auth-session-status.blade.php
```

<br>
　
　「<x-guest-layout>」は以下のフォルダにあります。このように「login.blade.php 」のコンポーネントは「resources/views/components/」と「app/View/Components/」配下に格納されています。<br>

```
ls -l app/View/Components/GuestLayout.php
```

<br>

　「app/View/Components/GuestLayout.php」の中に「return view('layouts.guest');」という記載があります。これは「resources/views/layouts/guest.blade.php 」を参照しています。

![image](https://user-images.githubusercontent.com/46124641/194960580-f164916e-90d6-4e90-b50b-4621c17dcda4.png)


<br>

　「resources/views/layouts/guest.blade.php 」を見てみましょう。<br>

1. 文字列を変換し、設定されている言語情報を取得。{{}}内はPHPが記述できる。
1. 「config/app.php」内のnameを参照しています。「grep name config/app.php | grep Laravel」で確認できます。
1. cssやjsのファイル
1. 別途以下に解説

![04_guest.blade.php.png](https://github.com/koishi755/public_wiki/blob/main/laravel/04_guest.blade.php.png)

<br>

　４についての解説<br>
　「resources/views/layouts/guest.blade.php 」の中に「{{ $slot }}」という記載があります。

![image](https://user-images.githubusercontent.com/46124641/194960867-6e98ccf4-2b61-4307-9007-ad270dcd8424.png)


「{{ $slot }}」には「resources/views/auth/login.blade.php」の&lt;x-guest-layout&gt;&lt;/x-guest-layout&gt;タグに挟まれた内容が表示されます。


　<br>

　「resources/views/auth/login.blade.php」には以下のようにスロットを&lt;x-slot name="logo"&gt;と記載しています。これはスロットにlogoという名前を付けています。

![image](https://user-images.githubusercontent.com/46124641/194974373-8a67db13-6176-4be4-a5cf-8d2126b42825.png)

<br>

　このスロットを使うには{{ $logo }}というように記載します。<br>
「resources/views/components/auth-card.blade.php」

![image](https://user-images.githubusercontent.com/46124641/194974804-25cd0c04-f74c-4010-b166-36924e635e1b.png)


<br>

[route()ヘルパ関数](https://readouble.com/laravel/9.x/ja/helpers.html#method-route)

　「resources/views/auth/login.blade.php」に「&lt;form method="POST" action="{{ route('login') }}"&gt;」という記載があります。これは「login」という名前のURLを作成します。<br>


## 新規登録画面

　「dashboard.blade.php」をコピーして「index.blade.php」を作成します。
```
cp -p resources/views/dashboard.blade.php resources/views/contacts/index.blade.php
```

<br>

　ここでのポイントは以下のように名前付きルートを設定しています。<br>

```
<a href="{{ route('contacts.create') }}">新規チケット</a>
```


[参照　index.blade.php](https://github.com/koishi755/public_wiki/blob/main/laravel/index.blade.php)

<br>

　ルーティングの情報を追記します。ここでは「Route::get('/create', 'create')->name('create');」追記します。<br>

```
vim routes/web.php 
```

[web.php](https://github.com/koishi755/public_wiki/blob/main/laravel/04_web.php)

<br>

　コントローラーにreturn対象のviewを指定します。
```
vim app/Http/Controllers/ContactFormController.php
```

![image](https://user-images.githubusercontent.com/46124641/195206076-affdb348-2b56-4ffe-befd-c9bbff2bdb26.png)


[ContactFormController.php](https://github.com/koishi755/public_wiki/blob/main/laravel/02_ContactFormController.php)

<br>


　[Tailblocks](https://tailblocks.cc/)を参照してフォームを作成します。
```
vim resources/views/contacts/create.blade.php
```


[create.blade.php](https://github.com/koishi755/public_wiki/blob/main/laravel/create.blade.php)

<br>


## Store

　「web.php」にStoreメソッドを呼び出すルーティングを記載します。今回は「Route::post('/', 'store')->name('store');」を追記しています。

```
vim routes/web.php
```

[web.php](https://github.com/koishi755/public_wiki/blob/main/laravel/05_web.php)

<br>


　次に「create.blade.php」にform内のactionを追記します。<br>
```
<form method="post" action="{{ route('contacts.store') }}">
```

```
vim resources/views/contacts/create.blade.php
```

[create.blade.php](https://github.com/koishi755/public_wiki/blob/main/laravel/02_create.blade.php)


<br>


　ContactForm.phpを編集します。「protected $fillable」以下を編集しています。<br>

![image](https://user-images.githubusercontent.com/46124641/195470344-40f277c5-c52c-4d59-813e-9abce0984d12.png)


```
vim app/Models/ContactForm.php
```

[ContactForm.php](https://github.com/koishi755/public_wiki/blob/main/laravel/ContactForm.php)

<br>


　ContactFormController.phpを編集します。ここではsotre関数を編集します。またモデルファイルを読み込むため「use App\Models\ContactForm;」を追記します。


![image](https://user-images.githubusercontent.com/46124641/195471062-1f7f7268-823b-41db-bfe0-d5f63bd0a862.png)


```
vim app/Http/Controllers/ContactFormController.php
```

[ContactFormController.php](https://github.com/koishi755/public_wiki/blob/main/laravel/ContactFormController.php)


<br>

　実際に入力してみます。<br>

![image](https://user-images.githubusercontent.com/46124641/195471543-1e149528-b3b5-4ff6-be45-623920a1add0.png)


　DBにデータが保存されました。<br>
![image](https://user-images.githubusercontent.com/46124641/195479116-d687be88-5a6b-4840-946d-ce7e05d9b248.png)

<br>

　
　DBの登録したデータを表示させます。まずコントローラーファイルを編集します。<br>
```
vim app/Http/Controllers/ContactFormController.php
```

<br>

　indexメソッドにContactFormからidやnameを取得する分を記載します。<br>
![image](https://user-images.githubusercontent.com/46124641/195486337-d0e169f1-0bcd-4cc9-93e0-23c3a844b270.png)

<br>

[ContactFormController.php](https://github.com/koishi755/public_wiki/blob/main/laravel/03_ContactFormController.php)
<br><br>

　「index.blade.php」にforeachでDBの内容を記載します。<br>

```
vim resources/views/contacts/index.blade.php
```
![image](https://user-images.githubusercontent.com/46124641/195588689-2d02a24f-1ba7-41cf-8d02-2a7270267d5b.png)

[index.blade.php](https://github.com/koishi755/public_wiki/blob/main/laravel/02_index.blade.php)

## 詳細画面の作成

```
vim routes/web.php 
```
　「Route::get('/{id}', 'show')->name('show');」を最終行に追記。
![image](https://user-images.githubusercontent.com/46124641/195595950-c2506a5b-a904-4aa1-abfb-31c51e5cdb3b.png)


　コントローラーにshowメソッドの処理を記載します。<br>
```
vim app/Http/Controllers/ContactFormController.php
```

![image](https://user-images.githubusercontent.com/46124641/195605891-d5982a5c-cc52-4505-abaf-72d4f7796921.png)


[ContactFormController.php](https://github.com/koishi755/public_wiki/blob/main/laravel/04_ContactFormController.php)


　「show.blade.php」を編集します。<br>
```
vim resources/views/contacts/show.blade.php
```

[show.blade.php](https://github.com/koishi755/public_wiki/blob/main/laravel/show.blade.php)

## 編集画面作成





```
vim resources/views/contacts/edit.blade.php
```


[edit.blade.php](https://github.com/koishi755/public_wiki/blob/main/laravel/https://github.com/koishi755/public_wiki/blob/main/laravel/edit.blade.php)


```
vim app/Http/Controllers/ContactFormController.php
```


[ContactFormController.php](https://github.com/koishi755/public_wiki/blob/main/laravel/05_ContactFormController.php)

　編集画面へのリンクを記載します。
```
vim resources/views/contacts/show.blade.php
```

![image](https://user-images.githubusercontent.com/46124641/195880316-394ef7b1-0f3d-4d0a-b879-805cd46bf1c5.png)

[show.blade.php](https://github.com/koishi755/public_wiki/blob/main/laravel/02_show.blade.php)


## バリエーション
　
　以下のコマンドを実行し、バリエーション用のファイルを作成します。
```
php artisan make:request StoreContactRequest
```

<br><br>

　バリエーション用のファイルを編集します。
```
vim app/Http/Requests/StoreContactRequest.php
```


