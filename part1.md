part1.a. introduction to React


****the important topic - React-library****

node.js 설치하고 cmd 터미널에서 node -v해서 잘 설치가 됐는지 확인하고 npx creat-react-app part1 만들고 cd part1으로 가서 npm start했다. 


이 강의를 통해 간단한 react application 만들거다.

****npm****(소프트웨어): Node.js 패키지 관리자. (Node.JS Package Manager) by wikipedia. :: 

참고 강의 : https://opentutorials.org/module/4044/24594


터미널 명령어 >> 내 컴에서는 command 명령어 $ 가 > 다!  // cd XXX : xxx로 디렉토리 변경  //  npm start : 코드 저장 후 실행해보려면 터미널에서 npm start  // 파일 지우기는 그냥 탐색기에서 하자.


이 강의만 해서는 react 다 알기 어려우니까 따로 더 공부해야한다. part1,2,3 까지는 다 이해안하고 넘어가도 된다. 이해 안 가도 쭉 다 읽어라. 그래야 내가 뭘 공부해야 할지 안다.  part1을 한달 공부하기로 했다면 abcd를 우선 일주일 안에 다 읽어라.

****ReactDOM.render(<APP/>......**** : 이 명령어가 실제로 페이지를 만드는 것. 이 함수가 rendering한다. 컴포넌트는 자바스크립트 함수다. react에서 {}안에 변수가 들어간다.


****JSX**** : 자바스크립트를 HTML 비슷하게 만든 표기법이 JSX.디자이너들도 같이 볼 수 있도록 보기 좋고 간결하다. 컴파일은 Babel이 한다. xml 형태이고 규칙을 xml을 따르기 때문에 자바코드랑 좀 다르다. 그 예로<br />


****Multiple component**** : 콤포넌트를 두개 쓰는 법. 1.const / 2.consst APP ....예로 greetings / <Hello />


****Props프롭스**** : 함수도 일종의 컴포넌트(부품)이다. 함수는 특정 동작을 수행하는 일정코드을 칭하는데... 언어마다 함수가 의미하는 것이 좀 다르다. 클레스, 함수, 콤포넌트, 메서트, 루틴...프롭스는 컴포넌트에 데이터를 넘기는 것 / {}안에 것은 evaluation된다. 프롭스 형식을 만들어 놓고 안에 인자가 몇개든 다양하게 쓸 수 있는 것이 장점. 함수형태를 만들어 놓고 안에 다양하게 넣는것.


참고 강의 :  https://ko.reactjs.org/docs/components-and-props.html


****soem notes**** : 항상 콘솔을 열어놓고 에러가 나면 콘솔보고 해결해라. react는 콘솔 로고를 쓰기 때문에 에러나면 볼 수 있다. 


****블라우져에서 일정 위치 코드를 알고 싶으면 그 부분에서 오른쪽 마루스 눌러서 검사 하면 콘솔에서 딱 그 위치에 코드를 보여준다.****


****콤포넌트는 항상 대문자**** : footer라는 컴포넌트를 쓰는 것. 하나의 root element최상위 엘레먼트)를 가져야 한다. 

****react**** 는 자바스크립트의 프레임웍 ****JQuery**** 는 자바스크립트의 라이브러리

****JSX에서 자바스크립트 넣으려면 {}안에 쓴다****
{}는 evaluation