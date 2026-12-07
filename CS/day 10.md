# Enum Class
- 이전 방법
	- Enum 안의 데이터 앞에 약어를 붙였음
	- enum KOOPA_PATTERN{KP_ATTACK, ...}등
- 모던 c++
	- enum class로 사용
	- 기능은 enum과 enum class는 동일하지만 사용법이 조금 다름
	- enum에서는 값을 그대로 넣어줘도 됐지만, enum class에서는 class 안에있는 내용을 넣어주거나 사용해야되도록 바뀜
```C++
//이전
enum DRAGON_PATTERN
{
	BREATH,
	IDLE,
	ATTACK,
	TRACING,
	DIE,
};
DRAGON_PATTERN dragon = BREATH;

//현재
enum class DRAGON_PATTERN
{
	BREATH,
	IDLE,
	ATTACK,
	TRACING,
	DIE,
};

DRAGON_PATTERN dragon = DRAGON_PATTERN::BREATH;
```
<details>
<summary>Why</summary>

enum에서는 그냥 enum의 있는 값을 사용 가능<br>
이때문에 이름은 다르지만 enum안의 값들이 같거나 하는 등에 대해 문제가 생김<br>
ex) enum DRAGON_PATTERN{BREATH}; enum  KOOPA_PATTERN{BREATH};
(어떤 enum의 값을 컴퓨터 입장에서 사용해야하는지 모르는 문제 발생)<br>
하지만 enum class는 해당 enum class안에 있는 특정 값을 사용하게 하므로써 이를 방지<br>
ex) enum calss DRAGON_PATTERN{BREATH}; enum calss KOOPA_PATTERN{BREATH};<br>
DRAGON_PATTERN dragon = DRAGON_PATTERN::BREATH;

</details>
--------------------------------
# 형변환(Type Casting)
- 정의
	- 데이터의 형태를 변환하는 것
## 명시적 형변환(Explicit Type Casting) 
- 정의
	- 사용자가 직접 형변환을 지정하는 것
	- 강제 형변환을 명시적 형변환이라 함
```C++
enum class KOOPA_PATTERN
{
	ATTACK,
	TRACING,
	DIE,
	HIT,
	HEAL,
	STUN,
	IDLE,
};

enum class DRAGON_PATTERN
{
	BREATH,
	IDLE,
	ATTACK,
	TRACING,
	DIE,
};

int main()
{
	KOOPA_PATTERN Koopa = KOOPA_PATTERN::IDLE;
	Koopa = (KOOPA_PATTERN)DRAGON_PATTERN::BREATH;
	switch (Koopa)
	{
	case KOOPA_PATTERN::ATTACK:
		cout << "ATTACK" << endl;
		break;
	case KOOPA_PATTERN::TRACING:
		cout << "TRACING" << endl;
		break;
	case KOOPA_PATTERN::DIE:
		cout << "DIE" << endl;
		break;
	case KOOPA_PATTERN::HIT:
		cout << "HIT" << endl;
		break;
	case KOOPA_PATTERN::HEAL:
		cout << "HEAL" << endl;
		break;
	case KOOPA_PATTERN::STUN:
		cout << "STUN" << endl;
		break;
	case KOOPA_PATTERN::IDLE:
		cout << "IDLE" << endl;
		break;
	default:
		cout << "DEFAULT" << endl;
		break;
	}
}
//ATTACK 출력
//(KOOPA_PATTERN)DRAGON_PATTERN::BREATH 이런식으로 명시해서 타입을 변환하는 것
```
## 암시적 형변환, 묵시적 형변환(Implicit Type Conversion)
- 정의
	- 자동 형변환을 해주는 것'
	- 암시적 형변환' or '묵시적 형변환' 이라한다
```C++
	enum NUMBER
	{
		ONE = 1,
		TWO,
		THREE,
		FOUR,
		FIVE
	};
int main()
{
	int iNumber = ONE + TWO;
	//위의 코드는 사실상 아래와 같은 일어남
	//int iNumber = (int)(ONE + TWO);
	//따라서 명시적으로 하지 않고도 형태가 변환하는 것을 암시적 형변환이라 한다
}
```
### 문제) eNumber의 출력되는 값은?
```C++
	NUMBER eNumber = ONE + TWO;

	cout << eNumber << endl;
```
<details>
<summary>정답</summary>

