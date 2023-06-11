## AWS란?

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/b1993a69-1c4e-4bd0-9af2-bc91d00398c4" width="500">


클라우드 컴퓨팅은 인터넷을 통해 IT 리소스를 제공하는 컴퓨팅 모델. 이 모델은 기업이나 개인이 자체적으로 서버를 보유하거나 유지 관리할 필요 없이 필요한 컴퓨팅 리소스에 접근할 수 있게 함. 클라우드 컴퓨팅은 가상화 기술을 기반으로 하여 서버, 스토리지, 네트워크, 데이터베이스, 애플리케이션 및 기타 IT 리소스를 필요한 만큼 확장하거나 축소할 수 있음.

AWS(Amazon Web Services)는 아마존 닷컴에서 제공하는 클라우드 컴퓨팅 플랫폼.

AWS는 다양한 클라우드 기반 서비스를 제공하여 기업과 개발자가 안전하고 확장 가능한 방식으로 애플리케이션을 실행, 관리 및 확장할 수 있게 해줌. AWS는 글로벌 인프라를 통해 컴퓨팅 파워, 스토리지, 데이터베이스, 인공 지능, 보안 및 기타 기술 서비스를 제공함.

* * *

## Amazon IoT Core

- Amazon IoT Core는 AWS에서 제공하는 인터넷 상의 사물(Internet of Things, IoT)을 연결, 관리 및 보안하기 위한 서비스입니다.
- MQTT(Messaging Queue Telemetry Transport) 프로토콜을 기반으로 하는 디바이스와의 통신을 지원합니다.
- MQTT를 사용하여 디바이스 간의 메시징, 실시간 데이터 스트리밍, 디바이스 상태 관리 등을 수행할 수 있습니다.
- MQTT를 통해 수집한 디바이스 데이터를 다른 AWS 서비스와 연계하여 분석, 저장, 가시화하는 등의 작업을 수행할 수 있습니다.

* * *

## AWS 실습

DHT11 -> ESP32 -> pub(MQTT) -> AWS(MQTT broker & client + Node-RED) -> HTTP -> PC or SmartPhone Web Browser

```
//https://aws.amazon.com/ko/blogs/compute/building-an-aws-iot-core-device-using-aws-serverless-and-an-esp32/

#include <pgmspace.h>
#include "secrets.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include "WiFi.h"

#define SECRET
#define THINGNAME "Mtest"
// The MQTT topics that this device should publish/subscribe
#define AWS_IOT_PUBLISH_TOPIC   "outTopic"
#define AWS_IOT_SUBSCRIBE_TOPIC "inTopic"

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);

const char WIFI_SSID[] = "i2r";
const char WIFI_PASSWORD[] = "00000000";
const char AWS_IOT_ENDPOINT[] = "*****************.iot.us-east-2.amazonaws.com";

void connectAWS()
{
  // Connect to Wi-Fi
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.println("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
    Serial.print(".");
  }

  // Configure WiFiClientSecure to use the AWS IoT device credentials
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  // Connect to the MQTT broker on the AWS endpoint
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);

  Serial.print("Connecting to AWS IoT");

  // Keep trying to connect until successful
  while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
  }

  if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  // Subscribe to a topic
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);

  Serial.println("AWS IoT Connected!");
}

void publishMessage()
{
  // Create a JSON document
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["sensor_a0"] = analogRead(0);
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // Convert JSON document to string

  // Publish the message to the specified topic
  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);

  // Handle the received message here
  // You can parse the payload JSON and perform actions based on the data
}

void setup() {
  Serial.begin(9600);
  connectAWS();
}

void loop() {
  publishMessage();
  client.loop();
  delay(1000);
}

```

## 후기

실습을 통해 AWS의 다양한 서비스를 경험해보면서, 서버 설정, 데이터베이스 관리, 스케일링 등의 작업을 쉽게 수행할 수 있다는 점을 느낄 수 있었습니다.