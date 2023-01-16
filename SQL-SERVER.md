### 入力または出力のオプション
| オプション | 説明 |
-|-
|-i|SQL ステートメントまたはストアド プロシージャのバッチを含むファイルを指定します。 複数のファイルを指定すると、それらのファイルは順番に読み取られて処理されます。 ファイル名とファイル名の間には空白を使用しないでください。 sqlcmd により、最初に、指定したすべてのファイルが存在しているかどうかがチェックされます。 1 つ以上のファイルが存在していない場合は、 sqlcmd は終了します。 -i と -Q/-q オプションは同時に使用できません。|
|-o|sqlcmd からの出力を受信するファイルを指定します。|

### 書式設定のオプション
| オプション | 説明 |
-|-
| -h | 列ヘッダーの間に出力する行数を指定します。 既定では、各クエリの結果に対して、ヘッダーは 1 つだけ表示されます。 このオプションにより、 sqlcmd スクリプト変数 SQLCMDHEADERS が設定されます。 ヘッダーを出力しない場合は、 -1 を指定します。 有効でない値があると、 sqlcmd はエラー メッセージを生成してから終了します。 |
| -s | 列の区切り文字を指定します。 既定では、空白になっています。 このオプションにより、 sqlcmd スクリプト変数 SQLCMDCOLSEP が設定されます。 アンパサンド (&)、セミコロン (;) など、オペレーティング システムで特別な意味を持つ文字を使用する場合は、その文字を引用符 (") で囲みます。 列の区切り文字には、任意の 8 ビットの文字を指定できます。 |
| -W |このオプションは、列から後続の空白を削除します。 他のアプリケーションにエクスポートするデータを準備するときは、 -s オプションと同時にこのオプションを使用します。 -y または -Y オプションと共には使用できません。 |

<br>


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
### DBの作成
```
CREATE DATABASE [DB名];
```

```
CREATE DATABASE testdb;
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
    id int,
    name varchar(50),
    age float,
    class varchar(50)
);
```

<br>

### テーブルの存在確認

```
select name from sys.objects where name='[テーブル名]' ;
```

実行例
```
select name from sys.objects where name='STUDENT' ;
```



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
    id,
    name,
    age,
    class
)
VALUES(
    1,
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

<br>

test.sqlの中

```
SET NOCOUNT ON;

SELECT * FROM dbo.student;
```


### パスワード変更
```
sp_password @new='P@ssw0rd', @loginame='sa';
```

<br>

## Transact-SQL
### 変数の定義

```
DECLARE @[変数名] [データ型];
```

### 変数に値をセット
```
SET @[変数名] = [値];
```

```
SELECT @[変数名] = [値];
```

<br>

```
DECLARE @name varchar(50);
SELECT @name = name FROM dbo.STUDENT
WHERE id = 1;
PRINT @name;
```

<br>

### 演算
変数は演算子を用いて演算が可能です。

```
DECLARE @a INT;
SET @a = 10;

DECLARE @b INT;
SET @b = 20;

DECLARE @answer INT;
SET @answer = @a + @b;

PRINT @answer;
```

#### 文字列の結合


```
DECLARE @c varchar(50);
SET @c = 'テスト';

DECLARE @d varchar(50);
SET @d = '結合';

DECLARE @answer varchar(50);
SET @answer = @c + @d;

PRINT @answer;
```

### ストアドプロシージャ

ストアドプロシージャの作成
```
CREATE PROCEDURE [ストアドプロシージャ名]
[] [],
[] []

AS
BEGIN
  (クエリ群)
END
```

<br>

実行例

```
CREATE PROCEDURE STUDENT_PROCEDURE
@param1 INT,
@param2 INT,
@param3 INT = 3

AS
BEGIN
  SET NOCOUNT ON;
  
  BEGIN TRY

-- データの取得
  SELECT
    id,
    name
  FROM
    STUDENT
  WHERE
    id = @param1
  END TRY

-- 発生したエラーを取得
  BEGIN CATCH
  SELECT
    ERROR_NUMBER() AS err_num

  END CATCH

-- 正常終了返す
  RETURN 0;

END
```

<br>

### ストアドプロシージャの実行

```
EXECUTE [ストアドプロシージャ名] [パラメータ１], [パラメータ２];
```

```
EXECUTE STUDENT_PROCEDURE 1, 0;
```

<br>


### ストアドプロシージャの取得

```
SELECT * FROM sys.objects
WHERE type = 'P';
```

### ストアドプロシージャの削除
```
DROP PROCEDURE [ストアドプロシージャ名];
```
<br>

実行例

```
DROP PROCEDURE STUDENT_PROCEDURE;
```


<br>


### ストアドプロシージャの構造を取得
#### 1.SQLファイルを作成

get.sqlを作成。

```
EXECUTE sp_helptext @objname = '$(param1)';
```

#### 2.実行結果をファイルに出力

以下の例では、「STUDENT_PROCEDURE.sql」というファイルに結果を取得

```
$object_name = "STUDENT_PROCEDURE"
sqlcmd -S 192.168.10.60 -U sa -P P@ssw0rd -d TEST_DB -i get.sql -v param1=$object_name　-s ',' -W -h -1 -o "$object_name.sql"
```

[気になる](https://www.it-mure.jp.net/ja/sql-server/sql-server-2012%EF%BC%9A%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%8B%E3%82%89%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E7%94%9F%E6%88%90%E3%81%99%E3%82%8B/l958327940/)

# Index 

全てのIndexを取得

```
SELECT	S.name AS SchemaName,
	O.name AS ObjectName,
	I.name AS IndexName,
	I.type_desc AS IndexTypeDesc,
	I.is_primary_key AS IsPrimaryKey,
	I.is_unique AS IsUnique,
	I.is_disabled AS IsDisabled
FROM	sys.indexes AS I
	   INNER JOIN sys.objects AS O
	      ON I.object_id = O.object_id
	   INNER JOIN sys.schemas AS S
	      ON O.schema_id = S.schema_id
WHERE	I.index_id > 0
	AND O.is_ms_shipped = 0
ORDER BY S.name,
	 O.name,
	 I.name;
```

# バージョン６
環境設定は以下から
![環境設定](https://github.com/koishi755/public_wiki/blob/main/%E7%94%BB%E5%83%8F/SQL2.png)

<br>

# sqlcmdｎインストール
[インストーラー](https://docs.microsoft.com/ja-jp/sql/tools/sqlcmd-utility?view=sql-server-ver15)