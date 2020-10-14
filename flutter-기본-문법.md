Layout Edite
- C#에 xaml 또는 HTML의 Layout 분할 방법과 비슷한 트리형태 구조입니다.
- 하지만 xaml과 html하고 다른 점은 부모 위젯의 크기에 영향을 받습니다.
- 위젯의 크기와 자녀 크기 https://flutter.dev/docs/development/ui/layout/constraints
- 애니메이션은 animation를 끝과 함께 distory를 해야 합니다. 메모리 leak이 발생할 수 있기 때문에.