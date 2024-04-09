# 목차
+ 웹(Web)이란?
  + 웹의 정의
  + 팀 버너스리
  + HTML정의
+ 간단한 웹사이트 만들기
  + 코드
  + 결과
+ 글자 변경
  + 코드
  + 결과
+ 후기

# 웹(Web)이란?

### 웹의 정의

월드와이드 웹(World Wide Web)이란 인터넷에 연결된 사용자들이 서로의 정보를 공유할 수 있는 공간을 의미한다.
인터넷과 같은 의미로 많이 사용되지만 웹은 인터넷 상의 하나의 서비스일 뿐 웹,이메일 같은 서비스들 전체가 인터넷이다.

### 팀 버너스리

![](http://wiki.hash.kr/images/thumb/1/17/%ED%8C%80_%EB%B2%84%EB%84%88%EC%8A%A4-%EB%A6%AC.jpg/300px-%ED%8C%80_%EB%B2%84%EB%84%88%EC%8A%A4-%EB%A6%AC.jpg)

1989년 월드 와이드 웹의 하이퍼텍스트 시스템을 개발해 인터넷의 기반을 닦은 공로로 웹의 아버지라고 불리는 인물 중 하나이다. URL, HTTP, HTML 최초 설계와 구현도 그가 주도한 것이다. 주요 업적으로는 최초의 웹 서버 CERN HTTPd를 만들었으며 이 웹서버를 만들면서 웹페이지를 제작하고 읽을 수 있는 브라우저인 '월드와이드웹'도 함께 개발하였다. 월드 와이드 웹은 URL, HTTP, HTML 등 하이퍼 텍스트 구성 요소를 통해 각 컴퓨터에 담긴 정보를 쉽게 검색하고 게시할 수 있게 하였다.

### HTML정의

HTML(Hyper Text Markup Language)은 웹 페이지 표시를 위해 개발 된 지배적인 마크업 언어이다. 또 HTML은 제목,단락,목록 등과 같은 본문을 위한 구조적인 의미를 나타내는 것뿐만 아니라 링크, 인용과 그 밖의 항목으로 구조적 문서를 만들 수 있는 방법을 제공한다.


# 간단한 웹사이트 만들기

Wi-Fi 네트워크를 사용하여 ESP32를 통해 간단한 웹 서버를 만든다.

### 코드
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

모바일 핫스팟을 사용해서 핫스팟의  IP 주소로 실습을 진행하였다.

### 결과
시리얼 모니터 창을 열고 ESP32에 할당된 IP 주소를 확인한다.

![](https://ifh.cc/g/p3H9OX.png)

ESP32에 할당된 주소를 인터넷 브라우저에 입력한다.

![](https://ifh.cc/g/vf2AX3.jpg)

# 글자 변경

추가적으로 HTML을 사용하여 글자 크기, 글꼴, 글자의 색을 변경하여 보았다.

### 코드
<pre>
<code>
void handleRoot() {
  String html = "<p style='color:blue; font-size:60px; font-style:oblique;'>Hello from ESP32!</p>";
  server.send(200, "text/html", html);
}
</code>
</pre>

### 결과

![](https://ifh.cc/g/ZAQMqP.jpg)

위에서 출력했던 Hello from ESP32!를 색을 파란색으로, 글씨 크기는 60포인트로, oblique를 사용해 옆으로 기울였다.

# 후기
웹과 HTML의 정의와 개념을 알 수 있었고 '팀 버너스리'라는 영국의 컴퓨터 과학자에 대해 들어보게 되어 조사를 해보았는데 인터넷의 발전에 엄청난 기여를 한 과학자라는 것을 알 수 있었다.
