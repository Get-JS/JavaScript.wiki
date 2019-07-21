# 1) 웹 프로그래밍을 위한 프로그램 언어들
- 저급언어
- 고급언어
- 컴파일러

# 2) 웹의 동작(HTTP 프로토콜 이해)
핵심 개념
- HTTP
- Request 형식
- Request Method
- Response 형식
-응답 코드

## HTTP (Hypertext Transfer Protocol)란?
팀 버너스리(Tim Berners-Lee)와 그가 속한 팀은 CERN에서 HTML뿐만 아니라 웹 브라우저 및 웹 브라우저 관련 기술과 HTTP를 발명하였습니다.<BR>
문서화된 최초의 HTTP버전은 HTTP v0.9(1991년)입니다.<BR>
HTTP는 서버와 클라이언트가 인터넷상에서 데이터를 주고받기 위한 프로토콜(protocol)입니다.<BR>
HTTP는 계속 발전하여 HTTP/2까지 버전이 등장한 상태입니다.<BR>

## HTTP 작동방식
HTTP는 서버/클라이언트 모델을 따릅니다.

1. 장점
 - 불특정 다수를 대상으로 하는 서비스에는 적합하다.
 - 클라이언트와 서버가 계속 연결된 형태가 아니기 때문에 클라이언트와 서버 간의 최대 연결 수보다 훨씬 많은 요청과 응답을 처리할 수 있다.
2. 단점
 - 연결을 끊어버리기 때문에, 클라이언트의 이전 상황을 알 수가 없다.
 - 이러한 특징을 무상태(Stateless)라고 말한다.
 - 이러한 특징 때문에 정보를 유지하기 위해서 Cookie와 같은 기술이 등장하게 되었다.

## URL (Uniform Resource Locator)
- 인터넷 상의 자원의 위치
- 특정 웹 서버의 특정 파일에 접근하기 위한 경로 혹은 주소

