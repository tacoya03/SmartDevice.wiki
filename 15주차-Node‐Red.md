# 🎯Node-Red

## 📂 Node-Red

---
### 🔍 Node-Red란?
Node-RED는 JavaScript 기반의 플로우(flow) 기반 프로그래밍 도구로, IBM에서 개발하고 오픈소스로 공개된 프로젝트입니다.<br>
브라우저 기반의 그래픽 인터페이스를 통해 노드(node)를 끌어다 놓아 쉽게 워크플로우를 구성할 수 있습니다.

---
### 🔍 Node-Red 특징
* **브라우저 기반**의 비주얼 프로그래밍 환경

* **Node.js 기반**으로 동작

* 수많은 노드와 커뮤니티 노드 지원

* 다양한 프로토콜 지원 (MQTT, HTTP, WebSocket 등)

* 플로우를 **JSON 파일로 저장**하여 버전 관리 용이

* 다양한 플랫폼(Raspberry Pi, Windows, Linux 등)에서 실행 가능

---
### 🔍 Node-Red 장점

항목 | 설명
-- | --
쉬운 사용성 | 드래그 앤 드롭 UI로 초보자도 빠르게 사용 가능
빠른 프로토타이핑 | 간단한 IoT/웹 자동화를 빠르게 구현
확장성 | 사용자 정의 노드, 서드파티 노드 설치 가능
강력한 통합 능력 | REST API, MQTT, WebSocket, 데이터베이스 등 다양한 시스템과 통합
실시간 처리 | 이벤트 기반으로 실시간 데이터 처리에 적합

---
### 🔍 Node-Red 단점

항목 | 설명
-- | --
복잡한 로직 한계 | UI 중심이라 복잡한 로직 처리엔 한계가 있음 (JavaScript function 노드로 보완 가능)
성능 문제 | 대규모 트래픽이나 고성능이 필요한 시스템에는 비효율적일 수 있음
협업 어려움 | 시각적 인터페이스라 협업이나 버전관리가 어렵거나 제한될 수 있음
보안 고려 필요 | 인증, 접근 제어 설정을 제대로 하지 않으면 보안에 취약

---
### 🔍 Node-Red 사용되는 곳
* **IoT 프로젝트:** 센서 데이터 수집, 처리, MQTT 브로커 연결

* **홈 오토메이션:** 스마트홈 자동화 (ex: 전등 켜짐/꺼짐, 알림)

* **웹 API 통합:** 외부 REST API 호출 및 데이터 처리

* **데이터 시각화:** 데이터 수집 후 Dashboard를 통해 시각화

* **챗봇 백엔드:** 메시지 처리 흐름 구현

* **알림 시스템:** 조건에 따른 Slack/Discord/Email 자동 알림

---
### 🔍 Node-Red 역할
* **데이터 흐름 관리자:** 다양한 데이터 출처를 받아 변환 및 전달

* **자동화 허브:** 이벤트 중심으로 동작하여 다양한 시스템 자동화 구현

* **중계자 (Bridge):** 센서, 클라우드, 데이터베이스 등 이질적인 시스템 간의 브릿지 역할

---
### 🔍 Node-Red 주의사항
* **Function 노드 과용 주의:** 비주얼 프로그래밍의 장점이 사라짐

* **루프 형성 금지:** 메시지가 무한 순환하지 않도록 주의

* **보안 강화:** 인증, TLS 설정, 관리자 비밀번호 설정 필수

* **리소스 관리:** 무거운 연산은 외부 서버나 함수로 분리

* **버전 관리:** 플로우 JSON 파일은 Git 등으로 관리 필요

---
# 🎯Node-Red 실습

## ⭐ "Node-Red" 실습 준비

---
### ✅ 실습 준비
* Node-Red를 위해 "Node.Js"를 설치합니다.<br>
"https://nodejs.org/ko"

