# 객체지향
# 1. 생성자와 new
## 객체 
객체란 __`서로 연관된 변수와 함수를` 그룹핑한 그릇이라고__ 할 수 있다. 

__객체 내의 변수를 프로퍼티(property) 함수를 메소드(method)라고 부른다.__ 

객체를 만들어보자.
```javascript
    var person = {}
    person.name = 'yjkwon07';
    person.introduce = function(){
        return 'My name is '+this.name;
    }
    console.log(person.introduce());
```

객체를 만드는 과정에 분산되어 있다. 

객체를 정의 할 때 값을 셋팅하도록 코드를 바꿔보자.

```javascript
    var person = {
        'name' : 'yjkwon07',
        'introduce' : function(){
            return 'My name is '+this.name;
        }
    }
    console.log(person.introduce());
```

만약 다른 사람의 이름을 담을 객체가 필요하다면 객체의 정의를 반복해야 할 것이다.
 
__객체의 구조를 `재활용할 수 있는 방법`이 필요하다.__

이 때 사용하는 것이 __`생성자다.`__

## 생성자
생성자(constructor)는 __객체를 만드는 역할을 하는 `함수`다.__

 __자바스크립트에서 `함수는` 재사용 가능한 로직의 묶음이 아니라 `객체를 만드는 창조자`라고 할 수 있다.__
```javascript
    function Person(){}
    var p = new Person();
    p.name = 'yjkwon07';
    p.introduce = function(){
        return 'My name is '+this.name; 
    }
    console.log(p.introduce());
```
__함수를 호출할 때 `new`을 붙이면 `새로운 객체를 만든 후에` 이를 리턴한다.__

위의 코드는 새로운 객체를 변수 'p'에 담았다. 

여러사람을 위한 객체를 만든다면 아래와 같이 코드를 작성해야 할 것이다. 
```javascript
    function Person(){}
    var p1 = new Person();
    p1.name = 'yjkwon07';
    p1.introduce = function(){
        return 'My name is '+this.name; 
    }
    console.log(p1.introduce());
    
    var p2 = new Person();
    p2.name = 'leezche';
    p2.introduce = function(){
        return 'My name is '+this.name; 
    }
    console.log(p2.introduce());
```
별로 개선된 것이 없다. 

```javascript
    function Person(name){
        this.name = name;
        this.introduce = function(){
            return 'My name is '+this.name; 
        }   
    }
    var p1 = new Person('yjkwon07');
    console.log(p1.introduce());
    
    var p2 = new Person('leezche');
    console.log(p2.introduce());
```

__생성자 내에서 이 객체의 `프로퍼티를` 정의하고 있다.__ 

이러한 작업을 __초기화라고 한다.__ 이를 통해서 코드의 재사용성이 대폭 높아졌다.

코드를 통해서 알 수 있듯이 __`생성자 함수는` 일반함수와 구분하기 위해서 첫글자를 `대문자로 표시`한다.__

## 자바스크립트 생성자의 특징
일반적인 객체지향 언어에서 __생성자는 클래스의 소속이다.__ 

__하지만 자바스크립트에서 객체를 만드는 주체는 `함수다.`__ 

__함수에 new를 붙이는 것을 통해서 객체를 만들 수 있다는 점은__ 자바스크립트에서 함수의 __`위상을 암시하는`__ 단서이면서 또 자바스크립트가 추구하는 __`자유로움을 보여주는`__ 사례라고 할 수 있다.

### 🤔?!
new를 안쓰면 그냥 함수를 호출한 것이고,

new를 쓰면 그 함수를 `객체의 생성자로서 호출한 것입니다.` 

`그 결과 값은 객체가 됩니다.` 

이것은 단지 `약속일 뿐이랍니다.`

# 2. 전역객체
## 전역객체란?
__전역객체(Global object)는 특수한 객체다.__

