# 🎯IP
## **IP(Internet Protocol)란?**
### 🔍 IP의 정의
IP는 인터넷에 연결된 장치들이 서로 데이터를 주고받을 수 있도록 도와주는 통신 규칙(프로토콜)입니다.<br>
데이터를 패킷 단위로 나누어 목적지까지 전달하는 역할을 합니다.

---
### 🔍 IP의 특징
* **비연결형 (Connectionless)**
   * 데이터를 보낼 때 일일이 연결을 설정하지 않습니다
   * 마치 편지를 보내는 것처럼, 보내고 나면 상대가 받았는지 여부는 확인하지 않습니다.<br><br>

* **비신뢰성 (Unreliable)**
   * IP는 데이터의 손실 여부, 순서 변경, 중복 전송 등을 자체적으로 확인하지 않습니다.
   * 이러한 기능은 TCP 같은 상위 계층 프로토콜이 담당합니다.<br><br>

* **패킷 기반 전송**
   * 데이터를 작은 단위(패킷)로 나누어 전송하고, 목적지에서 다시 조립됩니다.<br><br>

* **라우팅 가능**
   * 패킷이 도착해야 할 위치(IP 주소)를 기반으로, 중간 경로를 자동으로 찾아서 전달할 수 있습니다.

---
### 🔍 IP의 주요 역할
* **주소 지정 (Addressing)**<br>
IP는 모든 장치에 고유한 주소(IP 주소)를 부여하여 서로를 식별할 수 있도록 합니다.<br>

* **패킷 전달 (Packet Delivery)**<br>
출발지에서 목적지까지 데이터를 안전하게 전달하는 기본적인 역할을 수행합니다.<br>

* **라우팅 (Routing)**<br>
다양한 네트워크를 통과하며 최적의 경로를 찾아 패킷을 전송합니다.

---
### 🔍 IP 주소의 종류
* **IPv4 (32비트 주소)**
   * 가장 널리 사용되는 주소 체계입니다.
   * 예: 192.168.1.1
   * 약 43억 개의 주소를 제공합니다.<br><br>

* **IPv6 (128비트 주소)**
   * 주소 부족 문제를 해결하기 위해 등장한 체계입니다.
   * 예: 2001:0db8::1
   * 사실상 무한에 가까운 주소를 제공합니다.<br><br>

* **공인 IP vs 사설 IP**
   * 공인 IP: 인터넷 상에서 고유하게 식별 가능한 주소
   * 사설 IP: 가정이나 회사 내부 네트워크에서만 사용하는 주소<br>
   (예: 192.168.x.x, 10.x.x.x 등)

---
### 🔍 IP 주소 확인 방법
* **윈도우에서 확인**<br>
명령 프롬프트에서 ipconfig 명령어 입력<br>

* **맥에서 확인**<br>
터미널에서 ifconfig 명령어 입력<br>

* **웹사이트 사용**<br>
예를 들어, whatismyip.com에서 현재 기기의 공인 IP 확인 가능

---
### 🔍 공인 IP / 사설 IP
* **공인 IP (Public IP)**<br>
   * 인터넷의 집 주소 같은 것이라고 생각하면 됩니다.<br>
   * 전 세계 어디서든 고유하게 할당된 주소로, 인터넷에 직접 연결되는 기기나 네트워크에 부여됩니다.<br>
   * 예를 들어, 누군가가 웹사이트를 보거나 이메일을 보내려면 이 공인 IP 주소가 필요합니다.<br>
   * 예시: 친구에게 편지를 보낼 때, 정확한 집 주소가 필요하듯이, 인터넷에서도 각 기기가 공인 IP 주소를 통해 서로 데이터를 주고받습니다.<br>

* **사설 IP (Private IP)**<br>
   * 집안의 방 번호처럼 생각하면 됩니다.<br>
   * 집 안이나 회사 안에서만 사용하는 주소로, 외부 인터넷에서는 이 주소를 알 수 없습니다.<br>
   * 같은 사설 IP 주소라도 다른 네트워크(예: 집과 회사)에서는 충돌하지 않고 사용할 수 있습니다.<br>
   * 예시: 가족끼리 방에서 방으로 전화를 걸 때는 사설 번호를 쓰는 것처럼, 집 안이나 회사 내부에서만 사용되므로 외부에서 접근할 수 없습니다.

