# CH2. 함수지향
함수지향 카테고리의 하위 수업들은 함수형 언어로서 자바스크립트의 면모를 다룬다. 자바스크립트의 핵심적인 도구는 함수다. __자바스크립트의 함수는 매우 강력하다.__ 함수에 대한 이해 없이는 자바스크립트를 잘 다루기 어렵다. 또한 __자바스크립트에서 함수는 객체를 이해하는 데 가장 중요한 기초를 이룬다.__  
***
# 1. 유효범위
현재 ES6의 const, let의 키워드를 사용하여 변수의 모호함을 해결 해주며 var 키워드는 현재 잘 사용하지 않고 있다.

하지만 웹브라우저 환경에서 IE에서는 아직 const, let을 지원하지 않는다.
***
유효범위(Scope)는 변수의 수명을 의미한다. 아래의 예제를 보자. 결과는 global이다.
```javascript
var vscope = 'global';
function fscope(){
    alert(vscope);
}
fscope();
```
__함수 밖에서 변수를 선언하면 그 변수는 전역변수가 된다.__ 전역변수는 에플리케이션 전역에서 접근이 가능한 변수다. 다시 말해서 어떤 함수 안에서도 그 변수에 접근 할 수 있다. 그렇기 때문에 함수 fscope 내에서 vscope를 호출 했을 때 함수 밖에서 선언된 vscope의 값 global이 반환된 것이다. 

아래 예제를 보자. 결과는 '함수안 local'과 '함수밖 global'이 출력된다.

```javascript
1: var vscope = 'global';
2: function fscope(){
3:     var vscope = 'local';
4:     alert('함수안 '+vscope);
5: }
6: fscope();
7: alert('함수밖 '+vscope);
```
함수 안에서 변수 vscope을 조회(4행) 했을 때 함수 내에서 선언한 지역변수 vscope(3행)의 값인 local이 사용되었다. 하지만 함수 밖에서 vscope를 호출(7행) 했을 때는 전역변수 vscope(1행)의 값인 global이 사용된 것이다. __즉 지역변수의 유효범위는 함수 안이고, 전역변수의 유효범위는 에플리케이션 전역인데, 같은 이름의 지역변수와 전역변수가 동시에 정의되어 있다면 지역변수가 우선한다는 것을 알 수 있다.__ 

아래 예제를 보자. 결과는 모두 local이다.
```javascript
var vscope = 'global';
function fscope(){
    vscope = 'local';
    alert('함수안'+vscope);
}
fscope();
alert('함수밖'+vscope);
```
함수밖에서도 vscope의 값이 local인 이유는 무엇일까? 그것은 함수 fscope의 지역변수를 선언할 때 __var를 사용하지 않았기 때문이다.__ var를 사용하지 않은 지역변수는 전역변수가 된다. 따라서 3행은 전역변수의 값을 local로 변경하게 된 것이다. var을 쓰는 것과 쓰지 않는 것의 차이를 이해해야 한다.

__전역변수는 사용하지 않는 것이 좋다.__ 여러가지 이유로 그 값이 변경될 수 있기 때문이다. 함수 안에서 전역변수를 사용하고 있는데, 누군가에 의해서 전역변수의 값이 달라졌다면 어떻게 될까? 함수의 동작도 달라지게 된다. 이것은 버그의 원인이 된다. 또한 함수를 다른 에플리케이션에 이식하는데도 어려움을 초래한다. 함수의 핵심은 로직의 재활용이라는 점을 상기하자. __변수를 선언할 때는 꼭 var을 붙이는 것을 습관화해야 한다. 전역변수를 사용해야 하는 경우라면 그것을 사용하는 이유를 명확히 알고 있을 때 사용하도록 하자.__

## 1-1. 유효범위의 효용
### 1-1-1. 지역변수의 사용
```javascript
function a (){
    // 지역변수
    var i = 0;
}
for(var i = 0; i < 5; i++){
    a();
    document.write(i);
```
```
결과: 01234
```
### 1-1-2. 전역변수의 사용
```javascript
function a (){
    // 전역변수 사용
    i = 0;
}
// 함수에 소속되어 있지 않기 때문에 전역 변수
for(var i = 0; i < 5; i++){
    a();
    document.write(i);
}
```
```
결과: 무한반복
```

