# 숙제 풀이 중 질문
- system 함수의 Command중 pause>null
  ![[Pasted image 20251218203713.png]]
	- pause는 잠시 멈추는 명령어
	- "계속하려면....." 이런 문자열이 출력이 됨
	- 하지만 pause>null을 출력시 문자열이 안뜨고 pause가 됨![[Pasted image 20251218203811.png]]
- SetConsoleOutputCP(\_In_UINT wCodePageID)
	- 콘솔창에서 어떤 유니코드를 출력할지 결정해주는 함수
- SetConsoleTitle(LPCWSTR)
	- 콘솔창의 타이틀을 설정해주는 함수
	- LPCWSTR은 const WCHAR* 로 이뤄짐
- system("mode con:cols=67 lines=40");
	- 콘솔창의 크기 변경
	- 관리자모드로 실행시 변경되는거 볼 수 있음
- SetConsoleTextAttribute(\_In_ HANDLE hConsoleOutput, \_In_ WORD wAttributes)
	- Handle을 가져와 넣어줌
		- Handle이란?
			- 
	- wAttributes에 원하는 색상값을 넣어 색을 변경해줌

------
# for문
- 정의
	- Iteration(Loop) Statements의 한 종류
- format
	- for(Init Expression; Conditional Expression; Loop Expression) { Statement }의 형태로 구성
	- for(초기식; 조건식; 증감식) { 실행문; }
	- 조건식이 참일 경우 Code Block이 동작