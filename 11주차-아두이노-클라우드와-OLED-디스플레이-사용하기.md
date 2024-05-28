# 목차
+ 아두이노 클라우드
  + 회로
  + 클라우드 설정
  + 코드
  + 업로드
  + 실행 결과
+ OLED 디스플레이
  + 회로
  + 라이브러리 설치
  + 코드
  + 실행 결과
+ 후기

# 아두이노 클라우드

### 회로

![](https://ifh.cc/g/YwLm0l.jpg)


### 클라우드 설정

https://cloud.arduino.cc/ 에 로그인 하고 오른쪽 상단의 메뉴를 통해 Cloud 사이트로 이동한다.

![](https://ifh.cc/g/B8tQ2p.png)
![](https://ifh.cc/g/8rCp8B.png)

Things에서 CREATE THING 버튼을 클릭한다.

![](https://ifh.cc/g/hRJXg4.png)

프로젝트의 이름을 입력하고 ADD 버튼을 클릭한다.

![](https://ifh.cc/g/TaWrrg.png)

LED 상태를 제어하는 led_state 변수를 추가한다.

![](https://ifh.cc/g/N0oBLr.png) ![](https://ifh.cc/g/8mkWQr.png)

온습도 센서를 모니터링 하기 위해 temperature변수를 추가한다.

![](https://ifh.cc/g/blsRWS.png) ![](https://ifh.cc/g/3Mwo2s.png)

Associated Device 에서 Select Device 버튼을 클릭한다.

![](https://ifh.cc/g/fKsDsC.png)

SET UP NEW DEVICE를 선택하고 ESP32를 사용하므로 3rd Party를 클릭한다.

![](https://ifh.cc/g/1Yjacg.png) ![](https://ifh.cc/g/LQ5qDB.png)



### 코드

### 업로드

### 실행 결과