## 1-2. 전역변수의 사용
__불가피하게 전역변수를 사용해야 하는 경우는 하나의 객체를 전역변수로 만들고 객체의 속성으로 변수를 관리하는 방법을 사용한다.__
```javascript
var MYAPP = {}
MYAPP.calculator = {
    'left' : null,
    'right' : null
}
MYAPP.coordinate = {
    'left' : null,
    'right' : null
}
 
MYAPP.calculator.left = 10;
MYAPP.calculator.right = 20;
function sum(){
    return MYAPP.calculator.left + MYAPP.calculator.right;
}
document.write(sum());
```
전역변수를 사용하고 싶지 않다면 아래와 같이 __익명함수를__ 호출함으로서 이러한 목적을 달성할 수 있다.
```javascript

// 바로 호출 하고 싶을 때 ()로 감싼다. 
// function myappfn() ? -> 이름도 변수안에 함수가 들어가기 때문에 전역변수 해당
// so. 익명함수 사용
(function(){
    // 함수의 지역변수
    var MYAPP = {}
    MYAPP.calculator = {
        'left' : null,
        'right' : null
    }
    MYAPP.coordinate = {
        'left' : null,
        'right' : null
    }
    MYAPP.calculator.left = 10;
    MYAPP.calculator.right = 20;
    function sum(){
        return MYAPP.calculator.left + MYAPP.calculator.right;
    }
    document.write(sum());
}())
```
위와 같은 방법은 자바스크립트에서 __로직을 모듈화하는 일반적인 방법이다.__

## 1-3. 유효범위의 대상 (함수)
자바스크립트는 함수에 대한 유효범위만을 제공한다. 많은 언어들이 블록(대체로 {,})에 대한 유효범위를 제공하는 것과 다른 점이다. 

아래 예제의 결과는 coding everybody이다.
```javascript
for(var i = 0; i < 1; i++){
    var name = 'coding everybody';
}
alert(name);
```

__자바에서는__ 아래의 코드는 허용되지 않는다. name은 지역변수로 for 문 안에서 선언 되었는데 이를 for문 밖에서 호출하고 있기 때문이다.
```java
for(int i = 0; i < 10; i++){
    String name = "egoing";
}
System.out.println(name);
```
자바스크립트에서는 __함수의 중괄호 안에서__ 선언된 변수만 그 함수 안에서의 __지역변수가 된다.__ 

__for문이나 if문이나__ 분기문의 중괄호 안에서 선언된 변수는 __지역변수로써의 의미를 두지 않는다.__

__자바스크립트의 지역변수는 함수에서만 유효하다!!!!.__

## 1-4. 정적 유효범위
자바스크립트는 함수가 선언된 시점에서의 유효범위를 갖는다. 

이러한 유효범위의 방식을 __정적 유효범위(static scoping), 혹은 렉시컬(lexical scoping)이라고 한다.__

함수 b가 선언된 시점에서 i의 유효범위를 찾는다. 즉, 사용될 때가 아닌 정의될 때 사용된다. => 정적 유효범위 

__b()의 함수가 누구에게 사용될지 알수 없다.__

case1.
```
사용되는 대상에(사용될 때) 따라서 그 대상이 갖고 있는 i변수에 접근할 수 있다면 => 동적인 유효범위라고 한다.
```

case2.
```
이 메소드가 정의되는 시점에 변수를 바라보게 된다면 그것은 누가 사용하곤 상관없이 똑같은 결과를 갖기 때문에 => 정적 유효범위라고 한다.
``` 

실행 결과는 5이다. 
```javascript
var i = 5;
 
function a(){
    var i = 10;
    b();
}
 
function b(){
    document.write(i);
}
 
a();
```

# 2. 값으로서의 함수와 콜백
## 2-1. 값으로서의 함수
__JavaScript에서는 함수도 객체다. 다시 말해서 일종의 값이다.__ 거의 모든 언어가 함수를 가지고 있다. __JavaScript의 함수가 다른 언어의 함수와 다른 점은 함수가 값이 될 수 있다는 점이다.__ 다음 예제를 통해서 그 의미를 알아보자.
```javascript
function a(){}
```
위의 예제에서 함수 a는 변수 a에 담겨진 값이다. 

