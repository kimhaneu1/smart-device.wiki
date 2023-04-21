
## 목차   
1. Node-RED 설명
2. Node-RED 설치
3. Node-RED로 "Hello, World!" 출력
4. Node-RED 대시보드 
5. 후기

## Node-RED란?

* Node-RED는 IBM사에서 만든 프로그래밍 도구이며 오픈 소스로 공개되어 있습니다.
* 처음부터 IoT를 위해서 만들어졌기 때문에, IoT 기기나 API(응용 프로그램 인터페이스) 또는 여러 서비스를 시각적으로 쉽게 연결할 수 있습니다.
* 노드를 기본으로 하고, 각 노드를 선으로 연결해서 플로우를 만드는 방식입니다. 노드는 특정 기능을 수행하는 프로그램 묶음을 말합니다.
> 로우코드 개발 방법
* Node-RED는 로우코드 개발 플랫폼인데, 코드를 적게 작성하고도 응용시스템을 빠르게 만들 수 있습니다.
* 데이터 모델이나 논리의 흐름, 사용자 인터페이스를 시각적인 방식으로 블록을 연결합니다.
> 작동 환경
* 인터넷 브라우저에서는 동적인 정보를 표현하기 위해 인터프리터 언어인 자바스크립트를 사용합니다.
* 크롬의 자바스크립트 런타임 엔진을 브라우저가 아닌 컴퓨터에서 작동하도록 한 것이 Node.js이고 Node-RED는 Node.js 환경에서 작동합니다.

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

<img src="https://user-images.githubusercontent.com/109423895/233660287-ea14399e-36bb-4153-b9fa-cb7fff1779c4.jpg" width="600">

* 팔레트에서 "Dashboard" 카테고리를 선택하고, slider노드와  gauge노드를 드래그하여 편집창에서 연결합니다.

<img src="https://user-images.githubusercontent.com/109423895/233661516-b7cc27b9-13cf-47fc-b4a1-86171a722975.jpg" width="400">

* 대시보드창에 웹브라우저 버튼을 클릭합니다.

<img src="https://user-images.githubusercontent.com/109423895/233661866-42ef5cf7-c813-432c-9a7e-905dbeacfd96.jpg" width="400">

* slider로 gauge의 값을 바꿀 수 있습니다.
## 후기

* Node-RED로 helloworld를 출력하고 대시보드를 사용해본 실습을 통해, Node-RED의 기본 개념과 사용법을 익힐 수 있었습니다. helloworld를 출력하는 과정에서는, Node-RED의 흐름을 이해하고, 흐름을 구성하는 노드의 역할과 사용 방법을 익힐 수 있었습니다.
* Node-RED는 다양한 노드 패키지를 제공하여, 다양한 프로토콜과 장치와 쉽게 연결할 수 있다는 점도 장점 중 하나입니다. 대시보드를 사용해본 과정에서는, Node-RED의 대시보드 기능이 간단하고 직관적이라는 점을 알게 되었습니다.