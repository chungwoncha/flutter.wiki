- var 키워드를 주로 사용 했으나 let을 지원하기 시작했습니다. var는 함수단위의 스코프며, 중복 선언이 가능합니다. let은 블록 단위 스코프며, 중복 선언이 불가능합니다.

- Default Parameter를 이용하여 기본 값을 선언 할 수 있으며, Rest Parameter을 이용하여 여러개의 파라미터 값을 배열로 받을 수 있습니다.

ex) function foodReport(name, age, ...favoriteFoods)      foodReport("cha","34","고기", "짜장면", "족발");

- 구조분해 할당 : 배열, 객체의 값들을 추출하여 여러 변수에 할당 할 수 있습니다.

- Destructuring Assignment (비구조화 할당) 배열이나 객체의 속성을 해체하여 그 값을 개별 변수에 담을 수 있게 하는 JavaScript 표현식입니다.

ex) const[cat, dog. tiger = "TIGER"] = ["CAT", "DOG"]; or const [cat, ...restAnimalList] = ["CAT", "DOG","TIGER"]; //restAnimalList = [DOG,TIGER]

- 또한 Default 값을 지정 할 수 있고, 객체에서 같은 식으로 동작합니다.

ex) const{cat, dog, tiger = "TIGER"} = {cat:"CAT", dog:"DOG"}; or const {cat, ...restAnimalList} = {"CAT", "DOG","TIGER"}; //restAnimalList = [DOG,TIGER]
const animals = { cat: "CAT", dog: "DOG", tiger: "TIGER"};