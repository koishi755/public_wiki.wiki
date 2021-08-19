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
enp0s25 ethernet  接続済み  有線接続 1
lo      loopback  管理無し  --
```
<br>


### 接続確認<br>

```
nmcli connection show
```
```
NAME        UUID                                  TYPE      DEVICE
有線接続 1  07e33c91-dd42-3f00-aabe-6d510106fab7  ethernet  enp0s25 
```

<br>

### 不要な接続を削除

```
sudo nmcli connection delete "有線接続 1"
```

<br>

### ブリッジ接続作成<br>

```
sudo nmcli connection add type bridge con-name test ifname br0
```

<br>

### ブリッジのSTPを無効化<br>

```
sudo nmcli connection modify test bridge.stp no
```

<br>

### IPアドレスとゲートウェイの設定<br>
```
sudo nmcli connection modify test ipv4.method manual ipv4.addresses 192.168.10.40/24 ipv4.gateway 192.168.10.11. 
```

<br>

### 物理デバイスの追加

```
sudo nmcli connection add type bridge-slave con-name test_slave-enp0s25 ifname enp0s25 master br0
```

<br>

### 接続の有効化

```
sudo nmcli connection down test ; sudo nmcli connection up test
```

<br>

### KVMのNIC設定
以下のようにブリッジbr0:ホストデバイス enp0s25を選択します。


![](https://github.com/koishi755/public_linux/blob/main/kvm_nic.png)
