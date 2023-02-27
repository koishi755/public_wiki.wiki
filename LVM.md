# 1. 物理ボリュームの作成

現在のストレージ状況を確認

```
lsblk
```

<pre>
NAME            MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sr0              11:0    1 1024M  0 rom  
vda             252:0    0   20G  0 disk 
 ├vda1          252:1    0    1G  0 part /boot
 └vda2          252:2    0   19G  0 part 
   ├centos-root 253:0    0   17G  0 lvm  /
   └centos-swap 253:1    0    2G  0 lvm  [SWAP]
vdb             252:16   0    5G  0 disk 
vdc             252:32   0    1G  0 disk 
vdd             252:48   0    2G  0 disk 
</pre>

PV（物理ボリューム）の状態を確認

```
pvdisplay
```

<pre>
  --- Physical volume ---
  PV Name               /dev/vda2
  VG Name               centos
  PV Size               <19.00 GiB / not usable 3.00 MiB
  Allocatable           yes (but full)
  PE Size               4.00 MiB
  Total PE              4863
  Free PE               0
  Allocated PE          4863
  PV UUID               u2wupu-MQxg-Kz5h-Yd8B-H8dc-Nwt5-Ej9AUN
</pre>

PVの作成

```
pvcreate /dev/vdb /dev/vdc
```

<pre>
[root@localhost ~]# pvcreate /dev/vdb /dev/vdc
  Physical volume "/dev/vdb" successfully created.
  Physical volume "/dev/vdc" successfully created.
</pre>


PVの状態を確認
<pre>
[root@localhost ~]# pvdisplay 
  --- Physical volume ---
  PV Name               /dev/vda2
  VG Name               centos
  PV Size               <19.00 GiB / not usable 3.00 MiB
  Allocatable           yes (but full)
  PE Size               4.00 MiB
  Total PE              4863
  Free PE               0
  Allocated PE          4863
  PV UUID               u2wupu-MQxg-Kz5h-Yd8B-H8dc-Nwt5-Ej9AUN
   
  "/dev/vdc" is a new physical volume of "1.00 GiB"
  --- NEW Physical volume ---
  PV Name               /dev/vdc
  VG Name               
  PV Size               1.00 GiB
  Allocatable           NO
  PE Size               0   
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               Y7QS6X-PkHe-Z5MU-S4l2-StM4-Hrzj-6onQpG
   
  "/dev/vdb" is a new physical volume of "5.00 GiB"
  --- NEW Physical volume ---
  PV Name               /dev/vdb
  VG Name               
  PV Size               5.00 GiB
  Allocatable           NO
  PE Size               0   
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               ev1q3X-dCQo-ZrTM-C85c-dJT1-Sc0b-q0KxdY
</pre>

PVの状態を確認

```
pvscan
```

<pre>
[root@localhost ~]# pvscan 
  PV /dev/vda2   VG centos          lvm2 [<19.00 GiB / 0    free]
  PV /dev/vdc                       lvm2 [1.00 GiB]
  PV /dev/vdb                       lvm2 [5.00 GiB]
  Total: 3 [<25.00 GiB] / in use: 1 [<19.00 GiB] / in no VG: 2 [6.00 GiB]
</pre>


# 2. ボリュームグループの作成

```
vgcreate testvg /dev/vdb /dev/vdc
```

<pre>
[root@localhost ~]# vgcreate testvg /dev/vdb /dev/vdc
  Volume group "testvg" successfully created
</pre>

VGが作成されたことを確認
```
vgdisplay testvg
```


<pre>
[root@localhost ~]# vgdisplay testvg
  --- Volume group ---
  VG Name               testvg
  System ID             
  Format                lvm2
  Metadata Areas        2
  Metadata Sequence No  1
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                0
  Open LV               0
  Max PV                0
  Cur PV                2
  Act PV                2
  VG Size               5.99 GiB
  PE Size               4.00 MiB
  Total PE              1534
  Alloc PE / Size       0 / 0   
  Free  PE / Size       1534 / 5.99 GiB
  VG UUID               gCJhhD-wWZy-5dGl-teua-xhaP-deNh-ZRkT7B
</pre>

