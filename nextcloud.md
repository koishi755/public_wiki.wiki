Nextcloud Snapパッケージをダウンロードしてシステムにインストール

```
snap install nextcloud
```

```
nextcloud.manual-install euew raul755
```

```
nextcloud.occ config:system:set trusted_domains 1 --value=*
```

```
nextcloud.occ config:system:get trusted_domains
```


```
nextcloud.enable-https self-signed
```

```
ufw allow 80,443/tcp
```

```
apt install lvm2
```

```
pvscan 
```

```
vgscan 
```


```
lvscan
```

```
lvchange -ay /dev/nextcloud_data/nextcloud_lv
```

```
mount /dev/nextcloud_data/nextcloud_lv /var/snap/nextcloud/common/nextcloud/data
```


