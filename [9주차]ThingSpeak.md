
## ThingSpeak :
* ThingSpeak은 인터넷에 연결된 디바이스들간의 데이터를 송수신하고 저장할 수 있는 IoT 플랫폼임.
* 센서로부터 수집한 데이터를 ThingSpeak 서버에 업로드하면, 해당 데이터를 가공하고 분석하여 그래프나 차트 등으로 시각화 함.
* REST API를 제공하므로, 다른 서비스나 애플리케이션과 연동하여 활용함.
* 오픈소스로 공개되어 있어, 누구나 자신의 서버에 설치해서 사용할 수도 있음.
## ThingSpeak 설정
* ThingSpeak사이트에 들어가서 회원가입 후 My Channels에서 New Channel 클릭.
> https://thingspeak.com/
<img src="https://user-images.githubusercontent.com/109423895/235851669-9c96b6bd-f3b9-459c-8857-7ce13374bacf.jpg" width="400">

* New Channel에서 Field1, Field2를 각각 temperature, humidity로 지정.
<img src="https://user-images.githubusercontent.com/109423895/235851902-e8a70852-7b72-44e4-a345-87a3e4485dc8.jpg" width="400">

## ESP32와 ThingSpeak 연결

* ThingSpeak 코드 및 설명

```
#include <WiFi.h>
#include <ThingSpeak.h>

const char* ssid = "현재 연결된 WIFI 이름";
const char* password = "WIFI 비밀번호";
WiFiClient client; // Thingspeak에 접속할 WiFi 객체 생성

unsigned long ch1_ID = 2126234; // Channel ID
const char* ch1_WriteKey = "FNFQI8CRE3SPD1JM"; // Write API Key

void setup() {
  Serial.begin(9600); //시리얼 통신 시작
  delay(10);
  initWiFi(); //WiFi 초기화
  ThingSpeak.begin(client); //WiFi 객체로 Thingspeak와 통신 시작
}

void loop() {
  int i;
  for (i = 0; i < 4; ++i) {
    ThingSpeak.writeField(ch1_ID, 1, i, ch1_WriteKey); //Thingspeak에 데이터 전송
    //인자로는 채널ID, 보낼필드, 보내려는 값, WriteKEY
    delay(2000);
  }
}

void initWiFi() {
  WiFi.begin(ssid, password); //입력받은 ID, PASSWORD로 WiFi 시작
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
    //WiFi가 접속될때까지 Serial에 . 을 입력
  }
}
```
> #include <ThingSpeak.h>

* ThingSpeak 헤더파일을 인클루드하기위한 라이브러리 설치

<img src="https://user-images.githubusercontent.com/109423895/235855931-6252db07-34e8-45e1-abf1-0648b7f31083.jpg" width="400">

***

> const char* ssid = "U+Net4D80";<br>
const char* password = "12345678";

* 현재 연결된 WIFI이름과 비밀번호 입력

<img src="https://user-images.githubusercontent.com/109423895/235854338-39ff80c0-5b6e-4f1d-86ba-d0dabf31cc62.jpg" width="400">

***

> unsigned long ch1_ID = 2126234;<br>
const char* ch1_WriteKey = "FNFQI8CRE3SPD1JM";

* Channel ID와 Write API Key 입력

<img src="https://user-images.githubusercontent.com/109423895/235854646-438e48b4-eee8-48d9-947e-39541d852f6a.jpg" width="400">

## 결과

ESP32연결 -> 아두이노IDE에서 코드 업로드 -> ThingSpeak 차트 확인

<img src="https://user-images.githubusercontent.com/109423895/235855305-5203d5d4-c6e9-414c-a522-35339cbf2525.jpg" width="400">

## 후기

* ThingSpeak을 사용하기 위해서는 사전에 계정을 생성하고, 해당 계정에 채널을 생성해야 했다.
* ThingSpeak과 같은 IoT 플랫폼이 어떻게 동작하는지 이해할 수 있었고, ThingSpeak 라이브러리를 이용하여 아두이노와 같은 디바이스에서 쉽게 ThingSpeak 서비스를 사용할 수 있었다.
* ThingSpeak 웹사이트에서 제공되는 다양한 기능을 이용하여 데이터를 시각화하고, 분석할 수 있었다.