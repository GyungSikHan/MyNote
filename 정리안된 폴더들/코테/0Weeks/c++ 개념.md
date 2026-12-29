# 컨테이너
- 여러가지 의미로 쓰이지만 여기선 C++에서 제공하는 자료구조
- 종류
	- 시퀀스 컨테이너
		- 데이터를 단순히 저장해 놓는 자료구조
		- array, vector, deque, forward_list, list 등
	- 연관 컨테이너
		- 자료가 저장됨에 따라 자동 정렬이 되지 않는 자료구조
		- unordered_set, unordered_map, unordered_multiset, unordered_multimap 등
	- 컨테이너 어댑터
		- 시퀀스 컨테이너를 이용해 만든 자료구조
		- statck, queue는 deque로 만들어져 있으며, prority_queue는 vector를 이용해 힙 자로구조로 만듦
# 펑터
- 함수 호출 연산자를 오버로드하는 클래스 인스턴스

# 입력
- cin
	- 개행문자 직전까지 입력
- scanf
	- 자료형에 따라 %d, %f, %c, %l등 다름
- getline
	- cin이 개행문자 직전까지 받지만 원하는 구분 문자 전까지 입력을 받고싶을때 사용
	- getline(iostream 객체, value, 구분문자), cin.getline(value, length, 구분문자)
	- getline은 cin등을 통해 string을 입력, cin.getline은 char 배열에 값을 입력할때 보통 쓰인다
- cin, getline 혼합 사용시 주의점
	- 문제점
		- cin은 개행문자 직전까지 값을 저장하고 개행문자는 입력 버퍼에 남겨놓는다
		- 그리고 다음 cin이 들어오면 개행문자는 무시한다
		- 하지만 getline은 개행문자도 값으로 저장이 가능하고, 구분 문자와 같은 개행 문자를 만나면 입력을 종료한다
		- 그렇기 때문에 cin에서 남은 입력버퍼 안에 개행 문자와 만나면 getline의 입력이 바로 종료되거나 의도치 않게 종료될 위험이 있다
	- 해결법
		- cin다음 getline전 string bufferflush같은 변수를 만들어 버퍼를 초기화 해준다
		- ~~~
		  #include <limits> 안에있는cin.ignore(numeric_limits<streamsize>::max(), '\n'); 사용하여 입력 버퍼안에 값을 초기화 해준다
		  cin.ignore()를 통해 입력버퍼 맨 앞 하나를 지워준다
		  ~~~
# 출력
- cout
	- c++ 기본 출력
	- 실수 타입 출력시  cout<<fixed<<setprecision(value)를 통해 value의 갯수만큼 소수점을 출력 가능
- printf
	- 출력 변수의 자료형에 따라 scanf처럼 포멧이 다름

# string 팁
- 배열로 접근해 저장
	- string s{};에 $s[0]$ = ‘c’등으로 index 접근하여 저장 가능
- += 을 통해 저장
	- s+=“dfs” 를 통해 s에 저장된 문자열 뒤에 추가로 문자열을 더할 수 있다
- push_back()
	- index 접근하듯이 push_back을 통해 문자를 저장할 수 있다
- begin()
	- 문자열의 첫번째 요소를 가르키는 이터레이터를 반환
- end()
	- 문자열의 마지막 요소 그 다음을 가르키는 이터레이터 반환
- size()
	- 문자열 사이즈 반환
	- O(1)의 시간 복잡도
- insert(위치, 문자열)
	- 특정 위치에 문자열 삽입
	- O(n)
- erase(위치, 크기)
	- 특정 위치에 크기만큼 문자열 지움
	- O(n)
- pop_back()
	- 문자열 끝을 지움
	- O(1)
- find(문자열)
	- 특정 문자열의 위치를 반환
	- 찾지 못한경우 string::npos를 반환
	- 보통 O(N), 최악(N\*M)
- substr(위치, 크기)
	- 특정 위치에서 크기만큼 문자열 추출
	- O(N)
	- 크기를 넣지 않는다면 위치로부터 문자열 가장 끝자리까지 추출

# 유용한 함수들
- std::reverse()
	- void reverse(first, last);
	- 문자열을 거꾸로 뒤집는 함수
	- void 타입으로 원본 문자열을 first위치부터 last위치까지 뒤집는다
- split()
	- 문자열을 특정 문자열 기준으로 쪼개서 배열화 시키는 함수
	- STL에 존재하지 않고 구현해야 함
```c++
vector<string> solit(const string& input, string delimiter)
{
	vector<string> retsult;
	auto start = 0;
	auto end = input.find(delimiter);
	while(end != string::npos)
	{
		result.push_back(input.substr(start, end - start));
		start = end + delimiter.size();
		end = input.find(delimiter, start);
	}
	result.push_back(input.substr(start));
	return result;
}
```
- sizeof()
	- 컴파일 타임 연산자
	- 피 연산자의 메모리 크기(바이트 단위)를 반환
```C++
tip) sizeof(arr) / sizeof(arr[0])
```
- atoi(s.cstr())
	- 문자열 s를 정수 int로 변환하는 함수
	- const char* 타입의 C스타일 문자열을 int로 변환하기 때문에 string을 c_str()을 통해 C 스타일로 변경해야한다
	- 입력값이 정수가 아닌 문자열이라면 0을 반환
