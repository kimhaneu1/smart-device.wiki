### DHT11

<img src="https://user-images.githubusercontent.com/109423895/229986475-fb963920-a39c-4317-b287-600f6c0c251d.jpg" width="400">

DHT11 센서는 습도와 온도 측정값을 디지털 신호로 출력합니다.<br>
DHT11은 3핀 구성으로, VCC, 데이터, GND핀이 있습니다.<br>
VCC 핀: 전원 공급 핀, 5V 핀에 연결<br>
데이터 핀: 데이터(센서에서 출력되는 신호) 핀, 디지털 입력 핀(13번)에 연결<br>
GND 핀: 접지 핀, GND 핀에 연결

### LCD

<img width="400" alt="lcd jpg" src="https://user-images.githubusercontent.com/109423895/229988434-a7430f53-20c5-40d2-8da9-d9f430ed7719.png">

LCD는 Liquid Crystal Display의 약자로 액정 표시장치를 의미한다. 뒷면에 빛을 내는 백라이트를 배치하고 앞면에 액정을 두어 전기신호에 따라 빛을 통과시켜 문자나 숫자등을 표시한다.

## DHT11로 온습도 측정하기(시리얼 모니터, 시리얼 플로터)

### 1. 배선(아래 사진과 같이 연결)

<img src="https://user-images.githubusercontent.com/109423895/229980163-9eb8e57f-2d50-4ffa-a71a-ce4959171166.jpg" width="600">

### 2. 라이브러리 설치

<img src="https://user-images.githubusercontent.com/109423895/229981362-9e314c1c-c622-41c1-a124-b635cfc28e46.jpg" width="400">

### 3.코드 및 설명
```
#include "DHT.h" // DHT.h 헤더파일 include
#define DHTPIN 13 //  데이터 핀 번호 13번으로 정의
#define DHTTYPE DHT11 // 센서 종류 정의
DHT dht(DHTPIN, DHTTYPE);

void setup(){
  Serial.begin(9600); // 시리얼 통신 시작
  dht.begin();
}

void loop(){
  Serial.print(F("Hum: "));
  Serial.print(dht.readHumidity()); // 습도 읽어오기
  Serial.print(F(" % "));
  Serial.print(F("Temp: "));
  Serial.print(dht.readTemperature); // 온도 읽어오기
  Serial.print(F(" *C "));
  delay(2000);
}
```
## 결과
### 시리얼 모니터

<img src="https://user-images.githubusercontent.com/109423895/229982001-7a76e2ef-abe5-4af6-be35-755730815640.jpg" width="600">

<br>

### 시리얼 플로터<br><br>

습도(void loop함수에서 Serial.print(dht.readHumidity());빼고 주석처리)

<img src="https://user-images.githubusercontent.com/109423895/229982060-f49293b3-2830-490c-9523-2b1054c814dc.jpg" width="600">


온도(void loop함수에서 Serial.print(dht.readTemperature());빼고 주석처리)

<img src="https://user-images.githubusercontent.com/109423895/229982037-7c424728-f690-4fcd-b1c4-4e637584007b.jpg" width="600">


## LCD로 "Hello, World!", 온습도 출력하기

### 1. 배선(아래 사진과 같이 연결)

<img src="https://user-images.githubusercontent.com/109423895/229983210-0a8565b4-0aa2-4edf-9e38-9e94ae4ef163.jpg" width="600">

### 2.라이브러리 설치

<img src="https://user-images.githubusercontent.com/109423895/229983633-196f0b4c-db50-4890-9b41-bb12eb7a42e7.jpg" width="400">

