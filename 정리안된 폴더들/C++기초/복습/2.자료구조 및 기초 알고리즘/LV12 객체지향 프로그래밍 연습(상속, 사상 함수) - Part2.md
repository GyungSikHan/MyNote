# 순수 가상함수와 추상 클래스(abstract Class)
- 순수 가상 함수란? 
	- 구현부가 없고 =0으로 선언된 가상 함수
	- 순수 가상 함수를 하나라도 포함하는 클래스는 추상 클래스가 되며, 이는 객체를 직접 생성할 수 없음
## 기본 문법
```c++
class Shape
{
public:
	virtual void Func() = 0;
}
```
# 형변환(dynamic_cast)
```c++
Mammal* m = dynamic_cast<Mammal*>(animal)
```
- 부모 포인터를 자식 타입으로 안전하게 변환
- 변환 실패시 nullptr 반환
# 다형성(Polymorphism)
```C++
Base* arr[] = {&child1, &child2};
arr[0]->VirtualFunc(): // 자식의 함수 호출
```

```c++
class Shape
{
public:
	virtual double Area() const =0;
	virtual double Perimeter() const = 0;
}

class Circle : public Shape
{
private:
	double radius;
public:
	Circle(double r) : radius(r){}
	double Area() const override
	{
		return 3.14 * radius * radius;
	}
	double Perimeter() const override
	{
		return 2 * 3.14 * radius;
	}
}
=> 반드시 모든 순수 가상 함수를 재정의 해야함
```