- stoi(s)
	- atoi()와 같은 기능을 하는 함수
	- string을 받아 정수 int를 반환
	- 입력값이 숫자로 변환이 불가능하다면 atoi와 다르게 에러를 띄움

# 자료형
- bool
	- 1byte
- int
	- 4byte
	- -2147483648~2147483647으로 약 20억까지 표현 가능
- long long
	- 8byte
	- -9223372036854775808~9223372036854775807으로 int로 20억이 넘어가는 케이스에서 사용

# 템플릿 클래스
- pair
	- 두개의 값을 하나의 변수에 담을 수 있게 해주는 클래스
	- std::pair<int, int> a; a.first; a.second; 
- tuple
	- 3개의 값을 하나의 변수에 담을 수 있게 해주는 클래스
	- std::tuple<int,int,int>a; get<0>(a); get<1>(a), get<2>(a);

# iterator
- \*(v.begin()+i)  : 시작 저점으로부터 i번째 떨어진 index에 접근한 뒤 해당 주소에 저장된 값 읽는 구조
- begin() : 컨테이너의 시작 위치 반환
- end() : 컨테이너의 끝 다음 위치 반환
- advance(iteraotr, cnt) : iterator를 cnt까지 증가시킴
- 이터레이터와 포인터 차이 : 
	- 이터레이터는 컨테이너의 범위 안에서 일부 요소를 카르키며 해당 요소들을 순회할 수 있는 개체, 컨테이너의 개체를 참조하는 것이기 때문에 이 자체를 제거 불가
	- 포인터는 변수 메모리 주소를 저장하는 개체로 포인터는 delete를 통해 포인터 제거 가능
- 이터레이터 = 일반화된 포인터?
	- 일반화는 여러 사례들의 공통되는 속성들을 일반적인 개념으로 추상화 하는 형태
	- 이터레이터는 컨테이너 구조나 컨테이너 안에 들어가 있는 요소의 타입과는 상관없이 컨테이너에 저장된 데이터를 순회하는 과정 담당, 즉 각각의 다른 요소들을 쉽게 탐색할 수 있게 “일반화”한 장치

# 코테에 자주 나오는 함수
- fill(), memset()
	- 배열을 초기화 할때 사용
	- -1,0으로 초기화 할때 memset이 약간 더 빠름
	- fill()
		- 모든 값을 원하는 값으로 초기화 가능
		- O(n)
		- fill(시작 값-first, 끝값-last, 초기화 하는 값 -val)
		- 모든 값이 아닌 일부 값 초기화 가능하지만 전체값 초기화 하는게 안전
		- 1차원 배열 초기화 : int arr\[10]; fill(a, a+10, 2);
		- 2차원 이상 배열 초기화: int arr\[10]\[10]; fill(&a\[0]\[0], &a\[0]\[0] + 10\*10, 2)
	- memset()
		- -1, 0으로만 초기화 가능
		- char형 하나의 문자로도 초기화 가능
		- 바이트 단위로 초화를 함
		- memset(배열 이름, 초기화 값, 배열의 크기)
- memcpy(), copy()
	- 어떤 변수를 깊은 복사를 할 때 사용
	- memcpy()는 Array 끼리 복사할때 copy()는 Array, Vector에 모두 쓰임
		- 앝은 복사와 깊은 복사
			- 얕은 복사(Shallow cpoy)는 메모리 주소값을 복사한 것이 아닌 복사한 배열을 수정하면 원본 배열이 수정되는 복사
			- 깊은 복사(Deep copy)는 새로운 메모리 공간을 확보해 완전히 복사해, 복사한 배열을 수정하면 원본 배열은 수정되지 않는 복사
	- memcpy()
		- 어떤 변수의 메모리에 있는 값들을 다른 변수의 "특정 메모리 값"으로 복사할 때 사용
		- Array를 깊은 복사할때 사용
		- void* memcpy(void* dest, const void* source, size_t num)
		- vector에서도 사용이 가능하지만 Trivially Copyable 타임인 경우 함수 자체가 제대로 동작하지 않아 함수 자체가 제대로 동작하지 않으므로 dest를 변경하면 원래 source도 변경이 된다
			- src가 가리키는 객체로부터 dest가 가리키는 객체로 바이트 단위로 count만큼 복사하는데, 객체들이 겹치거나 단순 복사가 가능하지 않은 경우(Trivially Copyable) 올바르게 함수가 동작하지 않음
	- copy()
		- memcpy와 같은 동작을 하는 함수
		- vector, Array 모두 사용 가능
		- copy(InputIterator first, InputIterator last, OutputIterator, result)
		- 복사를 하려는 대상을 InputIterator, 복사를 저장할 값을 OutputIterator에 넣는다
