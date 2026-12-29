# 제어문(Control Systement)
- 정의
	- 컴퓨터가 실행하는 코드의 흐름을 제어하는 문법
- 종류
	- Selection Statement(조건문) 
		- 조건에 따라 코드의 흐름을 제어하는 문법
		- if~else(branch), switch~case, ternary operator(삼항 연산자)
	- Iteration Statement(반복문)
		- 조건에 따라 코드의 흐름을 반복하는 문법(Loop Statement)
		- for, while, do~while, Range based for loop(for(iter : a))
	- Jump Statement(분기문)
		- 코드의 흐름을 특정 위치로 이동하는 문법
		- break, continue, goto, return
- for each
	- 특정 함수를 호출시키는 기능
	- algorithm.h에서 찾아보기
---------------------------------------------
# 조건문
- if
	- 조건을 체크하는 기능
	- Format
		- if(condition){ statement; }
		- if(condition){ statement; } else{ statement; }
	- 조건식의 조건이 참이라면 해당 Code block의 Statement가 실행된다
	- 조건식의 판별 기준: 참과 거짓(명제)
>![Note]
>사실 else if(condition){} 은 없는 문법!!
>```C++
>if(false)
>{
>	cout<<"false"<<endl;
>}
>else
>{
>	if(true)
>	{
>		cout<<"true"<<endl;
>	}
>}
>```
>위의 코드에서 else의 {}를 생략하여 표현한 것이 else if()인것이다

- 문제 1: if(0<= iNumber<=9){cout<<"1~9 사이 값"<<endl;} 여기서 출력되는 값은??
<details>
<summary>정답</summary>

iNumber가 0보다 작으면 아무것도 출력이 안됨<br>
iNumber가 0보다 크거나 같다면 무조건 1~9 사이 값이 출력됨<br>
그 이유는 iNumber가 0보다 크거나 같다면 결과는 true이므로, true는 1의 또다른 이름이기 때문에 1과 9를 비교하여 1이 9보다 작거나 같은게 또다시 true이므로 if문안의 코드가 무조건 실행될 것이다<br>
따라서 이를 방지하기 위해 비교구문을 나눠 && 연산이나 || 연산을 통해 비교해줘야한다
</details>
- 문제 2: 아래 코드가 실행되는 결과는?
```C++
if (false)
	if (true)
		cout << "First" << endl;
else if (true)
	if (true)
		cout << "Second" << endl;

if (true)
	if (true)
		cout << "Third" << endl;
else if (true)
	if (true)
		cout << "Fourth" << endl;
```
<details>
<summary>정답</summary>

C언어는 0은 거짓을 의미하고, 0이 아닌 모든 수를 참으로 의미<br>
그래서 boolean 자료형이 필요 없었던것
</details>
-------------------------------------------------------------
# scanf
- cin에 대응되는 scanf();
- C언어에서는 입력을 변수에 받을 때에는 scanf();
- Scanf()
	- scanf는 printf와는 다르게 입력받을 곳의 주소에 입력받는 형식
	- (%d의 경우 int의 크기인 32bit만큼을 int Data 공간취급하여 쓰기 처리하겠다.)으로 입력을 받아주기 때문에
	- 변수 앞에 주소를 의미하는 &를 붙이면 해당 변수의 주소가 된다.
- 사용 법
	- int : %d, %i
	- unsigned int : %u
	- long : ld
	- long long : %lld
	- unsigned long : %lu
	- float : %f
	- double : %lf
	- char : %c
	- string : %s (C 문자열을 의미하는 것. C++ 문자열 string class를 의미하는 것이 아니다.)
	- %d를 직접 출력: %를 앞에 하나 더 붙여주면 됨
- 주의
	- scanf_s	연속 사용시 오류
	- fflush(stdin); // 버퍼를 비워준다.
-----------------------------------------------------------------
# 삼항연산자(Ternary Operator)
- 조건문의 한 종류로 조건문을 간단하게 표현할 수 있는 연산자
- Format
	- Condition ? (Statement)True Value : (Statement)False Value;
	- 조건식 ? 참일 때 (함수가 있다면 실행 후) 값 : 거짓일 때(함수가 있다면 실행 후) 값;
	- Value 부분에 실행이 되고 값 자체를 Operator 식 자체에서 반환
	- 그렇기 때문에 Function이 들어가면 실행되고, Value 자체가 들어가도 된다
	- 그 실행된 Value부분의 값을 Operator 전체에서 반환한다
	- 해당 조건에 맞는 구문을 실행(Execution) 시키고 그에 대한 값을 Ternary Operator 전가 반환한다