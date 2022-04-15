Sotaの有線で固定IPにする。`/etc/wpa_supplicant/wpa_cli-actions.sh`を編集。
```
if [ "$CMD" = "CONNECTED" ]; then
    kill_daemon udhcpc /var/run/udhcpc-$IFNAME.pid
    udhcpc -i $IFNAME -p /var/run/udhcpc-$IFNAME.pid -S　←ここはコメントアウトしないように注意。WLANがつながらなくなる
    ifconfig デバイス名 固定IP netmask 255.255.255.0
```

- デバイス名はifconfig -a したときに出てくるenp0s17u1u4のような文字列。
- 固定IPは例えば10.1.1.100など。