<div align="center">

# skala-front

**SKALA 과정 HTML·CSS·JavaScript 실습 모음**

빌드 도구와 패키지 없이 정적 HTML, CSS, 순수 JavaScript로 만든 1일차·2일차 실습과 종합실습 4개

<img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
<img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES%20Module-F7DF1E?style=flat-square&logo=javascript&logoColor=black">

[소개](#소개) · [실습 구성](#실습-구성) · [종합실습](#종합실습) · [화면](#화면) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기) · [상세 문서](#상세-문서) · [개발 타임라인](#개발-타임라인)

</div>

## 소개

SKALA 교육 과정에서 HTML, CSS, JavaScript를 실습한 결과물을 모은 저장소다. 1일차와 2일차의 개별 실습 10개와 종합실습 4개를 날짜별 폴더에 담았고, 허브 페이지에서 자기소개, 시간표, 휴일 계획, 여행지, 회원가입 페이지로 이동할 수 있다. 종합실습에는 과제 요구사항 말고도 이메일 도메인 자동 조합, 장바구니와 담기 애니메이션, 할 일 앱의 월간 캘린더 같은 기능을 직접 더했다.

> [!NOTE]
> - 교육 실습 결과물이다. 서버, 데이터베이스, 로그인 같은 백엔드는 없다.
> - 회원가입 폼은 `method="get"`으로 결과 페이지에 값을 넘기므로 비밀번호를 포함한 입력값이 URL에 그대로 보인다. 값이 전달되는지 확인하려는 실습용 방식이고, 실제 서비스에는 맞지 않는다.
> - 할 일 관리 앱의 데이터는 브라우저 `localStorage`에만 저장된다.
> - 상품 갤러리의 게임 판매 화면과 가격은 실습용으로 꾸민 것이다.

## 실습 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/structure-dark.png">
  <img src="docs/images/structure.png" alt="실습 구성도. 허브 페이지와 1일차·2일차 실습이 공용 폴더 CSS, js, media를 상대 경로로 불러온다. 2일차 할 일 관리 앱은 ES 모듈, localStorage, fetch를 쓴다" width="100%">
</picture>

- 페이지는 공용 폴더의 파일을 `../CSS/style.css`, `../../../../js/todo/app.js` 같은 상대 경로로 불러온다. 폴더 구조를 바꾸면 스타일과 이미지가 깨진다.
- `CSS/style.css`는 허브와 기본 페이지가 함께 쓰고, 나머지 스타일시트 4개는 종합실습마다 하나씩 쓴다.

| 경로 | 실습 |
| --- | --- |
| `html/index.html` | 허브 페이지. 자기소개하기, 나의 강의 시간표, 나의 휴일 일정표, 나의 여행지, 회원가입 페이지로 연결한다 |
| `html/HTML_CSS_JS_DAY_1/Practice/` | `01_web_workflow`(before, after), `02_my_intro_page`, `03_shortcut_links`, `04_signUp`, `05_myTrip` |
| `html/HTML_CSS_JS_DAY_2/Practice/` | `01_css_styling`, `02_js_basic_programming`, `03_dom_event_practice`, `04_dom_async_modules`, `05_wrapup_quiz` |
| `html/HTML_CSS_JS_DAY_*/Comprehensive_Practice/` | 종합실습 4개([아래 표](#종합실습)) |

## 종합실습

| 종합실습 | 내용 | 사용한 기술 |
| --- | --- | --- |
| 1일차 `01_signUp` | 회원가입 폼과 결과 표. 이메일 도메인 자동 조합, 생년월일 범위 제한, 고정 헤더 | HTML5 검증(`required`, `pattern`, `minlength`), `URLSearchParams`의 `getAll()` |
| 1일차 `02_tripDestIntro` | 제주도 여행지를 한 페이지에 소개. 명소 갤러리, 먹거리 슬라이더, 영상, 맨 위로 버튼 | 시맨틱 태그, 앵커 이동, `scroll-behavior: smooth`, 강제 리플로우로 시작 위치를 확정한 뒤 움직이는 슬라이드 전환 |
| 2일차 `01_product_gallery` | 게임 판매 플랫폼 콘셉트의 상품 카드 6개. 다크모드, 장바구니, 담기 애니메이션, 구매 모달 | CSS 변수, CSS Grid 3열→2열(900px)→1열(600px), `<dialog>`의 `showModal()` |
| 2일차 `02_todo_app` | 월간 캘린더와 연동한 할 일 관리. 추가·완료·삭제, 필터, 인라인 수정, 완료율별 문구 | ES 모듈(`app.js`, `storage.js`), `localStorage`, `fetch`로 `feedback.json` 읽기(실패하면 기본 문구 표시) |

할 일 관리 앱의 완료율 문구는 `js/todo/feedback.json`에 0%, 1\~49%, 50\~99%, 100% 네 구간으로 나뉘어 있다.

## 화면

종합실습 폴더의 `screenshots/`에 있는 캡처 가운데 일부다. 나머지는 각 종합실습 README에 있다.

<table>
  <tr>
    <td width="50%"><img src="html/HTML_CSS_JS_DAY_1/Comprehensive_Practice/01_signUp/screenshots/01_signup_form.png" alt="회원가입 폼 전체 화면"></td>
    <td width="50%"><img src="html/HTML_CSS_JS_DAY_1/Comprehensive_Practice/02_tripDestIntro/screenshots/01_hero.png" alt="제주도 여행지 소개 첫 화면"></td>
  </tr>
  <tr>
    <td><b>회원가입</b> · 입력 종류별 폼과 HTML5 검증</td>
    <td><b>제주도 여행지 소개</b> · 배경 이미지 위에 그라데이션을 겹친 첫 화면</td>
  </tr>
  <tr>
    <td width="50%"><img src="html/HTML_CSS_JS_DAY_2/Comprehensive_Practice/01_product_gallery/screenshots/02_dark.png" alt="상품 갤러리 다크모드 화면"></td>
    <td width="50%"><img src="html/HTML_CSS_JS_DAY_2/Comprehensive_Practice/02_todo_app/screenshots/01_calendar.png" alt="할 일 관리 앱 캘린더 화면"></td>
  </tr>
  <tr>
    <td><b>상품 카드 갤러리</b> · CSS 변수로 바꾼 다크모드</td>
    <td><b>할 일 관리 앱</b> · 주말 색 강조와 날짜별 할 일 개수 뱃지</td>
  </tr>
</table>

## 저장소 구조

| 폴더 | 내용 |
| --- | --- |
| [`html/`](html/) | 허브 페이지와 거기서 연결되는 페이지, 날짜별 실습 폴더 |
| [`CSS/`](CSS/) | 스타일시트 5개. `style.css`는 공용, 나머지는 종합실습별 |
| [`js/`](js/) | `app.js`·`data.js`(2일차 `04_dom_async_modules`의 비동기·모듈 예제), `todo/`(할 일 관리 앱 모듈과 `feedback.json`) |
| [`media/`](media/) | 페이지에서 쓰는 사진(jpg), 영상(mp4), 음악(mp3) |
| [`docs/images/`](docs/images/) | README 그림. 원본 HTML은 `docs/images/diagrams/`에 있다 |

## 시작하기

설치할 패키지는 없다. 대부분의 페이지는 HTML 파일을 브라우저로 바로 열면 된다.

```bash
git clone https://github.com/SangMyeong5426/skala-front.git
cd skala-front
python3 -m http.server 8000
```

> [!IMPORTANT]
> `type="module"` 스크립트를 쓰는 `02_todo_app.html`과 `04_dom_async_modules.html`은 파일로 바로 열면 브라우저가 모듈 스크립트를 막아 동작하지 않는다. 로컬 서버를 띄워서 연다. 두 페이지 모두 저장소 루트의 `js/`를 상대 경로로 불러오므로 서버는 저장소 루트에서 띄운다.

### 실행 후 확인

- 허브: <http://localhost:8000/html/index.html>
- 할 일 관리 앱: <http://localhost:8000/html/HTML_CSS_JS_DAY_2/Comprehensive_Practice/02_todo_app/02_todo_app.html>
- 8000번 포트를 이미 쓰고 있으면 `python3 -m http.server 8001`처럼 다른 포트로 띄우고 주소의 포트만 바꾼다.
- VS Code의 Live Server로 열어도 된다.

> [!WARNING]
> `media/`의 영상까지 저장소에 들어 있어 clone 용량이 크다(약 125MB). 커밋 기록만 필요하면 `git clone --filter=blob:none --no-checkout`으로 파일 없이 받는다.

## 상세 문서

종합실습 폴더마다 구현 내용, 가이드 요구사항을 기준으로 한 평가, 직접 더한 기능, 실행 화면을 정리한 README가 있다.

| 문서 | 내용 |
| --- | --- |
| [`01_signUp/README.md`](html/HTML_CSS_JS_DAY_1/Comprehensive_Practice/01_signUp/README.md) | 회원가입 폼과 결과 페이지, 이메일 도메인 자동 조합 |
| [`02_tripDestIntro/README.md`](html/HTML_CSS_JS_DAY_1/Comprehensive_Practice/02_tripDestIntro/README.md) | 제주도 여행지 소개, 슬라이더, 맨 위로 버튼 |
| [`01_product_gallery/README.md`](html/HTML_CSS_JS_DAY_2/Comprehensive_Practice/01_product_gallery/README.md) | 상품 갤러리, 다크모드, 장바구니 애니메이션, 구매 모달 |
| [`02_todo_app/README.md`](html/HTML_CSS_JS_DAY_2/Comprehensive_Practice/02_todo_app/README.md) | 할 일 관리 앱, 캘린더, 인라인 수정, 완료율 피드백 |

## 개발 타임라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline.png" alt="개발 타임라인 gantt. 2026년 7월 15일부터 18일까지 허브 페이지, 1일차·2일차 실습, CSS, JavaScript, 미디어 커밋, 11월 17일 저장소 설정과 README 커밋. 커밋 13건" width="100%">
</picture>

- main 브랜치 git 기록으로 그렸다(2026-12-06, 커밋 `2521af0` 기준). 이 시점까지 커밋은 13건이다.
- 레인(그림의 가로줄)은 커밋이 바꾼 최상위 폴더로 나눴다. `html/`은 날짜별 실습 폴더(`HTML_CSS_JS_DAY_1/`, `HTML_CSS_JS_DAY_2/`)를 따로 떼고 나머지를 「html/ 바로 아래」로 묶었다. `.gitignore`, `.claude/`, `README.md`, `.DS_Store`는 「저장소 설정·문서」 레인에 넣었다.
- 막대는 그 레인의 첫 커밋부터 마지막 커밋까지이고, 눈금 하나가 커밋 한 건이다. 7/18과 11/17 사이는 줄여 그렸다.
- 날짜별 실습 폴더는 7/17에 `html/` 바로 아래에 있던 실습 파일을 `HTML_CSS_JS_DAY_1/`과 `HTML_CSS_JS_DAY_2/`로 옮기면서 생겼다. 7/18에는 두 폴더 안을 각각 `Practice/`와 `Comprehensive_Practice/`로 나눴다.
