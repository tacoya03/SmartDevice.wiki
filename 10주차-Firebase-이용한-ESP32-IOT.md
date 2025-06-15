# 🎯Firebase 이용한 ESP32 IOT

## 📂 Firebase

---
### 🔍 Firebase란?
**Firebase는 Google에서 제공하는 모바일 및 웹 애플리케이션 개발 플랫폼입니다.** <br>
**모바일 및 웹 애플리케이션 개발에 필요한 여러 기능을 제공하여 서버 없이도 빠르고 쉽게 앱을 만들 수 있게 도와줍니다.**

---
### 🔍 Firebase 주요특징
항목 | 설명
-- | --
통합 플랫폼 | 인증, DB, 호스팅, 알림, 분석 등 다양한 기능을 하나의 플랫폼에서 제공
서버리스(Serverless) | 별도의 서버를 구축하거나 관리하지 않아도 됨
실시간 동기화 | Realtime Database, Firestore 등은 클라이언트 간 실시간 데이터 업데이트 가능
크로스 플랫폼 지원 | Android, iOS, 웹, Unity, C++, Flutter 등 다양한 환경 지원
Google Cloud와의 연동성 | Google Cloud Functions, Cloud Storage 등과 연동하여 확장 가능

---
### 🔍 Firebase 내부 서비스
분류 | 서비스명 | 설명
-- | -- | --
인증 | Authentication | 이메일/비밀번호, 소셜 로그인, 익명 로그인 등을 쉽게 구현
데이터베이스 | Firestore, Realtime Database | NoSQL 기반 DB. 실시간 데이터 처리 지원
파일 저장 | Firebase Storage | 이미지, 동영상 등의 대용량 파일 저장
서버리스 함수 | Cloud Functions | 이벤트 기반으로 백엔드 로직 실행 가능 (ex: 사용자가 가입했을 때 이메일 전송)
호스팅 | Firebase Hosting | 정적 웹 페이지를 전 세계 CDN으로 빠르게 배포
알림 | Cloud Messaging (FCM) | 푸시 알림을 모바일 및 웹에 전송
분석 | Google Analytics for Firebase | 앱 사용 패턴 분석, 사용자 행동 추적
앱 품질 모니터링 | Crashlytics, Performance Monitoring | 앱 충돌 및 성능 이슈 모니터링
머신러닝 | Firebase ML | 이미지 라벨링, 텍스트 인식 등 ML 기능 제공

---
### 🔍 Firebase 장점
* **빠른 개발 속도**<br>
→ 서버 없이도 즉시 앱의 핵심 기능 구현 가능 (예: 인증, DB 등)

* **실시간 동기화**<br>
→ 채팅, 실시간 협업 앱 등에 유리

* **무료 요금제 제공 (Spark Plan)**<br>
→ 소규모 앱이나 학습 목적으로 충분

* **자동 확장**<br>
→ 사용자 수가 많아져도 별도 서버 관리 없이 확장 가능

* **강력한 통계 분석**<br>
→ Analytics를 통해 사용자 분석, 마케팅 전략 수립 가능

---
### 🔍 Firebase 단점
단점 | 설명
-- | --
비용 증가 | 사용량이 많아지면 유료 요금제에서 급격히 비용 증가 가능
NoSQL의 복잡성 | RDBMS에 익숙한 개발자에게는 데이터 구조 설계가 어려울 수 있음
복잡한 백엔드에 한계 | 서버리스 함수만으로는 복잡한 백엔드 시스템 구현이 어려울 수 있음
Google 종속성 | Google 서비스에 강하게 의존함 → 벤더 락인(Vendor Lock-in) 우려

---
### 🔍 Firebase 사용되는 분야
분야 | 예시
-- | --
모바일 앱 | SNS, 메신저, 쇼핑 앱 등
웹 애플리케이션 | 대시보드, 블로그, 포트폴리오 사이트
스타트업 MVP 개발 | 빠르게 프로토타입 만들기
실시간 기능 앱 | 채팅, 실시간 협업 툴 (예: Google Docs 유사 앱)
게임 앱 | 사용자 인증, 실시간 데이터 동기화, 점수 기록 등

