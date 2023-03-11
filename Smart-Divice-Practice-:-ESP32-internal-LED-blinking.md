
## 목차
1. 아두이노 IDE 설치 및 

● 문제 해결 과정

제어판 > 하드웨어 및 소리 > 장치관리자 > 포트에서 USB에 연결된 COM 확인. 

<img width="581" alt="포트" src="https://user-images.githubusercontent.com/109423895/224263979-ea036e0d-0661-4ff3-8f66-d79249c5b42e.png">

아두이노 Tools > Port: "COM5" 선택.

<img width="845" alt="아두이노" src="https://user-images.githubusercontent.com/109423895/224263551-1abd840d-db7f-4268-bf85-33836d02b012.png">

● ESP32 내부 LED 점등하기

<img width="845" alt="코드" src="https://user-images.githubusercontent.com/109423895/224259892-05cb5013-9348-438f-944a-0a86275d9b0b.png">

```
int ledPin = 2;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // LED를 켭니다.
  delay(1000); // 1초간 대기합니다.
  digitalWrite(ledPin, LOW); // LED를 끕니다.
  delay(1000); // 1초간 대기합니다.
}
```
● 실험 결과

https://user-images.githubusercontent.com/109423895/224264868-0d27055f-ae27-4c74-acb6-9c5671729675.mp4

