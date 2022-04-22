### はじめに
NVIDIAのGPUを用いて深層学習を用いた人物追跡を行う方法について説明する。
CUDA on WSLを利用するので、その設定についても説明する。

### 事前準備
- Windows11にアップグレードする。
  - 更新プログラムの確認を何度も行い最新の状態にする。
  - [公式ページ](https://www.microsoft.com/ja-jp/software-download/windows11/)から、Windows11をダウンロードしてインストールする。
- NVIDIA Driverをインストールする。
  - [公式ページ](https://www.nvidia.com/Download/index.aspx?lang=en-us)
    - 自分のGPUの種類に合ったものを選択し、ダウンロード＆インストールすること。
    - 自分のGPUは「デバイスマネージャー」の「ディスプレイドライバー」で確認できる。
  - ※Cuda on WSLについては[ここを参照](https://docs.nvidia.com/cuda/wsl-user-guide/index.html)。
  - 念のためPCを再起動
- WSLをインストールする。
  - Windowsターミナルを開き、
    - `wsl.exe --install`
    - `wsl.exe --update`
    - Ubuntuがインストールされたら、ユーザ名とパスワードを設定
  - 念のためPCを再起動
- Docker Desktopをインストールする。
  - [公式ページ](https://www.docker.com/products/docker-desktop/)からダウンロード＆インストール。
  - 念のためPCを再起動
- VcxSrvをインストールする。
  - [公式ページ](https://sourceforge.net/projects/vcxsrv/)からダウンロード＆インストール。
  - ※Dockerで開かれるGUIを表示するためのXサーバ。

### プログラムのダウンロード
- Ubuntuを開き、
  - `git clone https://github.com/social-robotics-lab/yolo_deepsort.git`
  - `cd yolo_deepsort`
  - `wget -P src/weights https://pjreddie.com/media/files/yolov3.weights`
  - `wget -P src/weights https://pjreddie.com/media/files/darknet53.conv.74`
  - ckpt.t7 を[ここからダウンロード](https://drive.google.com/drive/folders/1xhG0kRH1EX5B9_Iz8gQJb7UNnn_riXi6)し、`src/weights`に配置する。
    - WindowsのエクスプローラーからUbuntuにアクセスするには、フォルダのアドレスバーに`\\wsl$`と入力し、`Ubuntu/home/iiolab/yolo_deepsort`に行けばよい。

### Docker imageの作り方
- `docker build -t yolo_deepsort .`
  - かなり時間がかかる。

### Docker コンテナの実行方法
- スタートボタンを押し、xlaunchを起動しておく。
- WindowsターミナルからUbuntuを起動
  - `cd yolo_deepsort`
  - `docker run -it --name yolo_deepsort --mount type=bind,source="$(pwd)"/src,target=/tmp --rm --gpus all -p 5000:5000/udp yolo_deepsort /bin/bash`
  - `python sample.py --gpu`
- 動画が表示されて、人物が認識されていたら成功。
