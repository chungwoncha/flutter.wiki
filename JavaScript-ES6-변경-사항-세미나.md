<a href ="https://itstory.tk/entry/JavaScript-ES6-%EB%AC%B8%EB%B2%95-%EC%A0%95%EB%A6%AC#arrows"> <h2>참고 자료</h2> </a>

- var 키워드를 주로 사용 했으나 let을 지원하기 시작했습니다. var는 함수단위의 스코프며, 중복 선언이 가능합니다. let은 블록 단위 스코프며, 중복 선언이 불가능합니다.

- Default Parameter를 이용하여 기본 값을 선언 할 수 있으며, Rest Parameter을 이용하여 여러개의 파라미터 값을 배열로 받을 수 있습니다.

ex) function foodReport(name, age, ...favoriteFoods)      foodReport("cha","34","고기", "짜장면", "족발");

- 구조분해 할당 : 배열, 객체의 값들을 추출하여 여러 변수에 할당 할 수 있습니다.

- Destructuring Assignment (비구조화 할당) 배열이나 객체의 속성을 해체하여 그 값을 개별 변수에 담을 수 있게 하는 JavaScript 표현식입니다.

ex) const[cat, dog. tiger = "TIGER"] = ["CAT", "DOG"]; or const [cat, ...restAnimalList] = ["CAT", "DOG","TIGER"]; //restAnimalList = [DOG,TIGER]

- 또한 Default 값을 지정 할 수 있고, 객체에서 같은 식으로 동작합니다.

ex) const{cat, dog, tiger = "TIGER"} = {cat:"CAT", dog:"DOG"}; or const {cat, ...restAnimalList} = {"CAT", "DOG","TIGER"}; //restAnimalList = [DOG,TIGER]
const animals = { cat: "CAT", dog: "DOG", tiger: "TIGER"};

- arrows Function(화살표 함수)로 함수 선언 방식이 간결해졌습니다. let plus = (a,b) => {return a+b}

- this의 사용도 변경되었습니다. 객체 안에서 선언된 함수의 this는 해당 객체가 아닌 window를 바라보고 있었지만(innerInfo.call(this)로 가능했지만) Es6에선 자신을 둘러싸는 것을 바라봅니다.

- 템플릿 문자열을 사용함으로 `와 ${}를 통해 한줄로 표현 가능하며 줄바꿈도 표현한 그대로 가능합니다.

- class란 개념이 생겼습니다.

- for .. of 가 생기고 사용을 권장합니다. 배열의 내용을 출력할 수 있고 내부에서 break문도 사용 가능합니다.

- Set(중복x), Map (키-값 쌍의 집합체)을 지원합니다. arguments라는 함수 호출시 입력한 인자들을 저장하고 있고 배열과 흡사하지만 배열이 아닙니다. from으로 배열로 변경 할 수 있습니다.

- Rest Parameter(...)를 통해 함수의 인자를 배열로 받을 수 있습니다.

- Trailing Commas을 통해 배열 마지막에 , 붙여둬서 나중에 데이터를 추가 할 수 있습니다.

- Enhanced Object Literals 프로토타입 설정, foo: foo 선언을 위한 단축 표기법, 메서드 정의, super 클래스 호출 및 동적속성명을 지원합니다.

- Generator을 지원합니다 function* yield을 이용합니다.

- Unicode를 지원하기 위하여 정규표현식에 u모드가 추가 되었습니다.

- modules import와 export를 지원합니다.

- Weakmap, WeakSet을 지원합니다. weakmap은 키 값을 객체로 지정해야 하며, 참조하고 있는 값이 null이라면 메모리에서 삭제가 됩니다.

- Proxy를 지원합니다. 프로퍼티 읽기(Get), 쓰기(set) 같은 객체에 가해지는 작업을 중간에서 가로채는 객체입니다. <a href="https://ko.javascript.info/proxy">부가설명</a>

- Symbols은 새로운 원시타입으로 이름 충돌의 위험 없이 속성의 키로 사용할 수 있습니다.

- subclassable built-ins(상속) 개념이 추가 되었습니다.

- Promise는 비동기 프로그래밍을 위한 라이브러리를 지원합니다. 

- Tail calls로써 재귀 알고리즘에 매우 큰 입력 값에도 안전하게 하였습니다. 안정성이 보안되었습니다.

- Reflect는 Proxy와 같은 기능을 하지만 함수 객체가 아니므로 생성자(new 연산자)로 생성할 수 없습니다.