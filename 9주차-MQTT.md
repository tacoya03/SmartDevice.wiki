# 🎯MQTT
## **MQTT (Message Queuing Telemetry Transport)란?**
### 🔍 MTQQ의 정의
경량 메시지 통신 프로토콜로, 발행/구독(Publish/Subscribe) 모델을 사용합니다. IBM이 1999년에 개발했으며, 저전력·저대역폭 환경에 최적화되어 있어 IoT(사물인터넷) 분야에서 널리 사용됩니다.

---
### 🔍 MTQQ의 특징
* **경량성**
   * 헤더 크기가 작고 오버헤드가 적어 저사양 장치에서 사용하기 적합

* **발행/구독 모델**
   * 데이터 발신자(발행자)와 수신자(구독자)가 직접 연결되지 않음 (중앙 브로커가 중계함)

* **Qos 보장**
   * 메시지 품질을 3단계(Qos 0, 1, 2)로 설정 가능

* **지속 연결**
   * 연결 유지(Keep Alive) 기능을 통해 연결 상태를 지속적으로 관리

* **저전력 통신**
   * 소형 장치와 센서에 적합 (배터리 수명 연장 가능)

* **메시지 보존 (Retained Message)**
   * 브로커에 마지막 메시지를 보존하여 새로운 구독자에게 즉시 전달 가능

* **LWT (Last Will and Testament**
   * 클라이언트가 비정상적으로 연결이 끊길 때, 미리 설정한 메시지를 대신 전송

---
### 🔍 사용되는 분야
* **IOT (사물인터넷)**
   * 스마트홈, 스마트팩토리, 환경 센서

* **헬스케어**
   * 웨어러블 기기, 환자 모니터링 시스템

* **스마트 시티**
   * 도시 인프라 모니터링, 교통 제어 시스템

* **원격 제어/모니터링**
   * 드론, 보안 시스템, 원격 관제 시스템

* **금율/실시간 알림**
   * 실시간 주식 알림, 모바일 푸시 서비스

---
### 🔍 MQTT와 다른 프로토콜 비교
프로토콜 | 특징 | 주 사용 분야
-- | -- | --
MQTT | 경량, Pub/Sub, 실시간 | IoT, 저전력 장치
HTTP | 요청/응답, 무상태 | 웹, REST API
CoAP | UDP 기반, 경량 | 제한된 네트워크, IoT
AMQP | 신뢰성 높은 큐잉 | 기업 메시징, 금융
WebSocket | 양방향 통신 | 채팅, 실시간 웹 앱

---
### 🔍 MQTT 구성요소 요약
구성요소 | 설명
-- | --
Broker | 모든 메시지를 중개하는 서버 (예: Mosquitto, HiveMQ 등)
Publisher | 데이터를 발행하는 주체 (센서 등)
Subscriber | 특정 주제를 구독하여 메시지를 수신하는 주체 (앱 등)
Topic | 메시지를 구분하는 문자열 주소 체계 (예: home/temperature)

---
### 🔍 개발 및 디버깅 도구
* **MQTT Broker:** Mosquitto (오픈소스), HiveMQ, EMQX
* **클라이언트 도구:** MQTT Explorer, MQTT.fx, mosquitto_pub/sub (CLI)
* **라이브러리:**
   * **Python:** paho-mqtt
   * **JavaScript:** mqtt.js
   * **C:** paho.mqtt.c
   * **Java:** eclipse-paho

---
# 🎯MQTT 실습
## **1. 초음파 센서 거리 측정**
**ESP32에 초음파 센서를 연결하여 거리 측정해보는 실습입니다.**<br><br>

### ✅**실습 준비물**
**ESP32, ESP32 확장 실드, 초음파 센서**

### ✅**회로연결**

<img width="948" alt="2" src="https://github.com/user-attachments/assets/09a02d6d-b352-4915-8116-2c4782fc7935" />

### ✅**실습코드**
```
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

### ✅**실습결과**
**초음파 센서 거리에 따라 시리얼 모니터에 출력되는 값이 변하는 것을 확인할 수 있다.**

<img width="663" alt="a" src="https://github.com/user-attachments/assets/54ae216c-6009-4937-a683-9e79a317a634" />

---
## **2. 초음파 센서값 (Publish)**
**"MQTT Explorer" 프로그램을 이용하여 초음파 센서값을 출력하여 확인해보는 실습입니다.**

https://mqtt-explorer.com/

<br><br>

### ✅**실습준비**
**아래 사진과 같이 라이브러리 매니저에서 "Pubsubclient"를 설치한다.**<br>

<img width="227" alt="b" src="https://github.com/user-attachments/assets/91e7e265-e609-47b0-9230-f8df774a9fb2" />

### ✅**실습코드**
```
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "iPhone034";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "65432109";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```

### ✅**실습과정**
**1. "https://mqtt-explorer.com/" 사이트에서 자신의 운영체제에 맞는 프로그램을 설치한다.**<br><br>
**2. 아래 사진과 같이 Name을 "초음파센서" 지정.**<br>
**2-1. MQTT Server(Host)를 "test.mosquitto.org" 지정.**<br>
**2-2. Port는 "1883"을 입력하고 CONNECT 클릭**

<img width="759" alt="d" src="https://github.com/user-attachments/assets/0eea6024-a899-4f5c-a2e2-79123f8e7d4a" />

<br><br>
**3. "user1/esp32/ultra" 경로로 접속하고 초음파센서가 정상적으로 작동하는지 확인합니다.**

<img width="759" alt="c1" src="https://github.com/user-attachments/assets/febe81b3-175a-49fb-ac82-d8714e1b0fbf" />

### ✅**실습결과**

https://github.com/user-attachments/assets/ff98d5ca-a2ad-4d8e-84dc-823bbc8dbc3c

---
## **3. 능동 부저 제어**
**부저가 0.5초간 삐- 소리를 울리고, 1초간 꺼진 상태로 유지하는 행동을 반복하는 실습입니다.**<br><br>

### ✅**회로연결**

<img width="920" alt="f" src="https://github.com/user-attachments/assets/c67aed27-190c-4d2c-967a-d0251ab7df51" />

### ✅**실습코드**
```
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

### ✅**실습결과**

https://github.com/user-attachments/assets/edaabbed-37c4-41b7-9527-1c35071628f7

---
## **4. 능동 부저 (Subcriber)**
**"MQTT Explorer" 프로그램을 활용하여 부저 소리 제어하는 실습입니다.**<br><br>

### ✅**실습코드**
```
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "여기에_당신의_SSID_입력";
const char* password = "여기에_당신의_비밀번호_입력";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

### ✅**실습결과**
* **1을 입력하였을 때 삐- 소리가 출력된다.**
* **0을 입력하였을 때 꺼지는 것을 확인할 수 있다**

https://github.com/user-attachments/assets/0b6bab24-bfaa-4b52-a3f1-2f3ead42373a

