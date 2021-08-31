### SQL server 認証で接続
```
sqlcmd -S [サーバー名] -U [ユーザー名] -P [パスワード]
```

### DBへの接続
```
USE [DB名];
```

```
go
```


### クエリの実行結果をファイルにアウトプット
```
sqlcmd -E -S [サーバー] -d [DB名] -i [SQLファイル名] -s, -W -h -1 -o [出力ファイル名]
```

<br>
実行例

```
sqlcmd -E -S 192.168.10.60 -d TEST_DB -i test.sql -s, -W -h -1 -o result.csv
```