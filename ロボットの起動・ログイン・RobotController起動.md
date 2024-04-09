### Sotaにログイン
- PC上でコマンドプロンプトを開く
- `ssh root@192.168.11.10`を入力。ただし、「192.168.11.10」の部分は実際のSotaのIPアドレスを入力。
- passwordは`edison00`。passwordで入力した文字は見えないが入力自体はされている。
- 新しいIPアドレスが変更されていた場合、以下のような表示が出ることがある。
```
The authenticity of host '...' can't be established.
RSA key fingerprint is SHA256:....
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
- これはSSHサーバが本当に接続したいSSHサーバかどうかを確認するメッセージである。これが表示された場合、`yes`と入力。

### RobotControllerの起動と終了
- Sotaにログインしている状態で、以下を実行。
- `cd ~/RobotController_bin`を入力。
- `java -jar RobotController.jar`を入力。
- 実行後、サーボモーターに電流が入り軸が固定される。この状態になると、外部のクライアントプログラムからのコマンドを受けつけられる。
- RobotControllerを終了する時は`ctrl + c`を入力。
- SSHを終了するには、`exit`を入力。
