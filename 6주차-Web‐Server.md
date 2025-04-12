# 🎯STA(Station Mode) 모드
## **1. STA(Station Mode) 모드란?**
* STA 모드는 Wi-Fi 디바이스가 무선 액세스 포인트(AP, Access Point)에 클라이언트(혹은 단말기)로 연결되는 모드입니다.<br>
* 쉽게 말해, 노트북, 스마트폰, IoT 센서 등이 무선 공유기에 연결될 때의 상태를 말합니다.<br>
* STA 모드는 IEEE 802.11 표준을 따르며, 인프라 모드(infrastructure mode)에서 동작합니다.<br>

---
## **2. STA 모드 특징**
**1. 역할**
* AP에 연결되어 네트워크 자원(인터넷 등)에 접근하는 클라이언트<br>

**2. 네트워크 유형**
* 인프라스트럭처 모드 (infrastructure mode)<br>

**3. IP할당**
* 보통 DHCP를 통해 자동으로 할당 받음<br>

**4. 데이터 송수신**
* 모든 데이터는 AP를 통해 전달됨<br>

**5. 간편한 구현**
* 단순하게 AP에 연결하면 되므로 구현이 쉽고 안정적<br>

---
## **3. STA 모드의 주요역할**
**1. 무선 네트워크 접속**
* STA는 AP에 연결되어 무선 LAN을 통한 인터넷 사용 가능.<br>

**2. 데이터 송수신**
* 클라이언트에서 발생하는 트래픽은 모두 AP를 통해 전송.<br>

**3. 다수 STA 지원**
* 하나의 AP에 여러 STA가 동시에 접속 가능.<br>

**4. IoT 연결 수단**
* ESP8266/ESP32 같은 MCU 기반 장치도 STA 모드로 AP에 연결해 서버 통신 가능.

---
## **4. STA 모드 사용되는 예시**
* 스마트폰이 집에서 Wi-Fi에 연결될 때
* 노트북이 회사 무선 네트워크에 접속할 때
* IoT 장비(예: 온도 센서, 스마트 플러그)가 집 공유기에 붙어서 서버와 통신할 때

---
## **5. 관련 모드들과 비교**
### **1. AP 모드**
   * 디바이스가 액세스 포인트 역할을 수행

### **2. SoftAp**
   * 하나의 디바이스가 STA와 AP 역할을 동시에 수행 (예: ESP32 SoftAp + STA)

### **3. Ad-hoc 모드**
   * 디바이스 간 직접 연결. 요즘은 거의 사용 안 함

---
# 🎯AP 모드
## **1. AP (Access Point) 모드란?**
* AP 모드는 디바이스가 무선 공유기처럼 동작하는 모드입니다.
* 이 모드에서는 ESP32 같은 디바이스 자체가 Wi-Fi 네트워크를 생성하고, 다른 장치들이 여기에 **접속(연결)**할 수 있게 됩니다.

---
## **2. 주요 역할**
### **1. 독립적인 네트워크 구조**
   * 인터넷 없이도 클라이언트와 직접 통신 가능한 환경 제공

### **2. 설정 페이지 제공 (Wi-Fi Provisioning)**
   * 처음 연결 후 브라우저로 192.168.4.1 접속 시 설정 웹 페이지 제공 가능
   * 사용자가 자신의 Wi-Fi 정보 입력 → 이후 STA 모드로 전환

### **3. 디바이스 직접 제어**
   * 스마트폰이나 노트북이 ESP 장치에 직접 접속해 센서 제어, 데이터 확인 등 가능

---
## **3. 주요 특징**
### **1. SSID 제공**
   * 사용자가 설정한 이름의 Wi-Fi 네트워크를 주변에 브로드캐스팅

### **2. 암호화 지원**
   * WPA/WPA2 보안 방식으로 접속 제한 가능

### **3. IP 주소 제공**
   * 자체 DHCP 서버 기능으로 클라이언트에게 IP 주소 할당 가능

### **4. GET/POST 지원**
   * HTTP 메서드 처리 가능 (GET, POST, etc.)

### **5. 인터넷 없음**
   * 기본적으로는 인터넷 연결 없음 (별도 연동해야 가능)

### **6. 클라이언트 직접 연결**
   * 스마트폰, 노트북 등이 직접 ESP 장치에 연결 가능


