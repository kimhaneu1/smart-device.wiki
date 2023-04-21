
## 목차   
1. ESP32 LED 연결
2. 코드 및 설명   
3. Serial Bluetooth Terminal앱 설치 및 ESP32 연결
4. 실험 결과   
5. 후기

## ESP32 LED 연결

<img src="https://user-images.githubusercontent.com/109423895/231952395-18878fb4-4584-4f92-a2ef-66c78f6439c8.jpg" width="500">

데이터핀 22번으로 설정하여 ESP32에 pin22-저항-발광다이오드-GND 순으로 연결!<br>
 저항과 발광다이오드 순서는 상관없음.


## 코드 및 설명
```
#include "BluetoothSerial.h"   // BluetoothSerial 라이브러리를 불러옴

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

BluetoothSerial SerialBT;     // BluetoothSerial 객체를 생성

#define LED2 22               // LED2 핀을 22번으로 지정

void setup() {
  Serial.begin(115200);      // 시리얼 통신을 115200으로 설정
  SerialBT.begin("ESP32test_khn");   // BluetoothSerial 객체를 시작하고 "ESP32test_khn" 이름을 사용하여 블루투스 기기를 생성
  Serial.println("The device started, now you can pair it with bluetooth!");   // "The device started, now you can pair it with bluetooth!" 메시지를 시리얼 모니터에 출력
  pinMode(LED2, OUTPUT);     // LED2 핀을 출력으로 설정
}

void loop() {
  if (Serial.available()) {  // 시리얼 입력이 있을 때
    SerialBT.write(Serial.read());  // 시리얼에서 읽은 데이터를 BluetoothSerial로 보냄
  }
  
  if (SerialBT.available()) {   // BluetoothSerial 입력이 있을 때
    char txt = SerialBT.read(); // BluetoothSerial에서 문자 하나를 읽어옴
    Serial.write(txt);          // 시리얼 모니터에 문자 하나를 출력함
    
    if(txt == 'o'){             // 읽어온 문자가 'o'이면
      digitalWrite(LED2, HIGH); // LED2를 켬
    } else if(txt == 'x'){      // 읽어온 문자가 'x'이면
      digitalWrite(LED2, LOW);  // LED2를 끔
    }
  }
  delay(20);                    // 20ms 딜레이
}

```
## Serial Bluetooth Terminal앱 설치 및 ESP32 연결


<img src="https://user-images.githubusercontent.com/109423895/231953848-51b40c6a-207c-4014-8328-69cd5bb4f86e.jpg" width="300">

스마트폰으로 앱 설치 후 아두이노 업로딩 -> 블루투스설정에서 설정한 이름인 'ESP32test_khn"연결 -> 앱 목차에 Devicds에서 ESP32선택 -> 아두이노 업로딩 -> connecting 되면 앱 재접속 후 o, x 입력하여 결과 확인


## 실험 결과

앱에서 o를 입력하면 LED가 켜지고 x를 입력하면 LED가 꺼짐.

<img src="https://user-images.githubusercontent.com/109423895/231954700-0a456b65-73fd-4d70-a16e-235aadec0969.jpg" width="300">

<img src="https://user-images.githubusercontent.com/109423895/231954695-e8ca89da-96c9-4c82-985a-d652d1cfd7e6.jpg" width="300">

## 후기

* ESP32 보드에서는 BluetoothSerial 라이브러리를 사용하여 블루투스 모듈과의 통신을 구현할 수 있습니다.
* 블루투스 연결 과정에서는 ESP32 보드와 스마트폰이 서로 매칭되어야 하며, 이를 위해서는 블루투스 모듈의 이름과 비밀번호를 설정해야 합니다.
* 블루투스 연결 후에는 Serial Bluetooth Terminal 앱을 사용하여 ESP32 보드와 통신할 수 있으며, 이를 통해 LED 점멸 신호를 제어하는 등 다양한 기능을 구현할 수 있습니다.
