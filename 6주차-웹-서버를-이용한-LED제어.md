# 목차
+ LED 제어 웹 서버
  + 라이브러리 설치
  + 코드
  + 결과
+ 후기

# LED 제어 웹 서버

### 라이브러리 설치

"ESPAsyncWebSrv"를 검색하고 설치한다.

![](https://ifh.cc/g/x3bk8o.png)


누락된 라이브러리 종속성 설치도 모두 해준다.

![](https://ifh.cc/g/9pBspJ.png)

### 코드

람다 함수를 사용한 코드

<pre>
<code>

#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <AsyncTCP.h>

const char* ssid = "";          // WiFi 네트워크 이름
const char* password = "";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);   // GPIO 핀을 출력으로 설정
  digitalWrite(output2, LOW); // 초기 상태를 LOW로 설정

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("연결된 WiFi 네트워크: ");
  Serial.println(WiFi.SSID());
  Serial.print("IP 주소: ");
  Serial.println(WiFi.localIP());

  // 루트 경로 설정
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
    String message = "GPIO 2 현재 상태: " + output2State;
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    String message = "GPIO 2 변경됨: ON";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    String message = "GPIO 2 변경됨: OFF";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}

</code>
</pre>

아래는 람다 함수를 사용하지 않은 코드

<pre>
<code>

#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <AsyncTCP.h>

const char* ssid = "yourSSID";          // WiFi 네트워크 이름
const char* password = "yourPassword";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void handleRoot(AsyncWebServerRequest *request) {
  String message = "GPIO 2 현재 상태: " + output2State;
  request->send(200, "text/plain", message);
}

void handleGpioOn(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 ON");
  output2State = "on";
  digitalWrite(output2, HIGH);
  String message = "GPIO 2 변경됨: ON";
  request->send(200, "text/plain", message);
}

void handleGpioOff(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 OFF");
  output2State = "off";
  digitalWrite(output2, LOW);
  String message = "GPIO 2 변경됨: OFF";
  request->send(200, "text/plain", message);
}

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);
  digitalWrite(output2, LOW);

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("연결된 WiFi 네트워크: " + String(ssid));
  Serial.println("IP 주소: " + WiFi.localIP().toString());

  // 루트 경로 설정
  server.on("/", HTTP_GET, handleRoot);

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, handleGpioOn);

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, handleGpioOff);

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}

</code>
</pre>

### 결과

시리얼 모니터를 열고 ESP32에 할당된 IP 주소를 확인한다.

![](https://ifh.cc/g/XWtr0B.png)


ESP32의 IP 주소를 브라우저에 입력한다.

![](https://ifh.cc/g/BzBbjZ.jpg) ![](https://ifh.cc/g/S2NvjR.jpg)

처음에는 GPIO 2의 상태가 off이고, ESP32의 LED가 꺼져있지만

![](https://ifh.cc/g/VmpgXF.jpg) ![](https://ifh.cc/g/wF9MFw.jpg)

브라우저에서 ON 버튼을 누른다면 GPIO의 상태가 on으로 바뀌고 ESP32의 LED가 켜진다. 

![](https://ifh.cc/g/nyHqZZ.png)

시리얼 모니터에서도 GPIO의 상태가 바뀌는 것을 확인할 수 있다.

# 후기

ESP32에 내장되어있는 LED를 IP를 가져와서 브라우저를 이용하여 원격으로 키고 끄는 실습을 하였는데 지난 시간에 했던 실습과 크게 다르지 않아서 어렵지 않게 할 수 있었다.