<pre>
[root@localhost ~]# vgdisplay 
  --- Volume group ---
  VG Name               centos
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  3
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                2
  Open LV               2
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <19.00 GiB
  PE Size               4.00 MiB
  Total PE              4863
  Alloc PE / Size       4863 / <19.00 GiB
  Free  PE / Size       0 / 0   
  VG UUID               pojh7M-XgPI-43P9-8U4k-s0hr-IWYC-9tUcJC
   
  --- Volume group ---
  VG Name               testvg
  System ID             
  Format                lvm2
  Metadata Areas        2
  Metadata Sequence No  1
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                0
  Open LV               0
  Max PV                0
  Cur PV                2
  Act PV                2
  VG Size               5.99 GiB
  PE Size               4.00 MiB
  Total PE              1534
  Alloc PE / Size       0 / 0   
  Free  PE / Size       1534 / 5.99 GiB
  VG UUID               gCJhhD-wWZy-5dGl-teua-xhaP-deNh-ZRkT7B
</pre>

# 3. 論理ボリュームの作成

```
lvcreate -L 500M -n lv01 testvg 
```

```
lvcreate -L 300M -n lv02 testvg 
```

<pre>
[root@localhost ~]# lvcreate -L 500M -n lv01 testvg 
  Logical volume "lv01" created.
[root@localhost ~]# 
[root@localhost ~]# 
[root@localhost ~]# lvcreate -L 300M -n lv02 testvg 
  Logical volume "lv02" created.
</pre>

```
lvdisplay
```

<pre>
[root@localhost ~]# lvdisplay 
  --- Logical volume ---
  LV Path                /dev/centos/swap
  LV Name                swap
  VG Name                centos
  LV UUID                DPDS6z-YtFl-AUeC-Is41-owyk-Vyhj-8s3lrh
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-02-08 17:46:12 +0900
  LV Status              available
  # open                 2
  LV Size                2.00 GiB
  Current LE             512
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           253:1
   
  --- Logical volume ---
  LV Path                /dev/centos/root
  LV Name                root
  VG Name                centos
  LV UUID                JdAqW8-AkXy-OgQQ-FOQM-9yV9-D2nC-5tMvd1
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-02-08 17:46:12 +0900
  LV Status              available
  # open                 1
  LV Size                <17.00 GiB
  Current LE             4351
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           253:0
   
  --- Logical volume ---
  LV Path                /dev/testvg/lv01
  LV Name                lv01
  VG Name                testvg
  LV UUID                LjKEIi-w0js-BGQS-q6Nm-QftW-Tx6G-hpQFXN
  LV Write Access        read/write
  LV Creation host, time localhost.localdomain, 2022-02-17 15:21:18 +0900
  LV Status              available
  # open                 0
  LV Size                500.00 MiB
  Current LE             125
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           253:2
   
  --- Logical volume ---
  LV Path                /dev/testvg/lv02
  LV Name                lv02
  VG Name                testvg
  LV UUID                pwgAtf-EUJb-Ag4Z-zoO9-2JhH-lK93-yAtSI5
  LV Write Access        read/write
  LV Creation host, time localhost.localdomain, 2022-02-17 15:21:34 +0900
  LV Status              available
  # open                 0
  LV Size                300.00 MiB
  Current LE             75
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           253:3
</pre>


# 4. ファイルシステムの作成

```
mkfs.xfs /dev/testvg/lv01
```

<pre>
[root@localhost ~]# mkfs.xfs /dev/testvg/lv01
meta-data=/dev/testvg/lv01       isize=512    agcount=4, agsize=32000 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=0, sparse=0
data     =                       bsize=4096   blocks=128000, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal log           bsize=4096   blocks=855, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
</pre>

# 5. マウント

```
mkdir /lv01_mount
```
```
mount /dev/testvg/lv01 /lv01_mount
```

<pre>
[root@localhost ~]# df -h
ファイルシス            サイズ  使用  残り 使用% マウント位置
devtmpfs                  1.8G     0  1.8G    0% /dev
tmpfs                     1.9G     0  1.9G    0% /dev/shm
tmpfs                     1.9G  9.4M  1.8G    1% /run
tmpfs                     1.9G     0  1.9G    0% /sys/fs/cgroup
/dev/mapper/centos-root    17G  9.8G  7.3G   58% /
/dev/vda1                1014M  184M  831M   19% /boot
tmpfs                     370M   12K  370M    1% /run/user/42
tmpfs                     370M     0  370M    0% /run/user/1000
/dev/mapper/testvg-lv01   497M   26M  472M    6% /lv01_mount
</pre>


# 6. ボリュームグループの追加

追加するPVを作成する
```
pvcreate /dev/vdd
```

作成したPVをボリュームグループへ追加
```
vgextend testvg /dev/vdd
```