## HTTP (Hypertext Transfer Protocol)
![전송방식](https://github.com/yjkwon07/Front-End/blob/master/image/%EC%A0%84%EC%86%A1%EB%B0%A9%EC%8B%9D.JPG)

요청 메서드 : GET, PUT, POST, PUSH, OPTIONS 등의 요청 방식이 온다.

요청 URI : 요청하는 자원의 위치를 명시한다.

HTTP 프로토콜 버전 : 웹 브라우저가 사용하는 프로토콜 버전이다.

첫번째 줄의 요청메소드는 서버에게 요청의 종류를 알려주기 위해서 사용됩니다.

각각의 메소드 이름은 다음과 같은 의미를 가집니다.

참고로 최초의 웹 서버는 GET방식만 지원해줬습니다.

GET : 정보를 요청하기 위해서 사용한다. (SELECT)<BR>
POST : 정보를 밀어넣기 위해서 사용한다. (INSERT)<BR>
PUT : 정보를 업데이트하기 위해서 사용한다. (UPDATE)<BR>
DELETE : 정보를 삭제하기 위해서 사용한다. (DELETE)<BR>
HEAD : (HTTP)헤더 정보만 요청한다. 해당 자원이 존재하는지 혹은 서버에 문제가 없는지를 확인하기 위해서 사용한다.<BR>
OPTIONS : 웹서버가 지원하는 메서드의 종류를 요청한다.<BR>
TRACE : 클라이언트의 요청을 그대로 반환한다. 예컨데 echo 서비스로 서버 상태를 확인하기 위한 목적으로 주로 사용한다.
<BR>
```txt
https의 s는 security 보안이며 안전한 사이트라는것이 인증됬을때 발생합니다.
이 https이란 프로토콜에서 사용하는 기법은 비대칭 기법이며 간단하게 원리를 설명하자면 
클라이언트가 개인키를 가지고 데이터를 자신의 공개키와 함께 암호화 하여 웹서버에 요청하면 
웹서버가 본인의 개인키와 클라이언트의 공개키를 가지고 암호를 해독하며 
다시 응답을 할때도 웹서버의 공개키와 데이터를 암호화 하여 클라이언트의 개인키로 해독을 하는 방식으로 전송을 합니다.
```
# 3) 웹 Front-End 와 웹 Back-End
핵심 개념
- HTML
- CSS
- JavaScript
- 클라이언트
- 서버

## 웹프론트엔드?
사용자에게 웹을 통해 다양한 콘텐츠(문서, 동영상, 사진 등)를 제공합니다.

또한, 사용자의 요청(요구사항)에 반응해서 동작합니다.

## 웹프론트엔드의 역할

- 웹콘텐츠를 잘 보여주기 위해 구조를 만들어야 합니다.(신문,책등과 같이) - HTML
- 적절한 배치와 일관된 디자인 등을 제공해야 합니다.(보기 좋게) - CSS
- 사용자 요청을 잘 반영해야 합니다.(소통하듯이) - Javascript

## HTML 코드 예시

원하는 문서의 구조를 프로그래밍 언어로 표현해야 합니다.

HTML이라는 것은 그 구조를 잘 표현해 줍니다.
```HTML
<h1> 우리집에 오신걸 환영합니다 </h1>
<section >
   <h2> 위치</h2>
    <p> 경기도 시흥시 어딘가 위치하고 있어요~</p>
   <h2> 특징</h2>
    <p>  우리집은 마루가 아주 작아요~  하지만 옹기종기 모여있기 좋은 구조에요</p>
</section>
<footer>email : crong@kdd123.com</footer>
```
## 스타일 - CSS 코드예시

웹페이지를 꾸미기 위해서는 각각의 HTML 태그(문서의 구조를 표현한 각 조각 단위)를 꾸미기 위한 규칙이 필요합니다.

CSS는 이를 표현할 수 있는 프로그래밍 언어입니다.

```CSS
.window-header-icon {
left: -28px;
position: absolute;
top: 8px
}

.window-header-inline-content {
cursor: default;
display: inline-block;
margin: 4px 6px 0 0
}
```

## 동작 - JavaScript 코드예시

HTML,CSS를 이리저리 움직이고 변경할 필요가 있을 거예요.

JavaScript가 그걸 해줍니다.
```javascript
let aCardList = [];
for (var i = 0; i < cardList.length; i++) {
  let str =`${cardList[i]}번째 카드`;
  let id = `list-${cardList[i]}`;
  aCardList.push(<li id={id} key={i} draggable='true' onDragStart={dragStart}> {str} </li>)
}
```
[JS_Study](https://github.com/nhn/fe.javascript)

## 백 엔드(Back-End)란?

backend는 정보를 처리하고 저장하며, 요청에 따라 정보를 내려주는 역할을 한다. 가령 쇼핑몰이라면, 상품 정보를 가지고 있고, 주문을 받아서 저장하고, 사용자가 관심있어 하는 상품을 골라주는 역할이 back-End의 역할이다.

백 엔드 개발자가 알아야 할 것들

- 프로그래밍 언어(JAVA,  Python, PHP, Javascript 등)
- 웹의 동작 원리
- 알고리즘(algorithm), 자료구조 등 프로그래밍 기반 지식
- 운영체제, 네트워크 등에 대한 이해
- 프레임워크에 대한 이해(예: Spring)
- DBMS에 대한 이해와 사용방법(예: MySQL, Oracle 등)

# 4) browser의 동작
핵심 개념
- Web Browser Rendering

```txt
컴파일은 CPU가 알아들을 수 있는 machine code 또는 VM이 알아들을 수 있는 byte code 코드로 변환하는 단계를 말합니다. 
따라서 파싱작업이 컴파일 작업이라고 하는 것은 잘못된 표현입니다. 
```

브라우저는 월드와이드웹(WWW)에서 정보를 검색, 표현하고 탐색하기 위한 소프트웨어입니다.

인터넷에서 특정 정보로 이동할 수 있는 주소 입력창이 있고 서버와 HTTP로 정보를 주고 받을 수 있는 네트워크 모듈도 포함하고 있습니다.

그리고 서버에서 받은 문서(HTML, CSS, Javascript)를 해석하고 실행하여 화면에 표현하기 위한 해석기(Parser)들을 가지고 있습니다.

브라우저마다 서로 다른 엔진을 포함하고 있습니다.

아래 그림이 대표적인 내용입니다.
![엔진 과정](https://github.com/yjkwon07/Front-End/blob/master/image/%EC%97%94%EC%A7%84%EA%B3%BC%EC%A0%95.JPG)

사파리 브라우저에서 처리되는 webkit렌더링엔진의 처리과정
[번역본](https://d2.naver.com/helloworld/59361)

HTML을 해석해서 DOM Tree를 만들고, CSS를 해석해서 역시 CSS Tree(CSS Object Model)을 만듭니다. 

이 과정에서 Parsing 과정이 필요하며 토큰 단위로 해석되는 방식은 일반적인 소스코드의 컴파일 과정이라고 보시면 됩니다.

DOM Tree와 CSS Tree, 이 두 개는 연관되어 있으므로 Render Tree로 다시 조합됩니다.

이렇게 조합된 결과는 화면에 어떻게 배치할지 크기와 위치 정보를 담고 있습니다.

이후에 이렇게 구성된 Render Tree정보를 통해서 화면에 어떤 부분에 어떻게 색칠을 할지 Painting과정을 거치게 됩니다.

## 생각해보기

우리가 흔히 브라우저 탐색을 할 때 스크롤을 하거나, 어떤 것을 클릭하면서 화면의 위치를 바꿀 때, 브라우저는 어떻게 다시 화면을 그릴까요?

위에서 표현된 그림처럼 다시 렌더링 되지 않을까요? 

***

스크롤하거나, 화면의 위치를 바꿀때<BR>
DOM repaint - 위치를 제외한 CSS가 변경될 때<BR>
Render Tree(Layout)에 영향을 주지 않는 background-color, font color 변경시 발생<BR>

DOM reflow - 위치와 클래스가 변경될 때, 브라우저 창 크기가 변경될 때도 발생<BR>
Render Tree가 새롭게 재정립되는 과정<BR>
(repaint보다 reflow가 자원소모 크다.)<BR>


최소화하는 방법
1) 인라인 스타일 지양
2) table-layout:fixed 제외, 테이블 사용 지양
3) 변경이 자주 일어나는 요소는 Absolute에 배치(전체노드에서 분리)

배치방법

-Normal : 문서안 위치는 유형, 면적에 따라 배치, 랜더트리에서 DOM트리 위치와 동일<BR>
-Float : Normal과 같이 배치된 후 왼쪽 or 오른쪽으로 이동<BR>
-Absolute : DOM트리와 다른 트리에 배치<BR>

4) 스타일 변경은 DOM 구조상 제일 끝단 노드에서 수행
5) 스타일 변경은 한번에 처리하기
6) 스타일 최적화 하기(CSS최소화)
7) IE의 경우 CSS에서 js 표현식 쓰지 않기
8) position:relative 사용시 주의하기

