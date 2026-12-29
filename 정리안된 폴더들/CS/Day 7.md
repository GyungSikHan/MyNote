# Constant Number(상수)
- 정의
	- 변하지 않는 수
	- 변수 선언시 상수로 만들 수 있다
- 상수 만들기
	- 상수는 선언과 동시에 값을 지정해줘야 한다(Initializer 초기화)
	- ex) const int iNumber = 10;  const int iNumber(10);
>[!Note]
>10, 30 같은 수학에서의 상수는 CS에선 리터럴 넘버라(Literal Number) 는 명칭을 갖음

# 변수에 다른 진수 넣기
- 16진수
	- Literal Number앞에 0x가 붙으면 (0x......) 16진수를 의미한다
- 8진수
	- Literal Number앞에  0이 붙으면 (0......)  8진수를 의미한다.
- 2진수
	- Literal Number앞에 0b가 붙으면 (0b......)  2진수를 의미한다.

## Bit 마스킹을 이용한 최적화 기법
```c++
int iValue1 = 241;
int iValue2 = 30425;

cout << "Value1: " << iValue1 << endl;
cout << "Value2: " << iValue2 << endl << endl;
```
- 위의 코드는 총 8Byte를 활용해 두개의 값을 출력했다
- 하지만 4Byte로 두개의 값을 출력해보자
```c++
int iValue = 241;
iValue <<= 16;

iValue |= 30425;

cout << "Value1: " << ((iValue >> 16) & 0xffff) << endl;
cout << "Value2: " << (iValue & 0xffff) << endl << endl;
```
- 이처럼 총 32비트의 메모리안에 16비트씩 값을 넣어 4Byte에 2개의 값을 저장하고 출력할 수 있다
# 숙제
- 4Byte를 1Byte씩 쪼개서 Data를 저장.				4개의 데이터 저장
	- 1Byte씩 묶어서 사용하기 위해 1Byte가 8Bit이므로 왼쪽 shift연산자를 사용해 8씩 왼쪽으로 넘겨 값을 저장
	- 출력할때 Data값에서 8Bit 단위로 값을 찾아오기위해 32-8*n 만큼 오른쪽 shift연산자를 통해 값을 가져옴
	- 이후 0xff와 And연산 즉 16Bit가 모두 채워져 있는 값과 And연산을 통해 혹시모를 오른쪽 Shift연산에서 부호비트를 가져와 값이 달라지는 것을 방지
```C++
int data = 255;
data <<= 8;
data |= 240;
data <<= 8;
data |= 22;
data <<= 8;
data |= 177;
cout << "data " << ((data >> 24) & 0xff) << endl;
cout << "data1 " << ((data >> 16) & 0xff) << endl;
cout << "data2 " << ((data >> 8) & 0xff) << endl;
cout << "data3 " << (data & 0xff) << endl;
```
- 4Byte를 0.5Byte(4bit)씩 쪼개서 Data를 저장.		8개의 데이터 저장
	- 0.5Byte씩 묶어서 사용하기 위해 0.5Byte가 4Bit이므로  왼쪽 shift연산자를 사용해 4씩 왼쪽으로 넘겨 값을 저장
	- 출력할때 Data값에서 4Bit 단위로 값을 찾아오기위해 32-4*n 만큼 오른쪽 shift연산자를 통해 값을 가져옴
	- 이후 0xf와 And연산 즉 8Bit가 모두 채워져 있는 값과 And연산을 통해 혹시모를 오른쪽 Shift연산에서 부호비트를 가져와 값이 달라지는 것을 방지
```C++
int data = 15;
data <<= 4;
data |= 12;
data <<= 4;
data |= 1;
data <<= 4;
data |= 10;
data <<= 4;
data |= 2;
data <<= 4;
data |= 11;
data <<= 4;
data |= 0;
data <<= 4;
data |= 13;

cout << "data1 " << ((data >> 28) & 0xf) << endl;
cout << "data2 " << ((data >> 24) & 0xf) << endl;
cout << "data3 " << ((data >> 20) & 0xf) << endl;
cout << "data4 " << ((data >> 16) & 0xf) << endl;
cout << "data5 " << ((data >> 12) & 0xf) << endl;
cout << "data6 " << ((data >> 8) & 0xf) << endl;
cout << "data7 " << ((data >> 4) & 0xf) << endl;
cout << "data8 " << (data & 0xf) << endl;
```
>[!Note]
>왜 0xffff,0xff,0xf를 사용했느냐??
>16진수에서 f하나는 2진수의 4개의 Bit가 모두 1인 값인 15이다
>그래서 f 하나당 4개의 Bit를 사용한다
> 0xffff은 00000000 00000000 11111111 11111111
>0xff은 00000000 00000000 00000000 11111111
>0xf은 00000000 00000000 00000000 00001111

