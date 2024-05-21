# 목차
+ Firebase
  + Firebase 프로젝트 만들기
  + 라이브러리 설치
  + 코드
  + 결과
+ 빛 감지 센서값 읽기
  + 회로
  + 코드
  + 결과
+ 앱 등록하기
  + 앱 등록
  + 코드
  + 결과
  + 앱 호스팅
+ 후기

# Firebase

### Firebase 프로젝트 만들기

로그인을 한 뒤 프로젝트 만들기를 선택한다.

![](https://ifh.cc/g/na5KOw.jpg)

프로젝트 이름을 입력하고 진행한다.

![](https://ifh.cc/g/9A8xYL.png)

빌드에서 Realtime Database로 이동하고 데이터베이스 만들기를 클릭한다.

![](https://ifh.cc/g/g08DGg.jpg)
![](https://ifh.cc/g/amATQj.jpg)

데이터베이스 설정도 아래와 같이 진행해 준다.

![](https://ifh.cc/g/jrsQ80.png)
![](https://ifh.cc/g/WjSN0o.png)

데이터베이스의 URL을 확인하고 복사해둔다.

![](https://ifh.cc/g/wWHD7q.png)

데이터베이스의 읽기, 쓰기 규칙도 설정한다.

![](https://ifh.cc/g/V1bG2g.png)

빌드에서 Authentication로 이동하여 시작하기를 클릭한다.

![](https://ifh.cc/g/PKm8Q9.png)
![](https://ifh.cc/g/ov24ZB.jpg)

익명 방식을 선택하고, 사용 설정도 ON으로 바꾸어준다.

![](https://ifh.cc/g/xHgs3A.png)
![](https://ifh.cc/g/Mts4Qs.png)

프로젝트 설정으로 이동하여 웹 API키를 복사해둔다.

![](https://ifh.cc/g/rj3jZP.png)
![](https://ifh.cc/g/O7VmdV.png)

### 라이브러리 설치

"Firebase ESP32 Client by Mobizt"를 검색하고 설치한다.

![](https://ifh.cc/g/F7D8q2.png)

### 코드

<pre>
<code>

#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}

</code>
</pre>

### 결과

라이브러리에 버전을 최신버전으로도 해보고 다운그레이드 해봐도 계속 오류가 나서 다른 실습도 해보지 못했습니다. 추후에 다시 시도해보겠습니다.

# 빛 감지 센서값 읽기

### 회로


### 코드



### 결과
