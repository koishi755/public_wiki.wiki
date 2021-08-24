### lspci

lspciは、システム内のPCIバスとそれに接続されたデバイスに関する情報を表示するユーティリティです。

| オプション | 説明 |
-|-
| TD1 | TD3 |
| TD2 | TD4 |



```
lspci
```

```
[root@localhost ~]# lspci
00:00.0 Host bridge: Intel Corporation 440FX - 82441FX PMC [Natoma] (rev 02)
00:01.0 ISA bridge: Intel Corporation 82371SB PIIX3 ISA [Natoma/Triton II]
00:01.1 IDE interface: Intel Corporation 82371SB PIIX3 IDE [Natoma/Triton II]
00:01.3 Bridge: Intel Corporation 82371AB/EB/MB PIIX4 ACPI (rev 03)
00:02.0 VGA compatible controller: Red Hat, Inc. QXL paravirtual graphic card (rev 04)
00:03.0 Ethernet controller: Red Hat, Inc Virtio network device
00:04.0 Audio device: Intel Corporation 82801FB/FBM/FR/FW/FRW (ICH6 Family) High Definition Audio Controller (rev 01)
00:05.0 USB controller: Intel Corporation 82801I (ICH9 Family) USB UHCI Controller #1 (rev 03)
00:05.1 USB controller: Intel Corporation 82801I (ICH9 Family) USB UHCI Controller #2 (rev 03)
00:05.2 USB controller: Intel Corporation 82801I (ICH9 Family) USB UHCI Controller #3 (rev 03)
00:05.7 USB controller: Intel Corporation 82801I (ICH9 Family) USB2 EHCI Controller #1 (rev 03)
00:06.0 Communication controller: Red Hat, Inc Virtio console
00:07.0 SCSI storage controller: Red Hat, Inc Virtio block device
00:08.0 Unclassified device [00ff]: Red Hat, Inc Virtio memory balloon
00:09.0 SCSI storage controller: Red Hat, Inc Virtio SCSI
```
<br>


特定のデバイスの詳細情報を確認するには以下のように実行します。
```
lspci -v -s 00:09.0
```


```
[root@localhost ~]# lspci -v -s 00:09.0
00:09.0 SCSI storage controller: Red Hat, Inc Virtio SCSI
        Subsystem: Red Hat, Inc Device 0008
        Physical Slot: 9
        Flags: bus master, fast devsel, latency 0, IRQ 10
        I/O ports at c100 [size=64]
        Memory at fc09a000 (32-bit, non-prefetchable) [size=4K]
        Memory at febfc000 (64-bit, prefetchable) [size=16K]
        Capabilities: [98] MSI-X: Enable+ Count=4 Masked-
        Capabilities: [84] Vendor Specific Information: Len=14 <?>
        Capabilities: [70] Vendor Specific Information: Len=14 <?>
        Capabilities: [60] Vendor Specific Information: Len=10 <?>
        Capabilities: [50] Vendor Specific Information: Len=10 <?>
        Capabilities: [40] Vendor Specific Information: Len=10 <?>
        Kernel driver in use: virtio-pci
        Kernel modules: virtio_pci
```

[参考](https://qiita.com/KenjiOtsuka/items/34c0476307103b21f6c7)

![aaa](https://www.dmm.co.jp/service/digitalapi/-/html5_player/=/cid=apad00048/mtype=AhRVShI_/service=digital/floor=videoa/mode=/)