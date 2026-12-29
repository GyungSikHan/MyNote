# 선택 정렬
```C++
for (int i = 0; i < DECK - 1; i++)
{
	// 현재 위치를 최소 인덱스로 가정
	int iMinIdx = i;

	// 최소 값을 찾는다.
	for (int j = i + 1; j < DECK; j++)
	{
		// 더 작은 값을 찾으면 index 갱싱
		if (iPlayer[j] < iPlayer[iMinIdx])
			iMinIdx = j;
	}
	
	if (iMinIdx != i)
	{
		int iTemp = iPlayer[i];
		iPlayer[i] = iPlayer[iMinIdx];
		iPlayer[iMinIdx] = iTemp;
	}
```

# 삽입 정렬
```C++
for (int i = 1; i < DECK; i++)
{
	int key = iPlayer[i];
	int j = i - 1;

	while (j >= 0 && iPlayer[j] > key)
	{
		iPlayer[j + 1] = iPlayer[j]; 
		j--;
	}

	iPlayer[j + 1] = key;
}
```

# 버블 정렬
```C++
for (int i = 0; i < DECK - 1; i++)
{
	for (int j = 0; j < DECK - 1 - i; j++)
	{
		if (iPlayer[j] > iPlayer[j + 1])
		{
			int iTemp = iPlayer[j];
			iPlayer[j] = iPlayer[j + 1];
			iPlayer[j + 1] = iTemp;
		}
	}
}
```

# 최적화된 버블 정렬
```C++
for (int i = 0; i < DECK - 1; i++)
{
	bool bSwapped = false;
	for (int j = 0; j < DECK - 1 - i; j++)
	{
		if (iPlayer[j] > iPlayer[j + 1])
		{
			std::swap(iPlayer[j], iPlayer[j + 1]);
			bSwapped = true;
		}
	}

	if (!bSwapped)
		break;
}
```
- 버블 정렬에서 이미 정렬된 상태로 정렬을 하지 않아도 되는 문제가 발생할 수 있음
- 이러한 문제를 보완하기 위해 체크를 정렬을 안해도 되는지 판단해서 안해도 된다면 정렬이 됐다 판단하고 정렬을 끝냄

# 빠르게 정렬을 만들어야할때 꿀팁
- 이 코드 외워놓으면 정렬을 빠르게 만들어야할때 좋음
```C++
for (int i = 0; i < DECK; i++)
{
	for (int j = i + 1; j < DECK; j++)
	{
		if (iPlayer[i] > iPlayer[j])
		{
			int iTemp = iPlayer[i];
			iPlayer[i] = iPlayer[j];
			iPlayer[j] = iTemp;
		}
	}
}
```