- sort(), stable_sort()
	- sort()
		- 배열 등 컨테이너들의 요소를 정렬하는 함수
		- O(nlogn)의 시간복잡도를 가짐
		- sort(first, last, \*커스텀 비교함수)
		- 기본적으론 오름차순이며 greater<타입>() 넣으면 내림차순으로 변경할 수 있다(less<타입>()은 오름차순)
		- pair를 기반으로 만들어진 vector의 경우 따로 설정하지 않으면 fiste, second 순으로 오름차순 정렬이 된다
		- 원리
			- Compare함수가 true가 뜨면 "요소들의 순서"로 바꿔준다
			- 예를 들어 10, 4가 있따면 Comapre 함수에서 비교했을 때 10<4는 false이기 때문에 이를 바꿔 4, 10으로 만들고 다른 요소들도 그런지 확인한다
			- 즉 모든 요소가 a < b라는 조건식을 충족시키는 집합으로 만든다
	- stable_sort()
		- 들어온 순서대로 정렬을 할 때 사용한다
		- 즉, sort의 기능을 하면서 같은 값을 비교할 때 먼저 들어온 순서를 기준으로 정렬을 하게된다
	- 차이
		- sort는 불한정한 정렬 알고리즘으로 같은 값을 가진 요소들의 순서를 보장하지 않는다
		- stable_sort는 안정 정렬 알고리즘으로 같은 값을 가진 요소들의 들어온 순서를 정렬 후 보존한다
- unique()
	- 범위 안의 있는 요소 중 앞에서부터 서로를 비교해 중복 요소를 제거, 나머지 요소들은 삭제하지 않고 그대로 두는 함수
	- O(n)의 시간 복잡도를 가짐
	- 반드시 sort()와 같이 사용해야 함
	- erase()와 함께 사용하는 것도 좋음
```c++
vector<int> s{1,1,2,2,3,3,4,5,6,7,8,9};
unique(s.begin(), s.end());
//1,2,3,4,5,6,7,8,9,7,8,9,

vector<int> s{4,3,3,5,1,2,3};
unique(s2.begin(), s.end());
//4,3,5,1,2,3,3

vector<int> s2{4,3,3,5,1,2,3};
sort(s2.begin(), s2.end());
unique(s2.begin(), s2.end());
//1,2,3,4,5,4,5

vector<int> s3{4,3,3,5,1,2,3};
sort(s3.begin(), s3.end());
s3.erase(unique(s3.begin(), s3.end()), s3.end());
//1,2,3,4,5
```
- lower_bound(), upper_bound()
	- 정렬된 배열에서 어떤 값이 나오는 첫번째 지점 또는 초과하는 지점 찾을때 사용
	- 또한 이분 탐색을 쉽게 함수로 구현하는 할때 사용
	- 꼭 정렬된 배열에서 사용해야 함
	- 찾는 값이 존재하는 위치의 이터레이터를 반환
	- 이터레이터를 출력하면(\*를 붙여) 해당 값을 볼 수 있다
	- lower_bounc()
		- 찾는 값의 최소 시작 지점의 위치의 이터레이터 반환
		- 잘못된 target값을 넣으면 target 이상 첫 값을 반환
	- upper_bound()
		- 찾는 값이 초과하는 지점의 위치의 이터레이터 반환
		- 잘못된 target값을 넣으면 target을 초과하는 첫 값을 반환
```c++
vector<int> a{1,2,3,3,3,4};
cout<<lower_bound(a.begin(), a.end(), 3) - a.begin()<<endl;//2
cout<<upper_bound(a.begin(), a.end(), 3) - a.begin()<<endl;//5
```
- accumulate()
	- 배열의 합을 빠르게 구해주는 함수
	- 마지막 파라미터는 초기 값으로 해당 값에 배열의 시작부터 끝까지 더하게 된다
```c++
vector<int> v ={1,2,3,4,5,6,7,8,9,10};
cout<<accumulate(v.begin(), v.end(), 0);//55
cout<<accumulate(v.begin(), v.end(), 10);//65
```
- max_element()
	- 배열의 가장 큰 요소 추출
	- 이터레이터를 반환
```c++
vector<int> v = {1,2,3,4,5,6,7,8,9,10};
int a = *max_element(v.begin(), v.end());
int b = max_element(v.begin(), v.end());
cout<<a<<endl; //10
cout<<(int)(b-v.begin())<<endl;//9
```
- min_element
	- 배열의 가장 작은 요소 추출
	- 이터레이터를 반환
```c++
vector<int> v = {1,2,3,4,5,6,7,8,9,10};
int a = *min_element(v.begin(), v.end());
int b = min_element(v.begin(), v.end());
cout<<a<<endl; //1
cout<<(int)(b-v.begin())<<endl;//0
```
- 메모리 주소끼리 뺄셈
	- 포인터나 이터레이터의 뺄셈 연산은 메모리 주소의 차이를 바이트 단위로 반환하는 것이 아닌 요소의 인덱스 차이를 반환
	- 즉 두 메모리 주소간의 차리를 반환
	- 예를 들어 이미지와 같은 값이 있다고 하자 ![[Pasted image 20260607170019.png]]
	  a.begin() + 2를 하게되면 0x102가 아닌 해당 타입의 바이트 만큼의 값 \* 2 만큼 주소가 이동하는데, 즉 4바이트 차이가 나므로 첫 주소에 8바이트만큼 이동해 0x108로 이동하게 된다

# 자료구조
- 자료구조란?![[Pasted image 20260607170329.png]]
	- 데이터들과 관계, 함수, 명령 등 집합을 의미
	- 데이터에 대해 효율적 접근, 수정 등 데이터 처리에 효율적으로 할 수 있게 만든 구조
- 선형 자료구조
	- array, stack, queue, linked_list
- 비선형 자료구조
	- graph, tree
