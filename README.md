# Jinsimwoo · 진심우 매장 운영 시스템

**유료 의뢰 개발**　/　2026.06 – 현재　/　**매장 실사용 중**

진심우 사장님의 의뢰로 직원 앱, 근태 정산 웹, 전자 메뉴판을 개발했습니다. 영업 전에는 예약과 근무 인원을 확인하고, 영업 중에는 직원별 담당 테이블을 배정합니다. 마감 후에는 앱과 출퇴근 기기의 기록을 대조해 근무 시간을 정산합니다.

[직원 앱](apps/operations/)　·　[근태 정산 웹](apps/operations/app/office/)　·　[전자 메뉴판](apps/menu/)　·　[기능별 코드](#기능별-코드)　·　[실행 방법](#로컬에서-실행)

![직원 앱의 예약 현황, 시간별 테이블 배정, 월간 근무 일정](docs/screenshots/crew-overview.png)

| [01　예약 데스크](docs/screenshots/reservations.png) | [02　테이블 배정](docs/screenshots/assignments.png) | [03　근무 일정](docs/screenshots/schedule.png) |
| :--- | :--- | :--- |
| 단체 손님이 두 테이블을 써도 인원은 한 번만 집계합니다. | 교체 시각이 되면 해당 시간대의 담당 테이블을 보여 줍니다. | 예정 근무자와 실제 출퇴근 기록을 구분합니다. |

## 마감 정산과 메뉴 관리

<table>
<tr><th width="65%"><a href="apps/operations/app/office/">근태 정산 웹</a></th><th width="35%"><a href="apps/menu/">전자 메뉴판</a></th></tr>
<tr><td align="center"><a href="docs/screenshots/payroll.png"><img src="docs/screenshots/payroll.png" alt="일별 근태와 급여, 근무 일정 대조 화면" width="100%" /></a></td><td align="center"><a href="docs/screenshots/menu.png"><img src="docs/screenshots/menu.png" alt="손님용 한우 메뉴 목록" width="100%" /></a></td></tr>
<tr><td valign="top">캡스 엑셀과 앱 기록을 대조합니다. 출근과 퇴근 중 한쪽만 누락된 경우에도 나머지 기록을 살립니다.</td><td valign="top">손님은 메뉴와 가격을 보고, 직원은 편집기에서 사진과 순서를 바꿉니다.</td></tr>
</table>

> **새벽 00:10에 퇴근하면 어느 날 근무일까요?**  
> 한국 시간 정오를 영업일 경계로 둡니다. 캡스에 출근 **18:00**과 퇴근 오류가 남고 앱에 **다음 날 00:10**이 기록되면, 두 시각을 같은 근무로 묶습니다. 양쪽에 모두 없는 값은 확인 대상으로 남깁니다.

## 기능별 코드

| 기능 | 화면 | 처리 규칙 | 테스트 |
| :--- | :--- | :--- | :--- |
| 예약·인원 집계 | [reservations](apps/operations/features/reservations/) | [규칙](apps/operations/domain/reservations/) | [검증](apps/operations/tests/reservations/) |
| 테이블 배정 | [assignments](apps/operations/features/assignments/) | [규칙](apps/operations/domain/assignments/) | [검증](apps/operations/tests/assignments/) |
| 근무 일정 | [calendar](apps/operations/features/calendar/) | [규칙](apps/operations/domain/calendar/) | [검증](apps/operations/tests/calendar/) |
| 출퇴근 | [attendance](apps/operations/features/attendance/) | [규칙](apps/operations/domain/attendance/) | [검증](apps/operations/tests/attendance/) |
| 고객 관리 | [customers](apps/operations/features/customers/) | [규칙](apps/operations/domain/customers/) | [검증](apps/operations/tests/customers/) |
| 근태 정산 | [office](apps/operations/app/office/) | [규칙](apps/operations/domain/office/) | [검증](apps/operations/tests/office/) |
| 메뉴 관리 | [손님용](apps/menu/features/catalog/) | [편집기](apps/menu/features/editor/) | [검증](apps/menu/tests/) |

[Android 앱](apps/android/)　·　[문자와 푸시](apps/operations/integrations/)　·　[서비스 게이트웨이](services/)　·　[시스템 구조](docs/architecture.md)

<details>
<summary><b>직원 권한, 예약 알림, 태블릿과 기기별 동작 자세히 보기</b></summary>

| 어디서 | 할 수 있는 일 |
| --- | --- |
| **iPhone 직원 앱** | Safari에서 홈 화면에 추가해 독립 창으로 실행합니다. 역할에 따라 본인 배정, 출퇴근, 전체 스케줄 또는 매장 관리 화면이 열립니다. [iPhone 구현](apps/operations/#iphone-홈-화면-웹앱) |
| **예약 데스크** | 룸 **4·3·2·1**, 홀 **7·8·9**를 매장 배치대로 봅니다. 날짜별 건수·인원을 확인하고 단골을 검색해 예약을 등록합니다. 단체가 테이블을 두 개 사용해도 예약 건수와 총인원은 한 번만 집계합니다. [예약 화면](apps/operations/features/reservations/) |
| **배정표** | 왼쪽은 직원, 위쪽은 교체 시각입니다. 칸을 눌러 테이블이나 대기를 지정합니다. 가장 최근에 도달한 시간표가 현재 배정이 되며, 지난 시간의 기록도 수정할 수 있습니다. [배정 규칙과 테스트](apps/operations/tests/assignments/) |
| **스케줄·출퇴근** | 월간 달력에서 날짜별 근무자를 등록합니다. 당일 예정자가 근무 명단에 뜨고, 실제 출근·퇴근은 별도로 기록합니다. **한국 시간 정오**를 영업일 경계로 사용해 새벽 퇴근을 전날 근무와 연결합니다. [근무 달력](apps/operations/features/calendar/) · [출퇴근](apps/operations/domain/attendance/) |
| **직원·고객 관리** | 직원 역할, 계정 상태, 당일 명단과 고객 기록을 관리합니다. 직원 개인정보 조회는 사장님 권한으로 제한합니다. [권한 규칙](apps/operations/domain/accounts/access.mjs) · [고객 화면](apps/operations/features/customers/) |
| **알림** | 예약 등록·변경과 예약일 기준 안내, 수동 재발송, 직원별 앱 푸시를 처리합니다. 테이블·내부 메모만 바뀐 수정은 고객 문자 재발송 대상에서 제외합니다. 공개본에서 실제 발송은 기본으로 꺼져 있습니다. [발송 구현](apps/operations/integrations/) |
| **매장 태블릿·Android** | 태블릿 역할은 예약을 조회하고 5분마다 연결을 다시 확인합니다. Android 설치형 앱은 같은 직원 앱에 기기 연락처·파일 선택을 연결합니다. [태블릿 연결](apps/operations/domain/platform/tablet-connection.mjs) · [Android 앱](apps/android/) |

</details>

**기술 구성**　React · TypeScript · Vinext · Cloudflare Workers / D1 / R2 · ExcelJS · Android WebView

## 로컬에서 실행

| 프로젝트 | 준비물 | 실행 후 |
| --- | --- | --- |
| [직원 앱 설치](apps/operations/#로컬-실행) | Node.js 22.13 이상, pnpm | 직원 앱 `localhost:3000`, 같은 서버의 정산 웹 `/office` |
| [전자 메뉴판 설치](apps/menu/#로컬-실행) | Node.js 22.13 이상, npm | 메뉴판 `localhost:5176` |
| [Android 빌드](apps/android/#빌드) | JDK 17, Android SDK 36 | 로컬 디버그 APK 생성 |

모든 화면은 예시 데이터로 촬영했습니다. 공개본은 빈 로컬 데이터베이스에서 시작합니다. 운영 데이터, 개인 서류, API 키와 서명키는 포함하지 않습니다. [시스템 구조·검증 명령](docs/architecture.md) · [서드파티 라이선스](docs/third-party.md)
