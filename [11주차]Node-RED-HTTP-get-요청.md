## Node-RED HTTP get 설정

* cmd창에 node-red 검색해서 Node-RED에 다음과 같이 노드 설정

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/40c8433a-d2d5-4e3e-86df-103086f51a9d" width="600">

* http in 노드에 url창에 임시 url로 /update-sensor입력

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/b523857b-a0bb-4766-abd3-293dcd2a9509" width="400">

* function 노드에는 http 입력노드에서 수신한 요청의 내용을 포함하는 msg.payload 코드를 작성

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/2b0166fe-219c-45bb-bc0f-aaa0315ab42f" width="400">

* text 노드는 대시보드 확인을 위한 노드로 그룹1 생성 후 추가

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/48b83d30-a403-4141-8e4e-1cf2d652ef1c" width="400">

* debug 노드는 자동으로 msg.payload가 대상으로 되어있기 때문에 클릭 후 완료만 누르면 됨

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/df22484c-2348-40c6-90ca-d4735ca985e1" width="400">

## Node-RED HTTP get 요청

url창에 `http://자신의 ip 주소:1880/update-sensor?temperature=24.37` 입력

> 자신의 ip 주소는 cmd에 ipconfig라고 치면 IPv4 옆에 있는 주소임


***


url창에 입력 후 Node-RED에서 디버그 메세지를 확인하면 된다

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/232c6b2e-de3f-44cb-87d6-abed0dbe2c0b" width="400">

debug2 노드는 temperature: "24.37"란 메세지를 http get 요청으로 웹 서버에 보내고 debug1 노드는 "24.37"란 메세지를 포함함

***

text노드는 대시보드를 생성해서 "24.37" 메세지를 출력한다.

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/1dc86f1b-e783-4f03-ae77-0ea0b499ba2d" width="400">

## 번외-온습도 임의 값 HTTP GET 요청

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/993181a0-4548-45ef-84d3-428a5ac6e120" width="400">

function, text, debug 노드를 복사하고 gauge 노드를 추가한 후 temperature만 humidity로 바꾸고 배포


***

url창에는  `http://10.30.80.80:1880/update-sensor?temperature=24.37&humidity=30.45` 입력.
<br> 웹서버에 제공하는 온도, 습도 매개변수를 &를 통해 구분할 수 있음

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/deab8246-d5e9-4e2c-abf4-cc7f68f084b6" width="400">

### 대시보드

<img src="https://github.com/kimhaneu1/smart-device/assets/109423895/fef9d330-f611-4ad9-beb6-a3033754359e" width="300">

## 후기

* HTTP GET 요청은 웹 서버와의 상호 작용을 가능하게 해주고 매우 간단하고 직관적이었다.
* Node-RED에서 HTTP 입력 노드를 사용하여 요청을 받고, 필요한 처리를 추가한 후 HTTP 출력 노드를 사용하여 응답을 보낼 수 있었다.






