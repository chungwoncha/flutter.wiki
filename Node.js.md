- Node.js는 이벤트 기반의 플랫폼입니다. libuv라는 추상화된 lib이 이벤트루프를 제공합니다.
- 런타임 환경은 chrome V8엔진을 제공합니다.
- Javascript ES6 에서 import를 지원하지만 아직 Node.js에서는 지원하지 않습니다. 확장자를 mjs로 변경 후 사용 가능합니다.
- 웹서버의 기본 포트는 80입니다.
- http(Protocol)://opentutorials.org(host):3000(port)/main(path)?id=HTML&page=12(Query string)
- let query = url.parse(_url, true).query을 이용하여 query string 을 추출 가능하며 Object 형태로 나옵니다.
- null은 undefind 입니다!
- 기본적으로 node.js에선 비동기로 사용됩니다.
- NPM이란 Node Packged Manager입니다. 자신이 필요한 라이브러리와 패키지를 검색해서 설치하고 사용 가능합니다.
- node process manager는 node.js로 생성된 프로그램을 실행 상태를 유지시켜주며 변경사항이 있을 경우 자동으로 재시작 합니다. 
- 예제에서는 pm2를 이용하였습니다.
- http Head에서 404(에러) 301(주소가 변경) 200(성공) 302(리다이렉트)
- node.js는 이벤트루프 안에 단일 쓰레드 모델을 사용합니다.
- npm에서 일부 패키지를 설치 할 떄 python을 요구 하므로 호환성을 맞추기 위하여 파이썬 런타임도 설치해야합니다.
- let enevnetEmitter = event.Event.EventEmitter()을 통해 이벤트 핸들러를 생성하고 evnetEmitter.emit('connection') 이벤트를 발생, eventEmitter.on('connect', connectHandler);를 통해 이벤트를 받습니다.


- Libuv는 OS커널의 비동기 API를 사용하여 처리하지만, 파일읽기, DNS Lookup 등 OS커널이 비동기 API를 지원하지는 않는 작업들을 수행하기 위해 4개의 스레드를 스레드 풀에 할당하여 놓습니다. 환경 변수 설정 으로 늘릴 수 있습니다.(uv_threadpool 최대 128까지)
- Node.js에 이벤트 루프는 6개의 phase로 구분 되어있습니다. 각각의 페이즈엔 큐가 있습니다.
- timer, pending callbacks, idle/prepare, poll, check, close callbacks로 이루워져 있습니다.
- timers 에서는 setTimeout(), setInterval()로 스케줄링한 콜백을 실행합니다. min-heap 자료구조로 구성되어있습니다.
- pending callback 에서는 다음 루프 반복으로 연기된 I/O콜백들을 실행합니다.(TCP 오류 같은 시스템 작업의 콜백을 실행)
- idle/prepare는 내부용으로만 사용합니다.
- poll 은 새로운 I/O 이벤트를 가져옵니다. 큐에 있는 이벤트를 처리합니다. 약간의 대기도 합니다.
- check 에선 SetImmediate() 콜백은 여기서 실행 됩니다.
- close callbacks 에선 일부 close, destory 콜백들을 실행 합니다. ex) socket.on('close', ...)

- setImmediate()는 이어진 순회나 이벤트 루프의 'tick'에서 실행됩니다.
- process.nextTick()은 같은 단계에서 바로 실행됩니다.
- nextTick큐와 microTask규는 Node.js에 포함 된 기술 입니다. 가장 높은 우선 순위를 가지고 있습니다.
- microTask큐는 promise 큐입니다.



- express.js 프레임워크, react.js 프레임워크 등이 있습니다.
- app = express()를 생성 후 app.get으로 router을 생성 후 처리합니다.

- EJS 엔진이란 웹 페이지를 표시하는 기본적인 템플릿 엔진입니다.
  - <%= 값 %> 작성한 값을 표현하고 HTML 태그등이 이스케이프 처리 됩니다.
  - <%- 값 %> 작성한 값을 표현하고 HTML 태그는 이스케이프 처리되지 않습니다.
  - <% 스크립트 %> 스크립트를 작성하고 렌더링 할 때 실행 합니다. <script>태그는 클라이언트에 보내져서 실행되지만, <% 태그는 서버 Node.js에서 실행되어 결과가 클라이언트로 보내집니다.

- Node.js와 궁합이 잘 맞는 DB는 MongoDB입니다.
- PostMan 이란 HTTP 패킷을 요청하고 분석 할 수 있는 툴입니다.

- <a href="https://tk-one.github.io/2019/02/07/nodejs-event-loop/">이벤트 루프 참조 문헌1</a>
- <a href="https://nodejs.org/ko/docs/guides/event-loop-timers-and-nexttick/">이벤트 루프 참조 문헌2</a>
- <a href="https://evan-moon.github.io/2019/08/01/nodejs-event-loop-workflow/">이벤트 루프 참조 문헌3</a>