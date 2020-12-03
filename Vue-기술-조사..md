- Vue앱은 단일 DOM 요소에 연결되어 DOM 요소를 완전히 제어합니다.
- Dom의 구조에 Text, 속성, 데이터를 바인딩 할 수 있습니다.


- Vue 인스턴스 구조
  - el (htmlElement)
  - props (부모 컴포넌트로부터 받은 property들의 객체 또는 배열)
  - template 
  - data (객체로써 데이터(변수)를 지정)
  - methods (사용되는 메소드)
  - computed (계산된 속성, getter와 setter)
  - watch (Vue 인스턴스에서 데이터가 변경되는 시점에 호출)

- Vue앱에 컴포넌트(모듈)시스템은 중요한 개념입니다.
- Vue에서 => 함수를 지향합니다. 하지만 속성이나 콜백에서는 new Vue로 생성한 인스턴스에서 => method로 선언하면 안에 this변수는 Vue로 인식하고, function으로 method을 선언하게 되면 선언 된 함수 내부를 가르킵니다.
- Vue 인스턴스 라이플 사이클에 호출 되는 created, mounted, updated, destroyed등이 있습니다.
  - beforeCreate: Vue 인스턴스가 생성되기 전
  - created: vue 인스턴스가 생성된 후
  - beforeMount: Vue 인스턴스가 마운트되기 전
  - Mounted : Vue 인스턴스가 마운트된 후
  - beforeDestory: Vue 인스턴스가 파괴된기 전
  - Destory: Vue 인스턴스가 파괴된 후
  - beforeUpdate: Vue 인스턴스의 데이터가 변경되어 다시 렌더링하기 전
  - upDated: Vue 인스턴스의 데이터가 변경되어 다시 렌더링한 후
- 디렉티브는 v-접두사가 있는 특수 속성이고 렌더링 된 DOM에 특수한 반응형 동작을 합니다. 
- v-model 디렉티브는 입력과 앱 상태를 양방향으로 바인딩합니다.
- v-once는 데이터 변경 시 업데이트 되지 않는 일회성 보간을 수행합니다.
- v-html 을 이용해 실제 Html을 출력합니다. 사용하지 않으면 html을 일반 string으로 처리합니다.
- v-bind 을 이용해서 html 속성을 사용할 수 있습니다. boolean 형인 경우 null, undefined는 false로 처리합니다.
- 각 바인딩당 javascript 하나의 단일 표현식만 포함 할 수 있습니다. 또한 동적으로 'v-bind:[attribute]="url"' 형식으로 아규멘트(attribute) 사용이 가능합니다.
- 단 스페이스와 따옴표 같은 문자는 제외됩니다.
- v-on은 Vue 인스턴스에서 메소드를 호출하는 이벤트 리스너를 등록 할 수 있습니다.
- Vue에서 v-의 약어로써 'v-bind:href'는 ':href' 로 가능하며, 'v-on:click'은 '@click'으로 표현합니다.
- 컴포넌트는 미리 정의된 옵션을 가진 Vue 인스턴스 입니다.
- Vue 인스턴스가 생성 될때 data 객체에 있는 모든 속성이 Vue의 반응형 시스템에 추가됩니다. 하지만 인스턴스 생성 후 추가 된 속성은 반응형이 아닙니다.
- computed 속성은 계산해야 하는 목표데이터를 정의하는 방식(선언형 프로그래밍)입니다. getter와 setter을 정의합니다.
- computed는 종속 대상을 따라 저장(캐싱)되고 methede는 호출하거나 렌더링 되서 호출 할때마다 실행 됩니다.
- watch 속성은 감시할 데이터를 지정하고 그 데이터가 바뀌면 이런 함수를 실행하라는 방식(명령형 프로그래밍)입니다.
- v-bind는 class, style를 바인딩 할 수 있습니다.
  - class binding은 'v-bind:class="{ active: isActive}"'로 active 클래스의 포함 유무는 데이터 isActive의 boolean속성으로 결정 됩니다.(객체 구문)
  - 또한 배열 형태로써 데이터에 값과 바인딩 해서 렌더링 할 수 있습니다. 여기선 삼항연산자 또는 객체 구문도 사용 할 수 있습니다.(배열 구문)
  - 미리 정의한 구문(컴포넌트)로도 class binding을 할 수 있습니다.


  - css binding은 객체구문, 배열 구문 이용합니다.
  - 그리고 자동 접두사와 다중 값 제공이 있습니다.
  - 다중 값 제공으론 스타일 속성에 접두사가 있는 여러 값을 배열로 전달 하고 마지막 값만 렌더링 합니다.

- v-if을 하나 이상의 엘리먼트를 포함하려면 <template>로 묶어 v-if를 사용가능합니다.
- v-else-if, v-else도 사용 가능합니다.
- v-if,v-else에서 다른 조건에 같은 두 엘리먼트에 키값을 지정하여 사용하면 재사용을 하지 않습니다.
- v-for은 "item in items"로 선언하며 "(item, index) in items"로 0부터 시작하는 인덱스 옵션도 지원합니다. (in 대신 of로 대체 할 수 있습니다)
- 객체의 속성도 v-for 할 수 있습니다. "(value, name, index) in object"로  세개의 인자 중 처음은 값을, 두번째는 name을, 세번째는 index를 받아옵니다.
- 배열을 대체하는 방법 중 filter(), concat(), slice()은 새로운 배열로 반환합니다. 다른 메소드는 기존 배열을 변경 합니다.
- 반응형 시스템인 Vue에서 인덱스로 배열 항목을 직접 설정, 배열의 길이를 수정하는 경우 변경 사항을 감지 할 수 없습니다.
- 인덱스로 배열을 직접 설정할때는 Vue.set(vm.items, indexOfItem, newValue), .splice(indexOfItem, 1, newValue)을 이용합니다.
- 배열의 길이를 수정 할때는 .splice(newLength)을 이용합니다.