NUMBER의 변수에 int로 초기화 할 수 없다는 문제가 발생<br>
즉 형변환이 실패<br>
그 이유는 컴퓨터가 ONE + TWO가 1+2 = 3을 eNumber에 저장해야 하는지<br>
enum안의 THREE를 저장해야 하는지 알 수 없음<br>
그래서 type casting 오류가 뜨게됨<br>
올바르게 사용하려면 NUMBER eNumber = (NUMBER)(ONE + TWO);<br>
이렇게 명시적 형변환을 통해 저장해줘야함
</details>

### 문제) 아래 코드에서 출력될 값은?
```c++
float fValue = 1.2;

if (fValue == 1.2)
{
	cout << "참" << endl;
}
else
{
	cout << "거짓" << endl;
}
```
<details>
<summary>정답</summary>

거짓이 출력<br>
1.2는 double형으로 float 변수안에 값이 저장될 때 형변환이 필요<br>
이때 자료형이 큰 데이터가 작은 데이터에 형변환 되어 좁은변환(Narrowing Conversion) 발생<br>
이때 데이터가 저장되면서 데이터 손실이 발생할 수 있음<br>
그렇기 때문에 fvalue == 1.2가 아닌 값이 저장이 됨<br>
또한 실수는 값을 저장할때 부호, 지수, 가수 구조로 저장됨<br>

</details>
## 요약
- Type Casting(강제 형변환):
	- 프로그래머가 해당 언어의 Casting 연산자를 사용하여 기존 Data Type을 다른 Data Type으로 의도적으로 변환하는 작업.
- Type Conversion(자동 형변환):
	- Compiler가 또는 Interpreter 등을 통해 Compile Time, Run Time 동안 자동으로 다른 Data Type으로 변환되는 작업.
## **<font color="#ff0000">실제 Casting!!</font>![[Pasted image 20251217160407.png]]
- 정의
	- Data Type이라는 것은 Memory에 올라간 Instance의 해당 Bit들의 집합을 Data Type마다 Bit를 해석하는 방식에 따라 서로 다른 Data Type으로 자료 해석이 되는 것이다.
	- 이런 Data Type을 Assignment 시킬 때 내가 원하는 Type으로 Bit의 값을 그 순간에만 인식시키는 것.
	- 실제로는 해당 데이터로 바뀐 복사본의 임시 객체가 생성되는 것이지만 현재로서는 몰라도 된다.
		- 실제로는 Temporary Object가 생겨 이 값을 Assignment의 주체로 사용.
			- ex) char cTest = 'A
			  int iNumber = (int)cTest;
			- cTest는 형변환 이후에도 char형 Data Type이다.
- Format:
	1. C언어 문법(C Style)
		- (Data Type)Value;
	2. C++ 문법(C++ Style)
		1. static cast:
			- 일반적인 형변환을 수행하기 위해 사용하는 명시적 형변환.
			- Compile Time에 Type Safety(타입 안전성 검사)를 수행하며, Compiler가 지원하는 Implicit Type Conversion이 가능한 경우 사용할 수 있다.
			- 서로 관련된 타입 사이의 형변환 (int - enum, Base Class Pointer - Derived Class Pointer, ...)
				- (Base Pointer to Derived Pointer) or (Base Reference to Derived Reference)의 변환
				- Digit(정수형) - Enumerator(열거형)의 변환
				- Pointer와 Digit 사이의 변환(주의를 요함)
				- Pointer to Member Function(멤버 함수 포인터) - Void Pointer(일반 포인터)의 변환
		2. dynamic cast
			- class는 부모 자식 관계를 맺어줄 수 있다.
			- 부모 자식간 형변환을 할 때 부모 자식관계가 맞으면 정상적으로 형변환이 되고, 부모 자식 관계가 아니라면 nullptr을 반환한다.
		3. const cast
			- const의 상수성을 없애는 형변환
		4. reinterpret cast
			- Pointer 자료형끼리의 강제 형변환(C Sytle의 Casting처럼 강제하기 때문에 Type Safety를 보장하기 어렵다.)
			- 보다 낮은 수준의 형변환을 수행하기 위해 사용한다.
			- 이 형변환은 일반적인 형식의 제한을 무시하고 주어진 Pointer나 Reference를 다른 Pointer나 Reference로 해석한다.
			- 잘못된 사용은 정의되지 않은 동작(Undefined Behavior)을 초래할 수 있으므로 주의해야 한다.
			- reinterpert_cast는 Pointer와 Reference 간 변환을 지원하며, 데이터의 실제 Bit Pattern을 유지하면서 Type을 변경할 수 있다.
				- ex) int* -> char*		or		void* -> other*
			- 이 Cast는 Type Safety를 보장하지 않으며 잘못된 사용은 시스템에 종속적이며 정의되지 않은 동작을 초래할 수 있다.
			- reinterpret_cast는 enum class->enum class 끼리의 변환은 지원하지 않는다.
			- 주소(포인터)끼리만 형변환에 메모리 해석 변경용으로 사용한다.