<pre>
[root@localhost ~]# vgdisplay 
  --- Volume group ---
  VG Name               centos
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  3
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                2
  Open LV               2
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <19.00 GiB
  PE Size               4.00 MiB
  Total PE              4863
  Alloc PE / Size       4863 / <19.00 GiB
  Free  PE / Size       0 / 0   
  VG UUID               pojh7M-XgPI-43P9-8U4k-s0hr-IWYC-9tUcJC
   
  --- Volume group ---
  VG Name               testvg
  System ID             
  Format                lvm2
  Metadata Areas        2
  Metadata Sequence No  3
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                2
  Open LV               1
  Max PV                0
  Cur PV                2
  Act PV                2
  VG Size               5.99 GiB
  PE Size               4.00 MiB
  Total PE              1534
  Alloc PE / Size       200 / 800.00 MiB
  Free  PE / Size       1334 / 5.21 GiB
  VG UUID               gCJhhD-wWZy-5dGl-teua-xhaP-deNh-ZRkT7B


[root@localhost ~]# pvcreate /dev/vdd
  Physical volume "/dev/vdd" successfully created.


[root@localhost ~]# vgextend testvg /dev/vdd
  Volume group "testvg" successfully extended

[root@localhost ~]# vgdisplay 
  --- Volume group ---
  VG Name               centos
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  3
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                2
  Open LV               2
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <19.00 GiB
  PE Size               4.00 MiB
  Total PE              4863
  Alloc PE / Size       4863 / <19.00 GiB
  Free  PE / Size       0 / 0   
  VG UUID               pojh7M-XgPI-43P9-8U4k-s0hr-IWYC-9tUcJC
   
  --- Volume group ---
  VG Name               testvg
  System ID             
  Format                lvm2
  Metadata Areas        3
  Metadata Sequence No  4
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                2
  Open LV               1
  Max PV                0
  Cur PV                3
  Act PV                3
  VG Size               <7.99 GiB
  PE Size               4.00 MiB
  Total PE              2045
  Alloc PE / Size       200 / 800.00 MiB
  Free  PE / Size       1845 / <7.21 GiB
  VG UUID               gCJhhD-wWZy-5dGl-teua-xhaP-deNh-ZRkT7B
</pre>


# 7. LVの追加

```
lvextend -L +200M /dev/testvg/lv01
```


<pre>
[root@localhost ~]# lvextend -L +200M /dev/testvg/lv01
  Size of logical volume testvg/lv01 changed from 500.00 MiB (125 extents) to 700.00 MiB (175 extents).
  Logical volume testvg/lv01 successfully resized.
</pre>


# ファイルシステムの拡張

```
xfs_growfs /lv01_mount/
```

ファイルシステムがext2、ext3、ext4の場合はresize2fsを使う　<br>
ファイルシステムの種類は　df -T　で確認

```
resize2fs /lv01_mount/
```

<pre>
[root@localhost ~]# df -h
ファイルシス            サイズ  使用  残り 使用% マウント位置
devtmpfs                  1.8G     0  1.8G    0% /dev
tmpfs                     1.9G     0  1.9G    0% /dev/shm
tmpfs                     1.9G  9.4M  1.8G    1% /run
tmpfs                     1.9G     0  1.9G    0% /sys/fs/cgroup
/dev/mapper/centos-root    17G  9.8G  7.3G   58% /
/dev/vda1                1014M  184M  831M   19% /boot
tmpfs                     370M   12K  370M    1% /run/user/42
tmpfs                     370M     0  370M    0% /run/user/1000
/dev/mapper/testvg-lv01   497M   26M  472M    6% /lv01_mount


[root@localhost ~]# xfs_growfs /lv01_mount/


meta-data=/dev/mapper/testvg-lv01 isize=512    agcount=4, agsize=32000 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=0 spinodes=0
data     =                       bsize=4096   blocks=128000, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal               bsize=4096   blocks=855, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 128000 to 179200


[root@localhost ~]# df -hT
ファイルシス            タイプ   サイズ  使用  残り 使用% マウント位置
devtmpfs                devtmpfs   1.8G     0  1.8G    0% /dev
tmpfs                   tmpfs      1.9G     0  1.9G    0% /dev/shm
tmpfs                   tmpfs      1.9G  9.4M  1.8G    1% /run
tmpfs                   tmpfs      1.9G     0  1.9G    0% /sys/fs/cgroup
/dev/mapper/centos-root xfs         17G  9.8G  7.3G   58% /
/dev/vda1               xfs       1014M  184M  831M   19% /boot
tmpfs                   tmpfs      370M   12K  370M    1% /run/user/42
tmpfs                   tmpfs      370M     0  370M    0% /run/user/1000
/dev/mapper/testvg-lv01 xfs        697M   26M  672M    4% /lv01_mount
</pre>




pvscan
vgscan
lvscan

lvchange -ay <lvscanで見つけたLVM>