모든 객체는 이 전역객체의 프로퍼티다. 
```javascript
    function func(){
        alert('Hello?');    
    }
    func();
    window.func();
```
`func();`와 `window.func();`는 모두 실행이 된다. 

__모든 전역변수와 함수는 사실 window 객체의 프로퍼티다.__
 
__객체를 명시하지 않으면 암시적으로 `window의 프로퍼티로` 간주된다.__ 

```javascript
    var o = {'func':function(){
        alert('Hello?');
    }}
    o.func();
    window.o.func();
```
자바스크립트에서 __`모든 객체는` 기본적으로 `전역객체의 프로퍼티임을` 알 수 있다.__ 

## 전역객체 API
`ECMAScript에서는` __전역객체의 API를 정의해두었다.__

__그 외의 API는 호스트 환경에서 필요에 따라서 추가로 정의하고 있다.__

이를테면 웹브라우저 자바스크립트에서는 alert()이라는 전역객체의 메소드가 존재하지만 node.js에는 존재하지 않는다. 

또한 전역객체의 이름도 호스트환경에 따라서 다른데, `웹브라우저에서 전역객체는 window이지만` `node.js에서는 global이다.`

# 3. this 🤔😢
__this는 함수 내에서 함수 호출 맥락(context)를 의미한다.__

맥락이라는 것은 `상황에 따라서 달라진다는 의미`인데 __즉 함수를어떻게 호출하느냐에 따라서 this가 가리키는 대상이 달라진다는뜻이다.__ 

함수와 객체의 관계가 느슨한 자바스크립트에서 this는 이둘을 연결시켜주는 `실질적인 연결점의 역할`을 한다.

## 함수호출
__함수를 호출했을 때__ this는 무엇을 가르키는지 살펴보자. this는 전역객체인 `window와 같다.`
```javascript
    function func(){
        if(window === this){
            console.log("window === this");
        }
    }
    func(); 
```
결과 
```
    window === this
```

## 메소드의 호출
__`객체의 소속인 메소드의 this는` 그 객체를 가르킨다.__
```javascript
    var o = {
        func : function(){
            if(o === this){
                console.log("o === this");
            }
        }
    }
    o.func(); 
```
결과
```
    o === this
```

## 생성자의 호출
아래 코드는 __`함수를 호출했을 때`와 `new를 이용해서 생성자를 호출했을 때`의 차이를 보여준다.__

```javascript
    var funcThis = null; 
    
    function Func(){
        funcThis = this;
    }

    var o1 = Func();
    if(funcThis === window){
        console.log('window');
    }
    
    var o2 = new Func();
    if(funcThis === o2){
        console.log('o2');
    }
```
결과
```
    window 
    o2
```

```javascript
    function func1(){}
    // this -> obj1 
    var obj1 = new func1();
    
    obj1.func2 = function(){
        if(window === this){
            console.log("window === this");
        }else if(obj1 === this){
            console.log("obj1 === this");
        }	
    }
```
결과
```
    obj1 === this
```

__`생성자는` 빈 객체를 만든다.__

__그리고 이 객체내에서 `this는` 만들어진 객체를 가르킨다.__

이것은 매우 중요한 사실이다. 

__생성자가 실행되기 전까지는 객체(생성자)는 `변수에도 할당될 수 없기때문에`__ 

__`this가 아니면` 객체에 대한 어떠한 작업을 할 수 없기때문이다.__

```javascript
    function Func(){
        if(o2 === this) {
            console.log('o2');
        }
        console.log(o2);
    }
    var o2 = new Func();
```
결과는 아래와 같다.
```
    undefined
``` 
처음에 __`new라는 키워드로`__ 객체를 만들 때 만드는 과정에서 __`Func라는 빈 객체가 생성`이 되고__ 

그 다음 로직구성에서 __`프로퍼타입들(객체 내에서)을 Func객체에 할당을`__ 해준다. 

다 끝난 과정에서 __`o2에게`__ 객체를 할당을 해주게 된다면 그 후에 __this는 Func에서 o2로 부여가 된다.__ 

