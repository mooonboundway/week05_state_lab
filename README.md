# 5주차 과제 — 할 일 완료·취소

학번·이름: 2022134063 오유진

## 제출 설명

- 상태 소유자: _TaskPageState. 카드와 남은 수가 같은 완료 여부(_done)를 봐야 해서 둘을 모두 가진 화면이 기억한다. 남은 수는 저장하지 않고 _done에서 계산한다.
- AI에게 제공한 자료와 이유: 요청 B에서 lib/main.dart(실제 코드 확인), STATE_CONTEXT_MAP.md(상태와 영향 범위), CONTEXT_PACKET.md(목표·제약·AC)를 읽게 했다.
- AI 사용: Antigravity IDE에서는 수정 계획만 받았다. lib/main.dart 수정 코드는 채팅 AI Claude가 작성한 것을 붙여 넣고 flutter analyze와 에뮬레이터로 확인했다.
- 다음 수정에 다시 읽을 것: lib/main.dart, STATE_CONTEXT_MAP.md, CONTEXT_PACKET.md

## 증거가 확인한 AC (과제 문서 번호)

- AC1 초기값과 첫 화면: evidence/ac1-initial.png
- AC2 입력 한 번에 상태와 화면 변경: evidence/ac2-done.png
- AC3 역동작 원복: evidence/ac2-undone.png
- AC4 계산값 중복 저장 없음: lib/main.dart의 _remaining
- AC5 작업 맥락 일치: CONTEXT_PACKET.md
- AC6 두 요청 비교: PROMPT_COMPARISON.md
- AC7 같은 기능을 가리킴: 위 파일들과 evidence/analyze.txt

검사 결과: flutter analyze No issues found. 자동 테스트 없음.