> # 1. 순수 가상 함수와 추상 클래스>
> ```cpp
> class Shape 
> {
> public:
 >    virtual double Area() const = 0;  // 순수 가상 함수
 >    virtual double Perimeter() const = 0;
> };
> class Circle : public Shape 
> {
> private:
 >    double radius;
> public:
 >    Circle(double r) : radius(r) {}
 >    // 반드시 모든 순수 가상 함수를 구현해야 함
 >    double Area() const override 
 >    {
 >        return 3.14159 * radius * radius;
 >    }
 >    double Perimeter() const override 
 >    {
 >        return 2 * 3.14159 * radius;
 >    }
> };
> ```
> ## 왜 사용하는가?
> - 인터페이스 정의: 자식 클래스가 반드시 구현해야 할 함수 강제
> - 다형성 보장: 부모 포인터로 여러 자식 객체를 동일한 인터페이스로 다룰 수 있음
> - 설계 명확성: 클래스를 직접 사용할 수 없고, 상속을 통해 구현해야 한다는 의도 명확히 표현
> ```Cpp
> //Shape s; // 오류! 추상 클래스는 객체 생성 불가
> Circle c(5.0); // OK 모든 순수 가상함 수 구현 했으므로
> Shape* shape = &c; //OK 부모 포인터로 참조 가능
> ```
> >[핵심]: 추상 클래스는 "설계도", 직접 사용할 수 없지만, 이를 기반으로 구체적인 클래스 만들 수 있음
> # 2. dynamic_cast(동적 형변환)
> dynamic_cast는 런타임에 안전하게 타입을 변환하는 연산자
> 특히 상속 관계에서 부모 포인터를 자식 타입으로 변환할 때 사용
> ## 기본 문법과 동작
> ```cpp
> class Animal 
> {
> public:
 >    virtual void Eat() { cout << "Eating..." << endl; }
 >    virtual ~Animal() {}
> };
> class Mammal : public Animal 
> {
> public:
 >    void Sleep() { cout << "Sleeping..." << endl; }
};
> class Dog : public Mammal 
> {
> public:
 >    void Bark() { cout << "Woof!" << endl; }
> };
> ```
>  ```cpp
>  Dog d;
>  Animal* animal = &d;  // 업캐스팅 (자식 → 부모): 항상 안전
>  // 다운캐스팅 (부모 → 자식): dynamic_cast로 안전하게
>  if (Mammal* m = dynamic_cast<Mammal*>(animal)) 
>  {
 >     m->Sleep();  // 변환 성공! Mammal이 맞음
>  } else 
>  {
 >     cout << "변환 실패" << endl;  // nullptr 반환
>  }
>  // 더 구체적인 타입으로 변환
>  if (Dog* dog = dynamic_cast<Dog*>(animal)) 
>  {
 >     dog->Bark();  // 변환 성공! Dog가 맞음
>  }
>  ```
>  ## 왜 사용하는가?
>  - 타입 안정성: 잘못된 변환을 시도하면 nullptr을 반환하여 런타임 오류 방지
>  - 타입 확인: 현재 객체가 특정 타입인지 확인 가능
>  - 선택적 기능 사용: 특정 타입일 때만 추가 기능 호출 가능
>```cpp
>// 배열 순회하며 타입별로 다른 동작
>Animal* animals[] = { &dog, &cat, &bird };
>for (int i = 0; i < 3; ++i) {
 >   animals[i]->Eat();  // 공통 기능 
>    // Mammal인 경우에만 Sleep() 호출
 >   if (Mammal* m = dynamic_cast<Mammal*>(animals[i])) {
>       m->Sleep();
>   }
>}
>```
>[주의] : dynamic_cast를 사용하려면 부모 클래스에 가상 함수가 최소 1개 있어야 함(vtable이 필요하므로)
># 3. 포인터 맴버 변수와 컴포지션(Composition)
>컴포지션은 "has-a"관계를 표현
>즉, 한 클래스가 다른 클래스의 객체를 맴버로 포함하는 것
>상속("is-a")과 달리, 컴포지션은 더 유연하고 결합도가 낮은 설계가 가능
>## 기본 패턴
>```cpp
>class Engine 
>{
>public:
>    void Start() { cout << "Engine started" << endl; }
>    void Stop() { cout << "Engine stopped" << endl; }
>};
>class Car 
>{
>public:
>    Car(Engine* e) : engine(e) {}   
>    void Drive() 
>    {
>        if (engine) 
>        {
>            engine->Start();
>            cout << "Driving..." << endl;
>        }
>    }  
>private:
>    Engine* engine;  // 다른 객체를 포함
>};
>int main()
>{
>	Engine engine;
>	Car car(&engine);  // Engine 객체를 Car 객체에 전달
>	car.Drive();  // Car 객체의 Drive 메서드 호출
>    return 0;
>}
>```
>- 클래스가 다른 객체의 포인터를 맴버로 보관
>- 생성자에서 포인터를 초기화
>- 외부에서 생성된 객체를 받아 사용(의존성 주입)
># 데코레이터 활용
>데코레이터는 기존 객체에 새로운 기능을 동적으로 추가하는 패턴
>컴포지션을 활용해 원봅 객체를 감싸고, 기능을 확장
>```cpp
>#include <iostream>
>#include <vector>
>#include <algorithm>
>#include <numeric> // iota 함수를 위해 필요
>using namespace std;
>class Beverage
>{
>public:
>    virtual int GetCost() = 0;
>    virtual string GetDescription() = 0;
>    virtual ~Beverage() {}
>};
>class Coffee : public Beverage
>{
>public:
>    int GetCost() override { return 2000; }
>    string GetDescription() override { return "Coffee"; }
>};
>class AddOn : public Beverage
>{
>public:
>    AddOn(Beverage* b) : beverage(b) {}
>protected:
>    Beverage* beverage;  // 다른 음료를 "감싸는" 패턴
>};
>class Milk : public AddOn
>{
>public:
>    Milk(Beverage* b) : AddOn(b) {}
>    int GetCost() override
>    {
>        return beverage->GetCost() + 500;  // 기존 비용에 추가
>    }
>    string GetDescription() override
>    {
>        return beverage->GetDescription() + " + Milk";
>    }
>};
>int main()
>{
>	Coffee* myCoffee = new Coffee();
>	cout << myCoffee->GetDescription() << " costs " << myCoffee->GetCost() << " won." << endl;
>	Beverage* myCoffeeWithMilk = new Milk(myCoffee);
>	cout << myCoffeeWithMilk->GetDescription() << " costs " << myCoffeeWithMilk->GetCost() << " won." << endl;
>	delete myCoffeeWithMilk; // Milk 객체 삭제
>	delete myCoffee; // Coffee 객체 삭제
>    return 0;
>}
>```

# Composite(컴포지트) 패턴
>[! ]
>게임 프로그래밍에서 Composite는 "단일 오브젝트(Leaf)와 오브젝트 묶음(Composite)을 같은 타입으로 취급"해서, 트리 구조를 한 번의 Update/Render 호출로 전체에 전파할 때 가장 빛남

