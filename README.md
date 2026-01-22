# 1ytybp

아래는 [refena 패키지](https://github.com/refena/refena/tree/main/refena)를 사용하는 방법과 Supabase를 함께 사용하는 예시를 정리한 가이드입니다. Flutter/Dart 환경을 기준으로 작성했습니다.

## 1) refena 기본 개념 요약

refena는 **상태 관리와 의존성 관리**를 위한 Flutter/Dart 라이브러리입니다. 핵심은 다음과 같습니다.

- **RefenaContainer**: 의존성과 상태를 보관하는 컨테이너입니다.
- **Provider**: 상태/서비스를 노출하는 단위입니다.
- **Ref**: Provider 내부에서 다른 Provider를 읽거나 상태를 업데이트할 때 사용하는 핸들입니다.
- **RefenaScope**: Flutter 위젯 트리에서 RefenaContainer를 주입하는 위젯입니다.

## 2) 설치

`pubspec.yaml`에 refena를 추가합니다.

```yaml
dependencies:
  flutter:
    sdk: flutter
  refena: ^x.y.z
```

> 실제 버전은 pub.dev의 최신 버전을 확인하세요.

## 3) 기본 사용 예시

### 3-1. 상태 Provider 생성

```dart
import 'package:refena/refena.dart';

final counterProvider = StateProvider<int>((ref) => 0);
```

### 3-2. 상태 읽기/업데이트

```dart
class CounterNotifier extends Notifier<int> {
  @override
  int init() => 0;

  void increment() => state++;
}

final counterNotifierProvider =
    NotifierProvider<CounterNotifier, int>(() => CounterNotifier());
```

### 3-3. Flutter 위젯에서 사용

```dart
class CounterPage extends StatelessWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context) {
    return RefenaScope(
      child: Builder(
        builder: (context) {
          final ref = RefenaScope.of(context);
          final count = ref.watch(counterNotifierProvider);

          return Column(
            children: [
              Text('count: $count'),
              ElevatedButton(
                onPressed: () =>
                    ref.read(counterNotifierProvider.notifier).increment(),
                child: const Text('increment'),
              ),
            ],
          );
        },
      ),
    );
  }
}
```

## 4) Supabase 연동 개요

Supabase를 사용할 때는 **Supabase 클라이언트를 Provider로 등록**하고, 데이터 조회/변경 로직을 Notifier/StateProvider에서 관리하는 방식이 일반적입니다.

### 4-1. Supabase 클라이언트 준비

```yaml
dependencies:
  supabase_flutter: ^x.y.z
```

```dart
import 'package:supabase_flutter/supabase_flutter.dart';

Future<void> initializeSupabase() async {
  await Supabase.initialize(
    url: 'https://YOUR_PROJECT.supabase.co',
    anonKey: 'YOUR_ANON_KEY',
  );
}
```

### 4-2. Supabase 클라이언트 Provider

```dart
import 'package:refena/refena.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

final supabaseClientProvider = Provider<SupabaseClient>(
  (ref) => Supabase.instance.client,
);
```

### 4-3. 데이터 읽기 Notifier 예시

```dart
class TodosNotifier extends Notifier<AsyncValue<List<Map<String, dynamic>>>> {
  @override
  AsyncValue<List<Map<String, dynamic>>> init() => const AsyncValue.loading();

  Future<void> fetchTodos() async {
    final client = ref.read(supabaseClientProvider);

    try {
      final response = await client.from('todos').select();
      state = AsyncValue.data(List<Map<String, dynamic>>.from(response));
    } catch (error, stackTrace) {
      state = AsyncValue.error(error, stackTrace);
    }
  }
}

final todosProvider =
    NotifierProvider<TodosNotifier, AsyncValue<List<Map<String, dynamic>>>>(
  () => TodosNotifier(),
);
```

### 4-4. 위젯에서 데이터 표시

```dart
class TodosPage extends StatelessWidget {
  const TodosPage({super.key});

  @override
  Widget build(BuildContext context) {
    return RefenaScope(
      child: Builder(
        builder: (context) {
          final ref = RefenaScope.of(context);
          final todos = ref.watch(todosProvider);

          return todos.when(
            data: (items) => ListView(
              children: [
                for (final item in items)
                  ListTile(title: Text(item['title']?.toString() ?? '')),
              ],
            ),
            loading: () => const Center(child: CircularProgressIndicator()),
            error: (error, _) => Text('Error: $error'),
          );
        },
      ),
    );
  }
}
```

## 5) 추천 구조 및 팁

- **앱 초기화**에서 Supabase와 RefenaContainer를 준비합니다.
- **데이터 접근 로직**은 Notifier나 Provider로 캡슐화해 UI와 분리합니다.
- **AsyncValue**를 활용해 로딩/에러/데이터 상태를 깔끔하게 표현합니다.
- **Supabase Realtime**을 쓴다면, 스트림을 제공하는 Provider(예: StreamProvider)를 정의해 위젯에서 구독하도록 구성합니다.

## 6) 참고 링크

- refena 공식 저장소: https://github.com/refena/refena/tree/main/refena
- Supabase Flutter: https://supabase.com/docs/guides/getting-started/quickstarts/flutter
