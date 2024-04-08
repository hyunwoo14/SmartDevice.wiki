# 목차
+ 웹(Web)이란?
  + 웹의 정의
  + 팀 버너스리
+ Arduino와 스마트폰 블루투스 통신하기
  + 예제
  + 코드
  + 통신 실습
+ Bluetooth RGB LED 제어
  + 회로도
  + 코드
  + 코드 설명
  + 실습 사진
+ 후기

# 웹(Web)이란?

### 웹의 정의

월드와이드 웹(World Wide Web)이란 인터넷에 연결된 사용자들이 서로의 정보를 공유할 수 있는 공간을 의미한다.
인터넷과 같은 의미로 많이 사용되지만 웹은 인터넷 상의 하나의 서비스일 뿐 웹,이메일 같은 서비스들 전체가 인터넷이다.

### 팀 버너스리



<pre>
<code>
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "YourWiFiSSID";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "YourWiFiPassword";     // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}
</code>
</pre>


ssid, password
Ip
DHCP, Ip4
팀 버너스리

과제(HTML)
폰트 키우기
폰트 바꾸기
폰트 색넣기