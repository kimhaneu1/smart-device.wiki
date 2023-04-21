
## 목차   
1. Node-RED 설명
2. Node-RED 설치
3. Node-RED로 "Hello, World!" 출력
4. Node-RED 대시보드 
5. 후기

## Node-RED란?

Node-RED는 IoT 애플리케이션을 만들기 위한 시각적인 플로우 기반 프로그래밍 환경으로, 사용자가 드래그 앤 드롭 방식으로 노드를 연결하여 다양한 소스로부터 데이터를 수집하고 처리하는 프로그램을 쉽게 만들 수 있습니다. 이를 위해 Node.js 기반으로 만들어졌으며, MQTT, HTTP, TCP, UDP, WebSocket 등 다양한 프로토콜을 지원합니다. Node-RED는 에디터와 런타임으로 구성되며, 현재 많은 기업과 개발자들이 사용하고 있습니다.

## Node-RED 설치
* Node.js 다운

https://nodejs.org/ko/download

<img src="https://user-images.githubusercontent.com/109423895/233633910-77055bcb-2b7e-4c58-b798-07f970e868fc.jpg" width="600">

* Node-RED 설치-명령 프롬프트에서 다음 명령어를 실행

   `npm install -g --unsafe-perm node-red`

* Node-RED 실행-명령 프롬프트에서 다음 명령어를 실행

   `node-red`

* Node-RED 접속-웹 브라우저에서 cmd에 뜬 URL에 접속하여 Node-RED 에디터를 열 수 있습니다.

<img src="https://user-images.githubusercontent.com/109423895/233636155-36651591-54c4-4d22-adbb-639ccccedec3.jpg" width="600">

## Node-RED로 "Hello, World!" 출력하기

<img src="https://user-images.githubusercontent.com/109423895/233637897-aa5ba8db-ab9f-445c-bf2b-70068ac27708.jpg" width="600">

* inject노드와 debug노드를 연결합니다.

<img src="https://user-images.githubusercontent.com/109423895/233638712-2a2ef818-1269-46e0-b6da-88bd7ec3b8fc.jpg" width="600">

* inject노드 수정에 들어가 timestamp를 string으로 바꿔준 후 "Hello, World!"를 입력합니다.

<img src="https://user-images.githubusercontent.com/109423895/233639805-d1509b0f-e908-4114-b37e-89c6e31a3461.jpg" width="600">

* 오른쪽 위 배포하기를 누른 후 inject노드의 블럭을 클릭합니다.

## Node-RED 대시보드

<img src="https://user-images.githubusercontent.com/109423895/233650205-db808792-ec6c-4772-b4ef-b1d21dc31e96.jpg" width="600">

* 메뉴의 팔렛트 관리에 들어가 node-red-dashboard를 검색하여 설치합니다.

<img src="https://user-images.githubusercontent.com/109423895/233655505-29159b5a-1681-42df-b60b-40e729722009.jpg" width="300">

* 팔레트에서 "Dashboard" 카테고리를 선택하고, 사용하려는 UI 노드를 드래그하여 편집창으로 끌어옵니다.

## 후기

* Node-RED로 helloworld를 출력하고 대시보드를 사용해본 실습을 통해, Node-RED의 기본 개념과 사용법을 익힐 수 있었습니다. helloworld를 출력하는 과정에서는, Node-RED의 흐름을 이해하고, 흐름을 구성하는 노드의 역할과 사용 방법을 익힐 수 있었습니다.
* Node-RED는 다양한 노드 패키지를 제공하여, 다양한 프로토콜과 장치와 쉽게 연결할 수 있다는 점도 장점 중 하나입니다. 대시보드를 사용해본 과정에서는, Node-RED의 대시보드 기능이 간단하고 직관적이라는 점을 알게 되었습니다.