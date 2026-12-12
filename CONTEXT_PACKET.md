# 완료·취소 기능 작업 컨텍스트

## 목표와 현재 상태

- 목표: 두 할 일의 완료·취소가 카드와 남은 수에 함께 반영된다.
- 구현 전 상태: lib/main.dart에 TaskPage(StatefulWidget), 제목 두 개(_titles), 카드 두 개, "완료" 버튼, 빈 _toggleDone(index)이 있었고 _remaining은 숫자 2를 그대로 돌려주었다.
- 현재 상태(구현 후): _done이 원본 상태이고, _toggleDone이 setState 안에서 값을 뒤집으며, _remaining은 _done에서 계산한다. 아이콘과 버튼 글자는 _done에 따라 바뀐다.
- 상태 소유자와 이유: _TaskPageState. 카드와 남은 수가 같은 완료 여부를 봐야 해서, 둘을 모두 가진 화면이 기억한다.

## 이번 작업에 필요한 자료

| 자료 | 이번 작업에 필요한 이유 | 확인한 사실 |
|---|---|---|
| lib/main.dart | 실제 화면·상태·TODO를 확인 | 구현 전에는 TODO(AC1)~TODO(AC3)이 비어 있었고, 구현 후 세 항목을 채움 |
| STATE_CONTEXT_MAP.md | 원본 상태와 영향 범위를 확인 | 완료 여부는 원본, 남은 수는 계산값이다 |
| Flutter State.setState 문서 | 갱신 알림의 API 계약을 확인 | 미확인(읽지 않음) |

관련 없는 파일을 제외한 이유: 이번 기능은 화면의 상태만 바꾸고 새 패키지를 쓰지 않으므로, android·ios·web 같은 실행 환경 폴더와 pubspec.yaml은 제외했다.
새 오류가 다른 파일을 가리킬 때 범위를 넓히는 기준: 오류 메시지가 다른 파일을 가리키면 그 파일만 추가로 읽는다.

## 변경 계약과 인수 조건

- 수정 범위: TODO(AC1) ~ TODO(AC3)과 직접 관련된 표시 코드
- 금지 범위: 새 패키지, 서버, 로그인, 영구 저장, 새 화면
- 화면 표시: 미완료는 빈 동그라미 아이콘과 "완료" 버튼, 완료는 체크된 동그라미 아이콘과 "취소" 버튼
- AC1: 시작 화면에 할 일 두 개와 남은 수 2
- AC2: 첫 항목 완료·취소 시 카드 표시가 왕복
- AC3: 같은 동작에서 남은 수가 2→1→2
- 검사 명령: flutter analyze
- 증거: evidence/ac1-initial.png, evidence/ac2-done.png, evidence/ac2-undone.png

## 실패와 갱신

| 관찰 시점 | 실제 값·화면 | 기대값 | 첫 오류·관련 코드 | 다음 행동 |
|---|---|---|---|---|
| 2026-12-12 폴더 준비 | 프로젝트만 생기고 SETUP_OK가 나오지 않았으며 실습자료가 복사되지 않음 | 복사까지 끝나고 SETUP_OK | setup-week5.cmd의 flutter create 앞에 call이 없음 | 파일을 직접 복사하고 git init, evidence 폴더 생성 |
| 2026-12-12 구현 전 검사 | flutter analyze 오류 1개 | 오류 0개 | test/widget_test.dart 16번째 줄, MyApp이 없음 | 기본 테스트 파일을 지우고 다시 검사해 No issues found 확인. 테스트 없음 |

## 다음 작업을 위한 인계

- 완료한 AC: AC1, AC2, AC3 (2026-12-12 에뮬레이터에서 확인)
- 아직 미확인 또는 실패한 AC: AC1~AC3 중 없음. setState 공식 문서는 미확인, 자동 테스트는 없음
- 선택한 상태 소유자와 근거: _TaskPageState, 카드와 남은 수가 같은 값을 쓴다
- 증거 파일과 분석 결과 위치: evidence/ 화면 캡처, evidence/analyze.txt (No issues found)
- 다음 한 행동: 이 기능을 다시 수정할 때 lib/main.dart, STATE_CONTEXT_MAP.md, 이 파일을 먼저 읽는다