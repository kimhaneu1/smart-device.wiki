
## 목차   
1. 아두이노 IDE 설치 및 ESP32 연결
2. ESP32 내부 LED 점등 코드 및 컴파일   
3. 컴파일 후 에러 해결
4. 실험 결과   

## 아두이노 IDE 설치 방법

https://www.arduino.cc/en/software

해당 링크에 들어가서 자신의 컴퓨터에 맞는 버젼을 다운로드받으면 된다.

<img width="718" alt="1" src="https://user-images.githubusercontent.com/109423895/224460318-b0ea5e9f-38f5-4213-b2ae-a0f1b21ef7d8.png">


## ESP32 연결 과정

ESP32를 연결하기 전 우선 Arduino IDE Additional boards manager URLs을 입력해야 한다.

<img width="852" alt="2" src="https://user-images.githubusercontent.com/109423895/224460569-e0f4bc21-87d7-4336-b2e7-266e5e84e260.png">


왼쪽 상단 File > Preferences > Additional boards manager URLs: 에 https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json 을 입력하면 된다.

그 다음 Tools > Board > Boards Manager 에 들어가서

<img width="555" alt="3" src="https://user-images.githubusercontent.com/109423895/224461158-b427e202-5554-4eef-9470-e50d075221c6.png">

ESP32 검색 후 Install.

<img width="846" alt="image" src="https://user-images.githubusercontent.com/109423895/224461455-f9fd3e88-6fef-4dc6-9550-bc2d60529aba.png">


## ESP32 내부 LED 점등 코드

```
int ledPin = 2; // ledPin 변수는 LED가 연결된 핀 번호를 저장합니다.

void setup() { // setup() 함수는 핀 모드를 OUTPUT으로 설정하여 해당 핀을 출력으로 사용할 수 있도록 합니다.
  pinMode(ledPin, OUTPUT);
}

void loop() { // loop() 함수는 무한 루프를 실행하며, 디지털 출력을 이용해 LED를 깜빡입니다.
  digitalWrite(ledPin, HIGH); // LED를 켭니다.
  delay(1000); // 1초간 대기합니다.
  digitalWrite(ledPin, LOW); // LED를 끕니다.
  delay(1000); // 1초간 대기합니다.
}
```

## 컴파일 결과

<img width="845" alt="코드" src="https://user-images.githubusercontent.com/109423895/224259892-05cb5013-9348-438f-944a-0a86275d9b0b.png">

## 에러 해결

avrdude: ser_open(): can't open device "/dev/ttyACM0": No such file or directory
An error occurred while uploading the sketch
시리얼 포트가 존재하지 않는다.

이 에러는 아두이노 보드를 컴퓨터에 연결하고 업로드를 시도했을 때, 시리얼 포트가 인식되지 않아 발생할 수 있습니다. 이 경우 해결 방법은 아래와 같습니다.

제어판 > 하드웨어 및 소리 > 장치관리자 > 포트에서 USB에 연결된 COM 확인. 

<img width="581" alt="포트" src="https://user-images.githubusercontent.com/109423895/224461614-0b81b04f-c2e4-41b3-89e7-aeb61a87e2ab.png">

아두이노 Tools > Port: "COM5" 선택.

<img width="845" alt="아두이노" src="https://user-images.githubusercontent.com/109423895/224263551-1abd840d-db7f-4268-bf85-33836d02b012.png">


## 실험 결과

https://user-images.githubusercontent.com/109423895/224264868-0d27055f-ae27-4c74-acb6-9c5671729675.mp4

