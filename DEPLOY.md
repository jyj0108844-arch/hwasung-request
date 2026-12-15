# 화성지점 불출요청 웹앱 — 배포 기록

- 서비스 URL: https://jyj0108844-arch.github.io/hwasung-request/
- 저장소: https://github.com/jyj0108844-arch/hwasung-request (public)
- 배포 방식: GitHub Pages — Deploy from a branch, `main` /(root)
- 원본: `downloads/화성지점-불출요청.html` → 이 폴더의 `index.html` (MD5 332397c8d80de8b6572ac80a3bb6ccfe, 32,060 bytes)
- 최초 배포: 2026-12-09 11:59 KST
- 집 노트북 사본: `C:\Users\jyj01\Documents\hwasung-request\index.html` (2026-12-09 13:35 동기화, 32,060 bytes)

## 공용 DB (2026-12-09 13:2x 추가)

관리자 모드에서 고친 품목이 50명 매니저 화면에 바로 반영되도록 Firebase Realtime Database를 붙였다.

- Google 계정: jyj0108844@gmail.com / Firebase 프로젝트: `hwasung-request` (Spark 무료 플랜, 결제수단 등록 없음, Analytics·Gemini 미사용)
- Realtime Database URL: `https://hwasung-request-default-rtdb.asia-southeast1.firebasedatabase.app`
  - 리전 **asia-southeast1(싱가포르)** — Realtime Database는 서울 리전 선택지가 없다.
- 웹 앱 등록: 닉네임 `화성지점 불출요청`, appId `1:281650345235:web:7c59e53122941acba556e6`
- 보안 규칙(만료 없음, 콘솔 ⚙ 규칙 탭에서 수정):
  ```json
  { "rules": { ".read": true, "items": { ".write": true }, "config": { ".write": true } } }
  ```
  읽기는 전체 공개(매니저가 로그인 없이 봄), 쓰기는 `items`·`config` 두 경로만 허용. 앱은 관리자 비밀번호를 통과해야만 그 경로에 쓴다. **주의: 루트(`/`)에는 쓰기 권한이 없다 — 앱에서 `ref().update(...)` 같은 루트 다중경로 쓰기를 하면 거부된다. 반드시 `ref().child("items")`처럼 경로 단위로 쓸 것.**
- DB 구조: `items` = 품목 배열(3탭 → 소분류 → 품목), `config/pw` = 관리자 비밀번호(변경했을 때만 생김, 없으면 코드 기본값 0404)
- 첫 접속 시 DB가 비어 있으면 앱이 기본 129개 품목을 자동으로 올린다(자동 초기화).
- 클라이언트 구성: Firebase compat SDK 10.12.2(app/database) CDN 로드. `onValue` 실시간 리스너로 다른 기기 수정이 열려 있는 화면에 바로 반영된다. 인터넷·CDN 문제로 DB에 못 붙으면 localStorage 캐시(키 `hw_items_v1`)와 기본값으로 그대로 동작한다.
- 관리자 화면 상단에 연결 상태 표시: 초록 `공용 DB 연결됨` / 빨강 `공용 DB 연결 안 됨 — 이 기기에만 저장됩니다`.
- 무료 한도: 저장 1GB, 다운로드 10GB/월. 페이지 한 번 열 때 약 15KB → 50명이 하루 10번 열어도 월 250MB 수준이라 무료 범위 안.

## SNS·메신저 미리보기(OG) 카드
- `og-image.png` (1200×630, PNG, 150,365 bytes) — 제목 `화성지점 장비·자재 불출요청` / 부제 `CA 기간계 장비 · 일반 장비 · 자재 모바일 요청서` / 배지 `홈앤서비스 화성지점 · B톡 간편 제출`. 네이비·블루 톤 카드 이미지.
- `index.html` `<head>`에 `og:type·og:site_name·og:title·og:description·og:url·og:image(+type/width/height/alt/locale)`과 `twitter:card(summary_large_image)` 계열, `description`, `theme-color` 추가. 앱 기능(Firebase DB·관리자 `0404`·B톡·사용법)은 손대지 않았다.
- 이미지는 HTML/CSS가 아니라 PIL(Noto Sans KR 가변폰트, Black/Bold/Medium)로 2배 해상도 렌더 후 LANCZOS 축소. 재생성 스크립트: `work/og-render/render.py`(+`fonts/NotoSansKR.ttf`).
- 라이브 확인: `https://jyj0108844-arch.github.io/hwasung-request/og-image.png` → HTTP 200, `content-type: image/png`, 153,865 bytes. 페이지 HTML에도 태그 반영 확인.
- B톡·카카오톡은 미리보기를 캐시하므로, 이미 공유한 링크는 예전처럼 보일 수 있다. 새 링크(뒤에 `?v=2` 등)로 보내면 새 카드가 뜬다.