또한 함수는 객체의 값으로 포함될 수 있다. __이렇게 객체의 속성 값으로 담겨진 함수를 메소드(method)라고 부른다.__
```javascript
a = {
    b:function(){
    }
};
```

함수는 값이기 때문에 다른 함수의 인자로 전달 될수도 있다. 아래 예제를 보자.

```javascript
1: function cal(func, num){
2:    return func(num)
3: }
4: function increase(num){
5:     return num+1
6: }
7: function decrease(num){
8:    return num-1
9: }
10: alert(cal(increase, 1));
11: alert(cal(decrease, 1));
```
10행을 실행하면 함수 increase와 값 1이 함수 cal의 인자로 전달된다. 함수 cal은 첫번째 인자로 전달된 increase를 실행하는데 이 때 두번째 인자의 값이 1을 인자로 전달한다. 함수 increase은 계산된 결과를 리턴하고 cal은 다시 그 값을 리턴한다.

함수는 함수의 리턴 값으로도 사용할 수 있다.
```javascript
function cal(mode){
    var funcs = {
        'plus' : function(left, right){return left + right},
        'minus' : function(left, right){return left - right}
    }
    return funcs[mode];
}
alert(cal('plus')(2,1));
alert(cal('minus')(2,1));  
```

당연히 배열의 값으로도 사용할 수 있다.
```javascript
var process = [
    function(input){ return input + 10;},
    function(input){ return input * input;},
    function(input){ return input / 2;}
];
var input = 1;
for(var i = 0; i < process.length; i++){
    input = process[i](input);
}
alert(input);
```
## 2-2. 콜백
### 2-2-1. 처리의 위임
값으로 사용될 수 있는 특성을 이용하면 함수의 인자로 함수로 전달할 수 있다. 값으로 전달된 함수는 호출될 수 있기 때문에 이를 이용하면 __함수의 동작을 완전히 바꿀 수 있다.__ 

인자로 전달된 함수 sortNumber의 구현에 따라서 sort의 동작방법이 완전히 바뀌게 된다.
```javascript
function sortNumber(a,b){
    // 위의 예제와 비교해서 a와 b의 순서를 바꾸면 정렬순서가 반대가 된다.
    return b-a;
}
var numbers = [20, 10, 9,8,7,6,5,4,3,2,1];
alert(numbers.sort(sortNumber)); // array, [20,10,9,8,7,6,5,4,3,2,1]
```
### 2-2-2. 비동기 처리
__콜백은 비동기처리에서도 유용하게 사용된다.__ 시간이 오래걸리는 작업이 있을 때 이 작업이 완료된 후에 처리해야 할 일을 콜백으로 지정하면 해당 작업이 끝났을 때 미리 등록한 작업을 실행하도록 할 수 있다. 다음 코드는 일반적인 환경에서는 작동하지 않고 서버 환경에서만 동작한다. 

__datasource.json.js__

```javascript
{"title":"JavaScript","author":"egoing"}
```

__demo1.html__

```html
<!DOCTYPE html>
<html>
<head>
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
</head>
<body>
<script type="text/javascript">
    $.get('./datasource.json.js', function(result){
        console.log(result);
    }, 'json');
</script>
</body>
</html>
```

# 3. 클로저
__클로저(closure)는 내부함수가 외부함수의 맥락(context)에 접근할 수 있는 것을 가르킨다.__

# 3-1. 내부함수, 외부함수
__자바스크립트는 함수 안에서 또 다른 함수를 선언할 수 있다.__

아래의 예제를 보자. 결과는 경고창에 coding everybody가 출력될 것이다.
```javascript
function outter(){
    function inner(){
        var title = 'coding everybody'; 
        alert(title);
    }
    inner();
}
outter();
```
위의 예제에서 함수 outter의 내부에는 함수 inner가 정의 되어 있다. 함수 inner를 내부 함수라고 한다.

