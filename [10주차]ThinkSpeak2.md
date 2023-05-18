

## DHT11로 온습도 값을 읽어와 ThingSpeak에 보내기
### 코드


```
#include <WiFi.h>
#include <WiFiClient.h>
#include <DHT.h>

#define WIFI_SSID "YourWiFiSSID"
#define WIFI_PASSWORD "YourWiFiPassword"

#define DHT_PIN 4 // DHT11 센서 연결 핀
#define DHT_TYPE DHT11

#define THINGSPEAK_SERVER "api.thingspeak.com"
#define THINGSPEAK_API_KEY "YourThingSpeakAPIKey"
#define THINGSPEAK_CHANNEL_ID "YourChannelID"

DHT dht(DHT_PIN, DHT_TYPE);

WiFiClient client;

void setup() {
  Serial.begin(115200);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }

  Serial.println("Connected to WiFi!");

  dht.begin();
}

void loop() {
  float temperature = dht.readTemperature(); // 온도 읽기
  float humidity = dht.readHumidity(); // 습도 읽기

  if (isnan(temperature) || isnan(humidity)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" °C, Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  if (client.connect(THINGSPEAK_SERVER, 80)) {
    String data = String("field1=") + String(temperature) +
                  "&field2=" + String(humidity);

    String request = String("POST /update HTTP/1.1\n") +
                     "Host: " + String(THINGSPEAK_SERVER) + "\n" +
                     "Connection: close\n" +
                     "X-THINGSPEAKAPIKEY: " + String(THINGSPEAK_API_KEY) + "\n" +
                     "Content-Type: application/x-www-form-urlencoded\n" +
                     "Content-Length: " + String(data.length()) + "\n\n" +
                     data;

    client.print(request);

    Serial.println("Sending data to ThingSpeak...");

    delay(2000); // ThingSpeak 서버에 전송을 위해 충분한 지연 시간

    client.stop();
  }
  else {
    Serial.println("Failed to connect to ThingSpeak!");
  }

  delay(5000); // 5초마다 전송
}
```


## 온도 값 확인

ESP32연결 -> 아두이노IDE에서 코드 업로드 -> ThingSpeak 차트 확인

<img src="https://user-images.githubusercontent.com/109423895/235855305-5203d5d4-c6e9-414c-a522-35339cbf2525.jpg" width="400">

## 위젯 추가

## 후기

* ThingSpeak을 사용하기 위해서는 사전에 계정을 생성하고, 해당 계정에 채널을 생성해야 했다.
* ThingSpeak과 같은 IoT 플랫폼이 어떻게 동작하는지 이해할 수 있었고, ThingSpeak 라이브러리를 이용하여 아두이노와 같은 디바이스에서 쉽게 ThingSpeak 서비스를 사용할 수 있었다.
* ThingSpeak 웹사이트에서 제공되는 다양한 기능을 이용하여 데이터를 시각화하고, 분석할 수 있었다.