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

ESP32를 선택하고 메뉴에서 "DOIT ESP32 DEVKIT V1"을 선택한뒤 디바이스의 이름도 정해준다.

![](https://ifh.cc/g/6ThRjQ.png) ![](https://ifh.cc/g/TGOYv9.png)

"Device ID"와 "Security Key"를 복사해 둔다.

![](https://ifh.cc/g/kBzgSR.png)

Network에서 Configure 버튼을 클릭한다.

![](https://ifh.cc/g/Mq1M52.png)

네트워크 이름, 암호, "Security Kay"를 입력하고 저장한다.

![](https://ifh.cc/g/3ha9AQ.png)

Sketch 탭으로 가서 코드를 입력한다.

![](https://ifh.cc/g/QGN4fw.png) 

### 코드

<pre>
<code>

#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}

</code>
</pre>

### 업로드

위 코드를 입력하고 업로드 한다.

![](https://ifh.cc/g/2c5m8L.png)

Dashboard 메뉴로 가서 Dashboard를 생성한다.

![](https://ifh.cc/g/cfcQlF.png)

시각적으로 볼 수 있는 위젯을 만든다.

먼저 led_state 변수를 제어할 switch 위젯을 선택한뒤 디바이스(ESP32)와 변수(led_state)를 선택하여 위젯에 연결해준다.

![](https://ifh.cc/g/vpR5TJ.png)
![](https://ifh.cc/g/tYl1mj.png)
![](https://ifh.cc/g/SJqNn2.png)

다음에는 temperature를 모니터링 할 Chart 위젯도 추가한 뒤 디바이스(ESP32)와 변수(temperature)를 선택하여 위젯에 연결해준다.

![](https://ifh.cc/g/WDg3TP.png)
![](https://ifh.cc/g/x2aPra.png)
![](https://ifh.cc/g/9XR1Lv.png)

### 실행 결과

위젯은 이곳에서 편집할 수 있다.

![](https://ifh.cc/g/sqhMAO.png)

Switch 위젯의 상태에 따라 LED가 켜지고 꺼진다.

OFF
![](https://ifh.cc/g/T5nRBm.jpg)

ON
![](https://ifh.cc/g/gkH0xp.jpg)

# OLED 디스플레이

### 회로

![](https://ifh.cc/g/5C9yK6.jpg)

### 라이브러리 설치



### 코드

### 실행 결과

# OLED 디스플레이 시계

### 코드

### 실행 결과