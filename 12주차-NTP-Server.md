# 🎯 NTP Server

## 📂 NTP Server

### 🔍 NTP Server란?
**NTP(Network Time Protocol) Server는 컴퓨터 시스템 간에 시간을 동기화(synchronize) 하기 위해 사용하는 서버입니다.**<br>
**여러 장비의 시계가 정확히 같은 시간을 유지할 수 있도록 도와주며, TCP/IP 프로토콜군에 속해 있습니다.**

---
### 🔍 NTP Server 특징
특징 항목 | 설명
-- | --
프로토콜 | UDP 123번 포트 사용
계층 구조 | Stratum 0~15 까지 존재
시간 정밀도 | 밀리초~마이크로초 단위로 정밀함
동기화 방식 | 클라이언트-서버 모델, Peer-to-Peer도 가능
보안 지원 | 인증(NTPv4 이상), 필터링 필요
다양한 구현체 | ntpd, chronyd, OpenNTPD, Windows Time 등

---
### 🔍 NTP Server 장점
장점 | 설명
-- | --
고정밀 | 마이크로초 단위 시간 동기화 가능
안정성 | 수십 년간 검증된 안정된 프로토콜
유연성 | 인터넷/내부망 모두에서 사용 가능
자동 조정 | 서서히 시간 조정하여 시스템 충격 최소화
멀티 서버 지원 | 여러 서버에 동시 접속해 가장 정확한 시간 선택 가능

---
### 🔍 NTP Server 단점
단점 | 설명
-- | --
보안 취약성 | 인증 없이 사용 시 스푸핑/리플레이 공격 가능성 있음
설정 오류 가능성 | 잘못된 서버 설정 시 오히려 시간 오차 유발
대기 시간 영향 | 네트워크 지연이 높을 경우 시간 정확도 저하
방화벽 문제 | UDP 123 포트가 막혀있을 경우 동작 안됨

---
### 🔍 NTP Server의 역할
**정확한 시간 소스를 기준으로 하여 다른 장비(클라이언트)들에게 현재 시간을 알려주는 역할을 합니다.**<br>

* **Stratum 구조**
   * **Stratum 0:** GPS, 원자시계 등 물리적으로 정확한 시간 소스

   * **Stratum 1:** Stratum 0에 직접 연결된 서버 (최상위 NTP 서버)

   * **Stratum 2:** Stratum 1 서버에 연결된 하위 서버

   * **Stratum N:** 그 이하 단계의 서버들

---
### 🔍 NTP Server 동작 방식
**1. NTP 클라이언트가 서버에 시간 요청**<br>

**2. NTP 서버가 응답으로 정확한 시간 전달**<br>

**3. 클라이언트는 받은 시간을 기반으로 시계 보정**

---
### 🔍 사용되는 분야
분야 | 적용 사례
-- | --
서버 시스템 | 로그, 트랜잭션 시간 동기화
보안 시스템 | 인증서 검증, 로그 분석
통신 장비 | 라우터, 스위치 등 네트워크 장비 간 시간 정렬
금융/거래 | 거래 시각 일치 (예: 주식거래 시스템)
산업제어 | PLC, SCADA 시스템 등 정확한 시간 제어 필요
IoT 시스템 | 여러 장비의 이벤트 시각 동기화

---
### 🔍 보안 주의사항
* **시간 스푸핑 공격을 막기 위해 인증이 필요할 수 있음** (예: NTPv4는 인증 기능 지원)
* **내부망에서는 신뢰 가능한 자체 NTP 서버 구성 권장**

---
### 🔍 대표 NTP 서버
* **공용 NTP 서버** (인터넷 연결 시 사용 가능)

   * **time.google.com**

   * **time.windows.com**

   * **pool.ntp.org** (가장 널리 쓰이는 공개 풀)

---
# 🎯 OLED 디스플레이

## ⭐ OLED 디스플레이에 문자 출력해보기

### ✅**회로연결**

![스크린샷 2025-05-31 112005](https://github.com/user-attachments/assets/a7cab1d4-f050-44d4-ba98-7ad040e3860b)

---
### ✅**실습코드**

~~~
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}
~~~

---
### ✅**실습과정**
**1. 라이브러리 매니저에서 "Adafruit SSD 1306" 설치한다**

![스크린샷 2025-05-28 143609](https://github.com/user-attachments/assets/8eab026f-cf38-467f-8abf-f0dfecab144a)

<br>**2. void loop() 구문 분석**<br><br>
**2-1. void loop() 첫 번째 구문을 해석하자면**<br>

~~~
  display.setTextSize(1); 
  display.setTextColor(WHITE); 
  display.setCursor(0, 0);
  display.println("Hello, World!");
~~~

* 텍스트 사이즈: **1 (기본크기)**
* 텍스트 컬러: **켜짐(White)**
* 텍스트의 시작 위치: **(0, 0) <- 좌측 상단 모서리 위치**
* 출력 문자: **Hello, World**

**라고 해석 할 수 있다**<br><br>

**2-2. void loop() 두 번째 구문을 해석하자면**<br>

~~~
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");
~~~

* 텍스트 사이즈: **2 (텍스트 크기 2배 확)**
* 텍스트 컬러: **켜짐 (White)**
* 텍스트의 시작 위치: **(0, 15) <- 왼쪽에서 0px, 위에서 15px 아래 위**
* 출력 문자: **Hello, World**

<br>✔️ **참고하면 좋은 점**<br>
* 대부분의 OLED는 흑백이기 때문에, **WHITE는 켜진 상태**를 의미합니다.<br>
* 반대로 **black은 꺼진 상태** 의미합니다.

---
### 🔥**실습결과**
**첫째 줄과 둘째 줄에 각각 다른 크기에 "Hello, World!"가 출력되는 것을 확인할 수 있다.**

![a1](https://github.com/user-attachments/assets/0f239aba-aed0-487b-982c-22dd2d146a52)

---
## ⭐ OLED 디스플레이에 시간 나타내기

### ✅**실습코드**

~~~
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
~~~

---
### 🔥**실습결과**
OLED 보드 첫째 줄에 **현재 시간 시/분/초**가 표시되고,<br>
둘째 줄에 **금일 날짜 일/월/년**이 출력된다.

https://github.com/user-attachments/assets/2495435c-c5e5-44db-ac23-80c6ba516051
