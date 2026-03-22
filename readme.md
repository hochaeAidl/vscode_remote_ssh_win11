# VS code setup

윈도우즈에서 VS code 개발 환경에서 X11 forwarding 정보를 처리하기 위해서는 아래와 같은 작업을 진행하여야 한다.

## 1. 환경변수 **DISPLAY** 추가
![fig](./images/display_sysenv.png)

## 2. VS code config

PC 의 Remote ssh: configurateion file 수정

>1\. VS code ssh connection 후 Ctrl + P -> Remote-SSH: Open SSH configuaration 

![fig2](./images/ssh_config.png)

>2\. ssh 연결에 X11 forwarding option 추가

```powershell
Host 192.168.1.38
  HostName 192.168.1.38
  User willtek
  ForwardX11 yes        # X11 포워딩 활성화
  ForwardX11Trusted yes # 신뢰할 수 있는 포워딩 허용
```

## 3. mobaterm 실행

X11 server가 동작하는지 확인

![fig3](./images/mobaterm_xsvr.png)

## 4. VScode 에서 `EX_02_Board_Webcam.py`를 실행

동작 예시:

![fig4](./images/example_run.png)