## vector
- 동적으로 요소를 할당할 수 있는 동적 배열
- 컴파일 시점에 사용해야 할 요소들의 개수를 모르면 사용해야 함
- 연속된 메모리 공간에 위치한 같은 타입의 요소들의 모음이며 순자 인덱스 기반으로 랜덤 접근이 가능하며 중복 허용
- 삽입 삭제
	- 맨 뒤 요소 삽입 삭제는 O(1)
	- 다른 요소는 O(n)
- push_back(
	- vector의 뒤에 요소를 더함
	- emplace_back()이 더 빠르지만 시간차이 별로 안남
		- 차이
			- push_back()
				- 완성된 객체를 저장
				- 복사 또는 이동 발생 가능
			- emplace_back()
				- 생성자 인자를 넘김
				- vector안에서 직접 생성
				- 복사/이동을 줄일 수 있음
- pop_back()
	- vector의 맨 뒤 요소 삭제
- erase()
```c++
iterator erase(const_iterator position) -> 해당 위치의 요소를 지움
iterator erase(const_iterator first, const_iterator last); [from, to)로 해당 범위내를 지움
erase 하면 그 index 자체가 사라지고, 뒤에 있던 요소들이 앞으로 한 칸씩 당겨져 빈 칸이 남지 않음
```
- find(from, to ,value)
	- STL 함수로 해당 범위 내에 요소를 찾고 싶을 때 사용
	- O(n)시간 복잡도를 가짐
- clear()
	- vector의 모든 요소 지움
- fill(from, to ,value)
	- value로 값을 할당하고 싶을때 사용
- size)
	- 배열의 크기 반환
	- size_t(unsigned) 타입
	- 이때 max 등으로 음수와 같이 값을 비교할때 (int)로 명시적 형변환을 해야함
- vector의 정적할당
	- 일반적으로 push_back()을 사용하여 동적할당으로 요소를 추가하는 방법 말고도 크기를 미리 정해놓고 index로 접근하여 값을 넣고 뺄 수 있다
- 2차원 배열 만드는 방법
```c++
vector<int> v[3];
vector<vector<int>> v(3, vector<int>(3,0));
```

## Array
- 정적 배열
- 선언할 때 크기를 설정해 연산 진행
- 연속된 메모리 공간에 위치한 같은 타입의 요소들의 모음, 숫자 인덱스를 기반으로 랜덤 접근 가능하며 중복 허용
```c++
int a[10]; //c 스타일
std::arr<int, 10> a;//std 스타일
```

# list![[Pasted image 20260607172147.png]]
- 연결리스트(linked list)
- 요소가 인접한 메모리 위치에 저장되지 않는 선형 자료 구조
- 랜덤 접근은 불가능하고 오로지 순차적 접근만 가능
- 요소들은 next, prev라는 포인터로 연결되어 중복 허용
- 데이터를 감싼 노드를 포인터로 연결해 공간적 효율성을 올림
- 삽입 삭제는 O(1)이며 k번째 요소를 참조한다면 O(k)가 걸림

- 싱글 연결 리스트![[Pasted image 20260607175054.png]]
	- next 포인터만 존재하며 한 방향으로 데이터 연결됨
- 이중 연결 리스트![[Pasted image 20260607175111.png]]
	- perv, next 두개의 포인터로 양방향으로 데이터 연결됨
- 원형 연결 리스트
	- 마지막 노드와 첫번째 노드가 연결되어 원을 형성
	- 싱글![[Pasted image 20260607175152.png]]
	- 이중![[Pasted image 20260607175159.png]]
- push_front(value)
	- 리스트의 앞부터 value를 넣음
- push_back(value)
	- 뒤에서 부터 value를 넣음
- insert(idx, value)
	- 요소를 몇번째에 삽입
- erase(idx)
	- 리스트의 idx번째 요소를 지움
- pop_front()
	- 첫번째 요소를 지움
- pop_back()
	- 맨 끝 요소를 지움
- front()
	- 맨 앞 요소를 참조
- back()
	- 맨 뒤 요소를 참조
- clear()
	- 모든 요소 삭제

## 배열과 연결리스트 비교![[Pasted image 20260607175618.png]]
- 배열
	- 연속된 메모리 공간에 데이터 저장
	- 삽입 삭제 O(n)![[Pasted image 20260607175927.png]]
		- 배열 중간 원소 삽입 삭제는 해당원소 이후 원소들을 이동해야 하므로 평균 O(N)이걸림
		- 즉 원소들의 위치 조정 때문에 시간이 걸림
	- 참조 O(1)
	- 참조 많이 할때 유리
- 연결 리스트
	- 연속되지 않은 메모리 공간에 데이터 저장
	- 삽입 삭제 O(1)![[Pasted image 20260607175852.png]]
		- 특정 위치에 삽입 삭제 할때 해당 위치로 이동해야 하므로 원칙적으론 O(n)이 걸리만, 이미 접근한다 했을 땐 노드의 포인터만 조정하면 되므로 O(1)이 걸림
	- 참조 O(n)
	- 데이터 추가와 삭제 많이 할때 유리

# map![[Pasted image 20260607180117.png]]
- 고유 키를 기반으로 키 - 값(key-value) 쌍으로 이뤄진 정렬된(삽입할 때마다 자동 정렬) 연관 컨테이너
- 레드 - 블랙트리로 구현되어 삽입 삭제 수정 탐색이  O(logN)
- 고유한 키를 갖아 하나의 키에 중복된 값이 들어갈 수 없고 자동으로 오름차순 정렬되기 때문에 넣은 순서가 아닌 아스키코드 순으로 정렬된 값들을 기반으로 탐색
- []를 이용해 해당 키로 직접 참조할 수 있음