쉽게 말하자면,
```
    생성자를 호출하게 되면 이 생성자에 대한 호출이 모두 끝난 다음에 
    그때 비로서 o2라고 하는 변수에 우리가 생성한 객체가 할당된다. 

    그 전까지는 객체가 만들어져 있지만 실제로 o2라는 변수에는 할당이 되어있지 않기 때문에 
    객체(o2)를 참조 할 수 없다.
    
    생성자 함수안에서 o2라고 하는 변수 객체와 this를 확인하면 아직 o2라는 변수에는 객체가 담겨있지 않은 상태이기 때문에 `undefined`
    this 또한 이 시점에서는 Func{ }로 할당된다.

    그 후에 o2객체가 완성된 후 this는 o2를 가리키게 된다. 
```

다시 요약 하자면, 

__this라는하는 것은 아직 그 객체를 참고할 수 있는 레퍼런스(식별자)이기때문에 this가 필수이다.__

## apply, call
함수의 메소드인 __`apply, call을 이용하면` this의 값을 `제어할 수` 있다.__
```javascript
    function sum(x, y) {return x + y}  // 함수 리터럴
    var sum2 = new Function(' x' , 'y' , 'return x+y'); // 객체 명시적
    var obj = {} // 객체 리터럴
    var obj = new Object(); // 객체 명시적
    var a = [1, 2, 3]; // 배열 리터럴
    var a = new Array(1,2,3); // 객체 명시적
```
객체는 프로퍼티를 가질 수 있다.

즉, 각각의 리터럴 마다 사용할 수 있는 프로퍼티가 존재한다.

```javascript
    var o = {}
    var p = {}
    function func(){
        switch(this){
            case o:
                console.log('o');
                break;
            case p:
                console.log('p');
                break;
            case window:
                console.log('window');
                break;          
        }
    }
    func(); // window
    func.apply(o);
    func.apply(p);
```
결과
```
    window
    o
    p
```
함수는 어떠한 객체의 종속되는 존재이기도 하다.

`일반적인 객체지향 언어는` 객체에 메소드가 견고하게 종속되어서 하나의 메소드는 다른 객체의 소속이 절대 될 수 없다. 

자바스립트의 __`apply는`__ 바로 이런 점에서 __메소드와 객체의 관계를 수평적으로 만들어줍니다.__

# 4. 상속
## 상속(inheritance)이란?
__객체는__ 연관된 로직들로 이루어진 __`작은 프로그램`이라고 할 수 있다.__ 

상속은 객체의 로직을 __`그대로 물려 받는` `또 다른 객체를` 만들 수 있는 기능을 의미한다.__ 

단순히 물려받는 것이라면 의미가 없을 것이다. 

기존의 로직을 수정하고 변경해서 파생된 __`새로운 객체를 만들 수 있게 해준다.`__

아래 코드는 이전 시간에 살펴본 코드다.
```javascript
    function Person(name){
        this.name = name;
        this.introduce = function(){
            return 'My name is '+this.name; 
        }   
    }
    var p1 = new Person('yjkwon07');
    console.log(p1.introduce());
```
결과
```
    My name is yjkwon07
```
위의 코드를 아래와 같이 바꿔보자.
```javascript
    function Person(name){
        this.name = name;
    }
    Person.prototype.name=null;
    Person.prototype.introduce = function(){
        return 'My name is '+this.name; 
    }
    var p1 = new Person('yjkwon07');
    console.log(p1.introduce());
```
결과는 같다. 

하지만 `상속을 위한 기본적인 준비를 마쳤다.` 

이제 상속을 해보자.

```javascript
    function Person(name){
        this.name = name;
    }
    Person.prototype.name=null;
    Person.prototype.introduce = function(){
        return 'My name is '+this.name; 
    }
    
    function Programmer(name){
        this.name = name;
    }
    Programmer.prototype = new Person();
    
    var p1 = new Programmer('yjkwon07');
    console.log(p1.introduce());
```

