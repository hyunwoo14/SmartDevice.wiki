# 목차
+ MQTT
  + MQTT란?
  + MQTT 구성요소
+ 초음파 센서 거리 측정
  + 회로
  + 코드
  + 결과
+ 초음파 센서값 서버 연결
  + 설치
  + 코드
  + 결과
+ 후기

# MQTT

### MQTT란?

MQTT(Message Queuing Telemetry Transport)는 ISO(국제 표준화 기구) 기반의 메시지 프로토콜이다. 주로 IoT(Internet of Things) 디바이스 간의 통신에 사용되며, 메시지 기반의 통신을 지원하여 서로 다른 디바이스 간에 데이터를 효율적으로 교환할 수 있습니다. MQTT는 TCP/IP 프로토콜을 기반으로 한다. 

### MQTT 구성요소

브로커(Broker): MQTT 메시지를 수신하고 전달하는 중간 서버이다. 클라이언트는 브로커에 연결하여 메시지를 발행(Publish)하거나 구독(Subscribe)할 수 있다.

클라이언트(Client): MQTT 메시지를 발행하고, 구독하는 디바이스나 애플리케이션이다. 클라이언트는 브로커에 연결하여 메시지를 주고받는다.

토픽(Topic): 메시지의 주제를 나타내는 문자열이다. 발행자는 메시지를 특정 토픽에 발행하고, 해당 토픽에 구독한 구독자는 해당 토픽의 메시지를 받을 수 있다. 토픽은 일종의 주소처럼 작동하여 메시지가 특정 주제에 속하도록 한다.

메시지(Message): 발행자가 브로커에 전송하는 데이터 조각입니다. 메시지에는 토픽과 페이로드(payload)가 포함됩니다. 페이로드는 메시지에 포함된 실제 데이터를 나타냅니다.

# 초음파 센서 거리 측정

### 회로

![](https://ifh.cc/g/kAjPp7.jpg)

### 코드

<pre>
<code>

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}

</code>
</pre>

### 결과

![](https://ifh.cc/g/73d4nH.png)

1초 간격으로 초음파 센서와 물체와의 거리가 측정되어 출력된다.

# 초음파 센서값 서버 연결

### 설치

"PubSubClient by Nick O'Leary"라이브러리를 검색하고 설치한다.

![](https://ifh.cc/g/zYnhZX.png)

### 코드

<pre>
<code>

#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}

</code>
</pre>

### 결과

MQTT Dashboard를 검색하고 설치한다.

![](https://ifh.cc/g/ZkfnjW.jpg)


![](https://ifh.cc/g/jCck2m.jpg) ![](https://ifh.cc/g/9bs9xG.jpg) ![](https://ifh.cc/g/k9sl61.jpg)

![](https://ifh.cc/g/HMz77B.jpg) ![](https://ifh.cc/g/MrwAZr.jpg) ![](https://ifh.cc/g/MrwAZr.jpg)

Messages에 가면 초음파 거리 측정 값이 나온다.

![](https://ifh.cc/g/xJTNWA.jpg)

# 후기

MQTT의 정의를 알고 MQTT를 활용하여 초음파 센서를 작동하고 데이터를 발행하는 퍼블리셔를 만들었다. 아직은 MQTT에 익숙하지 않아서 앱을 사용해서 실습을 하는데도 조금 시간이 걸렸다. 추가적으로 더 찾아보아야 할 것 같다.