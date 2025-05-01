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

# 🎯MQTT 실습
## **1. 초음파 센서 거리 측정**
ESP32에 초음파 센서를 연결하여 거리 측정해보는 실습입니다.<br>

### ✅**실습 준비물**
ESP32, ESP32 확장 실드, 초음파 센서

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

<img width="663" alt="a" src="https://github.com/user-attachments/assets/54ae216c-6009-4937-a683-9e79a317a634" />

---
## **2. Text Mode**