- insert({key, value})
	- map에 {key, value}를 넣음
- [key] = vlaue
	- 대괄호 []를 통해 key에 해당하는 value 할당
- size()
	- 요소들의 개수 반환
- erase(key)
	- 해당 키에 해당하는 요소 삭제
- find(key)
	- key를 가진 요소를 찾아 해당 이터레이터 반환
	- 못찾는 경우 map.end에 해당하는 이터레이터 반환
- for(auto it : map), for(auto it = map.begin(); it != map.end(), it++)
	- 반복문을 위에처럼 할 수 있음
- map.clear()
	- map에 있는 요소 다 제거
- 주의점!
	- 해당 index에 참조만 해도 맵의 요소가 생김
	- 즉, 해당 키에 해당하는 요소 없다면 0 또는 빈문자열로 초기화되어 할당
	- 그래서 map.find()함수를 통해 요소가 있는지 확인한는 것도 좋음

# unordered_map
- map과 다르게 정렬이 되지않은 map
- 메서드는 map과 동일
- 차이
	- map
		- 정렬
		- 레드블랙트리기반
		- 탐색, 삽입, 삭제 O(lngN)
	- unordered_map
		- 정렬 안됨
		- 해시테이블 기반
		- 탐색, 삽입, 삭제에 평균 O(1), 최악 O(n)

# set
- 고유한 요소만 저장, 중복 허용 X
- map처럼 key, value형태로 넣지 않아도 됨
- 중복된 값 제거되며 자동 정렬
- 메서드는 map과 같음
- set vs unque
	- vector에 set을 이용해 중복 요소 제거하려면 set, vector등 메모리를 더 써야됨
	- unique는 메모리 더 안써도 되지만 set보다 오래걸림
	- 따라서 상황에 따라 선택해서 사용하기

# multiset![[Pasted image 20260607181311.png]]
- 중복 요소도 저장 가능한 자료구조
- 자동 정렬됨
- 메서드는 map과 같음

# stack![[Pasted image 20260607181444.png]]
- 가장 마지막에 들어간 데이터가 가장 먼저 나오는 후입선출(LIFO, Last in First out)
- 삽입 삭제 O(1)
- 탐색 O(n)
	- n번째 요소를 찾을때 앞에 있는 요소를 끄집어 내는 과정이 필요하기 때문
- 문자열 폭발, 아름다운 괄호 만들기, 짝찾기 키워드를 기반으로 이뤄진 문제에 사용 가능
- 또한 "교차하지 않고" 라는 문장이 나오면 stack 사용 염두해야함

- push(value)
	- value를 스택에 추가
- pop()
	- 가장 마지막에 추가된 요소 지움
- top()
	- 가장 마지막 요소 참조
- size()
	- 스택 크기

# queue![[Pasted image 20260607181701.png]]
- 먼저 넣은 데이터가 먼저 나오는 성질인 선입선출(FIFO, nfirst in First out)
- 삽입 삭제  O(1)
- 탐색 O(n)

- push(value)
	- value를 규에 추가
- pop()
	- 가장 앞에 있는 요소 제거
- size()
	- 큐의 크기
- front()
	- 가장 앞에 있는 요소 참조

# deque![[Pasted image 20260607181809.png]]
- queue와 달리 앞뒤로 삽입 삭제 참조 가능

# struct
- C++에서 제공하는 자료구조가 아닌 커스텀 자료구조

# priority queue![[Pasted image 20260607182106.png]]
- 우선순위 큐로 각 요소에 어떠한 우선순위가 추가로 부여되어 있는 컨테이너를 말함
- 우선순위가 높은 요소는 순위가 낮은 요소보다 먼저 제공
- 일부 구현에선 두 요소의 순위가 같으면 대기열에 포함된 순서에 따라 제공
- 다른 구현에서 동일한 우선 순위를 가진 요소의 순서는 정의되지 않은 상태로 유지
## heap![[Pasted image 20260607182322.png]]
	- 완전 이진트리로 최소 힙, 최대 힙이 있으면 삽입, 삭제, 탐색, 수정에 O(logN)
	- 최대 힙은 루트 노드에 최대값이 있고, 최소 힙은 루트 노드에 최소값이 있는 힙

## int 형 우선순위 큐
- greater<타입>, less<타입>을 사용해 오름차순, 내림차순으로 변경 가능


# operator()
- 함수 호출 연산자
- 객체를 함수처럼 호출할 수 있게 해주는 연산자 오버로딩의 예
- 클래스, 구조체 내에 연산자 오버로딩을 통해 해당 타입의 객체에 대한 '호출 가능한 객체(callable object)' 또는 '함수 객체(function object)'를 만들 수 있음
```c++
class Test
{
public:
	반환형 operator()(매개변수목록)
	{
		//구현
	}
}

class adder
{
public:
	int operator()(int a, int b)
	{
		return a+b;
	}
}

int main()
{
	adder add;
	cout<<add(3,4); //7출력
}

struct cmp
{
	bool operator()(const int& a, const int& b)
	{
		return a > b //최소힙 구현
	}
}
prioirty_queue<int, vector<int>,cmp> pq;
```

