# 진심우 · 앱별 소스 안내

[전체 화면 보기](../README.md)　·　[시스템 구조](../docs/architecture.md)　·　[서비스 연결](../services/)

| 사용하는 사람 | 시작할 폴더 | 주요 기능 |
| :--- | :--- | :--- |
| 홀 직원과 예약 담당자 | [operations/](operations/) | 예약, 테이블 배정, 근무 일정과 출퇴근 |
| 정산 담당자 | [operations/app/office/](operations/app/office/) | 앱과 엑셀의 출퇴근 기록 대조 |
| 손님과 메뉴 관리자 | [menu/](menu/) | 메뉴 조회와 가격·사진 편집 |
| Android 사용자 | [android/](android/) | 직원 웹앱과 기기의 연락처·파일 선택 기능 연결 |

## 코드를 따라가는 세 가지 예시

### 01　단체 예약이 두 테이블을 쓰는 경우

[예약 화면](operations/features/reservations/) → [예약 집계 규칙](operations/domain/reservations/) → [테스트](operations/tests/reservations/)

테이블은 두 곳에 표시하되 예약 건수와 인원은 한 번만 집계합니다. 시간별로 담당 직원을 바꾸는 로직은 [배정 모듈](operations/domain/assignments/)에서 관리합니다.

### 02　자정을 넘겨 퇴근한 경우

[출퇴근 화면](operations/features/attendance/) → [영업일 처리](operations/domain/attendance/) → [정산 규칙](operations/domain/office/) → [테스트](operations/tests/office/)

정산 웹은 직원 앱과 같은 서버의 `/office` 경로에서 실행됩니다. 한국 시간 정오를 기준으로 영업일을 나눈 뒤, 엑셀과 앱의 출근 및 퇴근 값을 각각 대조합니다.

### 03　두 기기에서 같은 메뉴를 수정한 경우

[메뉴 편집기](menu/features/editor/) → [메뉴 테스트](menu/tests/) → [손님용 화면](menu/features/catalog/)

먼저 저장한 기기와 뒤에 저장하는 기기의 버전이 다르면 충돌을 감지합니다. 편집기와 손님용 메뉴는 같은 앱에서 별도 화면으로 나뉩니다.

## 개발 환경

- [직원 앱과 정산 웹](operations/#로컬-실행)　Node.js 22.13 이상 · pnpm · 기본 포트 3000
- [전자 메뉴판](menu/#로컬-실행)　Node.js 22.13 이상 · npm · 기본 포트 5176
- [Android 빌드](android/#빌드)　JDK 17 · Android SDK 36
