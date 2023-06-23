## AWS & Node-Red

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/78708e5c-2d88-4412-9468-907801146a34" width="500">


- AWS (Amazon Web Services)는 아마존에서 제공하는 클라우드 컴퓨팅 플랫폼입니다. AWS는 인프라, 서버, 데이터베이스, 저장소, 네트워킹 및 다양한 기능과 서비스를 제공하여 기업과 개발자가 안전하고 확장 가능한 애플리케이션을 구축하고 실행할 수 있도록 지원합니다. AWS는 글로벌 인프라스트럭처를 기반으로한 서비스로서, 수많은 데이터 센터 및 서버를 보유하고 있어 전세계에서 안정적인 서비스 제공이 가능합니다.

- Node-RED는 IBM에서 개발된 오픈 소스의 시각적 플로우 프로그래밍 툴입니다. Node-RED는 웹 기반의 편집기를 통해 드래그 앤 드롭 방식으로 노드(Node)를 연결하여 워크플로우를 구성하는 방식으로 프로그래밍을 수행할 수 있습니다. 노드는 데이터 처리, 제어, 연결, 통신 등 다양한 작업을 수행할 수 있는 기능을 가지고 있으며, 이러한 노드들을 연결하여 복잡한 로직을 시각적으로 구현할 수 있습니다.

- AWS와 Node-RED는 함께 사용되어 AWS의 다양한 서비스와 통합하고, 워크플로우 기반의 개발을 통해 효율적이고 유연한 클라우드 기반 애플리케이션을 구축할 수 있습니다. AWS에서는 Node-RED를 호스팅하고 실행할 수 있는 다양한 옵션을 제공하여 개발자들이 AWS 환경에서 손쉽게 Node-RED를 활용할 수 있도록 지원하고 있습니다.

# 실습 순서

1. AWS와 ESP32 연결
1. AWS와 MQTT 연결
1. ESP32 온습도 값 AWS로 출력
1. AWS와 Node-Red 연결

## 1. AWS와 ESP32 연결

### 순서

1. [AWS](https://portal.aws.amazon.com/billing/signup?refid=em_127222&redirect_url=https%3A%2F%2Faws.amazon.com%2Fregistration-confirmation&language=ko_kr#/start/email) 계정 생성 -> AWS IoT -> 모든 디바이스 -> 사물 생성
2. 인증키 다운로드

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/e28f3844-5044-45c4-9958-41dbf8dceda7" width="500">

3. 생성한 사물에서 ARN 복사 후 정책 생성 -> 정책 리소스에 ARN 기입
> iot:Connect -> client/사물이름<br>
> iot:Publish -> topic/토픽이름/pub<br>
> iot:Receive -> topic/토픽이름/sub<br>
> iot:Subscribe -> topicfilter/토픽이름/sub

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/679b431f-a1de-4469-9ef2-5de0b93be6dc" width="900">

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/91538a72-65eb-437a-a283-1f60c79e36f0" width="900">

4. 사물 선택 후 하단에 인증서 클릭 -> 작업 -> 정책 연결

5. 아두이노IDE ArduinoJson / lwmqtt 라이브러리 설치 -> 코드 입력

```
#include "secrets.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include "WiFi.h"

// The MQTT topics that this device should publish/subscribe
#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub" // publish토픽이름/pub
#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub" // subscribe토픽이름/sub

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);

void connectAWS()
{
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

  // Connect to the MQTT broker on the AWS endpoint we defined earlier
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);

  Serial.print("Connecting to AWS IOT");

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
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["sensor_a0"] = analogRead(0);
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // print to client

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);

//  StaticJsonDocument<200> doc;
//  deserializeJson(doc, payload);
//  const char* message = doc["message"];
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

6. secrets.h 헤더파일 생성
> 메모장으로 secrets.h 파일 생성 -> 인증서를 새 메모장에 드래그해서 나오는 암호키 입력

```

#include <pgmspace.h>

#define SECRET
#define THINGNAME ""

const char WIFI_SSID[] = "yourwifi";
const char WIFI_PASSWORD[] = "your password";
const char AWS_IOT_ENDPOINT[] = "xxxxx.amazonaws.com";  // AWS 엔드포인트 -> 설정에서 확인할 수 있음.

// Amazon Root CA 1
static const char AWS_CERT_CA[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)EOF";

// Device Certificate
static const char AWS_CERT_CRT[] PROGMEM = R"KEY(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)KEY";

// Device Private Key
static const char AWS_CERT_PRIVATE[] PROGMEM = R"KEY(
-----BEGIN RSA PRIVATE KEY-----
-----END RSA PRIVATE KEY-----
)KEY";
```

7. 시리얼 모니터 확인

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/c6b171e8-7115-4faf-9d34-f9079cba0023" width="800">

> 어떤 오류로 인해 연결이 되지 않음.

## 해결 방법

secrets.h파일에 #define THINGNAME ""에서 ""사이에 사물이름을 적어야 함.<br>
+wifi도 5g에서 LTE핫스팟으로 바꿈

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/a1198a63-0c02-4f31-a2c9-435187429df5" width="600">

## 2. AWS와 MQTT 연결

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/d0b5f3ea-e6ff-43c8-8255-4dc28f5ce686" width="400">

## 3. ESP32 온습도 값 AWS로 출력

### 코드 입력
```
#include "secrets.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>
#include <WiFi.h>

// AWS IoT 설정
#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"
#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"

// DHT11 센서 설정
#define DHT_PIN 13       // DHT11 데이터 핀
#define DHT_TYPE DHT11  // DHT11 센서

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);

DHT dht(DHT_PIN, DHT_TYPE);

void connectAWS()
{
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

  // Connect to the MQTT broker on the AWS endpoint we defined earlier
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);

  Serial.print("Connecting to AWS IoT");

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

void publishMessage(float temperature, float humidity)
{
  StaticJsonDocument<200> doc;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);
}

void setup() {
  Serial.begin(9600);
  connectAWS();
  dht.begin();
}

void loop() {
  // 온습도 데이터 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();
  Serial.println(temperature);
  Serial.println(humidity);
  // 유효한 값인지 확인
  // if (isnan(temperature) || isnan(humidity)) {
  //   Serial.println("Failed to read from DHT sensor!");
  //   return;
  // }

  // 온습도 데이터를 AWS IoT에 전송
  publishMessage(temperature, humidity);

  // AWS IoT 클라이언트 루프
  client.loop();

  delay(1000);
}
```

### 시리얼 모니터 확인

<img width="300" alt="스크린샷 2023-06-23 141422" src="https://github.com/kimhaneu1/smart-device/assets/109423895/c2d4c56c-8625-434f-bada-bd20e1dfe3e0">

### AWS-MQTT 테스트 클라이언트 확인
<img width="400" src="https://github.com/kimhaneu1/smart-device/assets/109423895/7a958f07-6cc6-45e4-b788-7526e645e73a">


## AWS와 Node-Red 연결



## 후기

- AWS와 접속이 안되는 이유를 찾아보려고 WIFI, topic이름, 엔드포인트 등 여러가지 문제를 고쳐봤지만 끝내 연결이 안돼서 아쉬움.
> ㄴ6/23 #define THINGNAME "" 에 사물이름을 적고 연결한 wifi를 5g에서 LTE핫스팟으로 변경하였더니 연결됨!
- AWS의 사물, 정책 등 클라우드 플랫폼 사용법을 어느정도 알게 되었음.