>핵심: 컴포지션은 "객체를 다른 객체 안에 넣는다"는 개념, 상속보다 유연하며, 런타임에 동작 변경 가능

## 1) 왜 게임에서 자주 쓰나?
- 씬 그래프(Scene Graph): 부모-자식 Transform 계층(캐릭터->손->무기)처럼, 부모의 작업이 자식에게 자연스럽게 전달됨
- UI트리: Panel(Composite) 안에 Button/Text(Leaf)가 들어가고, Panel의 Draw/HitTest가 자식들에게 재기로 전달
- 그룹 단위 처리: "이 오브젝트 묶음 전체를 숨김, 비활성화, 이동" 같은 요구를 그룹 1번 호출로 처리
## 2) 핵심 구조(게임 루프 관점)
- 공통 인터페이스(예: Update(), Render(), SetActive(bool))를 Component에 둠
- Leaf는 자기 동작만 수행
- Composite는 자기 동작(선택) + 자식들에게 같은 메시지 재귀 호출
## 3) 흔한 실무 포인트(버그 예방)
- 부모 포인터 보관 : 자식이 월드 변환 계산, 삭제 요청, 이벤트 버블링을 하려면 부모 참조가 필요
- 순회 중 수정 금지: Update 중 Add/Remove 하면 iterator/인덱스 꼬임이 생기기 쉬워, 규에 아 프레임 끝에 반영
- OnEnter/OnExit : 활성화 토글은 nsetActive만으로 끝나지 않고, 사운드/애니메이션 시작.정지를 위해 진입/이탈 콜백을 두는 경우가 있음
## 4) Composite vs ECS(컴포넌트 기반) 한줄 정리
- Composite는 계츨(트리)을 다루는 패턴
- ECS는 데이터/동작 분리 + 대량 처리에 강함
>정리: 게임에서는 "부모가 Update/Render/Transform을 호출하면 자식 전체가 따라오는 구조"가 필요할 때 Composite가 가장 직관적