** 면의 일부분이 변경되면 REFLOW, REPAINT가 일어나서 재렌더링되거나 translate 등 css를 어떻게 설정하는지에 따라 GPU가속이 일어나며 안일어나기도 한다.

# 5) browser에서의 웹 개발
핵심 개념
- Browser 안에서 동작할 수 있는 HTML, CSS, JavaScript의 코드구현 방법

## HTML 문서구조

뜯어보자 웹사이트!

1. 먼저 크롬브라우저가 없다면 설치하기
2. 크롬 브라우저를 열고 크롬 개발자도구 열기
3. 윈도우 (Ctrl + Shift + I)
4. 맥(Option + Command + i)
5. 접속 : http://www.amazon.com


## 알게 된 몇 가지 특징

- HTML문서는 html이라는 태그로 시작해서 html태그로 끝납니다.
- head는 무엇을 하는 걸까요?
- body는 무엇을 하는 걸까요?
- HTML은 계층적입니다.
- HTML은 tag를 사용해서 표현합니다.
```HTML
<tag class="title">안녕하세요</tag>
```

- JavaScript와 CSS가 html 안에 여기저기 존재합니다.
```HTML
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>저를소개해요</title>
    <link rel="stylesheet" href="css/style.css">
    <script src="js/start.js"></script>
  </head>
  <body>
    <h1>안녕하세요</h1>
    <div>코드스쿼드 크롱이라고 합니다</div>
    <script src="js/library.js"></script>
    <script src="js/main.js"></script>
  </body>
</html>
```
HTML 문서 안에 HTML태그뿐 아니라 CSS, JavaScript코드가 존재합니다.

JavaScript 코드는 body 태그 닫히기 전에 위치하는 것이 렌더링을 방해하지 않아도 좋고, css코드는 head 안에 위치해서 렌더링 처리 시에 브라우저가 더 빨리 참고할 수 있게 하는 것이 좋습니다.

# 6) 웹서버
핵심 개념
- Apache
- Nginx
- HTTP
- 클라이언트 (Client)
- 서버 (Server)

## 웹 서버란?

