# Bit의 특성
## MSB, LSB
- MSB(Most  Significant Bit)
	- 비트의 맨 왼쪽의 있는 Bit
	- 수의 음수 양수 판별이 가능하다. (부호 비트)
- LSB(Least Significant Bit)
	- 비트의 맨 오른쪽에 있는 Bit
	- 수의 홀짝 판별이 가능하다.

## 음수 표기법

<details>
<summary>음수의 비트 표기</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
- 틀린 표현<br>
	  +10:		 □□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□■□■□<br>
	   -10:	      ■□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□■□■□<br>
	   Sum:	■□□□□□□□ □□□□□□□□ □□□□□□□□ □□□■□■□□: 0이 아님	<br><br>
- 올바른 표현<br>
	  +10: :	□□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□■□■□<br>
       -10::		■■■■■■■■ ■■■■■■■■ ■■■■■■■■ ■■■■□■■□<br>
       Sum:	□□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□□□□□: 0이 맞음
</details>
- 컴퓨터는 음수를 표현할 때 보수법을 사용
- 보수(Complement)
	- 보충해주는 수
	- ex) 3의 10의 보수 = 7
	     5의 8의 보수 = 3
- 원리
	- Bit를 반전 시킨 후 +1을 해주면 해당 수의 부호가 반대인 수가 된다.
<details>
<summary>자세한 설명</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
- 10이라는 숫자를 비트를 반전하여 구한 값과 10을 더하면 모든 비트가 1로 만듦<br>
  10:		          □□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□■□■□<br>
비트 반전			■■■■■■■■ ■■■■■■■■ ■■■■■■■■ ■■■■□■□■<br>
Sum					■■■■■■■■ ■■■■■■■■ ■■■■■■■■ ■■■■■■■■<br><br>
- 여기서 1을 더하면 Overflow된 비트 하나가 1이되고 나머지 비트는 0이된다<br>
- +1					□□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□□□□■<br>
Sum<br>
Result:			  ■ □□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□□□□□<br><br>
- 마지막으로 Overflow된 비트를 폐기<br>
Overflow된 Bit 폐기:				□□□□□□□□ □□□□□□□□ □□□□□□□□ □□□□□□□□
</details>

1. 문제! 2147483647 + 1 은?
<details>
<summary>정답</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
int는 보통 32비트의 2의 보수를 사용하는 정수 타입<br>
표현 가능한 범위는 -2147483648~2147483647까지의 범위를 갖음<br>
여기서 2147483647과 1을 이진수로 표현하고 더하게 되면 부호 비트가 0에서 1로 바뀌고 나머지 값들도 모두 0으로 변경됨<br>
2의 보수에서 이 비트 패턴은 가장 작은 정수인  -2147483648을 나타내는 페턴이므로  -2147483648이 나옴<br>
</details>
2. 문제! unsigned int a = 4,294,967,295 + 1은?
<details>
<summary>정답</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
unsigned int은 0~4,294,967,295까지 표현 가능<br>
최대 값인 4,294,967,295는 이진수로 모든 비트가 1인데 여기에 1을 더하면 33번째 비트로 케리가 발생하여 32비트 범위를 넘어가면서 오버플로우 발생<br>
unsigned 오버플로우 는 c/c++에 정의된 동작이며, 결과는 2^32로 나눈 값이므로 0이됨<br>
2^32로 나누는 이유는 unsigned int가 표현 가능한 값의 개수가 2^32이므로
</details>
>[!Note]
>해당 Bitset을 어떤 자료형으로 어떻게 해석하는가에 따라서 표현되는 값이 달라지는 것.
>-1이라고 보이는 -1의 수학적인 값에 대한 가치가 중요한 것이 아니라 Bitset이 어떻게 표현된 상태인지 해당 Bitset을 자료형이 어떻게 해석을 하고 읽어들이는 것인지가 중요하다는 것.

---------------------------------------------------------------------
# Bool
- boolean이 처리하는 데이터 
	- 명제(참, 거짓)
	- Computer에서 거짓은 0
	- Computer에서 참은 0이 아닌 모든 수(값이 존재한다면 참)