># 예제(Leaf/Composite 명확히 분리)
>```cpp
>#include <iostream>
>#include <vector>
>#include <algorithm>
>#include <numeric> // iota 함수를 위해 필요
>using namespace std;
>class Component
>{
>public:
>    virtual void Display() = 0;
>    virtual ~Component() {}
>};
>class Transform : public Component
>{
>private:
>    string name;    
>public:
>    Transform(string n) : name(n) {}
>    void Display() override
>    {
>        cout << "Transform: " << name << endl;
>    }
>};
>class Renderer : public Component
>{
>private:
>    string name;
>public:
>    Renderer(string n) : name(n) {}
>    void Display() override
>    {
>        cout << "Renderer: " << name << endl;
>    }
>};
>class GameObject : public Component
>{
>private:
>    string name;
>    Component* components[10];
>    int childCount;    
>public:
>    GameObject(string n) : name(n), childCount(0) {}
>    void Add(Component* c)
>    {
>        components[childCount++] = c;
>    }
>    void Display() override
>    {
>        cout << "Composite: " << name << endl;
>        // 재귀적으로 모든 자식의 Display() 호출
>        for (int i = 0; i < childCount; ++i)
>        {
>            components[i]->Display();  // 여기서 재귀 발생
>        }
>    }
>};
>int main()
>{
>    Transform tr("file1.txt");
>    Renderer renderer("file2.txt");
>    GameObject player("Folder1");
>    player.Add(&tr);
>    player.Add(&renderer);
>    player.Display();
>    return 0;
>}
>```
># 5. 다중 상속(Multiple Inheritance)
>다중 상속은 하나의 클래스가 여러 부모 클래스를 동시에 상속받는 것
>C++에선 주로 인터페이스 패턴으로 사용됨
>## 기본 문법
>```cpp
>#include <iostream>
>#include <vector>
>#include <algorithm>
>using namespace std;
>// 인터페이스 정의 (순수 가상 함수만 포함)
>class IRenderable {
>public:
>    virtual void Render() = 0;
>    virtual ~IRenderable() {}
>};
>class IUpdatable {
>public:
>    virtual void Update() = 0;
>    virtual ~IUpdatable() {}
>};
>class ICollider {
>public:
>    virtual void CheckCollision() = 0;
>    virtual ~ICollider() {}
>};
>// 여러 인터페이스를 동시에 구현
>class GameObject : public IRenderable, public IUpdatable, public ICollider {
>private:
>    string name;
>public:
>    GameObject(string n) : name(n) {}
>    // 모든 인터페이스의 함수를 구현해야 함
>    void Render() override {
>        cout << name << " rendering" << endl;
>    }
>    void Update() override {
>        cout << name << " updating" << endl;
>    }
>    void CheckCollision() override {
>        cout << name << " collision check" << endl;
>    }
>};
>int main()
>{
>    GameObject player("Player");
>		player.Render();
>		player.Update();
>		player.CheckCollision();
>    return 0;
>}
>```
># 인터페이스별로 분리해 사용
>```cpp
>class Player : public GameObject {
>public:
>    Player(string n) : GameObject(n) {}    
>    void Render() override {
>        cout << "Player rendering with animation" << endl;
>    }
>};
>class Enemy : public GameObject {
>public:
>    Enemy(string n) : GameObject(n) {}
>    
>    void Update() override {
>        cout << "Enemy AI update" << endl;
>    }
>};
>```
>```cpp
>// 사용: 인터페이스별로 배열 관리 가능
>Player p("Hero");
>Enemy e("Goblin");
>// 렌더링만 필요한 경우
>IRenderable* renderables[] = { &p, &e };
>for (int i = 0; i < 2; ++i) {
>    renderables[i]->Render();
>}
>// 업데이트만 필요한 경우
>IUpdatable* updatables[] = { &p, &e };
>for (int i = 0; i < 2; ++i) {
>    updatables[i]->Update();
>}
>```
>## 다중 상속 주의사항
>1. 다이아몬드 문제: 같은 조상을 여러 경로로 상속받을 때 발생(virtual 상속으로 해결)
>2. 인터페이스만 사용: 데이터 맴버가 있는 클래스를 다중 상속하면 복잡해짐
>3. 명확한 목적: 보통 "이 객체는 여러 역할을 할 수 있다"는 의미로 사용
>>핵심: 다중 상속은 "여러 능력을 가진 객체"를 표현, 게임에서 GameObject가 렌더링도 되고, 업데이트도 되고, 충돌도 체크하는 것처럼
># 6. 함수 오버로딩과 비지터 패턴
>함수 오버로딩은 같은 이름의 함수를 매개변수 타입만 다르게 여러 개 정의하는 것
>비지터 패턴에서 타입별로 다른 동작을 구현할 때 유용
>```cpp
>#include <iostream>
>#include <vector>
>#include <algorithm>
>#include <numeric> // iota 함수를 위해 필요
>using namespace std;
>class ConcreteElementA;
>class ConcreteElementB;
>class Visitor 
>{
>public:
>    virtual void Visit(ConcreteElementA* element) = 0;
>    virtual void Visit(ConcreteElementB* element) = 0;  // 오버로딩
>    virtual ~Visitor() {}
>};
>class Element 
>{
>public:
>    virtual void Accept(Visitor* visitor) = 0;
>    virtual ~Element() {}
>};
>class ConcreteElementA : public Element 
>{
>public:
>    void Accept(Visitor* visitor) override {
>        visitor->Visit(this);  // 자신의 타입을 전달
>    }
>    void OperationA() {
>        cout << "Element A specific operation" << endl;
>    }
>};
>class ConcreteElementB : public Element 
>{
>public:
>    void Accept(Visitor* visitor) override {
>        visitor->Visit(this);  // 자신의 타입을 전달
>    }
>    void OperationB() {
>        cout << "Element B specific operation" << endl;
>    }
>};
>class ConcreteVisitor : public Visitor 
>{
>public:
>    void Visit(ConcreteElementA* element) override {
>        cout << "Visiting A: ";
>        element->OperationA();
>    }
>    void Visit(ConcreteElementB* element) override {
>        cout << "Visiting B: ";
>        element->OperationB();
>    }
>};
>int main()
>{
>	ConcreteElementA elementA;
>	ConcreteElementB elementB;
>	ConcreteVisitor visitor;
>	elementA.Accept(&visitor);  // A를 방문
>	elementB.Accept(&visitor);  // B를 방문
>    return 0;
>}
>```
>> 핵심: 오버로딩을 통해 타입별로 다른 동작을 깔끔하게 분리 가능
># 7. 포인터 체이닝(Chain of Responsibility)
>포인터 체이닝은 객체들을 연결 리스트처럼 연결하여, 요청을 순차적으로 전달하는 패턴
>```cpp
>class Handler {
>protected:
>    Handler* nextHandler;
>public:
>    Handler() : nextHandler(nullptr) {}
>    void SetNext(Handler* handler) {
>        nextHandler = handler;
>    }    
>    virtual void HandleRequest(int level) {
>        if (nextHandler) {
>            nextHandler->HandleRequest(level);  // 다음으로 전달
>        } else {
>            cout << "요청을 처리할 수 없습니다" << endl;
>        }
>    }    
>    virtual ~Handler() {}
>};
>class LowLevelHandler : public Handler {
>public:
>    void HandleRequest(int level) override {
>        if (level <= 1) {
>            cout << "Low level handler 처리" << endl;
>        } else {
>            Handler::HandleRequest(level);  // 다음 핸들러로
>        }
>    }
>};
>class MidLevelHandler : public Handler {
>public:
>    void HandleRequest(int level) override {
>        if (level <= 2) {
>            cout << "Mid level handler 처리" << endl;
>        } else {
>            Handler::HandleRequest(level);  // 다음 핸들러로
>        }
>    }
>};
>class HighLevelHandler : public Handler {
>public:
>    void HandleRequest(int level) override {
>        if (level <= 3) {
>            cout << "High level handler 처리" << endl;
>        } else {
>            Handler::HandleRequest(level);  // 다음 핸들러로
>        }
>    }
>};
>```
>```cpp
>// 체인 구성
>LowLevelHandler low;
>MidLevelHandler mid;
>HighLevelHandler high;
>low.SetNext(&mid);
>mid.SetNext(&high);
>// 요청 전달
>low.HandleRequest(1);  // Low가 처리
>low.HandleRequest(2);  // Mid가 처리
>low.HandleRequest(3);  // High가 처리
>```
>>핵심: 포인터로 다음 객체를 가리켜 연결하면, 책임을 순차적으로 전달할 수 있음
># 8. 정적 배열과 포인터 관리
>동적 할당 없이 객체들을 관리하는 방법
>```cpp
>Component* children[10] //최대 10개
>int count = 0;
>children[count++] = &newCild;
>```
>- 동적 할당 없이 배열로 여려 객체 관리
>- 배열 크기는 컴파일 타임에 고정
>- 객체의 주소만 저장하여 다형성 활용

