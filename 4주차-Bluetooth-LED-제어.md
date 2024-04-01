# 목차
+ Bluetooth란?
  + Bluetooth 정의
+ 외부 LED 점멸 실습
  + 디지털 출력을 이용한외부 LED 켜고 끄기
  + 아날로그 출력을 이용한 외부 LED 켜고 끄기
  + 디지털 입력을 이용한 외부 LED 켜고 끄기
  + 아날로그 입력을 이용한 외부 LED 켜고 끄기
+ PWM이란?
  + PWM의 정의
  + PWM의 활용 예시
+ 후기

# Bluetooth란?
### Bluetooth 정의

<pre>
<code>
#include "BluetoothSerial.h"


const char *pin = "1234"; 

String device_name = "ESP32-BT-Slave-hw";

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

#if !defined(CONFIG_BT_SPP_ENABLED)
#error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.
#endif

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200);
  SerialBT.begin(device_name); 
  Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
 
  #ifdef USE_PIN
    SerialBT.setPin(pin);
    Serial.println("Using PIN");
  #endif
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }
  delay(20);
}
</code>
</pre>


<pre>
<code>
#define RED_PIN 4
#define GREEN_PIN 15
#define BLUE_PIN 2

void setup() {
  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);

  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}
</code>
</pre>

전자기파 주파수

무선통신 위키