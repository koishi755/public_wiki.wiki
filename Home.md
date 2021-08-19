# 外部のPCからKVMへの接続<br>
<br>

## ネットワーク構成　<br>
ネットワークは以下のような構成になります。<br>
KVM内に仮想ブリッジを作成してWindowsとSUSEを同じネットワークに所属させます。<br>

![](https://github.com/koishi755/public_linux/blob/main/kvm.JPG)

## Ubntuでの操作<br>
### デバイスの確認
```
nmcli device
```
