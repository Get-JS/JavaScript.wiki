# CH1. Basic
***
# 1. JavaScript
- Java : 기본적인 문법
- Scheme : 1급함수(first-class function) 함수의 인자와 반환값으로 함수를 사용
- Self : prototype 기반의 상속 개념

# 2. Data type
## 2-1. 기본 자료형 (Primitive) 
Primitive 데이터 타입은 쉽게 말하자면 자바스크립트에서 객체가 아닌 것들이며 값 그 자체로 저장된 것입니다. 

1. Boolean
2. Null
3. Undefined
4. Number (두 배의 정밀함을 가진 64-bit float입니다. 자바스크립트에는 정수 타입은 존재하지 않습니다.)
5. String
6. Symbol (ECMAScript 6 에 추가됨)

# 3. 비교 
__===__

- undefined
- null
- NaN

## 4. 객체(Object)
지금까지 살펴본 __배열은 아이템에 대한 식별자로 숫자를 사용했다.__ 데이터가 추가되면 배열 전체에서 중복되지 않는 인덱스가 자동으로 만들어져서 추가된 데이터에 대한 식별자가 된다. 이 인덱스를 이용해서 데이터를 가져오게 되는 것이다. __만약 인덱스로 문자를 사용하고 싶다면 객체(dictionary)를 사용해야 한다.__ 다른 언어에서는 연관배열(associative array) 또는 맵( map), 딕셔너리(Dictionary)라는 데이터 타입이 객체에 해당한다.

### 4-1. 객체의 생성
```javascript
const grades = {'egoing': 10, 'k8805': 6, 'sorialgi': 80};

var grades = {};
grades['egoing'] = 10;
grades['k8805'] = 6;
grades['sorialgi'] = 80;

var grades = new Object();
grades['egoing'] = 10;
grades['k8805'] = 6;
grades['sorialgi'] = 80;

var grades = {'egoing': 10, 'k8805': 6, 'sorialgi': 80};
alert(grades['sorialgi']);
alert(grades.sorialgi);
```

### 4-2. 순서 vs 순서가 없는
- 배열: 순서가 있다.(index)
- 객체: 순서가 없다.(key , value)
```javascript
var grades = {'egoing': 10, 'k8805': 6, 'sorialgi': 80};
for(key in grades) {
    console.log("key : "+key+" value : "+grades[key]);
}
```

### 4-3. grouping
이것은 자바스크립트를 이용한 객체 지향 프로그래밍 기법의 핵심이 되는 성질로 __취지에 따라서 로직을 객체에 그룹핑해서 객체라는 부품을 조립해서 소프트웨어라는 완제품을 만들 수 있게 해준다.__ 
```javascript
var grades = {
    'list': {'egoing': 10, 'k8805': 6, 'sorialgi': 80},
    'show' : function(){
        for(var name in this.list){
            console.log(name+':'+this.list[name]);
        }
    }
};
grades.show();
```

### 4-4. this??
this는 약속되어 있는 정해져 있는 변수 이다.

함수가 속해있는 객체를 가리키는 변수이다.

함수를 어떻게 생성하냐에 따라서 달라질 수 있지만 맥락에서는 function을 가지고있는 grades를 말한다.

# 5. 함수
- argument(인자)
- return

