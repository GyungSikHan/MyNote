# 상속(Inheritance)
## 1. 개념
상속이란? 기존 클래스를 기반으로 새로운 클래스를 만드는 객체지향 개념
공통된 속성과 동작을 코드 재사용을 통해 자식 클래스에서 활용할 수 있음
```c++
class 부모
{
public:
	void 공통기능()
	{
		std::cout<<"모든 자식에게 공통"<<std::endl;
	}
}

class 자식 : public 부모
{
public:
	void 고유기능()
	{
		std::cout<<"자식 고유 기능"<<std::endl;
	}
}
```

## 2. 상속 키워드 종류

| 종류        | 의미                                    |
| --------- | ------------------------------------- |
| public    | 부모 클래스의 public/protected 맴버 -> 그대로 유지 |
| protected | 부모 public -> protected로               |
| private   | 부모의 모든 public/protected->private으로    |
보통은 public 상속을 사용

## 3. 단일 상속 예제
```c++
#include <iostream>
using namespace std;

class Animal
{
public:
    Animal():age()
    {
        cout << "Animal 생성자" << endl;
    }
    int age;
    void Eat()
    {
        cout << "먹는다" << endl;
    }
    virtual void Bark()
    {
        cout << "xx!" << endl;
    }
};

class Dog:public Animal
{
public:
    Dog() : smell()
    {
        cout << "Dog 생성자" << endl;
    }
    int smell;
    void Bark()
    {
        cout << "멍멍!" << endl;
    }
};

class Cat : public Animal
{
public:
    Cat():jump()
    {
        cout << "Cat 생성자" << endl;
    }
    int jump;
    void Bark()
    {
        cout << "야옹" << endl;
    }
};

int main()
{
    Dog d;
    d.Eat(); //Animal의 함수 호출
    d.Bark();//Dog 고유 함수 호출
  
    Cat c;
    c.Eat(); //Animal의 함수 호출
    c.Bark();//Cat 의 함수 호출
}
```
Dog, Cat은 Animal을 상속받아 Eat()을 사용할 수 있다
이때 Animal의 Bark와 Cat, Dog의 Bark는 이름은 같지만 다른 동작이다

## 4. virtual 함수와 다향성(Polymorphism)
### 가상함수 테이블(Virtual function table)
컴파일 시 가상함수가 정의된 클래스가 있다면 가상함수 테이블이 만들어져 바이너리 'rdata'영역에 기록되며 해당 클래스로 만들어진 객체에서 함수를 호출할 때 해당 클래스의 가상함수 테이블을 참조해서 함수를 호출하게 된다
이 가상함수 테이블은 'vtable'이라고 명칭한다
가상함수 테이블은 클래스 단위로 만들어진다![[Pasted image 20260531233654.png]]
객체 생성을 하면 위의 이미지와 같이 각 객체마다 메모리 공간이 생성되고, 해당 객체의 시작 주소에는 참조해야할 vtable의 주소가 저장된다
부모 클래스를 상속받는 자식 클래스에서 오버라이딩 함수들은 vtable의 함수 주소가 자식 클래스의 함수 주소로 업데이트 되며 자식 클래스에서 추가로 생성된 가상함수는 해당 클래스의 vtable아래 추가된다
vtable을 보면 같은 함수더라도 Child에서 오버라이딩 된 함수(func1, func3)는 주소가 다르고, 오버라이딩되지 않은 함수(func2)는 Parent 클래스 vtable의 함수 주소과 같다
자식 클래스의 vtable은 부모 클래스의 vtable 값이 그대로 복사되며, 오버라이딩된 함수만 주소가 새로 업데이트 되고, 만약 자식 클래스에 부모에 없는 새로운 가상 함수를 추가할 경우, 해당 함수는 vtable의 마지막 부분에 추가된다
vtable에는 virtual로 선언된 가상 함수만 저장되고, SourceCode를 보면 Parent에 func4만 일반 맴버 함수로 선언되어 있다
이는 Parent 클래스 vtable을 보면 func4r가 없는 것을 볼 수 있다![[Pasted image 20260531234143.png]]
>[!Tip]
>vtable 데이터 영역에 할당

```c++
#include <iostream>
#include <cstring>
#pragma warning(disable: 4996)

using std::cout;
using std::cin;
using std::endl;

class AAA 
{
private:
	int num1;
public:
	virtual void Func1() {
		cout << "Func1" << endl;
	}
	virtual void Func2() {
		cout << "Func2" << endl;
	}
};


class BBB : public AAA 
{
private:
	int num2;
public:
	virtual void Func1() {
		cout << "BBB::Func1" << endl;
	}
	void Func3() {
		cout << "Func3" << endl;
	}
};


int main()
{
	AAA* aptr = new AAA();
	aptr->Func1();
	BBB* bptr = new BBB();
	bptr->Func1();
	return 0;
}
```
A클래스에 virtual로 선언된 가상함수가 존재하는데, 이렇듯 한 개 이상의 가상함수를 포함하는 클래스에 대해서는 컴파일러가 다음 표와 같은 형태로 '가상함수 테이블' 이란 것을 만든다
이를 간단히 'V-Table(virtual table)'이라고 하는데, 이는 실제 호출되어야 할 함수의 위치 정보를 담고 있는 테이블이다
![[Pasted image 20260531234516.png]]
위의 가상함수 테이블을 보면, key가 있고 value가 있다
key는 호출하고자 하는 함수를 구분지어주는 구분자의 역할을 한다
value는 구분자에 해당하는 함수의 주소 정보를 알려주는 역할을 한다
그래서 AAA객체의 func1함수를 호출해야 할 경우, 위의 테이블에 첫 번째 행의 정보를 참조하여, 0x1번지에 등록되어 있는 func1 함수를 호출하게 되는 것이다
BBB 클래스 역시 한 개 이상의 가상함수를 포함하고 있으므로 다음 형태의 가상함수 테이블이 생성된다![[Pasted image 20260531234709.png]]
>[!Tip]
>virtual 키워드를 사용하면 부모 포인터/레퍼런스를 통해도 자식의 오버라이딩된 함수가 호출된다
>이걸 동적 바인딩 또는 런타임 다형성이라고 한다

## 5. 순수 가상함수(Abstract Class)
```C++
class Shape {
public:
    virtual double Area() const = 0;  // 순수 가상 함수
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double Area() const override {
        return 3.14 * radius * radius;
    }
};
```
>[! ]
>=0이 붙은 함수는 구현이 없는 순수 가상 함수이다
>이걸 포함한 클래스는 추상 클래스가 되며, 객체를 직접 생성할 수 없다

## 6. 주의 사항
- 소멸자는 반드시 virtual ~Base()로 선언하여 자식 객체 소멸 보장을 해야함
- 생성자/소멸자는 상속되지 않음->자식에서 명시 호출 필요 가능
- private 맴버는 자식에서 접근 불가