# 자료구조 시간 복잡도 정리![[Pasted image 20260607183116.png]]
- 최악의 시간 복잡도임
----------------------------
# 매개변수(parameter)![[Pasted image 20260607183322.png]]
- 함수에 전달되는 값이자 함수 괄호안에 선언된 값

# 값에 의한 호출(Call by value)
- 매개 변수로 전달되는 변수를 모두 함수 내부에 복사해 함수 실행
- 함수 내부에 전체 복사 일어남
- 실제 변수와 다른 주소에 할당되어 실제 변수와 매개 변수와 다른 주소 값을 가짐
- 복사본이 변경되더라도 원본값은 변경 안됨
```C++
void Func(int a){}

int data = 2;
Func(data);

data와 a는 다른 주소
```
# 참조에 의한 호출(Call by reference)
- 변수의 주소를 매개변수로 함수에 전달
- 매개변수를 변경하면 실제 원본 변수에 반영
- 실제 변수와 같은 주소가 할당됨
```c++
void Func(int& a);

int data = 3;
Func(data);

data와 a는 같은 주소
```

# 참조에 의한 호출로 넘길때
- primitive한 타입, 기본 자료형은 call by value로 넘기는게 좋음, 복사가 일어나지만 복사에 의한 코스트 크지 않고 내부에서 직접적으로 참조할 수 있기 때문에 더 빠름
- 복잡한 구조체나 많은 요소를 가진 배열은 참조를 써 매개변수를 넘기는게 더 좋은데, 그 이유 참조 없이 전체 복사를 하면 코스트가 더 크기 때문
----------------------------
# 재귀함수
- 특징
	- 정의 단계에서 자신을 재참조하는 함수
	- 전달되는 상태인 매개변수가 달라질 뿐 똑같은 일을 하는 함수
	- 큰 문제를 작은 부분 문제로 나눠 풀때 사용
- 주의!
	- 반드시 기저사레를 활용한 종료 조건이 있어야함
	- 사이클이 있으면 안됨 -> f(a)가 f(b)를 호출한 뒤 f(b)가 f(a)를 호출 X
	- 반복문으로 가능하면 반복문 사용(함수 호출에 대한 코스트가 더 큼)
- 기저사례 맨앞에 둬야하는 이유?
	- 효율성
		- 빠르게 종료 판단해야 필요없는 로직 사용 안함
	- 무한재귀방지
		- 메인 로직이 먼저 실행되면 무한 재귀에 빠질 가능성 있음
	- 논리적 흐름
		- 문재를 쪼개 더 작은 사례에 대한 해결책 푸는 방법으로 사용
		- 계속 작아지다가 문제에 주어진 최솟값이 되버리면 종료시켜야 하기 때문

# 순열과 조합
## 순열(Permutation)
- 순서가 정해진 임의 집합을 다른 순서로 섞는 연산
- n개 집합 중 n개를 고르는 순열의 개수는 n!
- 공식: ${}_nP_r= \frac{n!}{(n-r)!}$
- 집합은 "순서와 관계 있음"
### next_permutation, prev_permutation
- next_permutation
	- 오름차순 배열
- prev_permutation
	- 내림차순 배열
```c++
do{
	printV(v);
}while(next_permutation(v.begin(), v.end()));
1 2 3 
1 3 2 
2 1 3 
2 3 1 
3 1 2 
3 2 1

do{ 
	printV(v); 
}while(prev_permutation(v.begin(), v.end()));
3 2 1
3 1 2 
2 3 1 
2 1 3 
1 3 2
1 2 3
```
- 주의점
	- next, prev는 배열을 오름차순, 내림차순으로 정렬한 뒤 사용해야 됨
```c++
원리

int a[]{1,2,3};
bool bFlag = 1;
do{
	flag = next_permutation(a,a+1);
	cout<<"flag "<<bFalg<<endl;
	for(int i : a)
		cout<<i<<" ";
	cout<<endl;
}while(bFlag)

flag 1 1 3 2 
flag 1 2 1 3 
flag 1 2 3 1 
flag 1 3 1 2 
flag 1 3 2 1 
flag 0 1 2 3
```
### 재귀를 이용한 순열![[Pasted image 20260607185958.png]]
```c++
int a[3]{1,2,3};
int n = 3;
int r = 3;
void Print()
{
	for(int i = 0; i < r; i++)
		cout<<a[i]<<" ";
	cout<<endl;
}
void makePermutation(int n, int r, int depth)
{
	if(r == depth)
	{
		Print();
		return;
	}
	
	for(int i = depth; i<n; i++)
	{
		cout << i << " : " << depth << "를 바꾼다!\n";//디버깅
		swap(a[i], a[depth]);
		makePermutation(n,r,depth+1);
		cout << i << " : " << depth << "를 바꾼다!\n";//디버깅
		swap(a[i], a[depth]);
	}
	return;
}
int main()
{
	makePermutation(n,r,0);
}
```