---
### 🔍 활용할 때 도움되는 추가 정보
**1. 보안**<br>
* Firebase의 DB, Storage 등은 Security Rules를 통해 접근 제어 가능
* OAuth2, 토큰 기반 인증 지원

**2. 로컬 개발**<br>
* Firebase Emulator Suite를 사용하면 로컬에서 Authentication, Firestore, Functions 등을 테스트 가능

---
---
## 📂 NTP

### 🔍 NTP란?
**NTP(Network Time Protocol)는 David L. Mills가 최초로 개발한 컴퓨터 시스템 간에 정확한 시간 동기화를 하기 위해 설계된 인터넷 표준 프로토콜입니다. 현재는 NTPv4가 일반적으로 사용됩니다. 보통 UTC(협정 세계시) 기준으로 시간 정보를 동기화합니다.**

---
### 🔍 NTP 주요특징
항목 | 설명
-- | --
⏱️ 정확성 | 인터넷 환경에서 수 밀리초, 로컬 네트워크에서는 수 마이크로초 단위 정확도
🌐 계층 구조 (Stratum) | 서버의 시간 정확도에 따라 계층 구분 (Stratum 0~15)
📡 클라이언트-서버 모델 | 클라이언트가 NTP 서버에 요청을 보내고 응답받음
🔁 지속적 보정 | 주기적으로 서버와 통신하며 지속적으로 시계 보정
🔐 보안 확장 가능 | NTS(Network Time Security)로 보안 강화 가능 (최근 버전)

---
### 🔍 NTP가 필요한 이유
* **로그 정확성:** 서버나 기기 간 로그의 타임스탬프가 일치해야 추적 가능<br>
* **보안 프로토콜 작동:** 인증서/암호화 방식은 시간 의존성이 큼 (예: TLS)<br>
* **분산 시스템 정합성:** 시간차에 따라 트랜잭션 순서가 어긋날 수 있음<br>
* **임베디드 시스템 제어:** 시간 기반 이벤트(센서, 로깅, 타이머 등)에 필요<br>
* **자동화 및 IoT 통신:** 이벤트 기록과 제어에서 정확한 타이밍 요구됨<br>

---
### 🔍 NTP 사용되는 분야
분야 | 설명
-- | --
서버 및 데이터 센터 | 로그 동기화, 분산 처리 시간 정렬
IoT/임베디드 시스템 | 센서 기록, 주기적 통신, RTC 없이 시간 유지
네트워크 장비 | 보안 인증서 관리, SNMP 로그 시간 동기화
금융 시스템 | 거래 시점 기록 정확도 확보
보안 시스템 | CCTV, 알람 로그 기록 정확도 향상

---
### 🔍 NTP 장점
* **무료이자 공개 표준**
* **수많은 공개 NTP 서버 존재** (예: time.google.com, pool.ntp.org)
* **높은 정확도 유지 가능**
* **자동화된 시간 보정 및 재조정**
* **서버 다중 연결로 안정성 향상**

---
### 🔍 NTP 문제점 및 주의사항
문제/주의사항 | 설명
-- | --
⏳ 지연(Latency) | 인터넷 지연으로 정확도 오차 발생 가능
🛡 보안 취약성 | UDP 기반으로 스푸핑 및 MITM 공격 가능성 있음 (→ NTS 사용 권장)
❌ 서버 신뢰도 의존 | 잘못된 서버 사용 시 시간 오차 발생
🌐 인터넷 의존성 | 오프라인 환경에선 사용 불가하거나 제한적
🕒 클라이언트 시간 왜곡 | 클라이언트 시간과 서버 시간 차이로 생기는 시차 이슈