`Programmer이라는 생성자를 만들었다.` 

그리고 이 생성자의 prototype과 __`Person의 객체를 연결했더니`__ Programmer 객체도 메소드 __`introduce를 사용할 수 있게 되었다.`__

Programmer가 Person의 기능을 상속하고 있는 것이다. 

단순히 똑같은 기능을 갖게 되는 것이라면 상속의 의의는 사라질 것이다. 

__`부모의 기능을 계승 발전할 수 있는 것이` 상속의 가치다.__

```javascript
    function Person(name){
        this.name = name;
    }
    Person.prototype.name = null;
    Person.prototype.introduce = function(){
        return 'My name is '+this.name; 
    }
    
    function Programmer(name){
        this.name = name;
    }
    Programmer.prototype = new Person();
    Programmer.prototype.coding = function(){
        return "hello world";
    }
    
    var p1 = new Programmer('yjkwon07');
    console.log(p1.introduce());
    console.log(p1.coding());
```
결과
```
    My name is yjkwon07
    hello world
```
Programmer는 Person의 기능을 가지고 있으면서 Person이 가지고 있지 않은 기능인 메소드 coding을 가지고 있다. 

# 5. prototype
## prototype
그럼 prototype이란 무엇인가? 한국어로는 원형정도로 번역되는 __`prototype은`__ 말 그대로 __객체의 원형이라고 할 수 있다.__

__함수는 객체다.__

그러므로 __생성자로 사용될 함수도 객체다.__

__객체는 프로퍼티를 가질 수 있는데__ prototype이라는 프로퍼티는 그 용도가 약속되어 있는 특수한 프로퍼티다.

prototype에 저장된 속성들은 __생성자를 통해서 객체가 만들어질 때 그 객체에 연결된다.__

```javascript
    function Ultra(){}
    Ultra.prototype.ultraProp = true;
    
    function Super(){}
    Super.prototype = new Ultra();
    
    function Sub(){}
    Sub.prototype = new Super();
    
    var o = new Sub();
    console.log(o.ultraProp);
```
결과는 true다.

생성자 Sub를 통해서 만들어진 객체 'o'가 Ultra의 프로퍼티 ultraProp에 접근 가능한 것은 __prototype 체인으로 Sub와 Ultra가 연결되어 있기 때문이다.__

내부적으로는 아래와 같은 일이 일어난다.

1. 객체 o에서 ultraProp를 찾는다.
2. 없다면 Sub.prototype.ultraProp를 찾는다.
3. 없다면 Super.prototype.ultraProp를 찾는다.
4. 없다면 Ultra.prototype.ultraProp를 찾는다.

__prototype는 객체와 객체를 연결하는 체인의 역할을 하는 것이다. 이러한 관계를 prototype chain이라고 한다.__

```
    Super.prototype = Ultra.prototype 으로하면 안된다. 
    이렇게하면 Super.prototype의 값을 변경하면 그것이 Ultra.prototype도 변경하기 때문이다. 
    Super.prototype = new Ultra();는 Ultra.prototype의 원형으로 하는 객체가 생성되기 때문에 
    new Ultra()를 통해서 만들어진 객체에 변화가 생겨도 Ultra.prototype의 객체에는 영향을 주지 않는다.
```

# 6. 표준 내장 객체의 확장
표준 내장 객체(Standard Built-in Object)는 자바스크립트가 __기본적으로 가지고 있는 객체들을 의미한다.__

내장 객체가 중요한 이유는 프로그래밍을 하는데 기본적으로 필요한 도구들이기 때문에다. 

결국 __프로그래밍이라는 것은 언어와 호스트 환경에 제공하는 기능들을 통해서 새로운 소프트웨어를 만들어내는 것이기 때문에 `내장 객체에 대한 이해는 프로그래밍의 기본이라고 할 수 있다.`__

