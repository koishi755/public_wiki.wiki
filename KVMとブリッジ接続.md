# 外部のPCからKVMへの接続<br>
他の物理PCからKVM内のVMにアクセスできなかったので、解決方法をメモ。<br>
KVMのデフォルトのネットワーク設定はNATになっているので、ブリッジを作成して接続しています。

<br>

## ネットワーク構成　<br>
ネットワークは以下のような構成になります。<br>
KVM内に仮想ブリッジを作成してWindowsとSUSEを同じネットワークに所属させます。<br>

![](https://github.com/koishi755/public_linux/blob/main/kvm.JPG)

## Ubuntuでの操作<br>
### 1.デバイスの確認
以下の実行例では、enp0s25 というデバイスに有線接続 1という接続が存在していることが分かります。<br>


```
nmcli device
```

```
DEVICE  TYPE      STATE     CONNECTION
enp0s25 ethernet  接続済み  有線接続 1
lo      loopback  管理無し  --
```
<br>


### 2.接続確認<br>
こちらも同じような確認ですね。
<br>

```
nmcli connection show
```

```
NAME        UUID                                  TYPE      DEVICE
有線接続 1  07e33c91-dd42-3f00-aabe-6d510106fab7  ethernet  enp0s25 
```

<br>

### 3.不要な接続を削除
漢字の接続名とか分かりにくいので削除しました。<br>


```
sudo nmcli connection delete "有線接続 1"
```





<br>
以下のようにUUIDを指定しても削除できます。

```
sudo nmcli connection delete 07e33c91-dd42-3f00-aabe-6d510106fab7
```


<br>

### 4.ブリッジ接続作成<br>
ブリッジ接続を作成します。<br>
オプションとnmcli connection show　で表示される対応は以下の通りです。<br>
con-name　→　NAME<br>
ifname 　→　DEVICE<br>


```
sudo nmcli connection add type bridge con-name test ifname br0
```

```
NAME                UUID                                  TYPE      DEVICE
aterm-2747a7-g      fbb692e7-2317-46b9-a71d-4d5e2861efcb  wifi      wlp2s0
test                147f9196-3eb9-4ae4-ba60-1a1c08054170  bridge    br0
test_slave-enp0s25  9266768f-00fd-4e9e-b82b-e9b0135fecac  ethernet  enp0s25
```

<br>

### 5.ブリッジのSTPを無効化<br>

```
sudo nmcli connection modify test bridge.stp no
```

<br>

### 6.IPアドレスとゲートウェイの設定<br>
```
sudo nmcli connection modify test ipv4.method manual ipv4.addresses 192.168.10.40/24 ipv4.gateway 192.168.10.1
```

ゲートウェイを設定しない場合
```
sudo nmcli connection modify test ipv4.method manual ipv4.addresses 172.16.0.10
```

<br>

### 7.物理デバイスの追加

```
sudo nmcli connection add type bridge-slave con-name test_slave-enp0s25 ifname enp0s25 master br0
```

<br>

### 8.接続の有効化

```
sudo nmcli connection down test ; sudo nmcli connection up test
```

<br>

### 9.KVMのNIC設定
以下のようにブリッジbr0:ホストデバイス enp0s25を選択します。


![](https://github.com/koishi755/public_linux/blob/main/kvm_nic.png)

<br>

## SUSEでの操作
### 1.デバイスの確認など
Ubuntuで行った、以下の作業を行う<br>
1.デバイスの確認<br>
2.接続確認<br>
3.不要な接続を削除<br>
<br>

### 2.接続の追加
以下のように接続を追加します。今回はtypeがethernetとなっているので注意が必要です。

```
sudo nmcli connection add type ethernet con-name test ifname eth0
```

<br>

### 3.IPアドレスの設定

```
sudo nmcli connection modify test ipv4.method manual ipv4.addresses 192.168.10.50/24 
```

<br>

### 4.接続の有効化

```
sudo nmcli connection down test ; sudo nmcli connection up test
```

<br>

## Windowsでの操作
### 1.IPアドレスの設定
Ubuntu、SUSEと同じネットワークになるようにIPアドレスを設定します。<br>
今回は192.168.10.30/24としています。<br>

<br>

### 2.接続確認
pingで疎通確認してみましょう。

```
ping 192.168.10.50
```

これでWindowsからSUSEへ疎通できたと思います。

<br>

## その他確認
### ブリッジの確認

以下のコマンドでブリッジの状態を確認できます。

```
brctl show
```

```
bridge name     bridge id               STP enabled     interfaces
br0             8000.b86b23007079       no              enp0s25
                                                        vnet0
```

<br>

### 接続に紐づいているIPアドレスの確認
IPアドレスの確認は以下のようにgrepして確認すると分かりやすいかもしれないです。<br>

```
nmcli connection show test | grep ipv4
```

```
ipv4.method:                            manual
ipv4.dns:                               --
ipv4.dns-search:                        --
ipv4.dns-options:                       --
ipv4.dns-priority:                      0
ipv4.addresses:                         192.168.10.40/24
ipv4.gateway:                           192.168.10.1
ipv4.routes:                            --
ipv4.route-metric:                      -1
ipv4.route-table:                       0 (unspec)
ipv4.routing-rules:                     --
ipv4.ignore-auto-routes:                いいえ
ipv4.ignore-auto-dns:                   いいえ
ipv4.dhcp-client-id:                    --
ipv4.dhcp-iaid:                         --
ipv4.dhcp-timeout:                      0 (default)
ipv4.dhcp-send-hostname:                はい
ipv4.dhcp-hostname:                     --
ipv4.dhcp-fqdn:                         --
ipv4.dhcp-hostname-flags:               0x0 (none)
ipv4.never-default:                     いいえ
ipv4.may-fail:                          はい
ipv4.dad-timeout:                       -1 (default)
```

### 有線接続作成
```
sudo nmcli connection add type ethernet con-name enp0s25_con ifname enp0s25
sudo nmcli connection modify enp0s25_con ipv4.method manual ipv4.addresses 192.168.10.20/24
sudo nmcli connection down enp0s25_con ; sudo nmcli connection up enp0s25_con
```