---
### 🔍 NTP 문제점 및 주의사항
* **NTP는 요청(Request)과 응답(Response)으로 총 4개의 타임스탬프를 교환하여 시간 차이를 계산합니다.**
* **T1:** 클라이언트가 요청을 보낸 시간
* **T2:** 서버가 요청을 수신한 시간
* **T3:** 서버가 응답을 보낸 시간
* **T4:** 클라이언트가 응답을 받은 시간<br><br>

**이 4개를 바탕으로 지연 시간(latency)과 오차(offset)를 계산하여 시계를 보정합니다.**

---
---
# 🎯Firebase 이용한 ESP32 IOT 실습

## ⭐ 내장 LED On/Off
**Firebase의 LedState값에 따라 ESP32의 내장 LED가 켜고 꺼짐을 확인하는 실습**

---
### ✅ 실습 코드

```
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-6c792-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyCRO865EXIAcMpToAmfbktx-NlpDo9uzsQ"
#define WIFI_SSID "iPhone034"
#define WIFI_PASSWORD "65432109"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

---
### ✅실습 준비
1. "https://firebase.google.com/?hl=ko" 사이트에서 "ESP32-LED"라는 프로젝트 생성<br>

---
2. 데이터베이스를 생성한다<br>

---
3. Database의 읽기, 쓰기 규칙을 아래와 같이 설정한다

<img width="1280" alt="d3" src="https://github.com/user-attachments/assets/3568cd2e-df63-4fa9-93f5-df8338931a22" />

---
4. "Realtime Database" 창에서 데이터 부분 링크를 복사한다

<img width="1280" alt="b6" src="https://github.com/user-attachments/assets/1f61a559-bfaa-4006-a911-651ad11c08bf" />

---
5. "로그인 방법" 창에서 익명을 사용 설정한다

<img width="1280" alt="b5" src="https://github.com/user-attachments/assets/54df0dd9-1ac4-4c2c-9fec-39c927a2a038" />

---
6. "프로젝트 설정" 에서 "웹 API키" 복사한다

<img width="1280" alt="b7" src="https://github.com/user-attachments/assets/a444eff6-70c5-4d46-8c89-94e40d89d797" />

---
7. "라이브 매니저" 에서 "Firebase ESP32 Client" 설치한다

<img width="203" alt="b8" src="https://github.com/user-attachments/assets/65da095c-39c1-4e55-b7f3-72651479f72a" />

---
### 🔥 실습 결과
**1 입력** 시 LED가 켜지고,<br>
**0 입력** 시 불이 꺼지는것을 확인할 수 있다

https://github.com/user-attachments/assets/b33102cf-a6df-487b-8f54-a2795bbdc7c2

---
---
## ⭐ 빛 감지 센서값 읽기
**빛 감지 센서 값을 일정 시간 간격으로 읽어오는 실습**<br><br>

### ✅ 실습 준비물
**ESP32, ESP32 확장 실드, 빛 감지 센서**<br>

---
### ✅ 회로연결

<img width="921" alt="d4" src="https://github.com/user-attachments/assets/66372a38-887a-4ceb-9f76-7713cbc49978" />

---
### ✅ 실습코드

```
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

---
### 🔥 실습결과
**시리얼 모니터를 통해 빛 감지 센서를 가렸을 때 값이 감소하고 빛을 비추어보면 값이 증가하는 것을 확인할 수 있다.**

https://github.com/user-attachments/assets/4e2a6a98-d345-4642-a435-2eed28e0c453

---
---
## ⭐ 빛 센서값 데이터 로킹
**Esp32의 타임스탬프를 사용하여 Firebase 실시간 데이터베이스에 데이터 로깅하는 실습**<br><br>

### ✅ 실습코드

```
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"  //"https://esp32-light-sensor-49d0d-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "your_firebase_auth"  //"AIzaSyDpwhvYS26vq2UowbTusA502vJucotAPMI"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```

---
### 🔥 실습결과
**"room1" 폴더에서 새롭게 생성되는 노드에서 값을 확인할 수 있다.**

<img width="1279" alt="b9" src="https://github.com/user-attachments/assets/4ba9fb72-fcaf-495d-882b-a0c6411d8af4" />