자바스크립트는 아래와 같은 내장 객체를 가지고 있다. 

 - Object
 - Function
 - Array
 - String
 - Boolean
 - Number
 - Math
 - Date
 - RegExp

이제 우리는 내장객체라는 하늘에서 뚝떨어진 이것들이 무엇인지를 보다 잘 이해할 수 있게 되었다. 

new가 무엇인지, 함수가 객체를 어떻게 만드는지도 알았다.

또 원한다면 자바스크립트의 내장 객체와 같은 것을 우리도 만들 수 있다는 것도 알았다. 


## 배열을 확장
배열을 확장해보자. 아래 코드는 배열에서 특정한 값을 랜덤하게 추출하는 코드다. 
```javascript
    var arr = new Array('seoul','new york','ladarkh','pusan', 'Tsukuba');
    function getRandomValueFromArray(haystack){
        var index = Math.floor(haystack.length*Math.random());
        return haystack[index]; 
    }
    console.log(getRandomValueFromArray(arr));
```
이렇게 작성해도 된다! 잘못한 것이 아니다.

하지만 조금 더 세련된 방법은 이 함수를 배열 객체에 포함시키는 것이다. 

그렇게하면 마치 배열에 내장된 메소드인 것처럼 위의 기능을 사용할 수 있다.
```javascript
    Array.prototype.rand = function(){
        var index = Math.floor(this.length*Math.random());
        return this[index];
    }
    var arr = new Array('seoul','new york','ladarkh','pusan', 'Tsukuba');
    console.log(arr.rand());
```

# 7. Object
Object 객체는 객체의 __가장 기본적인 형태를 가지고 있는 객체이다.__

다시 말해서 __아무것도 상속받지 않는 순수한 객체다.__

__자바스크립트에서는 `값을 저장하는 기본적인 단위로` Object를 사용한다.__

```javascript
var grades = {'yjkwon07': 10, 'k8805': 6, 'sorialgi': 80};
```
동시에 자바스크립트의 __`모든 객체는 Object 객체를 상속 받는데,`__ 그런 이유로 __모든 객체는 Object 객체의 프로퍼티를 가지고 있다.__

또한 Object 객체를 확장하면 모든 객체가 접근할 수 있는 API를 만들 수 있다. 

아래는 Object 객체를 확장한 사례다.

```javascript
    Object.prototype.contain = function(neddle) {
        for(var name in this){
            if(this[name] === neddle){
                return true;
            }
        }
        return false;
    }
    var o = {'name':'yjkwon07', 'city':'seoul'}
    console.log(o.contain('yjkwon07'));
    var a = ['yjkwon07','leezche','grapittie'];
    console.log(a.contain('leezche'));
```
__그런데 Object 객체는 확장하지 않는 것이 바람직하다. 왜냐하면 모든 객체에 영향을 주기 때문이다.__

확장 후에 아래 코드를 실행해보자.
```javascript
    for(var name in o){
        console.log(name);  
    }
```
결과
```
    name
    contain
```

확장한 프로퍼티인 contain이 포함되어 있다. 

객체가 기본적으로 가지고 있을 것으로 예상하고 있는 객체 외에 다른 객체를 가지고 있는 것은 개발자들에게 혼란을 준다. 

이 문제를 회피하기 위해서는 __프로퍼티의 해당 객체의 소속인지를 체크해볼 수 있는 `hasOwnProperty를` 사용하면 된다.__ 

```javascript
    for(var name in o){
        if(o.hasOwnProperty(name))
            console.log(name);  
    }
```
hasOwnProperty는 인자로 전달된 속성의 이름이 객체의 속성인지 여부를 판단한다. 

`만약 prototype으로 상속 받은 객체라면 false가 된다.`

# 8. 데이터 타입
## 원시 데이터 타입 
데이터 타입이란 __`데이터의 형태를 의미한다.`__

데이터 타입은 크게 두가지로 구분할 수 있다. 

__객체와 객체가 아닌 것.__