## 변경 기록
- 2026-12-09 15:30 KST — **관리자 모드 품목 순서 변경(▲/▼) 추가.** 관리자 화면의 각 품목 줄에 `▲`/`▼` 버튼을 넣어 같은 소분류 안에서 순서를 한 칸씩 옮길 수 있다(맨 위 `▲`·맨 아래 `▼`는 비활성). 누르면 바로 `save()`를 타서 localStorage와 DB `items`에 저장되고, 열려 있는 매니저 화면에도 실시간 반영된다. 목록을 다시 그려도 스크롤 위치는 유지된다(긴 소분류 33개에서 확인). 좁은 화면(400px 이하)에서는 버튼 폭·글자 크기를 줄이고 품목명은 `min-width:0`으로 줄바꿈되게 해 가로 넘침이 없다(360px 폭 실측: 줄 넘침 0, 버튼 33×44px). 관리자 사용법에 "▲/▼ 버튼으로 목록 순서를 바꿀 수 있습니다" 한 줄 추가. 기존 기능(비밀번호 0404, DB 연동, 매니저 사용법, B톡 복사, OG 메타)은 그대로. MD5 6553576d294b384f90881167ea08f6f3, 35,172 bytes.
- 2026-12-09 14:22 KST — **OG 미리보기 이미지·제목 추가.** `og-image.png` 신규, `<head>`에 og/twitter 메타 태그 추가(제목·설명·1200×630 이미지). 화면·기능 변화 없음. MD5 8173c1814fd422432c11981d40659221, 33,461 bytes.
- 2026-12-09 13:35 KST — **공용 DB(Firebase Realtime Database) 연결.** 관리자 추가·수정·삭제·소분류 관리·기본값 복원·비밀번호 변경이 DB에 저장되고 `DB에 저장되었습니다` 안내가 뜬다. 다른 기기 수정이 실시간 반영. 관리자 사용법의 "현재 기기에만 저장됩니다" 문구를 공용 DB 안내로 교체. DB 쓰기를 `items` 경로 단위로 분리(루트 다중경로 쓰기는 규칙에 막혀 실패했다). MD5 332397c8d80de8b6572ac80a3bb6ccfe, 32,060 bytes.
- 2026-12-09 12:57 KST — '카톡' 표기를 사내 메신저 'B톡'으로 변경(하단 버튼 `B톡/텍스트 복사`, 사용법 3단계 `[B톡/텍스트 복사]`, 4단계 `장비실 B톡방이나 담당자에게`). 페이지 내 '카톡·카카오' 문구 0건 확인. MD5 b83a87cff7639af0b6719bf7dde5402a, 26,650 bytes.
- 2026-12-09 12:49 KST — 상단 [사용법] 버튼(매니저용 4단계 안내 모달)과 관리자 모드 [관리자 사용법] 토글 추가. 좁은 화면(430px 이하)에서는 상단 버튼 두 개가 둘째 줄로 내려가 날짜칸이 줄지 않는다. 최종 MD5 531f89fa303ed91ac3a6d42af1e0566a, 26,656 bytes.
- 2026-12-09 11:59 KST — 최초 배포(129개 품목, 성명 저장, 카톡 복사, 관리자 모드).

## 라이브 검증 (2026-12-09 15:31~15:34)
- 재배포 확인: `index.html?cb=...` 응답 MD5 `6553576d…` = 저장소 사본과 동일.
- 관리자 `0404` 진입 → 셋탑/단방향에서 `HD-STB(BHX-100)` ▼ → 목록 1·2번 자리 바뀜 + `순서를 아래로 옮겼습니다 — DB에 저장되었습니다`. DB REST 조회로 `items/0/g/0/i` 순서 변경 확인.
- 새로고침 후에도 바뀐 순서 유지(로컬·DB 모두).
- 다른 탭(매니저 화면 역할)을 열어 둔 상태에서 순서를 바꾸자 그 탭이 새로고침 없이 바뀐 순서로 갱신(`다른 곳에서 수정된 내용을 불러왔습니다`).
- 일반 자재(33개) 맨 아래 `케이블가이드` ▲ → 바로 위로 이동, 스크롤 위치 유지(scrollTop 2106 그대로), 맨 아래 항목 ▼ 비활성 정상.
- 검증 후 DB `items`를 검증 전 스냅샷과 비교: 125개 항목의 순서·이름·id 완전 일치(원상 복구 확인). `config`(비밀번호)도 변경 없음.
- `B톡/텍스트 복사` 정상 동작(`복사되었습니다`).

## 업데이트 방법
1. `downloads/화성지점-불출요청.html`을 고친 뒤 `work/hwasung-request-repo/index.html`로 복사
2. `cd work/hwasung-request-repo && git add -A && git commit -m "..." && git push`
3. 1~2분 뒤 Pages가 자동 재빌드 (별도 설정 불필요)

## 권한 메모 (2026-12-09 확인)
- Pickle의 GitHub 앱 자격: 기존/신규 저장소 **읽기·쓰기(push) 가능**, 그러나 `createRepository`(저장소 생성)와 Pages API(`POST /repos/{owner}/{repo}/pages`)는 403 "Resource not accessible by integration".
  - 즉 새 저장소 생성과 Pages 켜기는 사용자가 GitHub 웹에서 직접 해야 하고(브라우저 로그인), 그 뒤 push·수정·확인은 자동화로 가능.
