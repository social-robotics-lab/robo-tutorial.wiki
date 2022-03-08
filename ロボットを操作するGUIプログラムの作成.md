- 以下の`sample_gui.py`を作成。

```
import robotop as op
import PySimpleGUI as sg
from gtts import gTTS 
from pydub import AudioSegment

IP = '192.168.11.22'
PORT = 22222

# TTS用の便利関数
def make_wav(text:str, output_file_path='temp.wav', slow=False) -> int:
    gTTS(text=text, lang='ja', slow=slow).save('temp.mp3')
    sound = AudioSegment.from_mp3('temp.mp3')
    sound.export(output_file_path, format='wav')
    return sound.duration_seconds

def say_text(ip:str, port:int, text:str) -> int:
    duration = make_wav(text)
    op.play_wav(ip, port, 'temp.wav')
    return duration

# GUI設定
sg.theme('Black')
TEXT_DATA = [
    'こんにちは。ぼくはソータです。',
    '同志社大学文化情報学部へようこそ。',
    'これからどうぞ、よろしくお願いします。'
]
# Window layout
layout = []

# Motion buttons
idle_motion_start_btn = sg.Button('アイドルモーション開始', key='idle')
motion_stop_btn = sg.Button('アイドルモーション停止', key='stop')
reset_pose_btn = sg.Button('ポーズリセット', key='reset')
layout.append([idle_motion_start_btn, motion_stop_btn, reset_pose_btn])

# Speech buttons
for text in TEXT_DATA:
    label = sg.Text(text, size=(50, 1))
    btn = sg.Button('発話', key=f'speak_{text}')
    layout.append([label, btn])

# Text field
free_speech_field = sg.InputText(key='free_speech_field', size=(50, 1))
free_speech_btn = sg.Button('発話', key=f'free_speech')
layout.append([free_speech_field, free_speech_btn])


window = sg.Window('Sota controller', layout)

# Event loop
while True:
    event, values = window.read(timeout=1)
    if event is None:
        print('Window event is None. exit')
        break
    elif event.startswith('speak'):
        _, t = event.split('_')
        print(t)
        d = say_text(IP, PORT, t)
        beat_motion = op.make_beat_motion(d)
        op.play_motion(IP, PORT, beat_motion)
    elif event == 'free_speech':
        d = say_text(IP, PORT, values['free_speech_field'])
        beat_motion = op.make_beat_motion(d)
        op.play_motion(IP, PORT, beat_motion)
    elif event == 'idle':
        op.play_idle_motion(IP, PORT)
    elif event == 'stop':
        op.stop_idle_motion(IP, PORT)
    elif event == 'reset':
        op.reset_pose(IP, PORT)
    else:
        pass

window.close()

```

- Sota上でRobotControllerを起動
  - [[ロボットの環境構築]]を参照
- Visual Studio Code上でターミナルを起動
　- `ctrl + @`
- プログラムを実行
　- `python sample_gui.py`