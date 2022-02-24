## 크롬 익스텐션 기능이란?
### 1. Extension ?
- 정의 : Extension Program은 브라우징 경험을 사용자 정의하는 작은 소프트웨어 프로그램, 다양한 방식으로 Chrome 기능과 동작을 맞춤화
   * 생산성 도구
   * 웹 페이지 콘텐츠 보강
   * 정보 집계
   * 재미와 게임
- 동작 : HTML, JavaScript 및 CSS와 같은 웹 기술을 기반으로 동작하며 별도의 샌드박스 실행 환경에서 실행되며 Chrome 브라우저와 상호 작용

## 크롬 익스텐션 활용
### 1. manifest.json 만들기
* Background script : Extension의 이벤트 핸들러이며 필요할 때만 로드되고 유휴 상태가 되면 언로드 
  + service_worker : 단일 JavaScript 파일을 지정하는 키를 사용
  + type : 서비스 워커를 ES 모듈로 포함하기 위해 추가 필드를 지정
```
※ 서비스 워커의 ES 모듈 이란?
1. 이상적 사례
 -  ES 모듈을 지원하는 다른 런타임과 공유되는 최신 라이브러리 또는 구성 코드를 로드하는 것
2. 현재 제한 사항 
 - ES 모듈은 구문을 사용하여 정적으로 또는 메서드 를 사용하여 동적 으로 두 가지 방법 중 하나로 가져올 수 있습니다 . 서비스 워커 내부에서는 현재 정적 구문만 지원
 - 구문 예시 : import ... from '...'import()
3. 브라우저 지원
 - Chrome, Edge, Safari 가능 
 - Firefox 불가

참고 URL : https://web.dev/es-modules-in-sw/
```
* UI elements : Extension의 사용자 인터페이스는 목적이 있고 최소한
  + icons : icon images
  + action : popup
* Content Script : 웹 페이지를 읽거나 쓰는 Extension 프로그램의 기능
* Options Page
* Using Chrome APIs
* Asynchronous vs. synchronous methods : 대부분의 Chrome API 메서드는 비동기식
* 실제 작성한 소스 코드 :

```
{
    "name": "metaNFT wallet",
    "description": "metaNFT wallet",
    "version": "1.0",
    "manifest_version": 3,
    "icons": {
        "16": "./UI/icon/icon_main.png",
        "32": "./UI/icon/icon_main.png",
        "48": "./UI/icon/icon_main.png",
        "128": "./UI/icon/icon_main.png"
    },
    "background": {
        "service_worker": "./UI/app.js",
        "type": "module"
    },
    "permissions": [
        "storage"
    ],
    "action": {
        "default_icon": "./UI/icon/icon_main.png",
        "default_popup": "popup.html"
    }
}

 참고 URL : https://developer.chrome.com/docs/extensions/mv3/architecture-overview/
```

### 2. 크롬 브라우저에서 익스텐션 업데이트
+ 절차 :
```
1) chrome://extensions 접속
2) 우측 상단의 개발자모드를 활성화
3) 압축해제된 확장 프로그램을 로드 > manifest.json 파일의 상단 폴더를 업로드
```
![image](https://user-images.githubusercontent.com/2437078/155572101-1b713909-8597-4348-b8f7-bdfd7fc067f3.png)

### 3. Background Service Worker 추가
### 4. UI 그리기
+ 3번과 4번은 앞서 미리 추가함.
### 5. Icon 등록
+ 일단 wallet의 아이콘을 크기와 사이즈 관계없이 MetaNFT 아이콘으로 설정
+ 경로는 ./UI/icon/
### 6. Chrome 웹 스토어 개발자로 등록
+ 다른 사람과 함께 사용하기 위해서는 Chrome 웹 스토어 개발자로 등록 (최초 5달러 소요)