그럼 객체가 아닌 것은 무엇일까?

 - 숫자
 - 문자열
 - 불리언(true/false)
 - null
 - undefined

__객체가 아닌 데이터 타입을 `원시 데이터 타입(primitive type)`이라고 한다.__

__그 외의 모든 데이터 타입들은 `객체다.`__

## 레퍼 객체
아래 코드를 보자.

```javascript
    var str = 'coding';
    console.log(str.length);        // 6
    console.log(str.charAt(0));     // "C"
```

__'.' 으로 연결된 부분은 Object Access Operator라고 한다.__

=> 객체

__`문자열은` 분명히 프로퍼티와 메소드가 있다.__

그렇다면 객체다. 

__그런데 왜 문자열이 객체가 아니라고 할까?__

그것은 __`내부적으로 문자열이 원시 데이터 타입이고`__ 문자열과 관련된 __`어떤 작업을 하려고 할 때`__ 자바스크립트는 __`임시로 문자열 객체를 만들고 사용이 끝나면 제거하기 때문이다.`__ 

이러한 처리는 __`내부적으로 일어난다.`__ 

그렇기 때문에 몰라도 된다. 

하지만 원시 데이터 타입과 객체는 좀 다른 동작 방법을 가지고 있기 때문에 __`이들을 분별하는 것은 결국엔 필요하다.`__

```javascript
    var str = 'coding';
    str.prop = 'everybody';
    console.log(str.prop);      // undefined
```
__`str.prop를 하는 순간에`__ 자바스크립트 내부적으로 __`String 객체가 만들어진다.`__ 

prop 프로퍼티는 이 객체에 저장되고 __`이 객체는 곧 제거 된다.`__ 

그렇기 때문에 prop라는 속성이 저장된 객체는 존재하지 않게된다. 

이러한 특징은 일반적인 객체의 동작 방법과는 다르다. 

하지만 문자열과 관련해서 필요한 기능성을 객체지향적으로 제공해야 하는 필요 또한 있기 때문에 __`원시 데이터 형을 객체처럼 다룰 수 있도록 하기 위한`__ 
객체를 자바스크립트는 제공하고 있는데 그것이 __`레퍼객체(wrapper object)다.`__

__`레퍼객체로는` String, Number, Boolean이 있다.__

__`null과 undefined는` 레퍼 객체가 존재하지 않는다.__

# 9. 참조 
## 복제 
전자화된 시스템의 가장 중요한 특징은 `복제다.` 

현실의 사물과 다르게 전자화된 시스템 위의 데이터를 복제 하는데는 비용이 거의 들지 않는다. 

바로 이러한 특징이 소프트웨어를 기존의 산업과 구분하는 가장 큰 특징일 것이다. 

프로그래밍에서 복제가 무엇인가를 살펴보자. 
```javascript
    var a = 1;
    var b = a;
    b = 2;
    console.log(a); // 1
```
결과
```
    1
```
결과는 당연하다. 

값을 변경한 것은 변수 b이기 때문에 변수 a에 담겨있는 값은 그대로이다. 

__변수 b의 값에 변수 a의 값이 복제된 것이다.__

## 참조
그런데 자연의 산물이 아니라 거대한 약속의 집합인 소프트웨어의 세계에서 당연한 것은 없다. 

이것이 당연하지 않은 이유는 다음 예제를 통해서 좀 더 분명하게 드러난다.
```javascript
    var a = {'id':1};
    var b = a;
    b.id = 2;
    console.log(a.id);  // 2
```
결과
```
    2
```
이 코드의 주인공은 아래와 같다.
```javascript
    b.id = 2;
    System.out.println(a.id); // 2
```
놀라운 차이점이 있다. 

__변수 b에 담긴 객체의 id 값을 2로 변경했을 뿐인데 a.id의 값도 2가 된 것이다.__

이것은 변수 b와 변수 a에 담긴 __`객체가 서로 같다는 것을 의미하다.`__ 

