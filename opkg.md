# opkg

### フィードの設定

```
cd /etc/opkg
curl http://nonnoise.github.io/Edison/_sources/Edison/base-feeds.conf -o base-feeds.conf
curl http://nonnoise.github.io/Edison/_sources/Edison/intel-iotdk.conf -o intel-iotdk.conf
curl http://nonnoise.github.io/Edison/_sources/Edison/mraa-upm.conf -o mraa-upm.conf
```

### パッケージリストのアップデート
opkg update

### インストール可能なパッケージリストの表示
opkg list

### パッケージのインストール
opkg install *a-package*


