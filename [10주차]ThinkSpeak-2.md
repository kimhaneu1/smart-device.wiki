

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


## 온습도 값 확인

ESP32연결 -> 아두이노IDE에서 코드 업로드 -> ThingSpeak 차트 확인

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/a83adb0d-48ee-4bb9-be10-45d1fbd24d01" width="600">




## 위젯 추가
Add Widgets -> Gauge, Numeric Display 추가

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/96bcfb58-d243-4793-907d-3510707fca91" width="600">


## 후기

* DHT11을 이용하여 구한 온습도 값을 웹사이트에 다양한 시각화 자료를 통해 볼 수 있어서 흥미로웠다.
* 상황에 맞는 위젯을 추가하면 더 직관적으로 데이터를 확인할 수 있을거같다.