<details>
<summary>C언어에 bool이 없는 이유</summary>

C언어는 0은 거짓을 의미하고, 0이 아닌 모든 수를 참으로 의미<br>
그래서 boolean 자료형이 필요 없었던것
</details>
- 참/거짓
	- 조건식 판별과 같은 곳에서 쓰이는 진짜 명제
- true/false
	- 참 거짓을 의미하는 것이 아님
	- true : 1의 또 다른 이름
	- flase : 0의 또 다른 이름
>[!Note]
>실제로 C에서는 true/false 개념이 없기 때문에 참vs거짓(값이 존재하거나 vs 값이 존재하지 않거나)을 이용해서 식을 판별한다.
>판별식은 if, for, while문 등에 들어가는 조건식이 명제(참/거짓)을 받는다.
>boolean 변수는 표현 범위가 true / false 이기 때문에 어떤 값을 넣어도 '0이 아닌 모든 수 - 값이 존재한다'면 내부적으로 1(true)을 저장한다.
# Char
- 문자열은 큰 따옴표, 문자는 작은 따옴표안에 표현
- A라는 문자를 컴퓨터에서 처리하기 위해 내부적인 어떠한 값(65)을 char 메모리에 넣고, char로 출력하라 하면 A를 출력하는 것으로 이를 아스키 기법이라 함
# 정수형
- int와 long이 같은데 사용하는 이유?
	- int는 언어 표준(IOS10)에서 크기를 4Byte로 정한것이고, long은 OS에서 정한 것이므로 다르다
	- int 의 크기 : 해당 컴파일러와 언어 표준에 의해 정의되는 크기
	- long 의 크기 : 사용하는 OS의 Platform에 종속적
# 실수
- float
	- 뒤에 f가 붙으면 float자료형
- double
	- 뒤에 안붙으면 dougle 자료형이 됨
----------------------------------------------------------------------------
# 연산자
## 산술 연산자(Arithmetic Operators)
- + (Addition)
	- 2진수 Bit 집합을 양수로 표현된(Expression) Operator
	- 부호 표시라면 생략 가능
	- 수의 default연산으로는 plus 더하는 연산을 수행.
- - (Subtraction)
	- 2진수 Bit 집합을 음수로 표현된(Expression) Operator
	- Operator 뒤 숫자를 2의 보수법으로 음수로 바꿔서 표현(Expression)
- * (Multiplication)
	- 2진수 Bit 집합을 곱으로 표현된(Expression) Operator
	- 2진수의 곱을 나타내는 연산을 수행
- / (Division)
	- 2진수 Bit 나눗셈의 몫으로 표현된(Expression) Operator
	- int/int의 결과는 int로 나오기 때문에 소수점 이하를 버림처리하여 몫만 나옴.
	- Operand가 둘 중 하나라도 실수형일 경우 소수계산이 완료된다.
		- ex) float/int = float, int/float = float, float/float = float
		- 0으로 나눌 수 없다. - ex) int a = 0; cout<<10/a; //Zero Division Error
- % (Modulus)
	- 2진수 Bit 나눗셈의 나머지로 표현된(Expression) Operator
	- float의 경우 Operator 결과가 몫 계산이 완료되므로 나머지가 존재하지 않아 float이나 double로 % 연산이 불가능하다.

## 할당 연산자(Assignment Operators)
- Simple Assignment Operator(단순 할당) : =
- Compound Assignment Operators(복합 할당, 연산자 축약형) : += -= *= /= %= |= &= ^= <<= >>= ...

## 비교 구문 연산자(Comparison Operators)
- Comparison Operators(관계 연산자):	
	- 양 변의 값을 연산하여 그 결과를 true / false로 반환(내보내는)하는 연산자
	- < <= > >= == !=

## 부정 연산자(Negate Operator)
- Negate Operator(~): Bit Reversal (비트 반전)
- ex)
  10		:	00000000 00000000 00000000 00001010 : +10
  ~10		:	11111111 11111111 11111111 11110101 : -11
  
  -10		:	11111111 11111111 11111111 11110110 : -10
  ~-10	:	00000000 00000000 00000000 00001001 :  +9
