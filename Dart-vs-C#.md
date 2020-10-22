변수
- type 'num'이 존재합니다. int과 double형을 포함하는 타입입니다.
- type 'var'이 존재합니다. type을 명시하지 않고 초기화 값에 따라 알아서 정해줍니다.
- type 'bool' 역시 객체이기 때문에 null 값을 가질 수 있습니다.
- type 'int'는 크기의 범위가 없기 때문에 overhead의 걱정이 없습니다.
- int와 double은 서로 참조 할 수 없습니다.
- type 'dynamic'은 Type을 명시하지 않고 Type이 변경이 가능합니다.
- 'runes'는 string을 unicode로 표현합니다.
- 'collection if'와 'conllection for', 'spread operator', 'null-aware spread operator'가 존재 합니다.
- 'spread operator' var list = [1,2]; var list2 = [ 3, ...list]; list2.length = 3
- 'null-aware spread operator' var list; var list2 = [3, ...?list]; list2.length = 1
- raw String 을 사용 하려면 r을 사용 합니다. r'cha chung \n won'
- 문자열 포맷은 '$변수'로 지정되고 함수 호출 값을 넣을 땐 '${함수()}로 표현 합니다.
- List는 array와 같습니다.
- Set은 순서가 없고 중복이 없는 collection 입니다.
- Dart에는 array, List, Map이 존재 합니다. Map에 Key 값은 int로 선언하여도 항상 String으로 변경 되어 처리됩니다.
- Map에서 ifAbsent는 변경하고자 하는 키가 없을 떄 해당 키와 값을 추가 하는 명령어입니다.

상수
- 'collection if' var list = [ 'home', 'Furniture', if (promoActive) 'outlet'];
- 'collection for' var list = [ 1, 2, 3]; var listString = [ #0', for (var i in list) '#i']; listString.length = 4;
- const, final은 var 타입과 같이 사용하지 못합니다.
- const type은 컴파일 타임 상수로써 상수값이 적용됩니다.
- final type은 처음 사용되는 시점에 1번만 초기화 되는 상수입니다.

연산자 
- '~/' 몫을 구합니다. 
- 'a?.b = 4' a가 null이 아니라면 a.b = 4가 됩니다.
- 'a??new a' a가 null이라면 new a를, a != null 이면 a를 return 합니다.
- class 끼리 +, -가 가능합니다.

함수
- positional 파라미터와 Named 파라미터를 사용합니다.
- positional 파라미터 방식으론 '[' 대괄호로 지정하며 default 값은 null입니다.
- Named 파라미터 방식으론 '{' 중괄호로 지정하며 default 값을 ':' 지정 할 수 있습니다.
- '_'로 시작하는 함수는 library에서 비공개가 됩니다. private와 같습니다.
- 'try ~ catch'에서 catch Exception 에 타입을 on Exception으로 합니다.
- if(1) or if(name) 은 사용 할 수 없습니다. if (1 == true) 로 사용해야합니다.
- for(var x in collection)...으로 사용 가능합니다.
- foreach는 collection.foreach((x) => {....}) 으로 사용합니다.
- swith에서 C#,Java와 같이 상수, 정수, 문자열이 사용 가능합니다.
- C#에서는 delegate를 선언해서 함수 포인트를 이용하였으나, dart에선 Typedef를 사용합니다.
- 정의 하는 파라메터의 default 값은 '='으로 선언합니다.
- positional 호출 파라메터의 default 값은 ':'으로 선언합니다.
- assert 는 거짓이면 Error를 발생합니다. 다만 Debug 모드에서만 동작합니다.


Lexical closures
- 변수에 함수를 넣어 실행하는 방법입니다.

Cascade notation (..)
- 객체 반복 호출을 간단하게 도와줍니다.
- object() ..text='txt' ..add.('import') ..onClick.listen((e) => window.alert('confirmed'));

Restricting the parameterized type
- List, set, map에서 type 정의를 extends 롤 정의 할 수 있습니다. ex) class Foo<T extends SomeBaseClass> ...

Generics 
- 유형변수를 E,T, S, K, V로 정의 할 수 있습니다.
- 함수에 Return 값으로 정의 할 수 있습니다.
- List, set, map 에서 정의 할 수 있습니다.
- local 변수에서 정의 할 수 있습니다.

library
- import library as 'name'; 을 통해 library에 이름을 정의 할 수 있습니다.
- import library show 'method'; 은 library에서 method만 호출 할 수 있습니다.
- import library hide 'method'; 은 library에서 method만 제외하고 사용 할 수 있습니다.

asynchronus
- await 와 asyn 으로 비동기 메소드를 만듭니다.
- Future method asyn() => await method2; 리턴 값으로는 Future 객체로 반환 합니다.

isolate
- 싱글 스레드를 가지고 있고 이벤트 루프를 통해 작업을 처리 합니다.
- https://brunch.co.kr/@mystoryg/131
- isolate 를 생성하게 되면 각각 메모리를 가진 스레드가 생성되어 공유가 되지 않습니다.
- isolate는 .spawn(메소드, 파라메터)로 생성 가능합니다. 생성 후 바로 이벤트 큐에 들어갑니다.
- isolate에서 메세지를 주고 받기 위해선 ReceivePort를 사용합니다.
- 메세지를 보낼 땐 SendPort의 send를 이용하고 수신 할 때는 ReceivePort의 listen을 이용합니다.

Future
- 어떠한 A 작업 결과를 나중에 받기로 하고 다음 B 작업을 진행한 후 A 작업이 완료되면 결과를 받는 비동기 처리 입니다.
- 작업이 완료되면 변수.then()으로 호출이 됩니다.
- 함수 async { await 메소드;} 로 비동기화 함수를 만들 수 있습니다.

Stream
- Future 는 하나의 데이터를 받는 이미지 파일 보여주기가 어울리고, Stream은 연속된 데이터를 받는 동영상을 보여주기가 어울립니다.
- Stream.periodic()은 특정 주기로 반복적으로 이벤트를 발생시키는 Stream 입니다.
- Stream에 이벤트를 직접 지정하고 싶다면 StreamController 생성 후 add() 를 사용하면 됩니다.
- 두개 이상의 listen를 생성하려면 broadcast를 사용합니다.
- 재귀함수를 생성할때 return 대신 yield를 사용하고 메소드 뒤엔 async* 붙여서 생성합니다.



C#
- 모든 클래스는 object를 상속 받고 기본이 되는 class 입니다.
- 출력시 데이터 순서를 지정하여서 출력합니다.
- get,set 은 =로 처리 할 수 있습니다.
- 상속 명령어는 : 으로 합니다.
- sealed class A는 상속되지 않도록 처리 합니다.
- 상속에서 자식 클래스에서 부모 클래스 생성자를 선언 및 파라메터를 전달 할땐 : base(a,b)로 호출 합니다.