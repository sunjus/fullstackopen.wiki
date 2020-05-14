part1.a. introduction to React


****the important topic - React-library****

node.js 설치하고 cmd 터미널에서 node -v해서 잘 설치가 됐는지 확인하고 npx creat-react-app part1 만들고 cd part1으로 가서 npm start했다. 


이 강의를 통해 간단한 react application 만들거다.

****npm****(소프트웨어): Node.js 패키지 관리자. (Node.JS Package Manager) by wikipedia. :: 

참고 강의 : https://opentutorials.org/module/4044/24594


터미널 명령어 >> 내 컴에서는 command 명령어 $ 가 > 다!  // cd XXX : xxx로 디렉토리 변경  //  npm start : 코드 저장 후 실행해보려면 터미널에서 npm start  // 파일 지우기는 그냥 탐색기에서 하자.


이 강의만 해서는 react 다 알기 어려우니까 따로 더 공부해야한다. part1,2,3 까지는 다 이해안하고 넘어가도 된다. 이해 안 가도 쭉 다 읽어라. 그래야 내가 뭘 공부해야 할지 안다.  part1을 한달 공부하기로 했다면 abcd를 우선 일주일 안에 다 읽어라.

****ReactDOM.render(<APP/>......**** : 이 명령어가 실제로 페이지를 만드는 것. 이 함수가 rendering한다. 컴포넌트는 자바스크립트 함수다. react에서 {}안에 변수가 들어간다. 리액트에서 렌더링이란, 데이터를 html로 변환해서 렌더러에게 전달하는 일관작업을 일컫는다.렌더는 데이터를 html로 입력받아 해석해서 모니터에 출력해주는 것.


****JSX**** : 자바스크립트를 HTML 비슷하게 만든 표기법이 JSX.디자이너들도 같이 볼 수 있도록 보기 좋고 간결하다. 컴파일은 Babel이 한다. xml 형태이고 규칙을 xml을 따르기 때문에 자바코드랑 좀 다르다. 그 예로<br/>


****Multiple component**** : 콤포넌트를 두개 쓰는 법. 1.const / 2.consst APP ....예로 greetings / <Hello /> 컴포넌트를 통해 UI를 재사용가능한 개별적인 여러개의 조각으로 나누고, 각 조각을 개별적으로 살펴볼 수 있다. 컴포넌트는 자바스크립트 함수와 비슷하다. props라고 하는 임의의 입력을 받은 후, 화면에 어떻게 나타낼지를 알려주는 리액트 엘레먼트를 반환한다.


****Props프롭스**** : 함수도 일종의 컴포넌트(부품)이다. 함수는 특정 동작을 수행하는 일정코드을 칭하는데..프롭스는 속성을 나타내는 데이터라고 할수 있다.. 언어마다 함수가 의미하는 것이 좀 다르다. 클레스, 함수, 콤포넌트, 메서트, 루틴...프롭스는 컴포넌트에 데이터를 넘기는 것 / {}안에 것은 evaluation된다. 프롭스 형식을 만들어 놓고 안에 인자가 몇개든 다양하게 쓸 수 있는 것이 장점. 함수형태를 만들어 놓고 안에 다양하게 넣는것. 

자바스크립트의 기본 타입은 객체이다. 객체는 이름과 값으로 구성된 property의 정렬되지 않은 집합이다. 리액트 엘레먼트는 사용자 정의 컴퍼넌트로도 나타낼 수 있다.리액트가 사용자 정의 컴퍼넌트로 쓰인 엘리먼트를 발견하면 jsx어트리뷰트와 자식을 해당 컴포넌트에 단일 객체로 전달한다. 이 객체를 props라고 한다

****component와 props이해하기**** May/4

코드예제를 보면서 이해해보자.

**function Welcome(props) {**
   **return <h1>Hello,{props.name}</h1>;**
**}**
**const element = <Welcome name='sara' />;**

**ReactDOM.render(element,document.getElementById('root'));**

1.<welcome name='sara' />엘리멘트로 ReactDOM.render()를 호출한다.
2.React는 {name;'sara'}를 props로 하여 Welcome컴포넌트에 호출한다,
3.Welcome컴포넌트는 결과적으로 <h1>Hello,Sara</h1>엘리먼트를 반환한다.
4.ReactDOM은 <h1>Hello,Sara</h1>엘리먼트와 일치하도록 DOM을 효율적으로 업데이트한다.

참고 강의 :  https://ko.reactjs.org/docs/components-and-props.html


****some notes**** : 항상 콘솔을 열어놓고 에러가 나면 콘솔보고 해결해라. react는 콘솔 로고를 쓰기 때문에 에러나면 볼 수 있다. 


****블라우져에서 일정 위치 코드를 알고 싶으면 그 부분에서 오른쪽 마루스 눌러서 검사 하면 콘솔에서 딱 그 위치에 코드를 보여준다.****


****콤포넌트는 항상 대문자**** : footer라는 컴포넌트를 쓰는 것. 하나의 root element최상위 엘레먼트)를 가져야 한다. 

