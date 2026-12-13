# Park Hyo Jin — 포트폴리오 사이트

이 폴더 하나에 사이트 전체가 들어 있어요. 인터넷이나 설치 없이 `index.html`을 더블클릭하면 열려요.
(images, fonts 폴더는 index.html 옆에 그대로 두어야 이미지와 글꼴이 보여요.)

```
portfolio-site/
├─ index.html          ← 사이트 전체 (CSS + 애니메이션 + 작업물 목록 + 뷰어)
├─ images/
│   ├─ card-*.jpg       ← 작업물 띠 맨 앞에 크게 들어가는 사진 (Figma 카드에서 뽑은 것)
│   ├─ hanok-01~19.jpg  ← 더한옥헤리티지 포트폴리오 페이지 (뷰어에서 전부 보임)
│   ├─ kona-01~08.jpg   ← 코나아이
│   ├─ saero-01~06.jpg  ← 새로고침 (01은 표지, 뷰어에는 02~06)
│   ├─ grandeur-01~06.jpg  ← 그랜저 스마트카드키 (01은 표지, 뷰어에는 02~06)
│   └─ buri-01~02.jpg   ← 캐릭터 디자인
└─ fonts/              ← Pretendard Regular / SemiBold / Bold
```

## 페이지 구성 (위에서부터)
1. **헤더** (design-seoul.com과 같은 배치, 메인·About 공통) — 높이 88px, 선 없음, 위에 고정 안 됨. 왼쪽 로고 HYO JIN PARK (Bold 15px, 대문자, 자간 넓게 · 휴대폰 13px, 위 그래픽에 나온 글자에 밑줄) / 화면 28% 위치에 ABOUT · CONTACT / 오른쪽 EMAIL. 휴대폰은 로고 + 메뉴만.
2. **상단 점 글자** (index.html의 class="heroArt") — 이름 글자(H·Y·O·J·I·N·P·A·R·K) 중 하나를 점으로 크게. 새로고침마다 랜덤, 클릭하면 다른 글자. 점이 줄에 매달려 있어 마우스로 건드리면 흔들렸다가 2초쯤 뒤 멈춤. 높이 30vw(최소 260 최대 560). 시안은 type-options.html B.
3. **SELECTED WORKS (03)** — 아래 검은 선은 좌우 여백 안쪽까지만 (design-seoul 탭 줄과 같음).
4. **작업물 3개** — Figma "Portfolio Site — Main" 프레임과 같은 구성 (프로젝트마다 위아래 100px)
   - 13px 굵은 프로젝트명 / 밑줄 친 회색 태그만 (기간·역할 줄은 뺌)(scope를 — 로 나눈 것, order.design 참고). VIEW PROJECT 링크 없음
   - 51px 아래에 773×435(1920 기준) 가로 썸네일 3장 (5px 간격, 화면 오른쪽 끝까지). **옆으로 넘어가지 않음** — 더 보려면 눌러서 전체 뷰어로 들어가야 함 (장수는 STRIP_TILES)
   - 오른쪽 끝에 잘린 사진만 살짝 어둡게(32%) + 왼쪽 아래 흰 글씨 "VIEW MORE →"
   - 프로젝트 사이 연회색(#E0E0E0) 구분선: 띠 100px 아래, 왼쪽 여백에서 화면 오른쪽 끝까지 (마지막 프로젝트 아래에도 있음)
   - 이름·썸네일 어느 것을 눌러도 **프로젝트 뷰어**가 열림 (contentformcontext.com 프로젝트 페이지 참고)
     - 가운데 프로젝트명 → 큰 사진(photos 첫 장) → OVERVIEW 소개글(overview)
     - 크기·간격은 contentformcontext.com/time-flagship을 1512 화면에서 잰 그대로: 제목 30/34px, 큰 사진 16:9 · 좌우 60px, 소개글 15/26px 블랙 · 크레딧 13/22px 회색 #777 · 800px 칸, 사진→글 120px, 글→사진 150px, 사진 사이 간격 0
     - 사진이 다 끝난 뒤 맨 아래에 크레딧: 프로젝트명 / Client·Period·Role(credits) / - / Scope (time-flagship 페이지 참고)
     - 그 아래 사진들을 간격 없이 꽉 채워 이어 붙임(gallery): 'images/a.jpg' 는 한 장, ['a.jpg','b.jpg'] 는 두 장 나란히
     - gallery를 안 적으면 pages 사진이 한 장씩 차례로 나옴
     - 사진에는 글자를 넣지 않고(사진만), 설명은 PROJECTS의 overview·credits에 적기. 맨 아래 NEXT PROJECT →
5. **ABOUT •** (about.html, 별도 페이지) — 소개 문장(영문·국문) / PROJECTS 목록(기간·이름·분야) / CAPABILITIES / CONTACT.
   PROJECTS 목록과 CAPABILITIES는 `PROJECTS`에서 자동으로 만들어져요(분야는 info의 앞 두 칸, 역량은 scope를 — 로 나눈 것).
   헤더의 ABOUT을 누르면 이 페이지로 이동. 메인 페이지에는 About 섹션 없음. Figma 시안: "Portfolio Site — About" 파일.
6. **마무리 문구** (메인 맨 아래, design-seoul.com 참고) — 작은 라벨 “LET’S WORK TOGETHER.” / 영문 4줄(1920 기준 24px) / 연회색 국문 3줄(18px). 확정 문장 (index.html의 class="outro")
7. **푸터 바** (메인·About 공통, 위쪽 선 없음 — 여백으로만 구분. EMAIL · BACK TO TOP은 아래 줄 오른쪽, N. R. E. 줄과 높이 맞춤) — 저작권 / EMAIL ↗ · BACK TO TOP ↑ / N. 이름 R. 역할 E. 이메일

## 자주 바꿀 곳 (index.html 안)
- **프로젝트 내용**: `<script>` 맨 위 `PROJECTS` 목록 한 곳에서 이름·CLIENT·범위·기간·사진·페이지 수를 바꿔요.
  - `photos`: 띠 맨 앞 큰 사진 / `pages`: 전체 페이지 / `stripPages`: 띠에 같이 보일 페이지 수
  - 프로젝트를 추가하면 `(03)` 숫자와 VIEW ALL 숫자는 자동으로 바뀌어요.
- **색·여백**: `<style>` 맨 위 `:root`의 토큰 (글자색 `--ink`, 페이지 여백 `--pad` 등)

## 다른 컴퓨터의 Claude에게 이어서 맡길 때
이 폴더를 통째로 옮기고, 그 폴더에서 Claude Code를 연 다음 이렇게 말하면 돼요.

> 이 폴더는 내 포트폴리오 사이트야. README.md와 index.html을 먼저 읽고 구조를 파악해 줘.
> 아래 "디자인 규칙"을 지키면서 ○○을 바꿔 줘. 바꾼 뒤엔 index.html을 브라우저에서 열어 확인해 줘.

## 디자인 규칙 (지금까지 정한 것)
- 흰 바탕, 글자색 #2E2E2E, 글꼴: 영문 Switzer(Fontshare, 상업·웹 무료, 인터넷으로 불러옴) + 한글 Pretendard(fonts 폴더). 인터넷이 없으면 영문도 Pretendard로 보임. 장식 없이 얇은 선과 여백 위주.
- 페이지 좌우 여백은 하나의 기준: 50px, 휴대폰은 16px (`--pad`, design-seoul.com과 같음). 헤더·표지·작업물·푸터 모두 같은 기준.
- 상단은 에이전시처럼: 헤더 + 점 글자 그래픽 + 작업 목록. 원래 포트폴리오 표지 두 줄은 뺌 (이전 버전은 Claude 작업 폴더에 백업).
- **점(●)이 심볼**: 페이지 안의 점은 블랙. 마우스 커서는 기본 커서 그대로(커스텀 점 커서 없음).
  - 이유: 더한옥(초록) / 코나아이(블랙·레드) / 캐릭터(빨강·노랑) 어디와도 어울리고, 포트폴리오에서 색은 작업물이 담당하도록.
- 상단은 움직이지 않음. 작업물 움직임 시안: works-options.html (적용 안 함).
- 작업물: 메인은 썸네일 + 가로 띠로 훑어보기, 깊게 보는 건 전체 화면 뷰어. (프로젝트가 3개라 필터 탭은 쓰지 않음)
- 분야 표기 형식: `대분류 · 세부` (Branding · Hotel / Branding · In-house / Character · Emoticon)
- 휴대폰 번호는 사이트에 올리지 않음 (이메일만).

## 원본 디자인 (Figma)
- 파일: 더한옥 홈페이지_hj → 페이지 "콘텐츠"
  - `Portfolio Site — Main (revised)` (node 269:24906) — 지금 사이트의 기준
  - 원래 포트폴리오 PDF용 프레임: `261122_최종` (node 255:24619)

## 아직 남은 것
- Character design 띠/카드에 넣을 두 번째 사진 (Figma 카드의 회색 칸)
- 캐릭터 프로젝트의 실제 CLIENT 표기 (지금은 캐릭터 이름 Buri & Onbit)
- About 소개 문구(국문)는 임시 문장 — 본인 문장으로 바꾸기

- **사진은 지금 회색 면(#EEE)으로만 보임**: index.html의 `var SHOW_PHOTOS = false;`를 `true`로 바꾸면 사진이 다시 나옴 (images 폴더·PROJECTS 데이터는 그대로).

## 저장 (GitHub, 공개)
- 저장소: https://github.com/jini126/portfolio-site (공개 — 링크가 있으면 누구나 볼 수 있음)
- GitHub Desktop으로 관리: 파일을 고치면 왼쪽 Changes에 바뀐 파일이 뜸 → 아래 Summary에 한 줄 메모 → **Commit to main** → 위쪽 **Push origin**
- 예전 버전 보기: History 탭. 사진은 images 폴더에 넣고 똑같이 Commit → Push
