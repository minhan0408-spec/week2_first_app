10주차 PRD — 오늘 켠 게임·영상·책 몰입 체크 앱

1. 사용자 및 사용 상황
- 대상: 게임·영상·책 등 콘텐츠를 보다가 정작 오늘 끝내려던 과제나 목표를 미루기 쉬운 학생
- 사용 상황: 콘텐츠를 켜기 전이나 도중에 오늘 해야 할 목표를 정리하고 완료 여부를 확인할 때

2. 문제(사실 / 가정 / 확인 질문)
- 사실: 콘텐츠를 켜면 원래 끝내려던 목표를 미루게 되고, 오늘 끝낸 일과 남은 일을 한눈에 파악하기 어려움
- 가정: 오늘 끝낼 목표를 짧게 적어 두고 완료 체크와 남은 개수를 바로 보면 미루는 횟수가 줄어들 것
- 확인 질문: 어떤 순간에 콘텐츠를 켜면서 목표를 가장 자주 미루는지, 완료 체크만으로 충분한지

3. 핵심 가치
- 콘텐츠를 켜기 전·후에 오늘 끝낼 목표와 남은 목표 수를 바로 확인해 할 일을 미루지 않도록 돕는 것

4. 기능과 범위
- 핵심 행동: 목표 입력 및 추가, 완료 상태 전환, 남은 목표 수 확인
- 이번 구현(첫 화면): 예시 목표 표시(메모리 상태), 목표 입력·추가, 공백 입력 안내, 완료 전환 및 남은 목표 수 갱신, 빈 목록 안내
- 나중 구현: 기기 내 영구 저장, 카테고리 태그(게임/영상/책), 집중 통계
- 제외: 외부 계정·로그인, 서버 동기화, 플랫폼 자동 연동, 유료 API

5. 첫 화면 구성 및 데이터
- 표시 요소: 상단 제목, 남은 목표 수, 입력창과 추가 버튼, 목표 목록(체크 여부·상태 표시), 빈 상태 안내
- 데이터 구조: FocusGoalItem(id, title, isDone) 및 화면 상태(_items, _errorMessage)

6. 완료 기준(AC1~AC4) 및 확인·인계
- AC1(표시/추가): 앱 실행 시 기본 항목과 남은 목표 수가 보이고, 유효한 목표를 입력해 추가하면 목록과 남은 수가 갱신됨
- AC2(상태 전환): 항목을 누르거나 체크하면 해당 항목의 완료 상태가 바뀌고 남은 목표 수가 줄거나 늘어남
- AC3(경계 조건): 공백/빈 입력 시 안내 문구가 뜨고 목록 수는 유지되며, 항목이 없으면 빈 상태 안내가 표시됨
- 범위/인계: 첫 버전은 메모리 동작 기준이며, 실행 후 AC1~AC3 화면과 flutter analyze 결과 확인 및 커밋 진행
```[cite: 207, 208, 209, 210, 211, 212, 213, 214, 219, 224, 225]

---

### 2. 첫 화면 구현 코드 (`week10_main.dart`)

`lib/main.dart`에 복사해 넣으시면 됩니다[cite: 218, 223]. 마찬가지로 `material_ui` 관련 오류가 뜨면 첫 줄을 `import 'package:flutter/material.dart';`로 바꿔 주세요.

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
      home: FocusCheckFirstPage(),
    );
  }
}

class FocusGoalItem {
  const FocusGoalItem({
    required this.id,
    required this.title,
    required this.isDone,
  });

  final int id;
  final String title;
  final bool isDone;

  FocusGoalItem copyWith({
    int? id,
    String? title,
    bool? isDone,
  }) {
    return FocusGoalItem(
      id: id ?? this.id,
      title: title ?? this.title,
      isDone: isDone ?? this.isDone,
    );
  }
}

class FocusCheckFirstPage extends StatefulWidget {
  const FocusCheckFirstPage({super.key});

  @override
  State<FocusCheckFirstPage> createState() => _FocusCheckFirstPageState();
}

class _FocusCheckFirstPageState extends State<FocusCheckFirstPage> {
  final TextEditingController _controller = TextEditingController();
  final List<FocusGoalItem> _items = [
    const FocusGoalItem(
      id: 1,
      title: '게임·영상 켜기 전 오늘 목표 1개 끝내기',
      isDone: false,
    ),
    const FocusGoalItem(
      id: 2,
      title: '책 10쪽 읽고 몰입 체크하기',
      isDone: true,
    ),
  ];
  String? _errorMessage;
  int _nextId = 3;

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  void _addItem() {
    final trimmed = _controller.text.trim();
    if (trimmed.isEmpty) {
      setState(() {
        _errorMessage = '오늘 끝낼 목표를 입력해 주세요.';
      });
      return;
    }

    setState(() {
      _items.add(
        FocusGoalItem(
          id: _nextId,
          title: trimmed,
          isDone: false,
        ),
      );
      _nextId += 1;
      _errorMessage = null;
      _controller.clear();
    });
  }

  void _toggleItem(int index) {
    final current = _items[index];
    setState(() {
      _items[index] = current.copyWith(isDone: !current.isDone);
    });
  }

  int get _remainingCount => _items.where((item) => !item.isDone).length;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('오늘 몰입 체크 (첫 화면)'),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Text(
              '남은 목표: $_remainingCount개',
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 12),
            Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _controller,
                    decoration: InputDecoration(
                      labelText: '오늘 할 목표',
                      hintText: '예: 영상 보기 전 과제 1문제 풀기',
                      errorText: _errorMessage,
                      border: const OutlineInputBorder(),
                    ),
                    onSubmitted: (_) => _addItem(),
                  ),
                ),
                const SizedBox(width: 8),
                ElevatedButton(
                  onPressed: _addItem,
                  child: const Text('추가'),
                ),
              ],
            ),
            const SizedBox(height: 16),
            Expanded(
              child: _items.isEmpty
                  ? const Center(
                      child: Text('아직 등록한 목표가 없습니다. 오늘 끝낼 목표를 추가해 보세요.'),
                    )
                  : ListView.builder(
                      itemCount: _items.length,
                      itemBuilder: (context, index) {
                        final item = _items[index];
                        return Card(
                          margin: const EdgeInsets.only(bottom: 8),
                          child: ListTile(
                            leading: Checkbox(
                              value: item.isDone,
                              onChanged: (_) => _toggleItem(index),
                            ),
                            title: Text(
                              item.title,
                              style: TextStyle(
                                decoration: item.isDone
                                    ? TextDecoration.lineThrough
                                    : Text