---
### 🔍 고정 IP / 유동 IP
* **고정 IP (Static IP)**<br>
   * 변하지 않는 주소라고 생각하면 됩니다.<br>
   * 한 번 할당되면 계속 같은 IP 주소를 유지합니다.<br>
   * 서버나 CCTV, 원격 연결이 필요한 장비처럼 항상 같은 주소로 접근할 필요가 있는 경우에 주로 사용됩니다.<br>
   * 예시: 마치 가게의 고정된 위치처럼, 가게가 계속 그 자리에 있으니 사람들이 찾기 쉬운 것과 비슷합니다.<br>

* **유동 IP (Dynamic IP)**<br>
   * 변할 수 있는 주소입니다.<br>
   * 매번 인터넷에 연결할 때마다 새로운 IP 주소가 할당될 수 있습니다.<br>
   * 일반 사용자에게 주로 할당되며, ISP(인터넷 서비스 제공업체)에서 자동으로 주소를 배정하고 관리합니다.<br>
   * 예시: 휴대전화 번호가 바뀌는 것과는 다르지만, 매번 인터넷에 접속할 때마다 다른 임시 번호를 받는다고 생각하면 쉽습니다.

---
### 🔍 함께 알아두면 좋은 개념들
* **DNS (Domain Name System)**<br>
사람이 이해하기 쉬운 도메인 이름(ex: google.com)을 IP 주소로 변환해주는 시스템입니다.

* **NAT (Network Address Translation)**<br>
사설 IP 주소를 공인 IP 주소로 변환하거나 그 반대를 수행하여, 여러 장치가 하나의 공인 IP를 공유할 수 있게 해줍니다.

* **서브넷팅 (Subnetting)**<br>
하나의 네트워크를 여러 개의 작은 네트워크(서브넷)으로 나누는 기술입니다.

* **MAC 주소**<br>
장치(네트워크 카드)에 부여된 고유한 하드웨어 주소입니다. IP는 논리적 주소, MAC은 물리적 주소입니다.

---
# 🎯DHT11 온/습도센서 제어
## **1. Serial Monitor**
온도와 습도를 시리얼 모니터를 통해 출력하는 실습입니다.<br>

### ✅**회로연결**

<img width="965" alt="12" src="https://github.com/user-attachments/assets/221f330b-555d-4ca8-80dd-44ec330fb75e" />

### ✅**실습준비**
아래 사진처럼 라이브 매니저에서 "DHT sensor library"를 설치한다

<img width="203" alt="6" src="https://github.com/user-attachments/assets/0e4a0097-dfd9-4957-b262-98f560fa5dfd" />

### ✅**실습코드**
```
#include <DHT.h>

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}

```

### ✅**실습결과**
시리얼 모니터를 통해 현재 온도와 습도값이 출력되는 것을 확인할 수 있다.

<img width="1280" alt="2" src="https://github.com/user-attachments/assets/2b026c97-fd30-4116-87c8-bd94ebfa18a9" />

---
## **2. Text Mode**
온도와 습도를 TEXT모드로 출력하는 실습입니다.<br>
코드를 실행시킨 후, 시리얼 모니터에 출력된 IP주소로 접속합니다.<br>

### ✅**실습준비**
**1. 라이브러리 매니저에서 "Async TCP"를 설치한다.**

<img width="200" alt="4" src="https://github.com/user-attachments/assets/1d4dbfc9-d57d-415e-8504-289a42d61dc6" />

<br><br>
**2. 라이브러리 매니저에서 "ESPAsyncWebSrv"를 설치한다.**

<img width="206" alt="3" src="https://github.com/user-attachments/assets/baea0c86-f4cc-4143-bea6-b5d8210059ba" />

<br><br>
**3. 라이브러리 매니저에서 "Adafruit Unified Sensor"를 설치한다.**