---
# 🎯WebServer 객체
## **1. WebServer 객체란?**
* WebServer 객체는 **임베디드 디바이스**에서 간단한 HTTP 웹 서버를 구동할 수 있게 해주는 클래스입니다.
* 주로 ESP8266WebServer 또는 WebServer(ESP32의 경우)로 사용되며, HTTP 요청을 처리하고 클라이언트(브라우저 등)에게 응답을 제공하는 역할을 합니다.

---
## **2. 주요 역할**
### **1. HTTP 서버 역할 수**
   * ESP 보드가 AP 또는 STA 모드일 때, 클라이언트 요청을 처리

### **2. 제어 인터페이스 제공**
   * 브라우저에서 웹 페이지를 통해 LED On/Off, 센서 상태 확인 등

### **3. 데이터 제공 API**
   * 센서 값 등을 JSON 형식으로 전송하여 RESTful API처럼 활용 가능

### **4. OTA 업데이트 지원**
   * 웹 서버를 통해 펌웨어 업데이트 페이지 제공 가능

---
## **3. 주요 특징**
### **경량 서버**
   * 리소스가 적은 MCU에서도 실행 가능하도록 최적화된 HTTP 서버

### **비동기 요청 처리**
   * 비동기 버전(AsyncWebServer)도 있음. 기본은 동기 방식

### **라우팅 지원**
   * URL 경로에 따라 다른 함수를 실행 가능 (e.g. /, /led)

### **GET/POST 지원**
   * HTTP 메서드 처리 가능 (GET, POST, etc.)

### **HTML/CSS/JS 응답 가능**
   * 정적인 웹페이지 제공 가능

### **핸들러 등록 방식**
   * 함수 또는 람다식을 통해 처리 루틴 정의

---
# 🎯Web Server 실습
## **1. 간단한 웹서버 구축**
ESP32를 이용해 Wi-Fi에 연결하고, 간단한 웹서버를 만들어 클라이언트가 브라우저로 접속했을 때 **"Hello from ESP32!"** 라는 메시지를 출력해보기<br>

### ✅**실습과정**
   * 핫스팟을 구별되어 찾기 쉽게하기 위해, 이름을 **"iPhone034"** 로 변경하고 진행하였습니다.
   * 코드 업로드를 한 후, 시리얼 모니터에 출력되는 IP주소로 인터넷 브라우저에 접속해 메세지가 정상적으로 출력되는지 확인합니다

**⚠️iPhone 사용자인 경우⚠️**
   * 핫스팟 설정에서 **"호환성 최대화"** 활성화 하고,
   * Safari 설정에서 **"보안되지 않은 연결 경고"** 비활성화 시켜야 합니다


### ✅**실습코드**
```
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "iPhone034";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "65432109";     // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}
```

### ✅**실습결과**

<img width="1280" alt="1" src="https://github.com/user-attachments/assets/8aecfa0b-0d73-4848-ae8b-d9c9714fbec1" />

---
## **2. 내장 LED 제어하는 웹 서버**
### ✅**실습코드**
```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

// Replace with your network credentials
const char* ssid = "iPhone03";
const char* password = "j2y_031024";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```

### ✅**실습과정**
**1. 실습을 위해 라이브러리 매니저에서 "ESPAsyncWebServer" 를 설치한다**

<img width="165" alt="a" src="https://github.com/user-attachments/assets/702b74a6-f3bb-4824-abb1-c6863a02cc86" />

<br>
<br>

**2. 설치를 완료했다면, "AsyncTCP" 를 설치한다**

<img width="158" alt="b" src="https://github.com/user-attachments/assets/63c17827-7b8f-45e4-9c8b-5efe107710aa" />

<br>
<br>

**3. 코드 업로드하면 아래 사진과 같이 IP주소가 출력이된다.**<br>
**코드를 인터넷 브라우저에 출력된 IP주소로 입력 후 접속한다**

<img width="1280" alt="c" src="https://github.com/user-attachments/assets/d5601a31-4c02-40b8-9bec-2ebff70f4b85" />

<br>
<br>

### ✅**실습결과**

https://github.com/user-attachments/assets/bbb61510-8e2e-434b-84a0-619da9218640

