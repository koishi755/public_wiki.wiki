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
```
DEVICE  TYPE      STATE     CONNECTION
eth0    ethernet  接続済み  有線接続 1
lo      loopback  管理無し  --
```



<br>
### 