## 가장 중요한 핵심 개념 Top7
1. 순수 가상함수 - 인터페이스 정의, 자식 클래스가 반드시 구현 강제
2. dynamic_cast - 안전한 타입 변환, 런타임에 타입 확인 가능
3. 포인터 맴버 변수 - 객체 조함(컴포지션), 상속보다 유연한 설계
4. 재쉬 함수 - 트리 구조 탐색, 자기 자신을 호출하여 모든 노드 방문
5. 다중 상속 - 여러 인터페이스 구현, 하나의 객체가 여러 역할 수행
6. 함수 오버로딩 - 같은 이름, 다른 타입의 함수로 타입별 동작 분리
7. 포인터 체이닝 - 객체들을 연결하여 요청을 순차적으로 전달
## 각 개념이 사용되는 디자인 패턴

| 개념           | 주로 사용되는 패턴                | 핵심 아이디어     |
| ------------ | ------------------------- | ----------- |
| 순수 가상 함수     | Stategy, State, Command   | 동작을 교체 가능하게 |
| dynamic_cast | Composite, Visitor        | 런타임에 타입 확인  |
| 포인터 맴버       | Decorator, Proxy, Adapter | 객체를 감싸거나 위임 |
| 재귀           | Composite, Interperter    | 트리 구조 순회    |
| 다중 상속        | Bridge, Facade            | 여러 인터페이스 구현 |
| 함수 오버로딩      | Visitor                   | 타입별 동작 분리   |
| 포인터 체이닝      | Chain of Responsibility   | 책임 연쇄 달     |
