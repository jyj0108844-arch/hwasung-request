# 화성지점 불출요청 웹앱 — 배포 기록

- 서비스 URL: https://jyj0108844-arch.github.io/hwasung-request/
- 저장소: https://github.com/jyj0108844-arch/hwasung-request (public)
- 배포 방식: GitHub Pages — Deploy from a branch, `main` /(root)
- 원본: `downloads/화성지점-불출요청.html` → 이 폴더의 `index.html` (MD5 b83a87cff7639af0b6719bf7dde5402a, 26,650 bytes)
- 최초 배포: 2026-12-09 11:59 KST
- 집 노트북 사본: `C:\Users\jyj01\Documents\hwasung-request\index.html` (2026-12-09 12:57 동기화)

## 변경 기록
- 2026-12-09 12:57 KST — '카톡' 표기를 사내 메신저 'B톡'으로 변경(하단 버튼 `B톡/텍스트 복사`, 사용법 3단계 `[B톡/텍스트 복사]`, 4단계 `장비실 B톡방이나 담당자에게`). 페이지 내 '카톡·카카오' 문구 0건 확인. 최종 MD5 b83a87cff7639af0b6719bf7dde5402a, 26,650 bytes.
- 2026-12-09 12:49 KST — 상단 [사용법] 버튼(매니저용 4단계 안내 모달)과 관리자 모드 [관리자 사용법] 토글 추가. 좁은 화면(430px 이하)에서는 상단 버튼 두 개가 둘째 줄로 내려가 날짜칸이 줄지 않는다. 최종 MD5 531f89fa303ed91ac3a6d42af1e0566a, 26,656 bytes.
- 2026-12-09 11:59 KST — 최초 배포(129개 품목, 성명 저장, 카톡 복사, 관리자 모드).

## 업데이트 방법
1. `downloads/화성지점-불출요청.html`을 고친 뒤 `work/hwasung-request-repo/index.html`로 복사
2. `cd work/hwasung-request-repo && git add -A && git commit -m "..." && git push`
3. 1~2분 뒤 Pages가 자동 재빌드 (별도 설정 불필요)

## 권한 메모 (2026-12-09 확인)
- Pickle의 GitHub 앱 자격: 기존/신규 저장소 **읽기·쓰기(push) 가능**, 그러나 `createRepository`(저장소 생성)와 Pages API(`POST /repos/{owner}/{repo}/pages`)는 403 "Resource not accessible by integration".
  - 즉 새 저장소 생성과 Pages 켜기는 사용자가 GitHub 웹에서 직접 해야 하고(브라우저 로그인), 그 뒤 push·수정·확인은 자동화로 가능.
- 사용자 GitHub 계정 2FA는 SMS 방식이라 웹 로그인 때 문자 코드가 필요했다.

## 참고
- 앱 관리자 기본 비밀번호가 소스에 `0404`로 하드코딩되어 있어, 공개 페이지 소스를 보면 누구나 관리자 모드를 열 수 있다. 필요하면 배포 전에 바꾸는 것이 좋다.