- 사용자 GitHub 계정 2FA는 SMS 방식이라 웹 로그인 때 문자 코드가 필요했다.

## 참고
- 앱 관리자 기본 비밀번호가 소스에 `0404`로 하드코딩되어 있어, 공개 페이지 소스를 보면 누구나 관리자 모드를 열 수 있다. DB도 규칙상 쓰기가 열려 있으니, 필요하면 배포 전에 비밀번호를 바꾸고 규칙을 더 조이는 것이 좋다.

---

## 권역·담당자 검색 웹앱 (`/area/`, 2026-12-15 추가)

- 주소: https://jyj0108844-arch.github.io/hwasung-request/area/
- 파일: `area/index.html`(앱), `area/data.js`(기본 데이터 58건)
- 데이터 출처: 지점 권역표 3장 — ① 구성원 권역명(IP·CA) 21건 ② 봉담·남양·기업·AM 12건 ③ 향남·오산·병점·양산 25건
- 기능: 통합 실시간 검색(주소·동/리·아파트명·번지·담당자·구분) + 키워드 하이라이트, 권역 탭 7종+전체, 상세 전체보기, 관리자 모드(수정/추가/삭제), 비밀번호 변경(관리자 패널 안), JSON 내보내기·가져오기, 기본값 초기화(2단계 확인)
- 관리자 기본 비밀번호: `0404` → 관리자 패널의 `🔑 비밀번호 변경`으로 바꾸면 DB `config/pw`에 저장되어 다음 접속부터 적용
- **저장 위치**: 원래 설계는 최상위 `/hwasung_area_v1` 이지만, 현재 Realtime Database 보안 규칙이 `items`, `config` 두 경로만 쓰기를 허용해 `/hwasung_area_v1` 쓰기가 `PERMISSION_DENIED`로 막힌다. 그래서 앱이 자동으로 `/config/area_v1`(records·updatedAt·config/pw)에 저장한다(불출요청 `items`·`config/pw`와 겹치지 않음). 규칙에 `"hwasung_area_v1": { ".write": true }`를 추가하면 이후 저장부터 자동으로 `/hwasung_area_v1`을 사용한다(앱이 두 경로를 모두 감시하며 데이터가 있는 쪽을 채택).
- 실시간 공유: Realtime Database `on("value")` 리스너. 다른 직원이 고친 내용이 열려 있는 화면에 즉시 반영됨(2026-12-15 외부 쓰기로 검증).

### 2026-12-15 — 짝꿍(대체근무자)·회사차량번호 탭 + 사용설명서 추가

- 상단 탭 3개: `🗺️ 권역 검색` / `🤝 대체근무자(짝꿍)` / `🚗 회사차량번호`. 탭마다 검색어 안내(placeholder)가 바뀌고, 권역 칩은 `권역 검색` 탭에서만 보인다.
- 데이터 모델: `records[]` 각 항목에 `partner`(짝꿍)·`vehicle`(차량번호) 필드 추가. `normRecords`가 두 필드를 유지하므로 Firebase 저장·JSON 내보내기/가져오기·실시간 수신에서 값이 보존된다.
- 기본값(`area/data.js`): 구성원 권역표 21명(c01~c21)에 `partner`·`vehicle:""` 추가. 짝꿍 지정 15명(7쌍 + 최민호→이창수 단방향), 미지정 6명(박동욱·김지연·백성수·박상현·지시형·이정호). 사진의 `김동일`에 맞춰 c21 성함을 기존 `김동임` → `김동일`로 바로잡음(라이브 DB와 일치).
- Firebase `config/area_v1/records/c01~c21`에 `partner`·`vehicle` 필드를 기존 값 **위에 병합**(PATCH). 레코드 58건 구성·`config/pw`(1818)·기존 이름 수정 6건·`a01 공동맵핑`·`e09 role` 등 라이브 수정 내역 그대로 유지 확인.
- 권역 검색 카드에 해당 매니저의 `🤝 짝꿍`·`🚗 차량번호` 칩 표시(이름으로 구성원 표와 매칭, `AM`·`(AM)` 접미사 무시).
- 관리자: 짝꿍·차량 탭의 각 줄에 인라인 입력칸 → 엔터/블러 시 `records/{id}/partner|vehicle` 한 칸만 저장(권한 거부 시 대체 경로 재시도). `+ 구성원 추가`, `📋 차량 일괄 입력`(탭·쉼표·공백 구분, 미확인 이름 목록 안내), 편집 모달에 짝꿍·차량번호 필드 추가.
- `📖 사용설명서` 버튼(상단) → 5개 절 안내 모달(권역 검색 / 짝꿍 탭 / 차량 탭 / 관리자 수정·실시간 공유 / 팁).
- 실시간 리스너가 같은 값으로 되돌아올 때는 다시 그리지 않아(`RECSIG` 비교) 인라인 입력 중 커서가 유지된다.