__내부함수는 외부함수의 지역변수에 접근할 수 있다.__ 아래의 예제를 보자. 결과는 coding everybody이다.
```javascript
1: function outter(){
2:     var title = 'coding everybody';  
3:     function inner(){        
4:         alert(title);
5:     }
6:     inner();
7: }
8: outter();
```
위의 예제는 내부함수 inner에서 title을 호출(4행)했을 때 외부함수인 outter의 지역변수에 접근할 수 있음을 보여준다.

## 3-2. 클로저란?
클로저(closure)는 __내부함수와 밀접한 관계를 가지고 있는 주제다.__ 내부함수는 외부함수의 지역변수에 접근 할 수 있는데 __외부함수의 실행이 끝나서 외부함수가 소멸된 이후에도 내부함수가 외부함수의 변수에 접근 할 수 있다. 이러한 메커니즘을 클로저라고 한다.__

아래 예제는 이전의 예제를 조금 변형한 것이다. 결과는 경고창으로 coding everybody를 출력할 것이다.

```javascript
1: function outter(){
2:     var title = 'coding everybody';  
3:     return function(){        
4:         alert(title);
5:     }
6: }
7: inner = outter();
8: inner();
```
예제의 실행순서를 주의깊게 살펴보자. 7행에서 함수 outter를 호출하고 있다. 그 결과가 변수 inner에 담긴다. 그 결과는 이름이 없는 함수다.(function()) 실행이 8행으로 넘어오면 outter 함수는 실행이 끝났기 때문에 이 함수의 지역변수는 소멸되는 것이 자연스럽다. 하지만 __8행에서 함수 inner를 실행했을 때 coding everybody가 출력된 것은 외부함수의 지역변수 title이 소멸되지 않았다는 것을 의미한다.__ 

__클로저란 내부함수가 외부함수의 지역변수에 접근 할 수 있고, 외부함수는 외부함수의 지역변수를 사용하는 내부함수가 소멸될 때까지 소멸되지 않는 특성을 의미한다.__

### 3-2-1. private variable 
조금 더 복잡한 아래 예제를 살펴보자. 아래 예제는 클로저를 이용해서 영화의 제목을 저장하고 있는 객체를 정의하고 있다. 

실행결과는 Ghost in the shell -> Matrix -> 공각기동대 -> Matrix 이다.

```javascript
1: function factory_movie(title){
2:     return {
3:         get_title : function (){
4:             return title;
5:         },
6:         set_title : function(_title){
7:             title = _title
8:         }
9:     }
10: }
11: ghost = factory_movie('Ghost in the shell');
12: matrix = factory_movie('Matrix');
13:  
14: alert(ghost.get_title());
15: alert(matrix.get_title());
16:  
17: ghost.set_title('공각기동대');
18:  
19: alert(ghost.get_title());
20: alert(matrix.get_title());
```

위의 예제를 통해서 알 수 있는 것들을 정리해보면 아래와 같다.

1. 클로저는 __객체의 메소드에서도 사용할 수 있다.__ 위의 예제는 함수의 리턴값으로 객체를 반환하고 있다. 이 객체는 메소드 get_title과 set_title을 가지고 있다. __이 메소드들은 외부함수인 factory_movie의 인자값으로 전달된 지역변수 title을 사용하고 있다.__

2. 동일한 외부함수 안에서 만들어진 내부함수나 메소드는 외부함수의 지역변수를 공유한다. 17행에서 실행된 set_title은 외부함수 __factory_movie의 지역변수 title의 값을__ '공각기동대'로 변경했다. 19행에서 ghost.get_title();의 값이 '공각기동대'인 것은 __set_title와 get_title 함수가 title의 값을 공유하고 있다는 의미다.__

3. 그런데 똑같은 외부함수 factory_movie를 공유하고 있는 ghost와 matrix의 get_title의 결과는 서로 각각 다르다. 그것은 __외부함수가 실행될 때마다 새로운 지역변수를 포함하는 클로저가 생성되기 때문에 ghost와 matrix는 서로 완전히 독립된 객체가 된다.__