## 조합
- 순서가 없이 그저 몇명을 뽑을 것인가에서 사용
- 즉, 순서따윈 상관없이 오로지 다양하게 뽑을 때 사용
- 공식: ${}_nC_r= \frac{n!}{r!(n-r)!}$
### 재귀 이용
```C++
int n=5, k=3, a[5]{1,2,3,4,5};
void print(vector<int> b)
{
	for(int i : b)
		cout<<i<<" ";
	cout<<endl;
}
void combi(int s, vector<int>& b)
{
	if(b.size() == k)
	{
		print(b);
		return;
	}
	for(int i = s+1; i<n; i++)
	{
		b.push_back(i);
		combi(i,b);
		b.pop_back();
	}
}
int main() 
{
	vector b;
	combi(-1, b); 
	return 0; 
} 
0 1 2 
0 1 3 
0 1 4
0 2 3 
0 2 4 
0 3 4 
1 2 3 
1 2 4 
1 3 4 
2 3 4 
```
### 중첩 for문
```c++
int n=5, k=3, a[5]{1,2,3,4,5};

int main()
{
	for(int i = 0; i< n; i++)
	{
		for(int j = i+1; j<n;j++)
		{
			for(int k = j+1; k<n; k++)
			{
				cout<<i<<" "<<j<<" "<<k<<endl;
			}
		}
	}
}

//뽑는 갯수에 따라 for문의 갯수가 달라짐
0 1 2
0 1 3 
0 1 4 
0 2 3 
0 2 4 
0 3 4 
1 2 3 
1 2 4 
1 3 4 
2 3 4
```
### 조합의 특징 nCr = nC(n-r)

# 정수론
## 최대공약수, 최소공배수
- 최대공약수 gcd
```c++
int gcd(int a, int b)
{
	if(a == 0)
		return b;
	return gcd(b%a, a);
}
```
- 최소공배수 lcm
```c++
int lcm(int a, int b)
{
	return (a*b)/gcd(a,b);
}
```
## 모듈러 연산
1. a == b mod n과 b == c mod n은 a == c mod n을 의미
2. [(a % n) + (b % n)] % n = (a+b) %n
3. [(a % n) - (b % n)] % n = (a-b) %n
4. [(a % n) \* (b % n)] % n = (a\*b) %n
## 에라토스테네스의 체
- 소수가 아닌 값들에 대한 bool 배열을 만들어 소수만 걸러내는 방법
```c++
배열 사용

const int max_n = 40;
bool che[max_n + 1];

vector<int> era(int n)
{
	vector<int> v;
	for(int i = 2; i<= n; i++)
	{
		if(che[i])
			continue;
		for(int j = 2*i; j<= n; j+= i)
			che[j] = true;
	}
	for(int i = 2; i <= n; i++)
		if(che[i] == false)
			v.push_back(i);
	return v;
}

------------------------------------------------------------------------------
배열 사용 X

bool Check(int n)
{
	if(n <= 1)
		return 0;
	if(n == 2)
		return 1;
	if(n % 2 == 0)
		return 0;
	for(int i = 3; i*i <= n; i++)
		if(n % i == 0)
			return 0;
	return 1;
}

int main()
{
	for(int i = 1; i <= 20; i++)
		if(Check(i))
			cout<<i<<"소수"<<endl;
}
```
## 등차수열의 합
![[Pasted image 20260607192035.png]]
```c++
1부터 시갖해 1씩 증가하는 수열의 합

int n = 5;
int ret = 0;
for(int i = 0; i<= n; i++)
	ret += i;
	
cout<<ret<<endl;
cout<<n*(n+1) / 2<<endl; // O(1)만에 등차 수열 합 구함

15
15
```
- 공식: $S_{n}= \frac{n(a+l)}{2}$ (a = 시작 값, n = 횟수, l = 더할 값)
## 등비수열의 합
- 공식
  $\frac{a(r^{n}-1)}{r-1}$ (a: 초항, r: 공비, n: 더하는 것의 개수)
  $\frac{a}{1-r}$ (a: 초항, r: 공비)
```c++
int a = 1;
int r = 2;
int n = 4;
vector<int> v;

cout<< a*((int)pow(2,n)-1)/(r-1)<<endl;
for(int i = 0; i<n; i++)
{
	v.push_back(a);
	a *= r;
}
for(int i : v)
	cout<<i<<" ";
	
15
1 2 4 8
```
## 승수
- 승수는 math.h/cmath의 pow를 사용하면 된다
- pow는 double을 반환함
## 제곱근 구하기
- math.h/cmath의 sqrt함수를 사용하면 됨
- 역시 double을 반환

