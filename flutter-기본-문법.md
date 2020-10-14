Layout Edite
- flutter pub get 을 통해서 pubspec.yaml 에 있는 packge을 받아 프로젝트에 포함합니다.
- C#에 xaml 또는 HTML의 Layout 분할 방법과 비슷한 트리형태 구조입니다.
- 하지만 xaml과 html하고 다른 점은 부모 위젯의 크기에 영향을 받습니다.
- 위젯의 크기와 자녀 크기 https://flutter.dev/docs/development/ui/layout/constraints
- 위젯에서 child는 하나일 때, children은 복수개 일때 사용합니다.
- 애니메이션은 animation를 끝과 함께 distory를 해야 합니다. 메모리 leak이 발생할 수 있기 때문에.
-Dart에는 Isolates, 이벤트 루프 및 비동기 프로그래밍을 지원하는 단일 스레드 실행 모델이 있습니다. Isolate를 생성하지 않는 한 Dart 코드는 메인 UI 스레드에서 실행되며 이벤트 루프에 의해 구동됩니다. Flutter의 이벤트 루프는 Android의 기본 Looper, 즉 기본 스레드에 연결된 Looper와 동일합니다.
-이벤트 감지 방법으론 위젯 내부 함수로 처리 하는 방법이 있고, 이벤트 감지가 없는 위젯인 경우엔GestureDetector로 맵핑 한 후에 onTab()으로 호출 할 수 있습니다.