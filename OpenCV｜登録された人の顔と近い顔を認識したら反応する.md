```
import collections
import time
import threading
import cv2
import face_recognition
import matplotlib.pyplot as plt
###
# 12月19日の授業ではこのコードを書いてもらうことを課題にした。
# 12月26日の授業では最初にこのコードを確認し、ロボットに発話させるところまでを行う。
###

def load_encodings() -> dict:
    """ iio, xu, wang の画像を読み込み、それぞれの特徴量を返す """
    names = ['iio', 'wang', 'xu']
    # リスト内法表記　以下のループを一行で表せる。ぜひ覚えてください。
    imgs = [face_recognition.load_image_file(name + '.jpg') for name in names]

    # 顔の画像から顔の領域を検出する
    locs = [face_recognition.face_locations(img, model="hog") for img in imgs]

    # 顔の画像と顔の領域から特徴量を計算する
    known_encodings = [face_recognition.face_encodings(img, loc)[0] for img, loc in zip(imgs, locs)]
    return known_encodings

def identify(frame, known_encodings) -> str:
    """ OpenCVのフレームから顔の特徴量を抽出し、登録されている特徴量と一致するもののラベルを返す """
    # OpenCVのフレームをface_recognitionで読み込める形式に変換する
    # BGRをRGBすることでface_recognitionで使えるようになる
    img = frame[:, :, ::-1]
    # 顔の画像から顔の領域を検出する。
    loc = face_recognition.face_locations(img, model="hog")
    if not loc:
        return 'nobody'
    target_encoding, = face_recognition.face_encodings(img, loc)
    # matchesに入るのは[True, false, false]のような2値のリスト
    matches = face_recognition.compare_faces(known_encodings, target_encoding, tolerance=0.4)
    if matches == [True, False, False]:
        return 'iio'
    elif matches == [False, True, False]:
        return 'wang'
    elif matches == [False, False, True]:
        return 'xu'
    else:
        return 'unknown'

# Function for sub thread
def run_subthread():
    """ 時間のかかる処理。別スレッドで実行。 """
    while True:
        # STACKは2つのスレッドからアクセスされる。
        # 一方がアクセスしている時は片方がアクセスできないようにロックする
        try:
            with lock:
                # STACKが空の時はIndexErrorが発生
                frame = STACK.pop()
                STACK.clear()

                # 読み込んだフレームに映っていた人が登録された人かどうかを判定する                
                result = identify(frame, known_encodings)
                if result == 'iio':
                    print('おはようございます、飯尾さん。')
                elif result == 'wang':
                    print('こんにちは、王さん。')
                elif result == 'xu':
                    print('こんばんは、徐さん。')
                elif result == 'unknown':
                    print('あなたは誰ですか？')
                else:
                    # 何もしない
                    pass
                continue
        except IndexError:
            pass
        time.sleep(10)
        
#-------------
# Main thread
#-------------
STACK = collections.deque()
lock = threading.Lock()
# subthreadの生成と開始
subthread = threading.Thread(target=run_subthread, daemon=True)
subthread.start()

# 登録された顔写真を読み込む
known_encodings = load_encodings()
print("READY")

# Sotaから送られてくる映像を読み込むための変数を作成
cap = cv2.VideoCapture('udp://127.0.0.1:5000')
try:
    while(cap.isOpened()):
        # 映像ソースから１フレーム読み込む
        ret, frame = cap.read()
        if frame is None:
            break
        # 読み込んだフレームを表示する
        cv2.imshow('image', frame)
        # 画面上でqボタンが押されたらループを抜ける
        if cv2.waitKey(1) & 0xFF == ord('q'):
            raise KeyboardInterrupt

        # 判定処理をサブスレッドにさせるためにデータをスタックに積む
        with lock:
            STACK.append(frame)

except KeyboardInterrupt:
    cap.release()
    cv2.destroyAllWindows()


```