文字列のトリミング

```
test = '  abc  '
test.strip()
pritn(test)
```

文字列を時刻型に変換
```
import datetime

test_date = '20211015'
test_date = datetime.datetime.strptime(test_date, '%Y%m%d')
result = type(test_date)
pritn(result)
```