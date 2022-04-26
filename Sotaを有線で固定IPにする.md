Sotaの有線で固定IPにする。`/etc/wpa_supplicant/wpa_cli-actions.sh`を編集。
```
if [ "$CMD" = "CONNECTED" ]; then
    kill_daemon udhcpc /var/run/udhcpc-$IFNAME.pid
    udhcpc -i $IFNAME -p /var/run/udhcpc-$IFNAME.pid -S　←ここはコメントアウトしないように注意。WLANがつながらなくなる
    ifconfig デバイス名 固定IP netmask 255.255.255.0
```

- デバイス名はifconfig -a したときに出てくるenp0s17u1u4のような文字列。
- 固定IPは例えば10.1.1.100など。

# 注意
有線の固定IPを取得するには、一度だけ**Wifiに接続する**必要がある。（Wifiに接続する処理をしないと固定化の処理が実行されないため）

そのため、Wifiに接続できない場合は、スマホのテザリングを使って、[接続用QRコード作成サイト](https://sota.vstone.co.jp/home/wi-fi_qrcode/)でQRコードを作成し、それをSotaに読ませて、最初だけWifiに接続する。その後IPを確認すると「10.1.1.10x」になっている。