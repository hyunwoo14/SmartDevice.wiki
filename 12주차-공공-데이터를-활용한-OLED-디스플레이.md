# 목차
+ 공공 데이터
  + 공공 데이터 활용 신청
  + 데이터 미리 보기
+ OLED 디스플레이 아이콘 표시
  + 아이콘 변환
  + 회로
  + 이미지 코드
  + 코드
  + 실행 결과
+ OLED 디스플레이 미세먼지 표시
  + 코드
  + 실행 결과
+ 후기

# 공공 데이터

### 공공 데이터 활용 신청

(https://www.data.go.kr/) 공공 데이터 포털에 접속한 뒤 로그인 한다.

![](https://ifh.cc/g/Ylrn1m.png)


"한국환경공단_에어코리아_대기오염정보" Open API 데이터를 활용하겠다.

![](https://ifh.cc/g/b3A4mz.png)


오픈API에 들어가서 활용 신청 버튼을 클릭한다.

![](https://ifh.cc/g/FrGcDh.png)

활용 목적을 입력한다.
![](https://ifh.cc/g/wMHMTo.png)

측정소별 실시간 측정정보 조회 기능을 활용할 것이며 라이선스 표시에 동의한 후 활용신청한다.

![](https://ifh.cc/g/wpsbrz.png)

인증키는 ESP32에서 활용하게 되므로 복사해서 메모해 둔다.

![](https://ifh.cc/g/b3BnrQ.png)

### 데이터 미리 보기

측정소별 실시간 측정정보 조회 미리보기를 클릭한뒤 위에서 복사해 둔 일반 인증키를 붙여 넣고, 미리보기 버튼을 클릭한다.

![](https://ifh.cc/g/VtcApx.jpg)

우리가 사용할 데이터는 <pm10Value>,<dataTime>,<pm10Grade>를 사용한다.

"pm10Value"는 미세먼지 농도, "dataTime"은 현재 시간, "pm10Grade"는 좋음, 보통, 나쁨, 매우 나쁨으로 나누어지는 4개 등급이다.

![](https://ifh.cc/g/ZqCa1t.png)
![](https://ifh.cc/g/Z1wJd8.png)
![](https://ifh.cc/g/3KVarq.png)
![](https://ifh.cc/g/3pXwFz.png)

# OLED 디스플레이 아이콘 표시

### 아이콘 변환


### 회로


### 이미지 코드


### 코드


### 실행 결과


# OLED 디스플레이 미세먼지 표시


### 코드


### 실행 결과


# 후기