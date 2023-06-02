
## Node-Red&MQTT 온습도 출력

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

시리얼 모니터 확인 후 MQTT 설정

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/a7f0f8a4-d31a-4d61-a010-e4006a070eae" width="600">

***

아래 사진과 같이 mqtt in노드를 추가하여 설정

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/b149a866-05b4-44f2-b011-0c3648709ee6" width="600">

<br>

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/2bbe0728-7b3c-4dff-866f-558196010321" width="400">

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/be03c19c-44bd-4aa5-b094-c92e3a8f79b0" width="400">

## 결과

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/1143fdb4-90c3-449f-8311-a295d4dcda97" width="300">

## 후기

Node-RED를 사용하여 온습도 데이터를 실시간으로 시각화하는 경험을 했습니다. 센서에서 수집한 데이터를 MQTT 브로커를 통해 Node-RED로 전송하고, Node-RED 대시보드에서 이를 그래프나 게이지 등으로 표현하는 것은 매우 흥미로웠습니다.
