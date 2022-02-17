# 1. 物理ボリュームの作成

現在の状況を確認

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

&euro;