### 3."Hello, World!" 코드 및 설명
```
#include <LiquidCrystal_I2C.h> // LiquidCrystal_I2C 라이브러리를 include

int lcdColumns = 16; // 16x2 LCD 모듈을 사용하기 때문에 16,2로 설정
iny lcdRows = 2;

LiquidCrystal_I2C lcd (0x27, lcdColumns, lcdRows); // 인자 (I2C주소(0x27 or 0x3F), 컬럼, 로우)

void setup(){
  lcd.init(); // lCD초기화
  lcd.backlight // 백라이트 켜기
}

void loop(){
  lcd.secCursor(0,0); // 위치이동
  lcd.print("Hello, World!"); // 문자열 출력
  delay(1000); // 1초 대기
  lcd.clear(); // 삭제
  lcd.setCursor(0,1); // 위치이동
  lcd.print("Hello, World!"); // 문자열 출력
  delay(1000); // 1초 대기
  lcd.clear(); // 삭제
}
```
### 4.결과

https://user-images.githubusercontent.com/109423895/229984199-fcf5d99f-faa7-4bd7-b9a2-98d721fc70af.mp4

***

### 3-2.온습도 코드 및 설명
```
#include "DHT.h" // DHT.h 헤더파일 include
#define DHTPIN 13 //  데이터 핀 번호 13번으로 정의
#define DHTTYPE DHT11 // 센서 종류 정의
DHT dht(DHTPIN, DHTTYPE);

#include <LiquidCrystal_I2C.h> // LiquidCrystal_I2C 라이브러리를 include
#include <Wire.h> // Wire.h 라이브러리를 include
unsigned long delayTime;

int lcdColumns = 16; // 16x2 LCD 모듈을 사용하기 때문에 16,2로 설정
int lcdRows = 2;
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows); // 인자 (I2C주소(0x27 or 0x3F), 컬럼, 로우)

void setup(){
  Serial.begin(9600);
  lcd.init(); 
  lcd.backlight(); // 백라이트 켜기
  dht.begin();
}

void loop(){
  delay(1000);
  printValues(); // 온습도값을 읽어와 lcd.print()로 LCD화면에 출력
}

void printValues(){
  lcd.setCursor(0,0);
  lcd.print(F("Hum: "));
  lcd.print(dht.readHumidity());
  lcd.print(F(" %"));
  lcd.setCursor(0,1);
  lcd.print(F("Temp: "));
  lcd.print(dht.readTemperature());
  lcd.print(F(" *C "));
  delay(2000);
  lcd.clear();
}
```
### 4-2.결과

https://user-images.githubusercontent.com/109423895/229984355-cbafaf4f-2f6d-448f-abee-07bbaf498f1e.mp4

## 후기

* DHT11로 온습도 측정하는 과정에서는 DHT11 온습도 센서와 아두이노를 연결하고 라이브러리를 설치한 후, 코드를 작성해 온도와 습도 값을 측정할 수 있었습니다.

* LCD로 온습도 및 helloworld를 출력하는 과정에서는 LCD 모듈을 아두이노와 연결하고 라이브러리를 설치한 후, 코드를 작성하여 온습도 값을 LCD 모듈에 출력하고, 'Hello, World!' 라는 문자열도 출력해 볼 수 있었습니다. 이 과정에서 코드와 배선을 참고하여 작성하는 것이 중요했습니다.

* 시리얼 모니터와 시리얼 플로터에 관해서는 온습도 값을 측정하고, 시리얼 모니터와 시리얼 플로터를 이용하여 값을 확인하는 과정이었습니다. 이 때, 시리얼 통신에 관한 개념과 아두이노 IDE에서 제공하는 시리얼 모니터와 시리얼 플로터를 사용하는 방법을 이해하는 것이 중요했습니다.

* 실습을 진행하면서, 하드웨어 모듈과 아두이노 IDE를 연결하여 다양한 작업을 수행할 수 있는 것이 매우 흥미롭고 재밌다는 것을 느꼈습니다. 또한, 코드를 작성하고 실행해보면서 오류가 발생하면 오류 메시지를 읽고 이를 수정하여 프로그램을 작동시키는 과정에서 많은 것을 배우고 성장할 수 있다는 것을 느꼈습니다.