__참조(reference)의 세계에 온 것을 환영한다.__

비유하자면 __`복제는 파일을 복사하는 것이고`__ __`참조는 심볼릭 링크(symbolic link) 혹은 바로가기(윈도우)를 만드는 것과 비슷하다.`__

원본 파일에 대해서 심볼릭 링크를 만들면 원본이 수정되면 심볼릭 링크에도 그 내용이 실시간으로 반영되는 것과 같은 효과다. 

__심볼릭 링크를 통해서 만든 파일은 원본 파일에 대한 주소 값이 담겨 있다.__

누군가 심볼릭 링크에 접근하면 컴퓨터는 심볼릭 링크에 저장된 원본의 주소를 참조해서 원본의 위치를 알아내고 원본에 대한 작업을 하게 된다. 
 
다시 말해서 __`원본을 복제한 것이 아니라 원본 파일을 참조(reference)하고 있는 것이다.`__ 

덕분에 저장 장치의 용량을 절약할 수 있고, 원본 파일을 사용하고 있는 모든 복제본이 동일한 내용을 유지할 수 있게 된다. 

참조는 전자화된 세계의 극치라고 할 수 있다.

__프로그래밍에서 광범위하게 사용하는 라이브러리라는 개념도 일종의 참조라고 할 수 있다.__

공용 라이브러리를 사용하게 되면 하나의 라이브러리를 여러 애플리케이션에서 공유해서 사용하게 된다. 

__라이브러리의 내용이 변경되면 이를 참조하고 있는 애플리케이션에도 내용이 반영되게 된다.__

__또 우리가 변수를 사용하는 이유도 말하자면 참조를 위해서라고 할 수 있을 것이다.__

아래 두 개의 구문의 차이점을 생각해보자.
``` javascript
    a = 1;
```
``` javascript
    a = {'id':1};
``` 
전자는 데이터형이 숫자이고 후자는 객체다. 

__`숫자는 원시 데이터형(기본 데이터형, Primitive Data Types)이다.`__ 

자바스크립트에서는 원시 데이터형을 제외한 모든 데이터 타입은 객체이다. 

__`객체를 다른 말로는 참조 데이터 형(참조 자료형)이라고도 부른다.`__

기본 데이터형은 위와 같이 복제 되지만 참조 데이터형은 참조된다. 

__모든 객체는 참조 데이터형이다.__ 

__정리하면 변수에 담겨있는 데이터가 원시형이면 그 안에는 실제 데이터가 들어있고, 객체면 변수 안에는 데이터에 대한 참조 방법이 들어있다고 할 수 있다.__ 

## 함수
그럼 일종의 변수할당이라고 할 수 있는 메소드의 매개변수는 어떻게 동작하는가를 살펴보자. 

다음은 원시 데이터 타입을 인자로 넘겼을 때의 동작 모습이다.
```javascript
    var a = 1;
    function func(b){
        b = 2;
    }
    func(a);
    console.log(a);
```
결과
```
    1
```
다음은 참조 데이터 타입을 인자로 넘겼을 때 동작하는 장면이다. 
```javascript
    var a = {'id':1};
    function func(b){
        b = {'id':2};
    }
    func(a);
    console.log(a.id);  // 1
```
결과는 아래와 같다.
```
    1
```
함수 func의 파라미터 b로 전달된 값은 객체 a이다. 

(b = a) b를 새로운 객체로 대체하는 것은 (b = {'id':2}) b가 가르키는 객체를 변경하는 것이기 때문에 객체 a에 영향을 주지 않는다.

하지만 아래는 다르다.
```javascript
    var a = {'id':1};
    function func(b){
        b.id = 2;
    }
    func(a);
    console.log(a.id);  // 2
```
파라미터 b는 객체 a의 레퍼런스다. 

이 값의 속성을 바꾸면 그 속성이 소속된 객체를 대상으로 수정작업을 한 것이 되기 때문에 b의 변경은 a에도 영향을 미치게 된다. 