<img width="197" alt="5" src="https://github.com/user-attachments/assets/ab8953a6-340f-4669-a4a4-d6c8359a7fe3" />

<br><br>
**⚠️한글 깨짐 오류 발생시⚠️**<br>
"Content-Type" 항목에서 오류가 발생할 수 있습니다.<br>
"text/plain; charset=utf-8" 위 같이 코드를 수정하면 정상적으로 출력됩니다.<br><br>

### ✅**실습코드**
```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// Wi-Fi 정보 입력
const char* ssid = "iPhone034";
const char* password = "65432109";

// DHT 센서 설정
#define DHTPIN 18
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// 웹서버 객체 생성
AsyncWebServer server(80);

// 온도 읽기 함수
String readDHTTemperature() {
  float t = dht.readTemperature();
  if (isnan(t)) {
    Serial.println("온도 읽기 실패");
    return "--";
  } else {
    Serial.print("온도: ");
    Serial.println(t);
    return String(t);
  }
}

// 습도 읽기 함수
String readDHTHumidity() {
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("습도 읽기 실패");
    return "--";
  } else {
    Serial.print("습도: ");
    Serial.println(h);
    return String(h);
  }
}

void setup() {
  Serial.begin(115200);
  dht.begin();

  // Wi-Fi 연결
  Serial.print("Wi-Fi 연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("\nWi-Fi 연결됨. IP 주소:");
  Serial.println(WiFi.localIP());

  // 루트 페이지: 텍스트로 온습도 정보 출력
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String msg = "=== ESP32 온습도 정보 ===\n";
    msg += "온도: " + readDHTTemperature() + " °C\n";
    msg += "습도: " + readDHTHumidity() + " %\n";
    msg += "\n개별 확인: /temperature 또는 /humidity";
    request->send(200, "text/plain; charset=utf-8", msg);
  });

  // 온도 전용 요청 처리
  server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTTemperature());
  });

  // 습도 전용 요청 처리
  server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTHumidity());
  });

  server.begin();
}

void loop() {
  // 비동기 웹서버: loop 비워둠
}
```

### ✅**실습결과**
TEXT 모드로 출력하였을 때 정상적으로 출력되는 것을 확인할 수 있다.

<img width="640" alt="18" src="https://github.com/user-attachments/assets/dd970b95-5878-4325-b638-5a101cd6754e" />


---
## **3. HTML Mode**
온도와 습도를 HTML모드로 출력해보는 실습입니다.<br>
코드를 실행시킨 후, 시리얼 모니터에 출력된 IP주소로 접속합니다.<br>

### ✅**실습코드**
```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "iPhone034";
const char* password = "65432109";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}

```

### ✅**실습결과**
HTML 모드에서 정상적으로 출력되는 것을 확인할 수 있다.

<img width="1280" alt="8" src="https://github.com/user-attachments/assets/489e31b2-f6fe-43b2-aadc-8a5a5863b1dc" />


---
## **4. URL 접속**
### ✅**실습과정**
**1. "https://ngrok.com/download" 사이트에서 프로그램 설치 후 압축을 풀어준다.**<br><br>
**2. "Your Authtoken"에서 Authtoken 내역을 복사한다**

<img width="998" alt="13" src="https://github.com/user-attachments/assets/32792915-1361-4bf8-aa76-1472028e5bd7" />

<br><br>
**3. Ngrok 인증키값 저장하기**<br>
"ngrok config add-authtoken 인증키값" 명령을 프롬프트 창에서 실행하여 인증키 값을 저정해둡니다.

<img width="742" alt="15" src="https://github.com/user-attachments/assets/0ee146eb-66f6-49d8-a509-46b05c01d646" />

### ✅**실습결과**
URL에 정상적으로 접속되는 것을 확인할 수 있다.

<img width="379" alt="16" src="https://github.com/user-attachments/assets/d350a827-685e-47a0-a12a-ae3237896a48" />


![17](https://github.com/user-attachments/assets/9f1acb45-1c3c-4cd4-9a9a-0b43c876e883)