![스크린샷 2025-06-21 113315](https://github.com/user-attachments/assets/44586db2-2c75-447e-a31b-dedafd7fd77e)

---
* 설치된 파일을 실행시키고, "명령 프롬포트"를 열고, 아래 코드를 입력한다

```
npm install -g --unsafe-perm node-red
```

![스크린샷 2025-06-21 114527](https://github.com/user-attachments/assets/1d72258d-a92c-4095-8e8b-ef6d454ade29)

---
* 다음으로 "node-red" 입력해서 아래 주소를 복사하고, 웹 브라우저에 붙여넣는다

![스크린샷 2025-06-21 114852](https://github.com/user-attachments/assets/7356d8f7-72b2-498e-b199-9267b04d2899)

---
---
## ⭐ debug에 텍스트 출력

### ✅ 노드 연결

![스크린샷 2025-06-21 225540](https://github.com/user-attachments/assets/e5f59361-fed2-4511-a500-b22f72d5ee19)

---
### ✅ 실습 과정
* 일반에서 **"inject" 노드**를 추가
   * "msg.topic" 뒷부분에 원하는 text 삽입

![스크린샷 2025-06-21 225611](https://github.com/user-attachments/assets/d489252e-a712-4f82-b1d0-d612687cf9ba)

---
* 일반에서 **"debug" 노드**를 추가

![스크린샷 2025-06-21 225056](https://github.com/user-attachments/assets/a41fb158-2861-4ce6-84f8-ca2f6cda5dfe)

---
### 🔥 실습결과
"inject" 노드에 각각 "안녕하세요", "스마트 디바이스 실습 15주차 실습", "Node-Red 실습중입니다" 넣어서 출력해봤습니다

![스크린샷 2025-06-21 225552](https://github.com/user-attachments/assets/b7a411f4-1949-4795-8642-d84bb0b99af6)

---
---
## ⭐ 메세지 객체 속성 출력하기

### ✅ 노드 연결

![스크린샷 2025-06-22 205227](https://github.com/user-attachments/assets/804380db-c1e4-434e-b0e4-e5432f54b3fa)

---
### ✅ 실습 과정
* "inject" 노드

![스크린샷 2025-06-22 205240](https://github.com/user-attachments/assets/008b6d92-e6d9-4e38-9a4e-343750c1f029)

---
* 첫번째 "debug" 노드

![스크린샷 2025-06-22 205247](https://github.com/user-attachments/assets/1c5ca2d7-d0c9-4cae-8b9e-2e963fc76c27)

---
* 두번째 "debug" 노드

![스크린샷 2025-06-22 205253](https://github.com/user-attachments/assets/66174bad-1271-4c43-9e4c-49b5721f50f0)

---
* 세번째 "debug" 노드

![스크린샷 2025-06-22 205300](https://github.com/user-attachments/assets/280c610c-4d1a-4ac6-ad49-b622f9f825c3)

---
### 🔥 실습결과

![스크린샷 2025-06-22 205233](https://github.com/user-attachments/assets/a253a1d6-aaa3-449e-a6e4-e3144fd9b13c)

---
---
## ⭐ 디버그 모드 비활성화

### ✅ 노드 연결

![스크린샷 2025-06-22 205847](https://github.com/user-attachments/assets/95d54a6f-29b1-4f9c-9c9f-f5ff1f6536ec)

---
### ✅ 실습 과정
* "topic" 문구인 "debug 4"를 제외한 나머지를 비활성화 한다.

![스크린샷 2025-06-22 205847](https://github.com/user-attachments/assets/4e8b6450-d3ca-41b9-834b-cc93c52cfefb)

---
### 🔥 실습결과

![스크린샷 2025-06-22 205854](https://github.com/user-attachments/assets/06b0c821-f30e-4193-8807-fcb7106488db)

---
---
## ⭐ 문자열 변경

### ✅ 노드 연결

![스크린샷 2025-06-22 210445](https://github.com/user-attachments/assets/386203b1-28f2-41c8-91c9-663d6db688d8)

---
### ✅ 실습 과정
* "inject" 노드

![스크린샷 2025-06-22 210450](https://github.com/user-attachments/assets/83a0d430-2d78-4ee8-b613-119eed15666c)

---
* "function" 노드

![스크린샷 2025-06-22 210457](https://github.com/user-attachments/assets/5b65a7be-aa2f-4fd8-87a4-af373913d04d)

* "debug" 노드

![스크린샷 2025-06-22 210504](https://github.com/user-attachments/assets/2090e8a2-7935-446d-93f9-b2e75bd22d2d)

---
### 🔥 실습결과
"inject" 노드에 "안녕"과 "function" 노드의 "하십니까"가 합쳐져서 출력된다

![스크린샷 2025-06-22 210520](https://github.com/user-attachments/assets/a7eeab95-f0a8-4050-8cdf-96a9ce0ab868)

---
---
## ⭐ 덧셈
**"inject" 노드로 24 입력하고, "function" 노드로 +5 해보기**

---
### ✅ 노드 연결

![스크린샷 2025-06-22 211142](https://github.com/user-attachments/assets/38ddf8f8-feb1-46d2-b3ca-eeca56a5fcc2)

---
### ✅ 실습 과정
* 일반에서 **"inject" 노드**를 추가
   * msg.payload = 24
   * msg.topic = +5 실행

![스크린샷 2025-06-22 211153](https://github.com/user-attachments/assets/aac7ba52-a3a8-409f-b1ce-9bf2450767b0)

---
* "function" 노드

![스크린샷 2025-06-22 211203](https://github.com/user-attachments/assets/115ff9a5-d80f-430f-b26d-630e832495db)

---
* "debug" 노드

![스크린샷 2025-06-22 211434](https://github.com/user-attachments/assets/75540ec7-6efa-409c-9763-dd2f451c446f)

---
### 🔥 실습결과
아래와 같이 24 + 5 인 29가 출력되는 것을 확인할 수 있습니다.

![스크린샷 2025-06-22 211537](https://github.com/user-attachments/assets/6ab04fe8-1f2e-431e-950b-e8556d7239d5)

---
---
## ⭐ 날씨 Api 받아와서 출력해보기 **(추가실습)**
** "Open Weather Map" 사이트 날씨 Api 값을 받아와서 출력해 보았습니다.


### ✅ 노드 연결

![스크린샷 2025-06-21 234150](https://github.com/user-attachments/assets/a62bb2c5-e29d-45cf-8749-08d27e312b93)

---
### ✅ 실습 과정

* "https://openweathermap.org/" Open Weather Map 사이트에 접속한다

![스크린샷 2025-06-22 212227](https://github.com/user-attachments/assets/bc93ae87-caa5-47c0-85ee-14a4c391d99e)

---
"API" 카테고리에서 Api 호출 받아오는 방법을 참고한다

![스크린샷 2025-06-22 212142](https://github.com/user-attachments/assets/ae8032c9-fdbd-45e4-af75-23fbedb438e3)

---
* 일반에서 **"inject" 노드**를 추가

![스크린샷 2025-06-21 224946](https://github.com/user-attachments/assets/4ac6beec-1a3f-4495-a8ba-87d9de14de6d)

---
* 네트워크에서 **"http request" 노드**를 추가
   * 메소드: **GET**
   * URL: **"Open Weather Map" API 값**을 입력
   * 페이로드: **ignore**

![스크린샷 2025-06-21 224504](https://github.com/user-attachments/assets/232b2837-6499-436b-9b58-0bb1ac170f80)

---
* parser에서 **"json" 노드**를 추가
   * 동작: **항상 JavaScript 오브젝트로 변환**
   * 프로퍼티: **msg.payload**

![스크린샷 2025-06-21 224635](https://github.com/user-attachments/assets/6f5317ac-5faf-4e50-85c9-42f4afcc734f)

---
* 일반에서 **"debug" 노드**를 추가

![스크린샷 2025-06-21 224702](https://github.com/user-attachments/assets/f6eb0905-15c7-4ba9-9291-6d5abd4b5269)

---
### 🔥 실습결과
결과는 아래와 같이 출력이 되고, 상세설명한 부분을 추가로 정리해봤습니다
* weather
   * main: **Clouds** (구름)

* main
   * temp: **295.88K -> 22,7°C** (현재 온도)
   * fells_like: **296.69K -> 23.5°C** (체감 온도)
   * pressure: **1005hPa** (대기압)
   * humidity: **95%** (습도)
   * sea_level: **1005 hPa** → 해수면 기준 기압
   * grnd_level: **988 hPa** → 지상 기준 기압
   * visibility: **10000 m** → 시야 거리 (10km)

* wind
   * speed: **1.74m/s** (바람속도)
   * deg: **245°** (풍향)

![스크린샷 2025-06-21 222015](https://github.com/user-attachments/assets/f2b6e969-7ccf-4b23-be1a-ebdb9711c0fa)