4. __factory_movie의 지역변수 title은 2행에서 정의된 객체의 메소드에서만 접근 할 수 있는 값이다.__ 이 말은 title의 값을 읽고 수정 할 수 있는 것은 factory_movie 메소드를 통해서 만들어진 객체 뿐이라는 의미다. __JavaScript는 기본적으로 Private한 속성을 지원하지 않는데, 클로저의 이러한 특성을 이용해서 Private한 속성을 사용할 수 있게된다.__

```
참고 Private 속성은 객체의 외부에서는 접근 할 수 없는 외부에 감춰진 속성이나 메소드를 의미한다. 
이를 통해서 객체의 내부에서만 사용해야 하는 값이 노출됨으로서 생길 수 있는 오류를 줄일 수 있다. 
자바와 같은 언어에서는 이러한 특성을 언어 문법 차원에서 지원하고 있다.
```

### 3-2-2. 클로저의 응용
```javascript
var arr = []
for(var i = 0; i < 5; i++){
    arr[i] = function(){
        return i;
    }
}
for(var index in arr) {
    console.log(arr[index]());
}
```
함수가 함수 외부의 컨텍스트에 접근할 수 있을 것으로 기대하겠지만 위의 결과는 아래와 같다.
```
5
5
5
5
5
```
__배열들은 함수들의 참조만 가지고 있을 뿐입니다.(실행되지 않습니다!)__

반복문을 사용하며 5개의 클로저 환경이 생길 것 같지만 실은 모든 클로저가 그 __환경을 공유하고 있기 때문에 모두 5 가 찍히는 것입니다.__

여기서 말하는 "환경" 이란, 쉽게 말해 클로저를 사용해서 가져올 data를 말합니다. 
위의 예제에서는 outer함수의 지역변수나 factory_movie함수의 매개변수등

```javascript
arr[0] = function(){
return i;
}
arr[1] = function(){
return i;
}
arr[2] = function(){
return i;
}
arr[3] = function(){
return i;
}
arr[4] = function(){
return i;
}
```

위의 코드는 아래와 같이 변경해야 한다.
```javascript
var arr = []
for(var i = 0; i < 5; i++){
    arr[i] = function(id) {
        return function(){
            return id;
        }
    }(i); //즉시 실행.
//감싸주었던 함수의 매개변수(id)와 그 함수가 리턴한 함수가 클로저 관계를 맺게 되면서 그 값은 정해져버리게 됩니다. 

//그래서 마지막에 배열에 전달된 내부함수의 "참조"값이 "실행"되면서 값이 찍히게 되는겁니다.
}
for(var index in arr) {
    console.log(arr[index]());
}
```
결과는 아래와 같다.
```
0
1
2
3
4
```
__더 많은 클로저를 사용하는 것이 싫다면 ES2015의 let 키워드를 사용할 수 있다.__ 

```javascript
var arr= [];
for(var  i = 0; i < 5; i++){
    let j = i;
    arr[i] = function() {
        return j;
    }
}

for(var index in arr){
    console.log(arr[index]());
}
```

## 3-3. 클로저 스코프 체인
모든 클로저에는 세가지 스코프(범위)가 있다:-

- 지역 범위 (Local Scope, Own scope)
- 외부 함수 범위 (Outer Functions Scope)
- 전역 범위 (Global Scope)

따라서, 우리는 클로저에 대해 세가지 범위 모두 접근할 수 있지만, 중첩된 내부 함수가 있는 경우 종종 실수를 저지른다. 

아래 예제를 확인해보자:


```javascript
// 전역 범위 (global scope)
var e = 10;
function sum(a){
  return function(b){
    return function(c){
      // 외부 함수 범위 (outer functions scope)
      return function(d){
        // 지역 범위 (local scope)
        return a + b + c + d + e;
      }
    }
  }
}

console.log(sum(1)(2)(3)(4)); // log 20

// 익명 함수 없이 작성할 수도 있다.

// 전역 범위 (global scope)
var e = 10;
function sum(a){
  return function sum2(b){
    return function sum3(c){
      // 외부 함수 범위 (outer functions scope)
      return function sum4(d){
        // 지역 범위 (local scope)
        return a + b + c + d + e;
      }
    }
  }
}

var s = sum(1);
var s1 = s(2);
var s2 = s1(3);
var s3 = s2(4);
console.log(s3) //log 20
```

