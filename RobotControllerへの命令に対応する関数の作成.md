- `C:\Users\ユーザ名\workspace\tutorial`に`robotop.py`というファイルを作成
- 以下を記入

```
import json
import robotio as io 
import random
from typing import List

 
def read_axes(ip:str, port:int) -> dict:
    data = io.recv(ip, port, 'read_axes')
    axes = json.loads(data)
    return axes
    
def play_pose(ip:str, port:int, pose:dict):
    data = json.dumps(pose).encode('utf-8')
    io.send(ip, port, 'play_pose', data)
 
def reset_pose(ip:str, port:int, speed=1.0):
    servo_map = dict(HEAD_R=0, HEAD_P=-5, HEAD_Y=0, BODY_Y=0, 
                     L_SHOU=-90, L_ELBO=0, R_SHOU=90, R_ELBO=0)
    led_map = dict(L_EYE_R=255, L_EYE_G=255, L_EYE_B=255, 
                   R_EYE_R=255, R_EYE_G=255, R_EYE_B=255)
    msec = int(1000 / speed)
    pose = dict(Msec=msec, ServoMap=servo_map, LedMap=led_map)
    data = json.dumps(pose).encode('utf-8')
    io.send(ip, port, 'play_pose', data)
  
def stop_pose(ip:str, port:int):
    io.send(ip, port, 'stop_pose')
 
def play_motion(ip:str, port:int, motion:List[dict]):
    data = json.dumps(motion).encode('utf-8')
    io.send(ip, port, 'play_motion', data)
  
def stop_motion(ip:str, port:int):
    io.send(ip, port, 'stop_motion')
 
def play_idle_motion(ip:str, port:int, speed=1.0, pause=1000):
    data = json.dumps(dict(Speed=speed, Pause=pause)).encode('utf-8')
    io.send(ip, port, 'play_idle_motion', data)
     
def stop_idle_motion(ip:str, port:int):
    io.send(ip, port, 'stop_idle_motion')
     
def play_wav(ip:str, port:int, wav_file:str):
    with open(wav_file, 'rb') as f:
        data = f.read()
        io.send(ip, port, 'play_wav', data)
  
def stop_wav(ip:str, port:int):
    io.send(ip, port, 'stop_wav') 
 
def make_beat_motion(duration:int, speed=1.0):
    def __choose(prev, maps):
        while True:
            map = random.choice(maps)
            if map != prev:
                return map

    home_servo_map = dict(L_SHOU=-90, L_ELBO=0, R_SHOU=90, R_ELBO=0)
    servo_maps = [
            dict(R_SHOU=59, R_ELBO=23, L_ELBO=-21, L_SHOU=-63),
            dict(R_SHOU=32, R_ELBO=84, L_ELBO=-80, L_SHOU=-16),
            dict(R_SHOU=15, R_ELBO=84, L_ELBO=-76, L_SHOU=-40),
            dict(R_SHOU=57, R_ELBO=20, L_ELBO=-80, L_SHOU=-46),
            dict(R_SHOU=29, R_ELBO=92, L_ELBO=-36, L_SHOU=-74),
            dict(R_SHOU=75, R_ELBO=30, L_ELBO=-31, L_SHOU=-79)
    ]
    msec = int(1000 / speed)
    size = int(duration / msec)
    motion = []
    prev = {}
    for i in range(size):
        servo_map = __choose(prev, servo_maps)
        motion.append(dict(Msec=msec, ServoMap=servo_map))
        prev = servo_map

    motion.append(dict(Msec=1000, ServoMap=home_servo_map))
    return motion

```