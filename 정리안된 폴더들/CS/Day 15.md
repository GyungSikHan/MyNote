- 배열
	- 특정 데이터 타입의 여러 개의 변수를 한번에 할당할 수 있는 기능.
	- Format:				
		- DataType ArrayName[Count];
		- Count는 빈공간으로 둬도 가능
	- Array의 특징
		- 메모리에 할당될 때 그 Array의 Instance는 연속된 메모리 공간의 주소에 할당이 된다.
		- Array는 index를 사용해서 원하는 부분에 Access하여 사용할 수 있다.
		- Index는 0 ~ (N-1)까지 존재하며 N은 Array 전체의 개수.
		- ex) 7개 크기의 Array를 선언한다면 Array는 0 ~ 6까지의 7개의 Index를 가지게 된다.
	- Array Name:
		- Array Name은 Memory에 할당된 Instance의 주소.
	- Index의 실제 의미
		- Array의 Memory Instance의 시작 주소로부터 해당 Element의 Data Type 만큼의 상대적인 거리 값.
- Array[0]은 *(Array + 0)임
- 초기화 하지 않고 배열을 출력하면 쓰레기 값이 나옴


- 다차원 배열
	- 사실 다차원 배열은 없다
	- 이차원 배열
		- int arr[4][10]{{1,2,3}, {4,5,6}};
		- 이런 이차원 배열이 있을때 우리는 10개짜리 방이 4층으로 존재한다고 논리적으로 배웠다
		- 하지만 물리적 구조는 10개짜리 배열이 4개가 연속적으로 있는 것이다
		- 따라서 int형 정수를 10개를 연속으로 저장하는 배열이 4개 연속적으로 있는 것
	- 다차원 배열들도 그렇다
	- 또한 다차원 배열의 요소의 개수: 해당 선언된 모든 수의 곱이고, C언어의 배열은 행렬처럼 사용하기 위해 이런식으로 사용하는 것이다
	  
	- 다차원 배열은 연속된 메모리에 할당되어 있다.
	- 인간의 이해를 위해 논리적인 구조로 설명하기 위해서 입체 그림으로 그렸지만 실제 물리적인 구조는 모두 연속적인 구조로 할당되어 있다.

# 문제 1
- 2차원 배열이 1차원 배열이였더라면 1차원 배열의 index 값을 해당 2차원 배열에 넣기
```c++
	for (int i = 0; i < sizeof(iTest) / sizeof(int); i++)
	{
		iTest[i / 14][i % 14] = i;
	}


	for (int i = 0; i < 5; i++)
	{
		for (int j = 0; j < 14; j++)
		{
			iTest[i][j] = i * 14 + j;
		}
	}
	// 2차원
	int iTestArray2[3][4] = {};
	for (int y = 0; y < 3; y++)
	{
		for (int x = 0; x < 4; x++)
		{
			iTestArray2[y][x] = y * 4 + x;
			cout << iTestArray2[y][x] << "\t";
		}
		cout << endl << endl;
	}
```
- 3차원 배열
```c++
	int iTestArray3[2][3][4] = {};
	for (int z = 0; z < 2; z++)
	{
		for (int y = 0; y < 3; y++)
		{
			for (int x = 0; x < 4; x++)
			{
				iTestArray3[z][y][x] = z * (3 * 4) + y * 4 + x;
				cout << iTestArray3[z][y][x] << "\t";
			}
			cout << endl << endl;
		}
		cout << endl << endl << endl << endl;
	}
```

# 문제 2
- 아래 코드중 더 빠른것은? 1. 1이 빠르다, 2. 2가 빠르다, 3. 똑같다
```c++
int iQuestion[10][10] = {};

// 1
for (int i = 0; i < 10; i++)
{
	for (int j = 0; j < 10; j++)
	{
		cout << iQuestion[i][j] << "\t";
	}
	cout << endl << endl;
}
cout << endl << endl << endl << endl;


// 2
for (int i = 0; i < 10; i++)
{
	for (int j = 0; j < 10; j++)
	{
		cout << iQuestion[j][i] << "\t";
	}
	cout << endl << endl;
}
cout << endl << endl << endl << endl;

```
- 1번이 더 빠르다
- 그 이유는 캐시의 지역성(Locality of Reference)때문이다
- CPU 입장에서 RAM의 값을 읽고 쓰는것도 느리다
- 그래서 캐시 메모리를 사용하는데 이때 캐시 메모리(l1,l2,l3가 있고 위로 올라갈수록 속도 빠르고 메모리 적다)에 저장하는 조건은 시간 지역성과 공간 지역성이 있는데 이중 공간 지역성의 특성 때문에 그 주변의 주소를 저장하는 1번이 계속해서 RAM에 접근해서 값을 읽어와야 하는 2번에 비해 빠르다 
- 즉 이론보다 현실적인 부품 문제 때문에 생기는 오류이다

- 캐시의 지역성(Locality of Reference)
	- 시간 지역성 (Temporal Locality)			
		- 최근에 접근한 데이터는 곧 다시 접근될 가능성이 높다
		- 그래서 이를 캐시 메모리에 저장해 놓고 사용한다
	- 공간 지역성 (Spatial Locality)			
		- 어떤 주소를 접근하면 그 근처 주소도 곧 접근될 가능성이 높다
		- 그래서 그 주변의 주소도 캐시 메모리에 저장해 놓는다
