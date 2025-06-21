# 🎯Node-Red

## 📂 Node-Red

---
### 🔍 Firebase란?


---
# 🎯Node-Red 실습

## ⭐ debug에 텍스트 출력
**Firebase의 LedState값에 따라 ESP32의 내장 LED가 켜고 꺼짐을 확인하는 실습**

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
## ⭐ 덧셈
"inject" 노드로 24 입력하고, "function" 노드로 +5 해보기

### ✅ 실습 과정
* 일반에서 **"inject" 노드**를 추가
   * msg.payload = 24
   * msg.topic = +5 실행

![스크린샷 2025-06-21 231003](https://github.com/user-attachments/assets/11bdaf9e-85f8-4e97-a7be-7246433a72a6)

* 기능에서 "fumction" 노드를 추가
⚠️"Number" 붙이지 않으면 문자열로 인식하게 됩니다⚠️

```
msg.payload = Number(msg.payload)+5;
return msg;
```

![스크린샷 2025-06-21 231939](https://github.com/user-attachments/assets/d5e3da3c-0ac9-4e09-bbbd-24b27556084d)

### 🔥 실습결과
아래와 같이 24 + 5 인 29가 출력되는 것을 확인할 수 있습니다.

![스크린샷 2025-06-21 232118](https://github.com/user-attachments/assets/9f539b37-1d6b-4544-a013-02431d8cef88)

---
---
## ⭐ 날씨 Api 받아와서 출력해보기<br>

### ✅ 실습 과정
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
