# while 문
- 정의
	- Iteration(Loop) Statement의 한 종류
	- 조선식이 참인 동안 반복적인 코드를 실행하는 문법
- format
```c++
while(codition)
{
	Statement
}
```
## 문제
```
rand()에서 배운 아이템 강화

1단계부터 시작해서 10단계까지 실패시 아이템 단계 하락, 성공시 아이템 단계 상승으로
총 10단계가 될 때까지 도전하는 프로그램을 만드세요.

아이템 확률은 '단계별로 모두 다르게 설정'을 하도록 하고,

확률

	Item Stage

	1: 90%
	2: 80%
	3: 70%
	4: 60%
	5: 50%
	6: 40%
	7: 30%
	8: 20%
	9: 10%

중간에 강화하지 않거나 아이템이 10단계가 되었다면 프로그램을 종료.

강화하시겠습니까?
	1. 예
	2. 아니오

선택을 입력받아서 실행하도록 구현.

1, 2가 아닌 다른 값을 입력받았을 때 '잘못된 값을 입력하였습니다.' 출력 후 다시 입력받도록 실행
```
- 정답
```C++
unsigned int iItem = 1;
srand(time(nullptr));
while (true)
{
	int iInput = 0;
	int iData = 0;

	int iRand = rand() % 101;

	cout << "강화하시겠습니까?" << endl;
	cout << "1. 예" << endl;
	cout << "2. 아니오" << endl;
	cin >> iInput;

	if (iInput == 2)
	{
		break;
	}
	else if (iInput != 1)
	{
		cout << "잘못된 값을 입력하였습니다." << endl;
		continue;
	}

	cout << "randon " << iRand << endl;
	cout << "강화 단계를 입력하세요. 1~9" << endl;
	cin >> iData;
	iRand = iRand / 10;
	switch (iRand)
	{
	case 1:
		if (1 <= iData && iData <= 9)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 2:
		if (1 <= iData && iData <= 8)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 3:
		if (1 <= iData && iData <= 7)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 4:
		if (1 <= iData && iData <= 6)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 5:
		if (1 <= iData && iData <= 5)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 6:
		if (1 <= iData && iData <= 4)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 7:
		if (1 <= iData && iData <= 3)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 8:
		if (1 <= iData && iData <= 2)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	case 9:
		if (1 == iData)
		{
			cout << "강화 성공!! 아이템이 " << iItem++ << "에서 " << iItem << "으로 " << endl;
			break;
		}
	default:
		cout << "강화에 실패했습니다. 아이템이 " << iItem-- << "에서 " << iItem << "으로..." << endl;
	}

	if (iItem == 0)
	{
		cout << "무기 파괴!!" << endl;
		break;
	}
}
```
-------------
# Do While 
- 정의 
	- Iteration(Loop) Statement의 한 종류
	- 일단 최초 한번은 실행을 하고(do), 그 후에 조건식을 체크하여 반복적으로 코드를 실행하는 문법
- format
```c++
do{
statement;
}while(condition);
```
## 문제) do while문을 흉내내는 whilea문 만들기
```c++
bool bEnable = true;
while (bEnable || (iNumber > 0))
{
//	if (bEnable)
		bEnable = false;

	cout << iNumber << endl;
}

while (true)
{
	cout << iNumber << endl;
	if (iNumber > 0)
		continue;

//	else
		break;
}

bool isLoop = true;
while (isLoop)
{
	cout << iNumber << endl;
	if (iNumber > 0)
		isLoop = true;
	else
		isLoop = false;
}

bool bLoop = true;
while (bLoop)
{
	cout << iNumber << endl;
	// iNumber > 0 ? bLoop = true : bLoop = false;
	// bLoop = iNumber > 0 ? true : false;

	bLoop = iNumber > 0;
}
```
---
# 숙제 Rock Paper Scissors 만들기