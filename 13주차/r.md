[13주차 교재 읽기와 적용 과제 - 오늘 켠 게임·영상·책 몰입 체크 앱]

1. 책에서 확인 (16.2~16.3절 / AAA)
- 테스트 범위 비교: 단위 테스트는 함수나 계산·판단 규칙을, 위젯 테스트는 개별 화면 요소 표시와 입력·버튼 조작에 따른 화면 반응을, 통합 테스트는 여러 화면이나 구성 요소가 이어지는 흐름을 확인한다.
- AAA 순서(16.3.1절): 준비(Arrange)에서 초기 상태·데이터를 만들고, 실행(Act)에서 입력이나 버튼 탭 등 행동을 수행한 뒤, 검증(Assert)에서 기대한 값·상태·화면 변화를 비교해 확인한다.

2. 내 앱의 사례
- PRD 문장: 공백만 입력하면 목표를 추가하지 않고 안내 문구를 표시하며, 완료 전환 시 남은 목표 수가 갱신된다.
- 시작 상태: 목표 목록이 비어 있고 남은 목표 수가 0인 상태.
- 실행 방법: test\widget_test.dart에 단위 테스트 2건과 위젯 테스트 2건을 작성한 뒤, C:\Users\minhan\Projects\week2_first_app 경로에서 flutter test 및 flutter analyze를 실행해 확인한다.

3. 실행 근거
- 기대 결과: 단위 테스트와 위젯 테스트(공백 입력 안내 문구 노출 및 목표 미추가, 목표 추가 후 완료 전환 시 남은 목표 수 갱신)가 모두 통과하고, 정적 분석에서도 치명적 오류가 없어야 한다.
- 실제 결과: C:\Users\minhan\Projects\week2_first_app 경로에서 notepad test\widget_test.dart로 파일 생성 후 flutter test를 실행한 결과, 총 4개 테스트(+0 ~ +4: All tests passed!)가 모두 통과했다. 이어서 실행한 flutter analyze에서는 오류(error) 없이 info 레벨 권고 메시지(package:flutter/material.dart 대체 사용 안내 및 lib\main.dart의 flutter_test 의존성 관련 안내)가 출력되었다.
- 판정: 통과
- 근거 자료: flutter test(All tests passed!) 및 flutter analyze 출력이 포함된 터미널 캡처 이미지, test\widget_test.dart 테스트 코드 파일(초반 test 폴더 미존재로 발생한 'Test directory "test" not found.' 오류는 mkdir test 및 파일 생성으로 해결).

4. 확인 기준
- 검사 방식 선택 이유: 남은 목표 수 계산 규칙만 검증할 때는 단위 테스트가 맞고, 공백 입력 안내 문구 표시와 목표 추가·완료 전환에 따른 화면 갱신 여부를 볼 때는 위젯 테스트가 직접적이다.
- 스킬 경로: .agents/skills/check-my-feature/SKILL.md
