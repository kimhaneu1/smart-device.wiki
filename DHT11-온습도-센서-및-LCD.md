## DHT11 온습도 출력

**1. 배선**

<img src="https://user-images.githubusercontent.com/109423895/229980163-9eb8e57f-2d50-4ffa-a71a-ce4959171166.jpg" width="300">

**2. 라이브러리 설치**

<img src="https://user-images.githubusercontent.com/109423895/229981362-9e314c1c-c622-41c1-a124-b635cfc28e46.jpg" width="300">

**3.코드**
```
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

void setup(){
  Serial.begin(9600);
  dht.begin();
}

void loop(){
  Serial.print(F("Hum: "));
  Serial.print(dht.readHumidity());
  Serial.print(F(" % "));
  Serial.print(F("Temp: "));
  Serial.print(dht.readTemperature);
  Serial.print(F(" *C "));
  delay(2000);
}
```
## 결과
시리얼 모니터

<img src="https://user-images.githubusercontent.com/109423895/229982001-7a76e2ef-abe5-4af6-be35-755730815640.jpg" width="300">

<br>시리얼 플로터<br><br>
습도

<img src="https://user-images.githubusercontent.com/109423895/229982060-f49293b3-2830-490c-9523-2b1054c814dc.jpg" width="300">


온도

<img src="https://user-images.githubusercontent.com/109423895/229982037-7c424728-f690-4fcd-b1c4-4e637584007b.jpg" width="300">


## lcd

1. 배선

![lcd연결](https://user-images.githubusercontent.com/109423895/229983210-0a8565b4-0aa2-4edf-9e38-9e94ae4ef163.jpg)

2.라이브러리 설치

![lcd 라이브러리](https://user-images.githubusercontent.com/109423895/229983633-196f0b4c-db50-4890-9b41-bb12eb7a42e7.jpg)

helloworld 코드
```
#include <LiquidCrystal_I2C.h>

int lcdColumns = 16;
iny lcdRows = 2;

LiquidCrystal_I2C lcd (0x27, lcdColumns, lcdRows); // 0x27 or 0x3F

void setup(){
  lcd.init();
  lcd.backlight
}

void loop(){
  lcd.secCursor(0,0);
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear();
  lcd.setCursor(0,1);
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear();
}
```
결과

https://user-images.githubusercontent.com/109423895/229984199-fcf5d99f-faa7-4bd7-b9a2-98d721fc70af.mp4

온습도 코드
```
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

#include <LiquidCrystal_I2C.h>
#include <Wire.h>
unsigned long delayTime;

int lcdColumns = 16;
int lcdRows = 2;
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);

void setup(){
  Serial.begin(115200);
  lcd.init();
  lcd.backlight();
  dht.begin();
}

void loop(){
  delay(1000);
  printValues();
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
결과

https://user-images.githubusercontent.com/109423895/229984355-cbafaf4f-2f6d-448f-abee-07bbaf498f1e.mp4