### static cast, reinterpret cast 차이 요약: 
- static - 일반적인 형변환, reinterpret - 낮은 수준의 형변환 (제약을 무시)
- 실제로 reinterpret cast가 static cast가 하는 casting을 대체 가능하지만 Type Safety문제로 권장되지 않는다.
--------------------------
# 난수
- Random Number(난수):
	- 임의의 수, 무작위 수
- 난수를 만들어주는 함수:	
	- rand()
- 실제 동작하는 rand() 원리
	- current = (previous * mc + ac) % mo
	- previous 값이 최초 기준 1로 고정되어있기 때문에 언제나 같은 값이 나옴
	- 고정 값을 변경해주는 함수 = srand(unsigned int Seed)
		- 하지만 Seed를 변경해도 늘 같으므로 현재 시간을 넣어 조금더 예측하기 힘들게 만듦
		- 이때 사용하는 것이 time()함수임
		- time함수는 time_t* const Time 값이 들어가는데 time_t는 사실상 long long(__ int64)이다
		- 그래서 해당 변수로 된 주소를 넘겨주면 그 값으로, 해당 값이 nullptr로 아무것도 없으면 시간을 반환해준다
------------------
# 숙제 
1. 확률 만들기
```c++
int iUpgrade;
cout << "Upgrade할 장비의 단계를 입력해주세요: ";
std::cin >> iUpgrade;

float fPercent = rand() % 10001 * 0.01f;

/*
	확률

	Item Stage: 1 ~ 3	100%
	Item Stage: 4 ~ 6	 40%
	Item Stage: 7 ~ 9	  1%
*/

cout << "Upgrade: " << iUpgrade << endl;
cout << "Percent: " << fPercent << endl;

if (iUpgrade <= 3)
{
	cout << "강화 성공!!!" << endl;
	cout << iUpgrade++ << "단계 아이템이 " << iUpgrade << "단계가 되었습니다." << endl;
}
else if (4 <= iUpgrade && iUpgrade <= 6)
{
	if (fPercent <= 40.f)
	{
		cout << "강화 성공!!!" << endl;
		cout << iUpgrade++ << "단계 아이템이 " << iUpgrade << "단계가 되었습니다." << endl;
	}
	else
	{
		cout << "장비가 한순간 빛이 났지만 여신의 품으로 돌아갔습니다." << endl;
	}
}
else if (7 <= iUpgrade && iUpgrade <= 9)
{
	if (fPercent <= 1.f)
	{
		cout << "강화 성공!!!" << endl;
		cout << iUpgrade++ << "단계 아이템이 " << iUpgrade << "단계가 되었습니다." << endl;
	}
	else
	{
		cout << "장비가 한순간 빛이 났지만 여신의 품으로 돌아갔습니다." << endl;
	}
}
else
{
	cout << "강화할 수 있는 단계가 아닙니다." << endl;
}
```
1. switch문을 사용(if 없이)
```c++
switch (iUpgrade)
{
case 1:
case 2:
case 3:
	cout << "강화 성공!!!" << endl;
	cout << iUpgrade++ << "단계 아이템이 " << iUpgrade << "단계가 되었습니다." << endl;
	break;
case 4:
case 5:
case 6:
	switch (fPercent <= 40.0f)
	{
	case 1:
		cout << "강화 성공!!!" << endl;
		cout << iUpgrade++ << "단계 아이템이 " << iUpgrade << "단계가 되었습니다." << endl;
		break;
	default:
		cout << "장비가 한순간 빛이 났지만 여신의 품으로 돌아갔습니다." << endl;
		break;
	}
	break;
case 7:
case 8:
case 9:
	switch (fPercent <= 1.0f)
	{
	case 1:
		cout << "강화 성공!!!" << endl;
		cout << iUpgrade++ << "단계 아이템이 " << iUpgrade << "단계가 되었습니다." << endl;
		break;
	default:
		cout << "장비가 한순간 빛이 났지만 여신의 품으로 돌아갔습니다." << endl;
		break;
	}
	break;
default:
	cout << "강화할 수 있는 단계가 아닙니다." << endl;
	break;
}
```
