12주차 개인 프로젝트 메모 (중간발표 · 규칙 · 구현현황)

1. 12주차 중간발표(1~3쪽) 요약
- 주제: 게임·영상·책 등 콘텐츠를 켜기 전/중에 오늘 끝낼 목표와 남은 수를 체크하는 앱
- 문제: 콘텐츠를 켜면 원래 끝내려던 목표를 미루게 되고 남은 일을 한눈에 파악하기 어려움
- 핵심 가치: 오늘 끝낼 목표와 남은 개수를 바로 확인해 미루는 행동을 줄이는 것
- 15주차 목표: 목표 추가·공백 차단·완료 전환·남은 수 확인 흐름의 안정적 시연 및 검증 기록 완료

2. 정책·스킬·구현현황(GEMINI.md / SKILL.md / IMPLEMENTATION.md 기준)
- 정책 기준: 작업 전 PRD와 구현 현황 확인, 범위 밖 기능 임의 추가 금지, 미실행 검사를 통과로 기록하지 않기, 정적 분석 및 실제 실행 결과 기록
- 스킬 절차(prd-check): 대상 요구사항 및 인수 조건 확인 -> 코드·화면 대조 및 검사 실행 -> 미실행·실패 구분 -> IMPLEMENTATION.md 갱신
- 구현 현황(IMPLEMENTATION.md 초안)
  · R-01(목표 추가 및 목록 반영): 코드 반영, 실제 화면·입력 실행 및 flutter analyze 확인 필요
  · R-02(빈/공백 입력 차단): 공백 입력 시 추가 방지 및 안내 문구 로직 반영, 실제 실행 확인 필요
  · R-03(완료 상태 전환 및 남은 수 갱신): 완료/취소 토글 및 남은 수 계산 반영, 실제 실행 확인 필요
  · R-04(영구 저장): 이번 범위 미포함/보류(메모리 동작 기준)

3. 점검 및 다음 작업
- 터미널에서 dart format / flutter analyze 및 실제 화면 동작 확인
- 미실행 항목 구분 후 IMPLEMENTATION.md 갱신 및 의미 있는 commit 남기기
- 13주차에는 핵심 동작 테스트와 미확인 사례 보완 진행
```[cite: 256, 259, 261, 262, 265, 266, 273, 275, 279, 280]

---


```dart
import 'package:material_ui/material_ui.dart';

void main() {
  runApp(const FocusCheckApp());
}

class FocusCheckApp extends StatelessWidget {
  const FocusCheckApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: FocusCheckPage(),
    );
  }
}

class FocusGoal {
  const FocusGoal({
    required this.id,
    required this.title,
    required this.isCompleted,
  });

  final int id;
  final String title;
  final bool isCompleted;

  FocusGoal copyWith({
    int? id,
    String? title,
    bool? isCompleted,
  }) {
    return FocusGoal(
      id: id ?? this.id,
      title: title ?? this.title,
      isCompleted: isCompleted ?? this.isCompleted,
    );
  }
}

class FocusCheckPage extends StatefulWidget {
  const FocusCheckPage({super.key});

  @override
  State<FocusCheckPage> createState() => _FocusCheckPageState();
}

class _FocusCheckPageState extends State<FocusCheckPage> {
  final TextEditingController _titleController = TextEditingController();
  final List<FocusGoal> _goals = [];
  int _nextId = 1;
  String? _validationMessage;

  @override
  void dispose() {
    _titleController.dispose();
    super.dispose();
  }

  void _addGoal(String rawTitle) {
    final trimmedTitle = rawTitle.trim();
    if (trimmedTitle.isEmpty) {
      setState(() {
        _validationMessage = '목표를 입력해 주세요.';
      });
      return;
    }

    setState(() {
      _goals.add(
        FocusGoal(
          id: _nextId,
          title: trimmedTitle,
          isCompleted: false,
        ),
      );
      _nextId += 1;
      _validationMessage = null;
      _titleController.clear();
    });
  }

  void _toggleCompleted(int index) {
    if (index < 0 || index >= _goals.length) return;
    final currentGoal = _goals[index];
    setState(() {
      _goals[index] = currentGoal.copyWith(isCompleted: !currentGoal.isCompleted);
    });
  }

  int get _remainingGoalCount =>
      _goals.where((goal) => !goal.isCompleted).length;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('오늘 몰입 체크'),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Text(
              '남은 목표: $_remainingGoalCount개 (전체 ${_goals.length}개)',
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 12),
            Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _titleController,
                    decoration: InputDecoration(
                      labelText: '오늘 끝낼 목표',
                      hintText: '예: 영상 켜기 전 과제 1문제 풀기',
                      errorText: _validationMessage,
                      border: const OutlineInputBorder(),
                    ),
                    onSubmitted: _addGoal,
                  ),
                ),
                const SizedBox(width: 8),
                ElevatedButton(
                  onPressed: () => _addGoal(_titleController.text),
                  child: const Text('추가'),
                ),
              ],
            ),
            const SizedBox(height: 16),
            Expanded(
              child: _goals.isEmpty
                  ? const Center(
                      child: Text('아직 등록한 목표가 없습니다. 오늘 끝낼 목표를 추가해 보세요.'),
                    )
                  : ListView.builder(
                      itemCount: _goals.length,
                      itemBuilder: (context, index) {
                        final goal = _goals[index];
                        return Card(
                          margin: const EdgeInsets.only(bottom: 8),
                          child: ListTile(
                            leading: Checkbox(
                              value: goal.isCompleted,
                              onChanged: (_) => _toggleCompleted(index),
                            ),
                            title: Text(
                              goal.title,
                              style: TextStyle(
                                decoration: goal.isCompleted
                                    ? TextDecoration.lineThrough
                                    : TextDecoration.none,
                              ),
                            ),
                            subtitle: Text(goal.isCompleted ? '완료' : '남음'),
                            onTap: () => _toggleCompleted(index),
                          ),
                        );
                      },
                    ),
            ),
          ],
        ),
      ),
    );
  }
}
```[cite: 259, 267, 277]

