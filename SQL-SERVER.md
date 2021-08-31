### SQL server 認証で接続
-Sを-EにするとWindows認証になる

```
sqlcmd -S [サーバー名] -U [ユーザー名] -P [パスワード]
```

<br>
実行例

```
sqlcmd -S 192.168.10.60 -U sa -P P@ssw0rd
```


<br>

### DBへの接続
```
USE [DB名];
```

```
go
```

<br>

### テーブルの作成

```
CREATE TABLE [テーブル名]
(
    [列名１] [データ型],
    [列名２] [データ型],
    [列名３] [データ型]
);
```

<br>
実行例

```
CREATE TABLE STUDENT
(
    name varchar(50),
    age float,
    class varchar(50)
);
```

<br>

### テーブルの削除
```
DROP TABLE [テーブル名];
```

<br>

### テーブルにデータを追加
```
INSERT INTO [テーブル名](
    [列名１],
    [列名２]
)
VALUES(
    [値１],
    [値２]
);
```

<br>

実行例
```
INSERT INTO STUDENT(
    name,
    age,
    class
)
VALUES(
    "koishi",
    16,
    "1-A"
);
```


<br>

### クエリの実行結果をファイルにアウトプット
```
sqlcmd -S [サーバー] -d [DB名] -i [SQLファイル名] -s, -W -h -1 -o [出力ファイル名]
```

<br>
実行例

```
sqlcmd -S 192.168.10.60 -U sa -P P@ssw0rd -d TEST_DB -i test.sql -s ',' -W -h -1 -o result.csv
```


### パスワード変更
```
sp_password @new='P@ssw0rd', @loginame='sa';
```