# String
- 정의
	- 문자열이라는 자료형은 존재하지 않음
	- string은 자료형이 아닌 std안에 있는 Calss로 이뤄져 있음
	- 사실상 문자열은 char의 배열임

# 문자열 함수
- strcpy(char* \_Destination, char const* \_Source)
	- 문자열 복사 함수
	- 복사한 값을 저장할 char배열과 복사할 문자/문자열 또는 char배열을 넣는다
	- 문제
		- error C4996: 'strcpy': This function or variable may be unsafe. Consider using strcpy_s instead. To disable deprecation, use _CRT_SECURE_NO_WARNINGS. See online help for details.
		- 해당 함수를 사용하다 MS에서 문제를 발견하여 에러를 띄우게 됨
	- 해결
		- strcpy_s를 사용하도록 권고하도록 함
		- c/c++의 경고보안수준을 낮춤
		- \#pragma warning(disable:4996) 처럼 전처리기로 처리
		- \#define \_CRT_SECURE_NO_WARNINGS 로 처리해도됨 - 이때 주의할점은 iostream이든 그안에 포함된 헤더든 어딘가에 오류를 띄우라는 ifdef이 있으므로 그 위에 적혀있어야함
- strcpy 
	- 문자열을 복사하는 함수.
- strlen
	- 문자열의 길이를 구하는 함수.
- strcat
	- 문자열을 이어붙이는 함수.
- strcmp
	- 문자열을 비교하는 함수.

# 문제 1
- 아래 코드의 실행값
```c++
char szName[NAME_SIZE];
szName[0] = 'S';
szName[1] = 'm';
szName[2] = 'i';
szName[3] = 't';
szName[4] = 'h';
szName[5] = '\0';
std::cout<<szName<<endl;
```
-  smith?????이 나옴
- 이유는 초기화 하지 않은 값.....
- 발생하지 않게 하려면 문자의 맨 마지막에 '\0'(널문자 - 아스키코드상 0에 해당) 넣어야함
- 컴퓨터 입장에서는 사용자가 넣어준 의미 있는 값인지, 의미 없는 값인지 판단할 수 없으므로 이를 알려주기 위해 널문자를 사용해 이를 알려줘야한다
- \0, 0, NULL, false, 1>2, 1>>1 모두 가능하다
# 문제 2
- szName의 문자열 길이는?
```c++
strcpy_s(szName, "黃철순은 Jingman");의 문자열 길이
cout << strlen(szName) << endl;
```
- 문자는 영미권에서 사용되지 않으면 전부 2Byte를 사용
- 따라서 해당 문자열의 길이는 16임
# NULL vs nullptr
- NULL
	- C언어에선 주소를 의미하는 아무것도 가르키지 않는다의 의미
	- C++에서는 정수 0을미 
- nullptr
	- C의 NULL역할을 C++에서 함

# Character Set의 차이
- 우리가 지금까지 사용한 방식은 2Byte 문자를 알아서 Array 2칸에 할당을 해주는 형식을 MultiByte Character Set.
- 모든 문자를 2Byte로 할당을 해주는 형식을 UniCode Character Set은 wchar_t가 이 방식을 사용

- UniCode Character Set을 사용하는 이유
	- 전세계 문자를 모두 표현하지 못해 이를 2Byte로 늘려서 표현하도록 하기 위함
	- wchar_t data = L'황';
	- 하지만 이 역시 모든 문자를 표현하지 못하므로 현재 이 bit set은 한국어(다른 나라 언어)등으로 표현할것이다에 대한 정보를 나타내줘야함 
	- std::wcout.imbue(std::locale("Kor"));
	- 이를 출력하기 위해선 std::wcout를 사용해야함
- Unreal
	- TCHAR, TEXT("")는 사실 wchar임
	- MultiByte, UniCode중 UniCode로 설계를 한 이유는 좋은 설계는 사용할때 실수하긴 어렵고 사용하기엔 쉬운 설계를 말하는데 이를 지키기 위해 UniCode로 사용

# \#ifdef 
- format
```C++
#define DEBUG 10

#ifdef DEBUG
int a = 10;
#else
int b = 20;
#endif
```
- 사전에 DEBUG가 정의되어 있었으면 해당 아래 코드를 실행하고 그렇지 않으면 else 밑에 코드를 실행
- 이러한 이유로 TCHAR는 속성에 고급 - 문자집합을 보면 유니코드 문자 집합을 사용하므로 WCHAR이고 WCHAR는 wchar_t이다
- 이를 멀티바이트로 바꾸면 char로 돌아감

# \#pragma once
- 링크단계에서 중복 헤더를 하나만 포함시키겠다는 의미가 아님
- include 포함 관계에서 하나만 포함하겠다는 의미임
- 하나의 cpp 안에서 동일한 헤더 파일을 한번만 포함시키겠다는 의미!!!
- 꼭 단일 cpp안에서임, 전체 프로젝트 단위가 아니고!!!

# 장문 이어붙이기
- getline
	- format: cin.getline(char* \_Str, std::streamsize _Count)
	- 이땐 cin을 사용하면 안됨
	- 그 이유는 cin은 해당 변수에 값을 넣기위해 내부적으로 임시로 담고있을 버퍼를 만들어 그 버안에 보관하고 있다가 버퍼가 닫히는 순간 변수에 값을 넘긴다
	- 이때 닫히는 순간은 개행 문자인데 이때 띄어쓰기 등을 포함시키면 cin안의 버퍼에 해당개행 문자가 남아 다음 cin에 문제가 생긴다(이는 추후에 정리할 예정)
	- 따라서 해당 함수를 사용하여 이를 해결

# 문자열 비교 함수
- strcmp
	- strcmp 함수에서 두 문자열이 같을 때 0을 반환하는 이유는 C 표준 라이브러리의 설계 때문.
	- strcmp 함수는 문자열을 비교하여 **사전적 순서(lexicographical order)**에 따라 두 문자열의 차이를 반환.
