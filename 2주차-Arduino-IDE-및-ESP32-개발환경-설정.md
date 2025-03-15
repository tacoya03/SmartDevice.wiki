## 🎯 강의 내용 정리

## ✅1. IDE(Integrated Development Environment, 통합 개발 환경)란?
IDE(통합 개발 환경)는 프로그래밍을 보다 쉽게 할 수 있도록 여러 도구를 하나의 소프트웨어 패키지로 제공하는 개발 도구입니다. 보통 IDE는 다음과 같은 구성 요소를 포함합니다.

✅ 소스 코드 편집기: 코드 작성 및 편집을 위한 기능(문법 강조, 자동 완성 등)을 제공
컴파일러/인터프리터: 코드를 기계어로 변환하여 실행 가능하도록 함

✅ 디버거(Debugger): 코드의 오류를 찾아 수정할 수 있도록 도움
빌드 자동화 도구: 코드 컴파일 및 실행을 자동화하는 기능 제공

✅ 버전 관리 도구: Git 등과 연동하여 코드 변경 사항을 추적
IDE를 사용하면 프로그래밍 작업을 보다 효율적으로 수행할 수 있으며, 대표적인 IDE에는 Visual Studio, Eclipse, IntelliJ IDEA, PyCharm 등이 있습니다.

---
## 2. Arduino IDE의 주요 특징
✅ 간단한 코드 편집기: 아두이노의 기본 프로그래밍 언어(C++ 기반)를 쉽게 작성할 수 있도록 설계됨.

* 컴파일 및 업로드 기능: 코드를 작성한 후 아두이노 보드에 업로드하여 실행할 수 있음.
시리얼 모니터 제공: 보드와의 시리얼 통신을 확인할 수 있음.

* 라이브러리 관리 기능: 다양한 하드웨어 및 소프트웨어 기능을 추가할 수 있도록 라이브러리를 지원.

* 다양한 보드 지원: Arduino Uno, Mega, Nano 등 여러 아두이노 보드를 지원.

초기에는 단순한 인터페이스를 제공하는 Arduino IDE 1.x 버전이 주로 사용되었지만, 최신 버전(Arduino IDE 2.x)에서는 더욱 강력한 기능이 추가되었습니다.

---
## 3. ESP32란?
<p>ESP32는 Espressif Systems에서 개발한 MCU로, 고성능과 저전력을 모두 지원합니다. Wi-Fi, Bluetooth, BLE(Bluetooth Low Energy) 기능이 내장되어 있어 IoT(사물인터넷) 프로젝트에 적합합니다.</p>

---
## 4. ESP32 보드 종류
ESP32는 여러 가지 보드로 출시되었으며, 프로젝트에 맞게 선택할 수 있습니다.  

| 보드 이름 | 특징 |
|----------|------|
| **ESP32 DevKit V1** | 가장 많이 사용되는 일반적인 보드 |
| **ESP32-S3 DevKit** | 더 높은 성능과 USB 지원 |
| **ESP32-C3 DevKit** | RISC-V 기반 저전력 보드 |
| **ESP32-WROOM-32** | 기본 ESP32 모듈 |
| **ESP32-WROVER** | 추가 PSRAM(8MB) 포함 |
| **ESP32-CAM** | 카메라 모듈 내장, 영상 스트리밍 가능 |

---
## ✅ 궁금했던 부분
## Arduino 작동 원리
Arduino는 하드웨어(보드) + 소프트웨어(Arduino IDE)로 구성된 오픈 소스 마이크로컨트롤러 플랫폼 입니다.  
쉽게 프로그래밍하여 전자회로, 로봇, IoT(사물인터넷) 등 다양한 프로젝트를 만들 수 있습니다.  


ㅔㅔㅔ
Arduino와 Raspberry Pi는 모두 <strong>임베디드 시스템과 전자 프로젝트</strong>에 많이 사용되지만, <strong>근본적인 작동 방식과 목적이 완전히 다릅니다</strong>.</p>
<h2>✅ <strong>Arduino vs Raspberry Pi 비교</strong></h2>

  | Arduino | Raspberry Pi
-- | -- | --
정의 | 마이크로컨트롤러(MCU) 기반 개발 보드 | 리눅스 기반 초소형 컴퓨터 (SBC)
운영체제(OS) | 없음 (펌웨어 직접 실행) | Linux (Raspberry Pi OS 등)
프로그래밍 언어 | C++, Python, MicroPython | Python, C++, Java, Scratch 등
처리 능력 | 단순한 작업(센서 입력, 모터 제어) | 멀티태스킹, 영상·오디오 처리 가능
전원 관리 | 초저전력 (배터리 구동 가능) | 고전력 (5V 2A 이상 필요)
입출력 (I/O) | 아날로그 & 디지털 핀 직접 제어 가능 | GPIO 핀 있음, 하지만 아날로그 입력 없음
네트워크 지원 | 기본적으로 없음 (Wi-Fi, Bluetooth 모듈 필요) | 기본적으로 Wi-Fi, Bluetooth, Ethernet 가능 (모델에 따라 다름)
멀티태스킹 | 불가능 (한 번에 한 작업만 실행) | 가능 (여러 프로그램 동시 실행)
사용 용도 | 센서 데이터 수집, 로봇, IoT | 웹 서버, 미디어 센터, AI, 게임, IoT

<h2>✅ <strong>Arduino + Raspberry Pi를 함께 사용할 수도 있어!</strong></h2>
<p>🎯 <strong>예제: 스마트 홈 시스템</strong></p>
<ul>
<li><strong>Raspberry Pi</strong> → 메인 서버 역할 (웹 대시보드, 데이터 처리)</li>
<li><strong>Arduino</strong> → 센서 데이터 수집 및 실시간 제어</li>
</ul>
<p>📌 <strong>Raspberry Pi가 Arduino와 통신하면서 하드웨어를 직접 제어하는 방식도 가능!</strong><br>
📌 <strong>예: I2C, UART 시리얼 통신을 통해 Raspberry Pi ↔ Arduino 연결</strong></p>
<hr>
<h2>✅ <strong>결론</strong></h2>
<p>✅ <strong>Arduino = 하드웨어 제어 최적화 (센서, 모터, 실시간 제어)</strong><br>
✅ <strong>Raspberry Pi = 초소형 컴퓨터 (멀티태스킹, 네트워크, AI 가능)</strong><br>
✅ <strong>둘을 함께 사용하면 더욱 강력한 프로젝트 가능!</strong></p>
<p>🎯 <strong>한마디로, Arduino는 “손발”, Raspberry Pi는 “뇌” 역할을 한다고 보면 돼!</strong> 😊🔥</p></body></html><!--EndFragment-->
</body>
</html>