****react**** 는 자바스크립트의 프레임웍 ****JQuery**** 는 자바스크립트의 라이브러리

****JSX에서 자바스크립트 넣으려면 {}안에 쓴다****
{}는 evaluation



4/28
  Part1.b.Javascript


이 코스에서 필요한 만큼의 자바스크립트를 배울거다. 크롬 V8을 이용해, 자바스크립트를 돌리기 위한 환경을 node.js라고 한다.


****<서버>****

->console.log 'Hello World' 
결과 Hello ; 콘솔로그는 리턴값이 없다

->const Hello = () => {return'Hello World'}
->Hello
결과 Hello World


****<변수>****

자바스크립트에서 변수정의하는 법
const XXX 상수형 변수 혹은 상수라고도 할수도 있다. 상수 값이 바뀌지 않고 정해져 있는 수

const XXX = fdghdfkjgfdksjlgldfklg(여기 길고 복잡한 것이 온다면 XXX 만으로 간편히 호출가능)

*연산자 = 오른쪽에 있는 걸 왼쪽에 저장하는 연산자 

*연산자 += y+=10 ===  y=y+10 (y+10을 y에 저장하라는 의미)

자바스크립트는 동적인 언어


****<정수>****

*let y=5

*var z=10 자바스크립트에서는 var 대신에 let을 쓰자. 

*변수를 쓸 때 먼저 상수 const로 만들려고 해보고 안되면 변수 let으로 해라


****<배열array>****

const T  = [1,-1,3]

6을 추가하고 싶으면 T.push(6)하면 된다. const t가 상수라는 의미는 그 안에 있는 내용은 바뀔 수 있으나 t가 있는 위치가 바뀌지 않는 상수라는 뜻. const는 대입만 안된다고 생각하면 된다. 오브젝트나 어레이로 만든 경우 내용이 수정가능하다.

배열에서 쓸 수 있는 함수를 메소드라고 한다.

t.push / t.forEach ; t가 가진 각각의 위치를 돌면서 실행

>print_value (123)

123

>t.forEach(print_value)

1

2

3

함수가 몇개 인자를 받던 자바스크립트는 한개의 인자만 보낼 수 있다.

forEach는 사실 (값, 인덱스, 배열) 이렇게 3가지를 한번에 보낸다.


(5/11)
react에서 table 만들기 : https://code.tutsplus.com/ko/tutorials/working-with-tables-in-react-part-one--cms-29682


(5/14) https://stackoverflow.com/questions/20222501/how-to-create-a-zero-filled-javascript-array-of-arbitrary-length/22209781

Using an array might be the simpler choice in this case. Googling will provide you with lots of hints on how to create a zero-filled array of a desired length.

https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map


