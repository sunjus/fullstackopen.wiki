# Fullstackopen

코스듣고
practical work 다하고
시험 2021년1월까지 참가하면 
credits 얻을 수 있고
몇몇 특정 회사에 인터뷰 볼 기회를 준다.

*** 

****React, Redux, Node.js, MangoDB, GraphQL, TypeScript 배운다!   
결과적으로 Single page application(*SPA) with ReactJS (*REST APIs는 Node.js로 만든다) 만드는 것이 이 코스의 목표!!!  
 또 debugging, configuration, managing runtime environments, NoSQL databases 다룬다.****

* SPA 는 하나의 HTML 파일 혹은 페이지를 이용해서 다양한 기능을 가진 앱을 만드는 것.
옛날에는 HTML 파일을 여러개 만들었는데 이제는 HTML은 하나만 두고 자바스크립트로 컨트롤한다.

* REST(Representational State Transfer)는 월드 와이드 웹과 같은 분산 하이퍼미디어 시스템을 위한 소프트웨어 아키텍처의 한 형식이다. 이 용어는 로이 필딩(Roy Fielding)의 2000년 박사학위 논문에서 소개되었다. 필딩은 HTTP의 주요 저자 중 한 사람이다. 이 개념은 네트워킹 문화에 널리 퍼졌다.
엄격한 의미로 REST는 네트워크 아키텍처 원리의 모음이다. 여기서 '네트워크 아키텍처 원리'란 자원을 정의하고 자원에 대한 주소를 지정하는 방법 전반을 일컫는다. 간단한 의미로는, 웹 상의 자료를 HTTP위에서 SOAP이나 쿠키를 통한 세션 트랙킹 같은 별도의 전송 계층 없이 전송하기 위한 아주 간단한 인터페이스를 말한다. 이 두 가지의 의미는 겹치는 부분과 충돌되는 부분이 있다. 필딩의 REST 아키텍처 형식을 따르면 HTTP나 WWW이 아닌 아주 커다란 소프트웨어 시스템을 설계하는 것도 가능하다. 또한, 리모트 프로시저 콜 대신에 간단한 XML과 HTTP 인터페이스를 이용해 설계하는 것도 가능하다.
 



****Part 0.****
****이 파트에서는 우리 수업에 대해 소개하고,****
****web development의 기초에 대해 알아보고,****
****web application development의 발전사에 대해 알아본다.****

7/Apr
웹, 앱, 웹앱에 개념이 헷갈렸는데
* 웹은 www. 
* 앱은 하나의 독립 프로그램. =네이티브앱 ; 안드로이드용 프로그램, 리눅스용 프로그램.. 각자의 언어가 있음. os의 기능을 다 쓸 수 있으니까 빠르고 효율적.
* 웹앱은 앱에 웹의 개념이 들어간 것. 장점은 포터블, 아무곳에서나 돌아간다.
 
요즘은 웹, 앱, 웹앱의 개념과 기능들이 많이 믹스된 상태.
자바스크립트가 발전하면서 웹이 앱 기능을 하게 된것! 그래서 웹앱이라는 말이 나옴.
웹어플리케이션(웹앱)은 네이트브어플리케이션(앱)과 비교해야 한다. 핸드폰앱은 핸드폰네이티브앱의 줄임말.

이 코스는  JS나 다른 지식은 없어도 되는데 프로그래밍 스킬, 웹프로그래밍과 디비의 기본 지식, Git 사용기술, 문제해결능력이 있으면 좋다.


****Part 0 - Fundamentals****


8/Apr


****Rule of Web development****


 Keep the developer ****console**** open in my browser
 * Network tab is open
 * Disable cache option as shown
 * Preserve log


 Communicate ; server and browser by Hypertext transfer protocol


10/Apr

****HTTP 작동방식****
HTTP는 클라이언트/서버 모델을 따른다.


* connect ->
* request ->
* response <-
* close ->


* 장점 ; 불특정 다수를 대상으로 하는 서비스에는 적합하다. 클라이언트와 서버가 계속 연결된 형태가 아니기 떄문에 클라이언트와 서버간의 최대 연결수보다 훨씬 많은 요청과 응답을 처리할 수 있다.
* 단점 ; 연결을 끊어버리기 때문에 클라이언트의 이전 상황을 알 수 없다. 이러한 특징을 무상태 stateless라 한다. 이러한 특징 때문에 정보를 유지하기 위해 cookie와 같은 기술이 등장했다.

* 요청 방법 ; GET, PUT, POST, PUSH, OPTIONS 등의 요청 방식
* 요청 URL 요청하는 지원의 위치를 명시한다.
* Unicode 포맷 중 하나인 Utf-8 ; 컴퓨터가 내부적으로 글자를 표현 represent 하는 방법 들 중에서 요즘 가장 많이 쓰는 포맷.

****DOM****


The Document Object Model (DOM) is a cross-platform and language-independent interface that treats an XML or HTML document as a tree structure wherein each node is an object representing a part of the document. The DOM represents a document with a logical tree. Each branch of the tree ends in a node, and each node contains objects. DOM methods allow programmatic access to the tree; with them one can change the structure, style or content of a document. Nodes can have event handlers attached to them. Once an event is triggered, the event handlers get executed.

****part0을 이해하기 위해 참고했던 글****



(5/14)
https://stackoverflow.com/questions/20222501/how-to-create-a-zero-filled-javascript-array-of-arbitrary-length/22209781

Using an array might be the simpler choice in this case. Googling will provide you with lots of hints on how to create a zero-filled array of a desired length.


https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map


(2021/4/27)
[vlog: RESTAPI](https://meetup.toast.com/posts/92)


