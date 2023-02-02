文字列のトリミング

```.py
test = '  abc  '
test.strip()
print(test)
```
<br>

文字列の存在確認

```.py
test_str = 'JavaScriptとPython'
str_check = 'Python' in test_str
if str_check == True:
    print('Pythonが含まれています')
```
<br>


文字列を時刻型に変換
```.py
import datetime

test_date = '20211015'
test_date = datetime.datetime.strptime(test_date, '%Y%m%d')
result = type(test_date)
pritn(f'型は{result}です。')
```
<br>
２日前の日付か判定

```.py
two_day_ago = datetime.datetime.today() - datetime.timedelta(days=2)
if two_day_ago >= test_date:
    print('test_dateは２日前の日付です。')
```
<br>

日付を文字列に変換
```.py
import datetime
now = datetime.datetime.now()
today = f"{now:%Y-%m-%d %H:%M:%S}"
```

Linux環境で実行
```.py
#! /usr/bin/python3
import os

print('Hello')
path = '/root/batch/uesr.txt'
f = open(path, 'w')
f.write('') 
f.close()
```