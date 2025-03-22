# 🎯GPIO에 대하여...
## **1. GPIO란?**
GPIO는 General Purpose Input Output의 약자이며, "일반적인 목적의 입출력"을 의미합니다. 특정한 기능이 정해지지 않고 사용자가 원하는 대로 입력 또는 출력으로 설정하여 사용할 수 있는 핀을 뜻합니다. ESP32는 다양한 GPIO 핀을 제공하며, 이를 통해 LED, 버튼, 센서, 모터 등 여러 전자 부품과 연결할 수 있습니다.

---
## **2. ESP32 GPIO의 특징**
ESP32의 GPIO 핀들은 다양한 기능을 갖추고 있으며, 다음과 같은 주요 특징을 가집니다:
1. **다양한 입출력 모드 지원**  
   - **디지털 입력/출력**: 일반적인 HIGH(1) 또는 LOW(0) 신호를 처리  
   - **PWM 출력**: 모터 속도 제어나 LED 밝기 조절을 위한 PWM(Pulse Width Modulation) 신호 제공  
   - **아날로그 입력**: ADC(Analog-to-Digital Converter)를 통해 아날로그 값을 읽을 수 있음  
   - **아날로그 출력(DAC 지원)**: DAC(Digital-to-Analog Converter) 기능을 통해 아날로그 신호 출력 가능  

2. **고속 I/O 및 멀티태스킹 지원**  
   - 듀얼 코어 구조와 RTOS(Real-Time Operating System) 지원으로 다중 작업 처리 가능  
   - GPIO 속도가 빠르고, 효율적인 I/O 처리가 가능  

3. **내장 풀업(Pull-up) 및 풀다운(Pull-down) 저항**  
   - 특정 핀에는 내부 풀업/풀다운 저항이 내장되어 있어 외부 저항 없이도 입력 안정성을 높일 수 있음  

4. **인터럽트(Interrupt) 기능 지원**  
   - 특정 GPIO 핀에서 이벤트가 발생하면 즉시 대응할 수 있도록 인터럽트 기능 제공  

5. **멀티프로토콜 지원**  
   - I²C, SPI, UART 등의 통신 프로토콜을 지원하여 다양한 센서 및 디바이스와 연결 가능  

---
## **3. GPIO의 역할**
ESP32의 GPIO 핀들은 다양한 역할을 수행하며, 대표적인 용도는 다음과 같습니다.

### **1) 입력 역할**
   - **버튼 입력**: GPIO를 디지털 입력 모드로 설정하여 버튼 상태(눌림/안 눌림) 감지  
   - **센서 데이터 수집**: 온도, 습도, 거리 등 다양한 센서에서 데이터를 읽어옴  
   - **외부 신호 감지**: 광센서, 적외선 센서 등을 통해 신호 감지  

### **2) 출력 역할**
   - **LED 및 모터 제어**: GPIO를 디지털 출력 또는 PWM으로 설정하여 LED 밝기 및 모터 속도 조절  
   - **릴레이 컨트롤**: 전자 기기의 ON/OFF를 제어하는 릴레이 모듈과 연결하여 스마트 스위치 구현  

### **3) 통신 역할**
   - **I²C, SPI, UART 통신**: GPIO 핀을 사용하여 센서 및 디바이스와 데이터 송수신  
   - **Wi-Fi 및 Bluetooth 지원**: ESP32는 기본적으로 Wi-Fi 및 Bluetooth 기능을 내장하고 있어, GPIO를 활용하여 외부 모듈과 상호작용 가능  

---
## **4. ESP32 GPIO 사용 시 주의사항**
1. **GPIO 핀 맵 확인**  
   - ESP32에는 특정 용도로 예약된 핀(GPIO6~GPIO11 등)이 있으므로 사용 전 핀 맵을 확인해야 함  
   
2. **입출력 전압 제한**  
   - ESP32의 GPIO는 3.3V 로직 레벨을 사용하며, 5V 입력을 직접 연결하면 손상될 수 있음  

3. **전류 제한**  
   - 각 GPIO 핀의 최대 전류는 약 12mA이므로, 고출력 부하를 직접 구동하는 것은 피해야 함  

4. **부트 모드에 영향을 주는 핀 주의**  
   - GPIO0, GPIO2, GPIO5, GPIO12, GPIO15 등의 핀은 부트 모드 설정에 영향을 미칠 수 있으므로 주의해야 함  

---
# 🎯GPIO를 통한 입출력 실습
## **1. 디지털 출력을 이용하여 LED를 켜고 끄기**
LED가 자동으로 점멸한다<br>

✅**회로 연결**
- LED 모듈
   - S(신호): **D4**
   - VCC(전원): **3.3V**
   - GND(접지): **GND**<br>

✅**보드와 LED 모듈을 아래 그림과 동일하게 연결한다**

<img width="395" alt="1" src="https://github.com/user-attachments/assets/4ae032f0-0f51-4f00-8f09-aebf7c544e4d" /><br>

✅**실습 코드**
```
const int ledPin = 4; // D4 핀에 LED 연결

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // LED ON
  delay(1000);
  digitalWrite(ledPin, LOW);  // LED OFF
  delay(1000);
}
```

<br>
✅**실습 영상**
https://github.com/user-attachments/assets/338700b0-46a6-4968-88bf-5a8c3d8667bb

---
## **2. 버튼 제어를 통해 LED 끄기**
기본적으로 LED에 불이 켜져있는 상태이며, 버튼을 누를시에 LED에 불이 꺼지는 것을 확인할 수 있다.<br>

✅**회로 연결**
- LED 모듈
   - S: **D4**
   - VCC: **3.3V**
   - GND: **GND**
- 버튼 모듈
   - S: **D33**
   - VCC: **3.3V**
   - GND: **GND**<br>

✅**보드와 LED 모듈을 아래 그림과 동일하게 연결한다**

<img width="392" alt="2" src="https://github.com/user-attachments/assets/691be5fe-72db-4ac0-9081-fc68e7986221" /><br>

✅**실습 코드**
```
const int ledPin = 4;
const int buttonPin = 33;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  digitalWrite(ledPin, buttonState);
}
```

<br>
✅**실습 영상**


https://github.com/user-attachments/assets/121058bc-7e3a-4de1-a803-7136e8e92172

---
## **3. 버튼 제어를 통해 LED 켜기**
기본적으로 LED에 불이 꺼져있는 상태이며, 버튼을 누를시에 LED에 불이 켜지는 것을 확인할 수 있다.<br>

✅**회로 연결**
- LED 모듈
   - S: **D4**
   - VCC: **3.3V**
   - GND: **GND**
- 버튼 모듈
   - S: **D33**
   - VCC: **3.3V**
   - GND: **GND**<br>

✅**보드와 LED 모듈을 아래 그림과 동일하게 연결한다**

<img width="392" alt="2" src="https://github.com/user-attachments/assets/691be5fe-72db-4ac0-9081-fc68e7986221" /><br>

✅**실습 코드**
```
const int ledPin = 4;
const int buttonPin = 33;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  digitalWrite(ledPin, !buttonState);
}
```

<br>
✅**실습 영상**<br><br>
https://github.com/user-attachments/assets/fe7d1ec8-02f9-4af6-a790-ba64fbf0f864