----------------------------
# 코테 필수 로직
## 1차원 배열 회전![[Pasted image 20260607192934.png]]
- 시계, 반시계 방향 회전(ForwardIterator rotate(ForwardIterator first, ForwardIterator middle, ForwardIterator last);)
- middle을 기준으로 앞에 있는게 뒤로감
```c++
반시계방향

#include<algorithm>
vector<int> v = {1,2,3,4,5,6};
rotate(v.begin(), v.begin()+1, v.end());
2 3 4 5 6 1
------------------------------------------------------------------------------
중간 값만 회전, 원하는 지점만 회전
vector<int> v = {1,2,3,4,5,6};
rotate(v.begin()+1, v.begin()+2, v.begin()+5);
1 3 4 5 2 6
------------------------------------------------------------------------------
시계방향
vector v = {1, 2, 3, 4, 5, 6}; 
rotate(v.rbegin(), v.rbegin() + 1, v.rend());
6 1 2 3 4 5
```
## 2차원 배열 회전![[Pasted image 20260607193651.png]]
- array는 힘들고 vector 기반이 좋음
```c++
const int len = 4;
void rotate_left_90(vector<vector<int>>& key)
{
	int n = key.size();
	int m = key[0].size();
	vector<vector<int>> temp(m, vector<int>(n,0));
	
	for(int i = 0; i < m; i++)
		for(int j = 0; j<n; j++)
			tmep[i][j] = key[j][m-i-1];
	key = temp;
}
void rotate_right_90(vector<vector<int>>& key)
{
	int n = key.size();
	int m = key[0].size();
	vector<vector<int>> temp(m, vector<int>(n,0));
	
	for(int i = 0; i < m; i++)
		for(int j = 0; j<n; j++)
			tmep[i][j] = key[n-j-1][i];
	key = temp;
}

vector의 대입 연산자는 깊은 복사를 수행
기존 벡터 내부 메모리 모두 해제 후 오른쪽 백터 모든 요소를 새로운 메모리 공간에 복사
```
## 2차원 대칭
```c++
vector<vector<int>> v = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}; 
int b[3][3]; 
int main()
{ 
	for(int i = 0; i < 3; i++)
	{
		for(int j = 0; j < 3; j++)
		{
			b[j][i] = v[i][j];
		}
	} 
	for(int i = 0; i < 3; i++)
	{
		for(int j = 0; j < 3; j++)
		{ 
			cout << b[i][j] << " ";
		}
		cout << '\n';
	}
	return 0; 
}

1 4 7 
2 5 8 
3 6 9
```
## n진법 변환
```c++
vector<int> v;
int main()
{ 
	int n = 100; 
	int b = 2; 
	while(n > 1)
	{
		v.push_back(n % b); 
		n /= b; 
	} 
	if(n == 1)
		v.push_back(1); 
	reverse(v.begin(), v.end()); 
	for(int a : v)
	{ 
		// if(a >= 10) 이 조건은 16진법 변환을 위해 필요함. 
		// (16진법 : 0 ~ F로 표현하는 방법) 
		if(a >= 10)
			cout << char(a + 55); 
		else 
			cout << a; 
	} 
	return 0; 
}
```

--------------------------
# Tip
## 지역변수 보다는 전역변수 사용, 변수명은 간단히
## 배열은 최대 범위보다 조금 더 넓게
## 초기 값은 답의 범위 밖에![[Pasted image 20260607194638.png]]
## 이 정돈 외우기
- 시간복잡도 어림잡아 계산할 때 자주 나오는 수는 외우기
	- 10! = 3628800
	- 2^10 = 1024
	- 3^10 = 59049
- 외울땐 10!은 360만, 3^10은 6만 정도로...
# 맞왜틀 Tip
## 전역변수로 사용 못하는 변수들은 #define을 사용해 사용
## 입출력 싱크
- cin, cout 속도 빠르게 하는 방법
```c++
ios_base::sync_with_stdio(false);
cin.tie(NULL);
cout.tie(NULL);
```
## 스택 오버플로우 주의
## 변수 초기화 문제
## 실수형 연산의 제한된 정확도 주의
## 문자열 크기 선언
- string이 아닌 char[]일때 주의
- null문자를 저장해야 하므로 무조건 1개 더 크게 잡기
## 참조 에러
- queue, stack에서 top, pop연산 전 size로 항상 체크
## UB(Undefined Behavior)
- 배열 인덱스 밖으로 벗어난 곳 참조하는 경우, 예상치 못한 결과일 때 UB 발생
- 잘못된 로직 구축, 예상한 결과와 다른 결과값 또는 에러 발생일 때
## endl보단  \n
- endl은 \n + 버퍼 플러시 이므로 출력 싱크를 정확하게 만들어줌
- 버퍼 플러시는 임시 저장 영역에 컴퓨터의 영구 메모리로 컴퓨터 데이터를 전송하는 것
## 변수 초기화 문제
## 붙어있는 입력?
```c++
4 4 
1000 
0000 
0111 
0000

- string으로 저장
- scanf로 받기 -> 이중 for문 사용해 2차원 배열에 저장
- char 타입 & cin -> 위와 똑같음
```
## 문제에 입력 끝을 정하지 않는 경우
```c++
while(scanf("%d", &n) != EOF)
while(cin >> n)
```
## process exit call ?
- eixt(0)을 사용하면 프로그램을 종료할 수 있음

----------------------------------------
# 공부 TIP
## 집중하기
- 하루 3~4시간은 해야 됨
1. 고민: 브론즈, 실버: 30분 ~ 1시간 / 골드 : 1~2시간 / 플레 : 2시간 이상
2. 문제풀기 -> 해설강의 및 해설 코드와 자신 코드 비교하며 공부
3. 틀릴 경우 -> 틀린문제 다시 풀기 -> 이후 1, 3, 7, 21일 이후 다시 풀기(이 문제 처음 봤을때 30분 이내 풀면 다시 안풀어도 됨)
## 고민 방법
1. 문제에서 원하는것 파악: 출력값 무엇?, 어떤 조건 만족? 명확히 풀어 설명할 줄 알아야 함
2. 입력 크기(범위) 는 얼만지
3. 예외 상황은 무엇인지
## 손코딩![[Pasted image 20260607200414.png]]
- 위 3개를 기반으로 손코딩
- 자신이 이해하는 수준으로 코드를 손으로 쓰는 것
## 다양하게 풀 방법 찾기