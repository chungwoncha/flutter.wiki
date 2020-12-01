- Node.js을 이용해 컴퓨터를 컨트롤 합니다.
- Node.js는 이벤트 기반의 플랫폼입니다. libuv(이벤트루프)을 제공합니다.
- 런타임 환경은 chrome V8엔진을 제공합니다.
- Javascript ES6 에서 import를 지원하지만 아직 Node.js에서는 지원하지 않습니다. 확장자를 mjs로 변경 후 사용 가능합니다.
- 웹서버의 기본 포트는 80입니다.
- http(Protocol)://opentutorials.org(host):3000(port)/main(path)?id=HTML&page=12(Query string)
- let query = url.parse(_url, true).query을 이용하여 query string 을 추출 가능하며 Object 형태로 나옵니다.
- null은 undefind 입니다!
- 기본적으로 node.js에선 비동기로 사용됩니다.
- NPM이란 node process manager로써 node.js로 생성된 프로그램을 실행 상태를 유지시켜주며 변경사항이 있을 경우 자동으로 재시작 합니다.
- 예제에서는 pm2를 이용하였습니다.
- http Head에서 404(에러) 301(주소가 변경) 200(성공) 302(리다이렉트)
- node.js는 이벤트루프와 단일 쓰레드 모델을 사용합니다.
- npm에서 일부 패키지를 설치 할 떄 python을 요구 하므로 호환성을 맞추기 위하여 파이썬 런타임도 설치해야합니다.
- let enevnetEmitter = event.Event.EventEmitter()을 통해 이벤트 핸들러를 생성하고 evnetEmitter.emit('connection') 이벤트를 발생, eventEmitter.on('connect', connectHandler);를 통해 이벤트를 받습니다.
- express 프레임워크, react.js 프레임워크 등이 있습니다.
- app = express()를 생성 후 app.get으로 router을 생성 후 처리합니다.

- EJS 엔진이란 웹 페이지를 표시하는 기본적인 템플릿 엔진입니다.
  - <%= 값 %> 작성한 값을 표현하고 HTML 태그등이 이스케이프 처리 됩니다.
  - <%- 값 %> 작성한 값을 표현하고 HTML 태그는 이스케이프 처리되지 않습니다.
  - <% 스크립트 %> 스크립트를 작성하고 렌더링 할 때 실행 합니다. <script>태그는 클라이언트에 보내져서 실행되지만, <% 태그는 서버 Node.js에서 실행되어 결과가 클라이언트로 보내집니다.

- Node.js와 궁합이 잘 맞는 DB는 MongoDB입니다.


- PostMan 이란 HTTP 패킷을 요청하고 분석 할 수 있는 툴입니다.