---
---
## ⭐ Firebase의 데이터 활용
**ESP32에 시간대별로 저장된 빛 센서의 변화량을 실시간으로 표시해주는 실습**<br><br>

### ✅ 실습과정
**"ESP32-LIGHT-SENSOR" 프로젝트를 생성한다.**

---
### ✅ 실습코드

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
    // 웹 앱의 Firebase 구성
    const firebaseConfig = {
        apiKey: "AIzaSyAKW2uSinRbLXrASUgtZ61_pPYlhNfe_q0",
        authDomain: "esp32-light-sensor-85f51.firebaseapp.com",
        databaseURL: "https://esp32-light-sensor-85f51-default-rtdb.firebaseio.com/",
        projectId: "esp32-light-sensor-85f51",
        storageBucket: "esp32-light-sensor-85f51.firebasestorage.app",
        messagingSenderId: "721015223837",
        appId: "1:721015223837:web:0c9616a69f289ad9faf8f4"
    };

    // Firebase 초기화
    firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    const auth = firebase.auth();
    const db = firebase.database();
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```

---
### 🔥 실습결과
**인터넷 브라우저 창에서 실행되며, ESP32에서 Firebase로 보내는 데이터들이 실시간 그래프로 표현되는 것을 확인할 수 있다.**

<img width="1279" alt="c9" src="https://github.com/user-attachments/assets/913edfcc-88e5-4c46-bc6a-fe2a923667f4" />

---
---
## ⭐ Firebase 웹 앱 호스팅
**웹 앱을 통하여 조회할 수 있게 웹사이트 호스팅하는 실습**<br><br>

### ✅ 실습준비
**1. "https://firebase.google.com/docs/cli?hl=ko" 사이트에서 본인 운영체제에 맞는 CLI 바이너리를 설치한다.**<br>

---
2. 로그인 메시지 발생하고 Firebase 프롬프트를 통해 실습을 진행한다.
<img width="921" alt="c2" src="https://github.com/user-attachments/assets/94cde716-d7db-43f2-bb05-4ba93d24025c" />

---
3. "cd" 명령어를 사용하여 위치 이동 후, "mkdir" 명령어를 사용하여 폴더 생성, 다시 "cd" 명령어를 사용하여 생성한 프로젝트로 이동한다

<img width="921" alt="c3" src="https://github.com/user-attachments/assets/066b10c2-00b5-4139-9153-3b412f480381" />

---
4. "firebase projects"list" 입력하고 리스트를 확인한다.

<img width="689" alt="c4" src="https://github.com/user-attachments/assets/46f30f18-00e5-4d43-9867-cc73bd32f006" />

---
5. "firebase init" 입력하고 프로젝트 및 Hosting 설정을 진행한다.

<img width="893" alt="c5" src="https://github.com/user-attachments/assets/9f407a33-6a75-447d-a49f-d0434f4cdd5a" />

---
6. 첫번째 질문에는 "public", 두번째 질문에는 "n" 세번째 질문에는 "n"을 입력한다.

<img width="730" alt="c6" src="https://github.com/user-attachments/assets/4cd68176-bcb0-454a-9e0b-06fd1ecd8e30" />

---
7. 전 실습에서 작성하던 "index.html" 파일을 전에 생성한 "project" 폴더 안에있는 "public" 폴더에 덮어쓰기 한다.<br>

---
8. "firebase deploy" 입력하고 출력된 URL을 복사하여 인터넷 브라우저에 붙여넣는다.

<img width="676" alt="c7" src="https://github.com/user-attachments/assets/630533cc-e7ba-408c-afa6-272076d123db" />

---
### 🔥 실습 결과
**인터넷 브라우저 창에서 실행되며, ESP32에서 Firebase로 보내는 데이터들이 실시간 그래프로 표현되는 것을 확인할 수 있다.**

<img width="1280" alt="c8" src="https://github.com/user-attachments/assets/4ef62fa6-91fd-4c04-a48f-e2cfc21e187f" />
