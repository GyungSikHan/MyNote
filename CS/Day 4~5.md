# 변수
## 데이터 타입

| Data Type<center></center> | 또다른 이름                        | Size  | Data | Range(signed)                  | Range (unsigned)  |
| -------------------------- | ----------------------------- | ----- | ---- | ------------------------------ | ----------------- |
| <center>char</center>      | __int                         | 1Byte | 문자   | -128 ~ 127                     | 0 ~ 255           |
| <center>wchar_t</center>   | __wchar_t                     | 2Byte | 문자   | -32768 ~ 32767                 | 0 ~ 65535         |
| <center>bool</center>      |                               | 1Byte | 명제   | true / false                   | x                 |
| <center>short</center>     |                               | 2Byte | 정수   | -32,768 ~ 32,767               | 0 ~ 65,535        |
| <center>int</center>       | __int32, signed, signed int   | 4Byte | 정수   | -2,147,483,648 ~ 2,147,483,647 | 0 ~ 4,294,967,295 |
| <center>long</center>      | long int, signed long int     | 4Byte | 정수   | -2,147,483,648 ~ 2,147,483,647 | 0 ~ 4,2억          |
| <center>long long</center> | __int64, signed long long int | 8Byte | 정수   | -900경 ~ 900경                   | 0 ~ 1800경         |
| <center>float</center>     |                               | 4Byte | 실수   | -3.4e+38 ~ 3.4e+38             |                   |
| <center>double</center>    |                               | 8Byte | ~실수  | -1.7e+308 ~ 1.7e+308           |                   |

## 변수의 선언(Variable Declaration)
- 정의
	- 변수를 사용할 수 있도록 메모리 상에 할당을 받는 것
- Format : DataType VariableName;
	- VariableName은 _ 를 제외한 특수 문자나 숫자로 시작이 불가능
		1. 문법 규칙 
			- Compiler 가 혼동하지 않도록 하기 위해
			- ex) 1Variable이 변수명에서 1을 정수로 볼지 변수명의 일부로 볼지 모호해지는 문제 발생
				- Compiler가 Source Code를 읽을 때 1exing(토큰화) 과정을 거치는데 이 과정에서 숫자로 시작하는 문자열은 리터럴 넘버로 인식
				- 따라서 1Variable이라는 문자열을 봤을 때 1을 정수 리터럴로 해석하려 시하기 때문에 Variable은 별개의 토큰 Identifier(식별)로 인식되어 두개의 다른 토큰으로 분리됨
		2. 특수문자의 용도 제한 
			- +,-,/,* 등 Operator는 실제 쓰이기 때문에 불가능
			- _ 는Operaotr가 아니기 때문에 숫자 리터럴로 해석될 여지가 없음
<details>
<summary>토큰</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
번역을 실행할 때 과정으로 번역을 위해 어디까지 끊어 읽는가에 대한 단위<br><br>
번역을 하는 과정을 토큰화라 함
</details>
<details>
<summary>리터럴</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
'값 자체'를 직접 표현하는 것<br><br>
ex) 정수형 리터럴: a = 10, a = 23, 이처럼 10, 23과 같은 것<br><br>
ex)문자형 리터럴 : 'a', '\n'<br><br>
ex)문자열 리터럴 : "hello"
</details>
- 변수 선언 시 일어나는 것
	- 변수 선언 시 메모리 내에서 현재 빈 공간을 체크한 후 사용하지 않는 4바이트 크기인 32비트만큼 공간에 이름이 xxx라고 해주는 것
	- 이때 변수에 값을 넣는다면(Assignment) 값을 2진수로 변경 후 공간에 할당
<details>
<summary>ex</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
- 선언<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□<br><br>
  iNumber<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□<br><br>
- Assignment : iNumber = 10<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□<br><br>
  iNumber<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□■□■□<br><br>
  □□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□<br><br>
</details>

# Assignment Operator(대입 연산자)
- 정의
	- 오른쪽에 있는 값(R Value)을 왼쪽 변수(L Value)에 넣는다.
	- R Value를 L Value에 대입한다. (Assignment Operator의 실제 의미)
## L Value, R Value
- Classic C++
	- L Value
		- Assignment Operator를 기준으로 Left에 오는 Value를 의미.
		- 식이 수정할 수 있는 값이어야 한다: L Value에는 Variable만이 올 수 있다.
	- R Value
		- Assignment Operator를 기준으로 Right에 오는 Value를 의미.
		- 식이 수정할 수 없는 값이어도 된다: R Value에는 Variable, Constant Number, Literal Number가 올 수 있다.
- Modern C++
	- L Value
		- 메모리의 위치(주소)를 참조할 수 있는 값.
		- 즉, 대부분 수정 가능(const 제외)하고 특정 메모리 위치(레퍼런스 반환된 임시객체 제외)를 가리킬 수 있는 값을 의미한다.
		- 단일 평가식 이후에도 메모리에 남아 지속이 되는 개체.
	- R Value
		- 대부분 메모리에 직접 할당되지 않고(매우 큰 임시객체 제외) 계산된 데이터나Literal Number와 같이 값 자체로만 존재하는 값.
		- Literal Number, 표현식의 결과, 임시 객체 등
# Initializer(초기화)
- 정의
	- 변수를 선언과 동시에 값을 지정해주는 행위