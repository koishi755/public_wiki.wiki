文字列のトリミング

```
test = '  abc  '
test.strip()
print(test)
```

文字列の存在確認

```
test_str = 'JavaScriptとPython'
str_check = 'Python' in test_str
if str_check == True:
    print('Pythonが含まれています')


```



文字列を時刻型に変換
```
import datetime

test_date = '20211015'
test_date = datetime.datetime.strptime(test_date, '%Y%m%d')
result = type(test_date)
pritn(result)
```