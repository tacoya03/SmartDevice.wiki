# 🎯Blink를 이용하여 ESP32 보드의 내장 LED를 점멸하게 하는 실습

### ✅ 실습준비
* 개발 보드: **ESP32**
* 개발 도구: **Arduino IDE**
* 사용 언어: **C++**
* 필요 물품: **USB to Micro 5pin, USB to C**

### ✅ 실습 과정
개인 노트북에 USB to Micro 5pin 케이블을 이용하여 ESP32와 연결합니다<br>
(USB to C 젠더를 이용하여 진행하였습니다)

---
* 파일 -> 기본설정 클릭
* 편한 사용을 위해 언어를 한국어로 설정
* 추가 보드 관리자 URL에 "https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json" 입력

<img width="848" alt="1" src="https://github.com/user-attachments/assets/c6e73ce4-dc7e-44cc-a4a4-fd0c98d1ad50" />

---
* 보드 매니저 클릭 후, 표시한 "ESP32 by Espressif Systems" 설치

<img width="861" alt="2" src="https://github.com/user-attachments/assets/b673449a-ec28-4c5e-9d20-0f913ff43adb" />

---
* 표시한 곳에서 위 그림과 같이 셋팅

<img width="848" alt="3" src="https://github.com/user-attachments/assets/88f46759-827a-4e2a-a91b-0b3a0ed321a5" />

---
* CP210x 드라이버 다운로드 후, 장치 관리자에서 CP210x 드라이버 업데이트까지 진행
* 장치 관리자 - 포트를 통해 정상적으로 있는지 확인

<img width="586" alt="4" src="https://github.com/user-attachments/assets/ecb16459-d39c-4c0a-8b36-cc3a6388e4bd" />

---
* 보드 및 포트 확인
<img width="848" alt="5" src="https://github.com/user-attachments/assets/5ef39057-3911-42e9-8375-35e230f60eb9" />



---
* 파일 - 예제 - 01.Basics - Blink 클릭

<img width="848" alt="6" src="https://github.com/user-attachments/assets/fff220ae-be50-44bb-80ea-25ffb7c7fdda" />

---
* 보드/포트 확인하고 표시한 "->" 화살표를 누른다

<img width="847" alt="7" src="https://github.com/user-attachments/assets/09ad5463-3701-4440-8fd8-8defabec550d" />

---
### 🔥 실습결과
* 파란 LED가 정상적으로 점멸하는 것을 확인했습니다

![KakaoTalk_20250315_172929794](https://github.com/user-attachments/assets/79fd06d1-92f5-43af-92dd-4ca02c1251f8)

---
---
## ⭐ LED 점멸속도 조절 (추가실습)

### ✅ 추가실습
* **delay(500)으로 변경**했을 때 점멸 속도가 빨라졌다
* **delay(2000)으로 변경**했을 때 점멸 속도가 느려졌다

<img width="847" alt="8" src="https://github.com/user-attachments/assets/05b4a122-dfe1-48ca-b289-7cb4b182f14c" />

---
### 🔥 실습결과
* 아래 영상은 **delay(500) 설정**하였을 때 결과입니다

![KakaoTalk_20250315_184917805](https://github.com/user-attachments/assets/3ebb5e9f-58a7-47f7-9b68-e3ea2f042735)
