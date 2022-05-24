# インポート先のバケット作成

インポート先のバケットを作成
```
aws s3 mb s3://bucket-name
```

バケットが作成されたことを確認
```
aws s3 ls | grep bucket-name
```

```
aws s3 cp rac1.qcow2 koishi-kvm-test
```