- 웹 서버는 소프트웨어(Software)를 보통 말하지만, 웹 서버 소프트웨어가 동작하는 컴퓨터를 말합니다.
- 웹 서버의 가장 중요한 기능은 클라이언트(Client)가 요청하는 HTML 문서나 각종 리소스(Resource)를 전달하는 것입니다.
- 웹 브라우저나 웹 크롤러가 요청하는 리소스는 컴퓨터에 저장된 정적(static)인 데이터이거나 동적인 결과가 될 수 있습니다.
 
## 웹 서버 소프트웨어의 종류

- 가장 많이 사용하는 웹 서버는 Apache, Nginx, Microsoft IIS
- Apache웹 서버는 Apache Software Foundation에서 개발한 웹서버로 오픈소스 소프트웨어(Open-source Software)이며, 거의 대부분 운영체제에서 설치 및 사용을 할 수 있습니다.
- Nginx는 차세대 웹서버로 불리며 더 적은 자원으로 더 빠르게 데이터를 서비스하는 것을 목적으로 만들어진 서버이며 Apache웹 서버와 마찬가지로 오픈소스 소프트웨어입니다.

## 생각해보기

네이버, 구글과 같은 검색을 할 수 있는 사이트에서는 검색어를 입력하면 검색어가 포함된 웹 페이지 목록을 보여줍니다.

네이버와 구글은 검색어가 포함된 웹페이지를 어떻게 알 수 있었을까요?

***

웹 크롤러가 수많은 사이트를 돌아다니면서 방문한 사이트의 복사본을 생성하여 정보를 수집하고 이를 정리하여 데이터베이스화 합니다. 네이버, 구글 등의 검색엔진은 관련된 정보를 색인해둔 데이터베이스에서 검색하여 결과를 보여줍니다. 

웹 크롤러는 웹 로봇, 웹 스파이더 등으로 다양하게 불리며 특정 형태의 정보(스팸을 위한 이메일 수집)를 수집하는데도 사용됩니다. <BR>
참고로 네이버 검색로봇의 이름은 Yeti입니다! 

# 7) WAS
핵심 개념
- WAS (Web Application Server)
- Apache Tomcat

## 클라이언트/서버 구조

클라이언트(Client)는 서비스(Service)를 제공하는 서버(Server)에게 정보를 요청하여 응답 받은 결과를 사용합니다.
![클라이언트/서버 구조](https://github.com/yjkwon07/Front-End/blob/master/image/%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%EC%84%9C%EB%B2%84%EA%B5%AC%EC%A1%B0.JPG)

## DBMS (DataBase Management System)

다수의 사용자가 데이터베이스 내의 데이터에 접근할 수 있도록 해주는 소프트웨어입니다.
![DBMS](https://github.com/yjkwon07/Front-End/blob/master/image/DBMS.JPG)

## 미들웨어 (MiddleWare)

클라이언트 쪽에 비즈니스 로직이 많을 경우, 클라이언트 관리(배포 등)로 인해 비용이 많이 발생하는 문제가 있습니다.

비즈니스 로직을 클라이언트와 DBMS사이의 미들웨어 서버에서 동작하도록 함으로써 클라이언트는 입력과 출력만 담당하도록 합니다.
![미들웨어](https://github.com/yjkwon07/Front-End/blob/master/image/%EB%AF%B8%EB%93%A4%EC%9B%A8%EC%96%B4.JPG)

## WAS (Web Application Server)
WAS는 일종의 미들웨어로 웹 클라이언트(보통 웹 브라우저)의 요청 중 웹 애플리케이션이 동작하도록 지원하는 목적을 가집니다.
![WAS](https://github.com/yjkwon07/Front-End/blob/master/image/WAS.JPG)

## 웹 서버 vs WAS
- WAS도 보통 자체적으로 웹 서버 기능을 내장하고 있습니다.
- 현재는 WAS가 가지고 있는 웹 서버도 정적인 콘텐츠를 처리하는 데 있어서 성능상 큰 차이가 없습니다.
- 규모가 커질수록 웹 서버와 WAS를 분리합니다.
- 자원 이용의 효율성 및 장애 극복, 배포 및 유지보수의 편의성을 위해 웹서버와 WAS를 대체로 분리합니다.
![웹서버 vs WAS](https://github.com/yjkwon07/Front-End/blob/master/image/%EC%9B%B9%EC%84%9C%EB%B2%84vsWAS.JPG)