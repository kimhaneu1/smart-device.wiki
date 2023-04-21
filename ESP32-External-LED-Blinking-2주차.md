* ## 브레드보드 사용법

각 부품을 브레드보드에 꽂을 때는 내부에서 합선이 되지 않도록 해야 하고, 각각의 부품이 회로를 구성해야 하는 경우에는 점퍼케이블로 연결 되어야 합니다.

<img src="https://user-images.githubusercontent.com/109423895/226146696-7df3e746-bb9e-4e2f-aa2d-ba264d4215ce.png" width="700">

브레드보드에 전원을 연결할 때는 모든 회로의 구성이 완료된 후에 이상이 없는지 점검한 후에 이상이 없을 때 전원을 연결하도록 하여야 안전합니다.

아래 사진은 ESP32 외부 LED 점멸을 위한 브레드보드 회로 구성입니다.

<img src="https://user-images.githubusercontent.com/109423895/226146940-b591d381-7dea-4562-8cef-2296ca62a47d.jpg" width="700">

### 설명

1. 연결할 때 LED는 전기가 한쪽 방향으로 흐르는 다이오드라 극성이 있습니다. 긴다리는 +(양극), 짧은 다리는 -(음극)으로 거꾸로 연결하면 LED가 터질 수 있으니 조심합시다!

2. 330옴 저항을 직렬로 연결하는 이유는 LED가 과전류로부터 보호되고, 안정적으로 동작하기 위해서입니다.
3. 120 옴을 연결하면 옴의 법칙 _V=IR_ 에서 전압은 일정한데 저항값이 작아졌으므로 전류의 세기가 강해집니다.

***

* ## 외부 LED 점멸 코드

```
int ledPin = 22; // 내부 LED 는 22번에 할당되어 있다
void setup() {
pinMode(ledPin, OUTPUT); // ledPin을 출력모드로 설정
}
void loop() {
digitalWrite(ledPin, HIGH); // ledPin(22번pin)에 5V 인가
delay(500); //500ms 대기
digitalWrite(ledPin, LOW); // ledPin(22번pin)에 0V 인가
delay(500); // 500ms 대기
}
```

***

* ## 실험 결과

https://user-images.githubusercontent.com/109423895/226146543-b01bf960-04e7-488f-8654-85639b2f28e5.mp4


