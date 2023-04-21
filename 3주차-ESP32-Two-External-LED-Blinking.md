## 브레드보드
### ● 브레드보드가 무엇일까요?
브레드보드는 전자회로 실험을 위한 기판으로, 구멍이 뚫린 평면 판 위에 다양한 전자부품을 꽂아서 회로를 구성할 수 있도록 도와줍니다. 브레드보드는 핀을 꽂아서 연결하면 되기 때문에 납땜이 필요하지 않아서 편리합니다. 일반적으로 저항, 커패시터, 다이오드 등의 부품들을 연결하여 사용됩니다.
<br><br>
### ● 브레드보드 사용법.
전원 공급: 전원 모듈을 브레드보드에 연결합니다.<br>
부품 삽입: 저항, 콘덴서, 다이오드, 트랜지스터 등 부품을 정확한 위치에 꽂아줍니다.<br>
연결: 부품들을 서로 연결합니다. 전류의 흐름 방향과 전원 공급 방향을 확인하여 연결합니다.<br>
검증: 회로를 동작시키고, 전압과 전류를 측정하여 부품의 작동 여부를 확인합니다.

## ESP32 핀맵
<img src="https://user-images.githubusercontent.com/109423895/227842354-d5025637-41f8-4c01-9148-7c79b17457ad.jpg" width="400">
<br><br>
ESP32는 다목적 마이크로컨트롤러로, GPIO 핀, 병렬입출력 인터페이스, 기능 핀으로 분류됩니다. GPIO 핀은 일반적인 입력과 출력용 핀, 병렬입출력 인터페이스는 외부 장치 제어용 핀, 기능 핀은 Wi-Fi, Bluetooth, I2C, SPI, UART, ADC 등의 기능을 수행하는 핀입니다. ESP32는 아두이노 IDE에서 프로그래밍할 수 있으며, 각 핀의 기능과 역할을 이해하면 제대로 활용할 수 있습니다.

## ESP32 외부LED2개 점멸
<img src="https://user-images.githubusercontent.com/109423895/227846734-804f71ab-68bc-484f-ae2a-a1efed09e720.jpg" width="400">
<br><br>
LED 구성요소 두 개와 저항 구성요소 두 개를 이용해 위 사진과 같이 회로를 구성합니다. 저항 값은 적당한 전류가 흐를 수 있도록 330Ω 저항을 사용하고 브레드보드를 사용해 그라운드를 연결합니다. LED의 전원은 아두이노에서 5V의 전원을 공급받습니다. 또한 디지털 출력 핀은 22번과 23번을 사용해 각각 제어할 수 있도록 회로를 구성합니다.

## 코드
```
const int led1 = 22;
const int led2 = 23;

void setup() {
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
}

void loop() {
  digitalWrite(led1, HIGH);
  digitalWrite(led2, LOW);
  delay(1000);
  digitalWrite(led1, LOW);
  digitalWrite(led2, HIGH);
  delay(1000);
}
```
const int led1 = 22;와 const int led2 = 23;에서 각각 변수 led1과 led2를 22와 23으로 상수 선언해주고 있습니다. 이후, setup() 함수에서 pinMode() 함수를 사용하여 led1과 led2를 출력 모드로 설정합니다.

그리고 loop() 함수에서는 digitalWrite() 함수를 사용하여 led1과 led2의 출력 값을 HIGH와 LOW로 각각 바꾸고, delay() 함수를 사용하여 1초의 시간 지연을 추가합니다. 따라서, 핀 22에 연결된 LED가 켜지고, 1초 후에 핀 22가 꺼지고 핀 23이 켜지게 됩니다. 다시 1초 후에는 핀 23이 꺼지고 핀 22가 다시 켜지게 됩니다. 이 과정이 무한 반복되면서 LED가 깜빡이는 효과를 만들어냅니다.

## 실험 영상

https://user-images.githubusercontent.com/109423895/227847689-931e8095-078f-47e7-a3f6-5e06615948ad.mp4

## 주의사항

아두이노IDE에서 컴파일할 때 전력공급 버튼을 눌러줘야 하는데 ESP32 보드의 경우 너무 오래 누르게 되면, 보드에 전압이 지속적으로 공급되어 보드 내부의 전자 부품들이 과열되어 작동되지 않을 수 있습니다.
<br><br>
그래서 아래 사진처럼 Connecting...이 뜨는 동안만 눌러주는 것이 좋습니다.

<img src="https://user-images.githubusercontent.com/109423895/227850439-498207d7-a57d-4f7d-a136-9b9cffcfb1d3.jpg" width="400">

## 저항 값 계산 및 저항의 크기에 따른 비교 영상
### ● 저항 값 계산하는 방법
***
<img src="https://user-images.githubusercontent.com/109423895/227852371-0b177dcf-50b9-408d-9dbc-095f8560c00c.jpg" width="300"> <img src="https://user-images.githubusercontent.com/109423895/227852563-d2c4ec25-602f-4f26-9468-f64bf8d1c63f.jpg" width="360">

위 그림은 차례대로 4밴드, 5밴드 저항 계산기이다. 우리가 사용한 4밴드는 색깔순서대로 십의자리, 일의자리, 배율, 허용오차 순이다.<br>
십의자리: 주황색3, 일의자리: 주황색3, 배율: 갈색 x10Ω, 허용오차: 은색+-10% / 33x10=330Ω<br>
십의자리: 갈색1, 일의자리: 빨간색2, 배율: 갈색 x10Ω, 허용오차: 은색+-10% / 12x10=120Ω
<br><br>
아래 두 영상은 빨간색 LED에 직렬연결된 저항을 330Ω, 120Ω으로 바꿔서 찍은 영상이다.
<br>옴의 법칙 V(전압) = I(전류)R(저항)에 의해 330Ω에서 120Ω 저항으로 바꾸면 저항은 작아지고 전압은 5V로 일정하여 전류의 세기가 강해져 120Ω을 사용한 2번째 영상의 빨간색 LED가 더 밝게 빛나는 것을 확인할 수 있다.

https://user-images.githubusercontent.com/109423895/227851633-7454feb7-3154-4da4-a47c-9870a2647654.mp4

https://user-images.githubusercontent.com/109423895/227851610-d750b0a7-b13f-496d-b2d9-52aba60f3e0a.mp4


