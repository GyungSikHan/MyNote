- switch
	- Selection Statement의 한 종류
	- Format:
		- switch (expression) {}
			- Expression 자리에는 정수형이어야 한다. 통상적으로 이를 이용해서 주로 함수의 반환 값으로 사용한다.
			- switch문 안에 Code Block에는 case ~ break 구문이 들어간다.
	- 동작:
		- Expression의 값과 일치하는 case를 찾아서 해당 case부터 break 까지 실행된다.(실질적 Go-To 문)
		- 'case 정수(Literal Number or Constant): '의 형태로 처리가 되고 해당 변수의 값에 따라서
		- case 뒤에 오는 Literal Number 값에 해당하는 case 레이블의 코드(레이블은 위치일뿐 독립적 지역이 아님)가 동작한다.
		- case 구문은 switch(expression) 구문이 실행될 때 실행되어야 할 구문이 있는 곳의 목적지 역할을 한다.
		- 만약 case문을 찾지 못하면 default문이 실행된다.
```C++
switch (expression)
{
	case constant1:
				statement1;
				break;

	case constant2:
				statement2;
				break;
	...
	default:
				statement;
				break;
}
```
- if vs switch 속도
	- switch문이 조금 더 빠름
	- 하지만 debug모드에선  컴파일러 최적화가 비활성 되어있어 내부적으로 컨트리스 체인으로 하나하나 비교하기 때문에 그렇지 않음
	- 여기서 하나 더 고려해야하는데, 요즘 if문도 점프테이블을 사용함
		- 점프테이블
			- 스위치문이 빠른 이유!
			- 실행할 라인이 다가오면 컴파일되는씨점부터 이 스위치문은 해당 구문이 실행되야된다 미리정보를 기록
			- 요즘 if문도 점프테이블을싸용하지만 조금 까다로움
- 문제 두 코드중 안되는 것은?
```c++
int x{};
//1
switch (x)
{
case 1:
	int a = 10;
	break;//break를 지워도 똑같이 문제 발생
case 2:
	a = 7;
	break;
}
//2
switch (x)
{
case 1:
	break;
case 2:
	int a = 7;
	break;
}

```
<details>
<summary>정답</summary>

1번 코드는 실행이 안됨!<br>
switch문은 사실상 Go-To문<br>
c++ 표준에선 초기화를 건너뛰는 점프가 금지되어있음<br>
무슨 소리냐, 변수를 만들 때 선언과 초기화 과정을 거치면서 메모리 공간에 올려야한다<br>
하지만 x에 따라 이 과정이 생략되고 a를 사용하거나 해제하려 하기 때문에 문제가 생긴다<br>
즉 컴파일러가 case 1에 가지않고 case 2로 갈수도 있는 잠재적 문제를 사전에 차단하여 오류를 내게됨
</details>
-----------------------------
- Enumerator(열거형):
	- 정의
		- 연속된 정수에 대해서 가독성을 위해 이름을 가진 '자료형을 만들어서' 해당 자료형 enum의 멤버로 특정 정수를 지정할 수 있는 기능.
		- enum의 멤버에 아무것도 값을 지정하지 않을 경우 0부터 1씩 차례대로 값이 지정된다.
	- Format:	
		- enum EnumName { EnumMember1, EnumMember2, ... };
		  enum EnumName { EnumMember1 = value1, EnumMember2 = value2, ... };
		- 사용자 정의 자료형이다.
		- 사용자 정의 자료형(User Defined Data Type)		<->		내장 자료형(Built - in Data Type), 원시 자료형(Primitive Data Type)
>![면접질문] 언제 #define, const number, enum을 쓰는 이유
>(사실상 개발 철학을 묻는 질문)
>#define-전처리기는 컴파일 이전에 값을 치환하기 때문에 컴파일 과정에서 생긴 에러리스트 관점에서는 심볼릭 네임을 읽고 매직 넘버가 올라가기 때문에 트러블 슈팅에 버그를 고치는것이 힘듦
>즉 메모리에 올라가지 않는 rValue이지만 const 를 사용하여 메모리를 사용하더라도 심볼링 네임을 잃지않기 때문에 더욱 안전하게 사용 가능
>그리고 무엇보다 전처리 시간이 오래걸림 - 복사한 사본만큼 다 치환이 이뤄져야하기 때문
>FSM(유한 상태 기계)등에서 가독성을 위해 enum을 사용
<details>
<summary>또다른 답변</summary>

#define은 타입이 없고 디버깅이 힘들고, 스코프(범위)가 없기 때문에 잘 사용하지 않는다<br>
대신 정확한 타입이 필요하고, 값이 바뀌지 않는 변수를 표현하고 싶을떄 const를 사용한다<br>
하지만 상태, 종류, 선택지 같은 식별자를 표현할 땐 eunm을 사용한다
</details>

>![면접질문] 그렇다면 #define은 사용안하겠네요??
>메크로 함수, 싱글톤 패턴 등 디자인 패턴에서 내부적으로 생성자 컨스트럭트 같은것을 숨겨야되는 경우 private으로 할수도 있지만 #define 구문 하나로 편하게 가능하기 때문에 아직까진 사라지지 않고 사용을 한다
>즉 편의성 때문에 사용

>![#define의 함정]
>#define		Sum(_1Param, _2Param)			_1Param + _2Param
>int iNumber = Sum(1, 1) * 2;
>여기서 iNumber의 값은??
>3이나온다! 그 이유는 전처리기는 해당 구문을 복사해 붙여넣는 기능이므로, 알맞게 치환해보면
>iNumber = 1 + 1 * 2 가 되기 때문에 3이 된다
>여기서 원하는 메크로로 제대로 사용하기 위해선 괄호를 꼭 넣어줘야한다 - (_1param + _2Param)

>![면접질문] const-expression(상수 표현식)
>const-expression은 컴파일 시간에 값이 결정될지 런타임중에 결정될 지 알 수 없지만
>가능한 컴파일 타임에 값이 정해지도록 당겨온다
>그래서 언제 어떤 값으로 되는지 최대한 예측하는 시기를 당겨오는 용도로 사용한다
>ex) int c = 3;
>	const int a = 1; - 컴파일 타임
>	const int b = c; - 런타임

- FSM : 유한 상태 기계
	- 나의 상태를 스테이트로 표핸해놓고 그 상태를 변경하는 것
- 알아두면 좋은 키워드
	- sizeof 
		- 자료형이나 변수의 크기(바이트 단위)를 컴파일 시간에 계산해주는 연산자
		- 컴파일 시간에 결정되므로 상수 표현식이 가능(int a = 10; sizeof(a);)
		- 자료형에도 사용 가능(sizeof(int);)
		- 포인터 크기는 운영체제 비트에 따라 다름(32bit - 4byte, 64bit - 8byte)
		- 배열의 전체 크가 반환
		- 동적할당한 배열은 전체 크기 가져올 수 없음 - 포인터의 크기만 반환
		- 문자 리터럴도 가능
	- typeid
		- 객체의 실제 타입 정보를 알아내는 연산자
		- 다향성 상황에서  사용
		- RTTI(런타임중 객체의 실제 타입을 알아낼 수 있게 해주는 기능)를 사용하기 때문에 가상함수가 있는 클래스에서 제대로 작동
		- typeid(x),name()을 통해 알아낼 수있음
	- Computer는 변수를 수로 처리하기 때문에 당연히 Literal, Variable, Const Number 모두 수로 취급하기 때문에 sizeof, typeid에 변수, 값, 상수등을 사용 가능!!