# 6. 배열
## 6-1. 추가
```
push() : 인자로 전달된 값을 배열에 추가하는 명령이다.
concat(['f', 'g']) : 인자로 전달된 값을 추가하는 명령이다. 
unshift('z') : 인자로 전달한 값을 배열의 첫번째 원소로 추가하고 배열의 기존 값들의 색인을 1씩 증가시킨다.
```
## 6-2. 제거
[__splice__](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
```
splice(2, 0, 'B') : 첫번째 인자에 해당하는 원소부터 두번째 인자에 해당하는 원소의 숫자만큼의 값을 배열로부터 제거한 후에 리턴한다.
그리고 세번째 인자부터 전달된 인자들을 첫번째 인자의 원소 뒤에 추가한다.
shift() : 첫번째 원소를 제거하는 방법이다.
pop() : 배열 끝점의 원소를 배열에서 제거한다.
```
## 6-3. 정렬
```
sort()
reverse()
```

# 7. 모듈
프로그램은 작고 단순한 것에서 크고 복잡한 것으로 진화한다. 그 과정에서 코드의 __재활용성을 높이고, 유지보수를__ 쉽게 할 수 있는 다양한 기법들이 사용된다. __그 중의 하나가 코드를 여러개의 파일로 분리하는 것이다.__ 이를 통해서 얻을 수 있는 효과는 아래와 같다.

- 자주 사용되는 코드를 별도의 파일로 만들어서 필요할 때마다 재활용할 수 있다.
- 코드를 개선하면 이를 사용하고 있는 모든 애플리케이션의 동작이 개선된다.
- 코드 수정 시에 필요한 로직을 빠르게 찾을 수 있다.
필요한 로직만을 로드해서 메모리의 낭비를 줄일 수 있다.
- __한번 다운로드된 모듈은 웹브라우저에 의해서 저장되기 때문에__ 동일한 로직을 로드 할 때 시간과 네트워크 트래픽을 절약 할 수 있다. (브라우저에서만 해당)

## 7-1. 모듈이란
순수한 자바스크립트에서는 모듈(module)이라는 개념이 분명하게 존재하지는 않는다. 하지만 자바스크립트가 구동되는 호스트 환경에 따라서 서로 다른 모듈화 방법이 제공되고 있다.
```
호스트 환경이란?

호스트 환경이란 자바스크립트가 구동되는 환경을 의미한다. 
자바스크립트는 브라우저를 위한 언어로 시작했지만, 더 이상 브라우저만을 위한 언어가 아니다. 
예를들어 node.js는 서버 측에서 실행되는 자바스크립트다. 
이 언어는 자바스크립트의 문법을 따르지만 이 언어가 구동되는 환경은 브라우저가 아니라 서버측 환경이다. 
또 구글의 제품 위에서 돌아가는 Google Apps Script 역시 자바스크립트이지만 google apps script가 동작하는 환경은 구글 스프레드쉬트와 같은 구글의 제품 위이다. 
여러분은 자바스크립트의 문법을 이용해서 PHP와 같은 서버 시스템을 제어(node.js)하거나 구글의 제품(Google Apps Script)을 제어 할 수 있다. 
```

## 7-2. 모듈의 사용
새로운 파일을 만든다. 이름은 greeting.js 다. 자바스크립트 파일은 확장자로 js를 사용한다.

__greeting.js__

```javascript
function welcome(){
    return 'Hello world';
}
```

__main.html__

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8"/>
    <script src="greeting.js"></script>
</head>
<body>
    <script>
        alert(welcome());
    </script>
</body>
</html>
```
브라우저는 src 속성에 있는 파일을 다운로드해서 실행시킨다. greeting.js에는 함수 welcome가 정의되어 있기 때문에 main.html 안에 이 함수가 정의 되어 있지 않음에도 실행할 수 있는 것이다.

## 7-3. Node.js에서의 모듈의 로드
__node.circle.js (로드될 대상)__

```javascript
var PI = Math.PI;
  
exports.area = function (r) {
return PI * r * r;
};
  
exports.circumference = function (r) {
return 2 * PI * r;
};
```

__node.demo.js (로드의 주체)__

```javascript
var circle = require('./node.circle.js');
console.log( 'The area of a circle of radius 4 is '
           + circle.area(4));
```

## 7-4. 라이브러리
라이브러리는 모듈과 비슷한 개념이다. __모듈이 프로그램을 구성하는 작은 부품으로서의 로직을 의미한다면__ 라이브러리는 __자주 사용되는 로직을 재사용하기 편리하도록 잘 정리한 일련의 코드들의 집합을 의미한다고 할 수 있다.__ 

아래는 jQuery를 이용한 예제이다.

```html
<!DOCTYPE html>
<html>
<head>
    <script src="https://code.jquery.com/jquery-1.11.0.min.js"></script>
</head>
<body>
    <ul id="list">
        <li>empty</li>
        <li>empty</li>
        <li>empty</li>
        <li>empty</li>
    </ul>
    <input id="execute_btn" type="button" value="execute" />
    <script type="text/javascript">
     $('#execute_btn').click(function(){
        $('#list li').text('coding everybody');
     })
    </script>
</body>
</html>
```

# 모든 내용은 생활코딩을 참고!!
[__생활코딩__](https://opentutorials.org/course/743)