- ~: 해당 수의 부호를 반대로 하고 -1처리가 된 값
	why? 더했을 때 -1이 나온다.

## 논리 연산자(Logical Operators)
- Logical Operators(논리 연산자)
	- 참 / 거짓을 연산하여 결과를 true / false로 반환하는 연산자
	- AND(&&)
		- 양 변의 값이 모두 참일 때만 참을 반환
	- OR(||)
		- 양 변의 값 중 하나라도 참이면 참을 반환
	- NOT(!)
		- 값이 참이면 false, 거짓이면 true을 반환

## 비트 논리 연산자(Bit Logical Operators)
- Bit Logical Operators(비트 논리 연산자)
	- 비트 단위로 논리 연산을 하여 결과를 반환한다.
	- AND(&)
		- 둘 다 true여야 true
	- OR(|)
		- 둘 중 하나만 true여도 true
	- XOR(^)
		- 배타적 논리합(Exclusive OR)
		- 같으면 false, 다르면 true (둘 중 하나만 true여야 true)
## Shift Operators
- Shift Operators	
	- 비트를 좌측 혹은 우측으로 Right Operand 만큼 이동시키는 연산자
	- <<: 좌측으로 이동
	- >>: 우측으로 이동
- >> Operator
	- signed Data Type의 경우 MSB 모양대로 Padding 된다. (부호 유지
	- unsigned	Data Type의 경우 0으로 Padding 된다. (부호 무시)
- << Operator
	- 0으로 Padding된다.
>[!Note]
>Shift Operators의 결과는!!
>좌측으로 당기면 사실상 *2
우측으로 당기면 사실상 /2
why? 2진수이기 때문

## 전위, 후위 연산자(Prefix, Postfix Operator)
- Prefix, Postfix Operator
	- ++, -- Operator가 있다.
	- ++: 1증가
	- --: 1감소
	- 자기 자신에 값을 적용을 하기 때문에 Side Effect(값이 바뀌는 현상)가 일어난다.
	- Compound Assignment Operator
	- 변수 += 1; 하는 것과 같은 효과
	- 변수 -= 1; 하는 것과 같은 효과

### Sequence Point(시퀀스 포인트)
- 정의
	- C와 C++에서 연산 및 부수 효과(side effect)가 발생하는 지점을 의미.
	- 시퀀스 포인트는 언어 명세에서 표준화되어 있는 개념으로, 프로그램의 실행 동작을 명확하게 정의하고 예측 가능하게 만든다.
	- ex) ;(세미콜론), AND, OR, for, while,switch, 함수가 콜되는 순간, 함수가 리턴되는 순간 등
- Sequence Point는 다음과 같은 상황에서 발생
	1. 전체 식(Expression)의 평가가 완료되는 시점
	2. 함수 호출 시, 함수의 실행이 일시 중단되고 호출된 함수가 실행되는 시점과, 호출된 함수의 실행이 완료되어 호출자 함수로 복귀하는 시점.
	3. Operator의 왼쪽 Operand가 평가된 이후, 오른쪽 Operand가 평가되기 전의 시점.
- Sequence Point 사용 이유
	- 시퀀스 포인트 이전에 변경된 변수가 시퀀스 포인트 이후에 사용되는 경우, 이러한 동작은 정의되어 있지 않으며, 프로그램의 동작은 예측할 수 없게 된다.
	- 따라서 시퀀스 포인트는 연산의 순서와 부수 효과를 명확히 정의하여 프로그램의 실행 결과를 일관되고 예측 가능하게 만든다.
	- 시퀀스 포인트에 대한 이해는 복잡한 표현식, 다중 스레드 환경에서의 동기화, 연산자 우선순위 등을 다룰 때 중요.
	- 시퀀스 포인트를 고려하여 코드를 작성하면 의도한 동작을 확실하게 구현할 수 있다.