위의 예제를 보면 일련의 중첩된 함수들을 확인할 수 있다. 이 함수들은 전부 외부 함수의 스코프에 접근할 수 있다. __그런데 문제는 즉각적인 외부 함수의 스코프만을 추측한다는 것이다.__ 이 문맥에서는 모든 클로저가 선언된 외부 함수의 스코프에 접근한다라고 말할 수 있다.

## 3-4. 성능 관련 고려 사항섹션

특정 작업에 클로저가 필요하지 않는데 다른 함수 내에서 함수를 불필요하게 작성하는 것은 현명하지 않다. 이것은 처리 속도와 메모리 소비 측면에서 스크립트 성능에 부정적인 영향을 미칠 것이다.

예를 들어, 새로운 객체/클래스를 생성 할 때, 메소드는 일반적으로 객체 생성자에 정의되기보다는 객체의 프로토타입에 연결되어야 한다. 그 이유는 생성자가 호출 될 때마다 메서드가 다시 할당되기 때문이다 (즉, 모든 개체가 생성 될 때마다).

[성능 관련 고려 사항_MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Closures#%EC%84%B1%EB%8A%A5_%EA%B4%80%EB%A0%A8_%EA%B3%A0%EB%A0%A4_%EC%82%AC%ED%95%AD)

## 클로저 참고
[https://developer.mozilla.org/ko/docs/JavaScript/Guide/Closures](https://developer.mozilla.org/ko/docs/JavaScript/Guide/Closures)

[http://ejohn.org/apps/learn/#48](http://ejohn.org/apps/learn/#48)

[http://blog.javarouka.me/2012/01/javascripts-closure.html](http://blog.javarouka.me/2012/01/javascripts-closure.html)

# 4. arguments
함수에는 arguments라는 변수에 담긴 숨겨진 유사 배열이 있다. 이 배열에는 함수를 호출할 때 입력한 인자가 담겨있다. 

아래 예제를 보자. 결과는 10이다.
```javascript
1: function sum(){
2:     var i, _sum = 0;    
3:     for(i = 0; i < arguments.length; i++){
4:         document.write(i+' : '+arguments[i]+'<br />');
5:         _sum += arguments[i];
6:     }   
7:     return _sum;
8: }
9: document.write('result : ' + sum(1,2,3,4));
```
함수 sum은 인자로 전달된 값을 모두 더해서 리턴하는 함수다. 그런데 1행처럼 함수 sum은 인자에 대한 정의하가 없다. 하지만 마지막 라인에서는 4개의 인자를 함수 sum으로 전달하고 있다. 함수의 정의부분에서 인자에 대한 구현이 없음에도 인자를 전달 할 수 있는 것은 왜 그럴까? __그것은 arguments라는 특수한 배열이 있기 때문이다.__

arguments는 함수안에서 사용할 수 있도록 그 이름이나 특성이 약속되어 있는 일종의 배열이다. __(배열은 아니다)__ arguments[0]은 함수로 전달된 첫번째 인자를 알아낼 수 있다. 또 arguments.length를 이용해서 함수로 전달된 인자의 개수를 알아낼 수도 있다. 이러한 특성에 반복문을 결합하면 함수로 전달된 인자의 값을 순차적으로 가져올 수 있다. 그 값을 더해서 리턴하면 인자로 전달된 값에 대한 총합을 구하는 함수를 만들 수 있다.
```
arguments는 사실 배열은 아니다. 실제로는 arguments 객체의 인스턴스다.
그렇다면 js에서 보이는 배열은 Array 객체의 인스턴스 즉, 객체이다.
```

## 4-1. 매개변수의 수- function length
매개변수와 관련된 두가지 수가 있다. 
__하나는 함수.length, 다른 하나는 arguments.length이다.__ arguments.length는 함수로 전달된 실제 인자의 수를 의미하고, 함수.length는 함수에 정의된 인자의 수를 의미한다. 아래의 코드를 보자.
```javascript
function zero(){
    console.log(
        'zero.length', zero.length,
        'arguments', arguments.length
    );
}
function one(arg1){
    console.log(
        'one.length', one.length,
        'arguments', arguments.length
    );
}
function two(arg1, arg2){
    console.log(
        'two.length', two.length,
        'arguments', arguments.length
    );
}
zero(); // zero.length 0 arguments 0 
one('val1', 'val2');  // one.length 1 arguments 2 
two('val1');  // two.length 2 arguments 1
```

## 4-3. parameter vs arguments
- parameter : 함수의 매개변수 
- arguments : 함수의 매개변수의 값을 할당하는 인자 값

# 5. 함수의 호출
함수에 대한 기본 수업에서 함수를 호출하는 방법을 알아봤다. 아래는 함수를 호출하는 가장 기본적인 방법이다.
```javascript
function func(){
}
func();
```
JavaScript는 함수를 호출하는 특별한 방법을 제공한다. __본 토픽의 시작에서 함수를 객체라고 했다.__ 위의 예제에서 함수 func는 Function이라는 객체의 인스턴스다. __따라서 func는 객체 Function이 가지고 있는 메소드들을 상속하고 있다.__ 지금 이야기하려는 메소드는 Function.apply과 Function.call이다. 이 메소드들을 이용해서 함수를 호출해보자. 결과는 3이다.
```javascript
function sum(arg1, arg2){
    return arg1+arg2;
}
alert(sum.apply(null, [1,2]))
```

## 5-1. apply의 사용
__함수 sum은 Function 객체의 인스턴스다.__ 그렇기 때문에 객체 Function 의 메소드 __apply를 호출 할 수 있다.__ __apply 메소드는 두개의 인자를 가질 수 있는데, 첫번째 인자는 함수(sum)가 실행될 맥락이다. 맥락의 의미는 다음 예제를 통해서 살펴보자. 두번째 인자는 배열인데, 이 배열의 담겨있는 원소가 함수(sum)의 인자로 순차적으로 대입된다.__ Function.call은 사용법이 거의 비슷하다 여기서는 언급하지 않는다.

좀 더 흥미로운 예제를 살펴보자. 결과는 6과 185이다.
```javascript
o1 = {val1:1, val2:2, val3:3}
o2 = {v1:10, v2:50, v3:100, v4:25}
function sum(){
    var _sum = 0;
    for(name in this){
        _sum += this[name];
    }
    return _sum;
}
alert(sum.apply(o1)) // 6
alert(sum.apply(o2)) // 185
```
우선 두개의 객체를 만들었다. o1는 3개의 속성을 가지고 있다. 각각의 이름은 val1, val2,val3이다. o2는 4개의 속성을 가지고 있고 o1과는 다른 속성 이름을 가지고 있고 속성의 수도 다르다.

그 다음엔 함수 sum을 만들었다.  __이 함수는 객체의 속성을 열거할 때 사용하는 for in 문을 이용해서 객체 자신(this)의 값을 열거한 후에 각 속성의 값을 지역변수 \_sum에 저장한 후에 이를 리턴하고 있다.__ 

객체 Function의 메소드 __apply의 첫번째 인자는 함수가 실행될 맥락이다.__ 이렇게 생각하자. sum.apply(o1)은 __함수 sum을 객체 o1의 메소드로 만들고 sum을 호출한 후에 sum을 삭제한다.__ 아래와 비슷하다. 

(실행결과가 조금 다를 것이다. 그것은 함수 for in문으로 객체 o1의 값을 열거할 때 함수 sum도 포함되기 때문이다.)
```javascript
o1.sum = sum;
alert(o1.sum());
delete o1.sum();
```
sum의 o1 소속의 메소드가 된다는 것은 이렇게 바꿔 말할 수 있다. __함수 sum에서 this의 값이 전역객체가 아니라 o1이 된다는 의미다.__ 일반적인 객체지향 언어에서는 하나의 객체에 소속된 함수는 그 객체의 소유물이 된다. 하지만 __JavaScript에서 함수는 독립적인 객체로서 존재하고, apply나 call 메소드를 통해서 다른 객체의 소유물인 것처럼 실행할 수 있다.__ 흥미롭다.

__만약 apply의 첫번째 인자로 null을 전달하면 apply가 실행된 함수 인스턴스는 전역객체(브라우저에서는 window)를 맥락으로 실행되게 된다.__
