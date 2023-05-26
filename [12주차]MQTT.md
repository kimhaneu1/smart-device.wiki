## MQTT
> MQTT란?

* 사물인터넷(IoT)을 위한 OASIS 표준 메시징 프로토콜
* 작은 코드 풋 프린트와 최소 네트워크 대역폭으로 원격 장치를 연결하는 데 이상적인 매우 가벼운 게시/구독 메시징 전송으로 설계
* 오늘날 자동차,제조,통신,석유 및 가스 등과 같은 다양한 산업에서 사용됨

> MQTT의 장점

1. 가볍고 효율적
1. 양방향 통신
1. 수백만 사물로 확장
1. 안정적인 메시지 전달
1. 신뢰할 수 없는 네트워크 지원
1. 보안 활성화

## MQTT 브로커로 온습도 출력

ESP32에 DHT11 연결후 코드 작성

```
#include <WiFi.h>

#include <EspMQTTClient.h>

#include <DHT.h>

#define DHTTYPE DHT11

DHT dht(13, DHTTYPE);

float temp1,humid1;

char temp[10];

char humid[10];

EspMQTTClient client(

"haneul", // WiFi ID

"00000001", // WiFi PW

"broker.mqtt-dashboard.com", // Host

"MQTT_TestClient", // Client ID

1883// Port

);

void setup()

{

Serial.begin(115200);

dht.begin();

client.enableDebuggingMessages();

client.enableLastWillMessage("TestClient/lastwill", "I am going offline");

}

void onConnectionEstablished(){

}

void loop() {

client.loop();

temp1 = dht.readTemperature();

humid1 = dht.readHumidity();

sprintf(temp, "%.2f" ,dht.readTemperature());

sprintf(humid, "%.2f" ,dht.readHumidity());

Serial.print(F("Humidity : "));

Serial.println(humid1);

Serial.print(F("Temperature : "));

Serial.println(temp1);

client.publish("temp", temp);

client.publish("humid", humid);

delay(5000);

}
```
> 와이파이는 휴대용 핫스팟 사용 권장
<br>
<br>
<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/8bcd8af9-97a6-4825-a500-5aa187ef620e" width="300">

업로드 후 시리얼 모니터 확인

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/19ea6f9c-e8b1-48ff-80d8-f7e6e18cf1f4" width="350">

connect후 Qos:2 temp, Qos:1 humid 추가

## 결과

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/9445cfde-8525-4dfa-9e95-08c356fc57c8" width="350">

## 후기

MQTT연결이 잘 안돼서 와이파이나 DHT11연결, 코드의 오류를 찾아봤는데 잘 안됐었고 위 코드의 MQTT 클라이언트 ID랑 포트번호를 그대로 하고 연결을 여러번 하니까 됐는데 이유는 코드에서 주어진 값인 "MQTT_TestClient"와 1883은 MQTT 브로커의 설정과 일치하는 경우가 많기 때문에 기본값으로 사용되는 경우입니다. 일반적으로 MQTT 브로커는 클라이언트 ID를 고유하게 식별하고, 포트 번호는 MQTT 프로토콜의 기본 포트인 1883을 사용합니다.


