```C#

ProcedureComponentInspector::Start() : 유니티 엔진에서 게임 시작시 호출
{
	ProcedureBase[] 생성 -> 자식 클래스인 ProcedureMain, ProcedureGameOver 를 

	procedureType으로 생성 후 mEntranceProcedure에 등록
	ProcedureManager 초기화
	
	yield return new WaitForEndOfFrame();을 만나 현재 함수만 멈추고 현재 프레임을 렌더링하면서 다른 컴포넌트들의 Start함수가 실행되는듯??? (그중 하나로 SoundComponent에서 이벤트, SoundManager등 생성및 초기화가 이뤄짐)

	렌더링이 다 되면 다시 해당 함수로 돌아와 ProcedureManager.StartProcedure()을 통해 mProcedureFsm에 Start함수에 넘겨줌, FsmState에서 실행하고자 하는 ProcedureMain 타입을 가져와 state에 저장 후 StateTime초기화 및 mCurrentState에 해당 state저장 및 연결된 State에 OnEnter 함수 호출
}

ProcedureMain::OnEnter()
{
	오버라이딩 된 부모 함수 호출(ProcedureBase -> FSM의 OnEnter 호출)
	
	WarnIfSceneIsIncomplete()에서 AI가 움직이 수 있는 NavMesh와 Player Fllow Camera가 생성되어 있는지 판단 후 리턴(둘다 있음)
	
	GameSound에서 SoundComponent를 가져와 배경음악 재생
	
	SubscribeUIFailure()를 통해 UI 여는 것을 실패하면 실패 이벤트 등록
	
	OpenOnce()에서 현재 UIComponent에서 파라미터로 넘긴 UI가 열려있는지 확인 후 열려 있다면 return, 안열려 있다면 UI 그룹 지정, 팝업 번호 지정 및 UI Open
	=> HUD, PauseMenu 엶
	
	mGame에 메인 게임인 SurvivalGame 생성 => EnumySpawber, AkkySquad 객체 생성
	
	mGame.Initialize()
		=> base.Initialize()를 통해 GameOver = false, 스폰 지점에 적힌 이름이 스탯 테이블에 등록되어 있는지, 다른 스폰 지점과 중복되지 않는지 확인	
	
		=> ResetRoundState()를 통해 RoundState초기화(점수, 시간, 플레이어 등등 초기화)
		=> SubscribeEvents()를 통해 엔티티 성공/실패 호출 이벤트, 적/플레이어 죽었을때 이벤트, 캐릭터 선택 이벤트 연결
		=> SpawnSelectCharacters()를 통해 선택할 캐릭터 생성 및 캐릭터 선태 화면 조명 스폰
}

```

```C#
유니티 엔진 -> BaseComponent.Update() -> GameFrameworkEntry.Update() 호출
 GameFrameworkEntry.Update()
 {
	 GameFrameworkModules에 저장된 게임 관련 Manager들의 Update 함수를 지속해서 호출
	 예를 들어 FSMManager->FSM->ProcedureMain.Update()에서는 플레이어가 선택이 됐는지, 됐다면 게임 시간, 아군 위치나 행동 등 업데이트, 또는 게임 종료 상태 계속 업데이트
 }
```

# ProcedureComponent
- Unity의 실행 흐름과 GameFramework 코어의 프로시저 관리를 연결하는 컴포넌트
- `Awake()`에서 GameFramework의 IProcedureManager를 가져옴
- Start()에서 Inspector에 등록된 프로시저 타입으로 객체를 생성하고, 프로시저 매니저를 초기화
- 프레임 끝에 StartProcedure()를 호출해 설정된 시작 프로시저에 진입한다. MainScene에서는 ProcedureMain.OnEnter()가 실행

# BaseComponent
- `Awake()`에서 로그, 텍스트 처리 등 GameFramework가 공통으로 사용하는 기능을 초기화
- Unity가 매 프레임 `Update()`를 호출하면, 프레임 경과 시간을 `GameFrameworkEntry.Update()`에 전달
- `GameFrameworkEntry`는 전달받은 시간으로 등록된 각 매니저의 `Update()`를 호출
#  GameFrameworkEntry
- GameFramework 코어의 메니저들을 가져오고, 갱신, 종료하는 진입점
- Manager들이 각자의 역할을 처리한다면 이들을 관리하는 곳

# Manager
## ProcedureManager
- 게임의 프로시저 초기화하고 시작
- ex) StartProcedure(Type) -> 시작 Procedure의 FSM 시작
## FsmManager
- 여러 FSM 관리하고 생신
- 매 프레임 가 FSM 갱신하면 각 FSM이 현재 상태의 OnUpdate 호출
## EventManager
- 이벤트 구독과 발행 처리
- CharacterSelected 이벤트 받아 등록된 OnCharacterSelected() 호출
## EntityManager
- 엔티티의 표시, 겡신, 회수 처리
- ShowEntity()로 요청한 플레이어 표시, 회수 요청시 정리
등등

# FSM
- 등록된 상태 중 현재 상태를 관리하고, 매 프레임 그 상태의 `OnUpdate()`를 호출
- 시작할 때 시작 상태의 `OnEnter()`를 호출
- 상태를 전환할 때 기존 상태의 `OnLeave()`와 새 상태의 `OnEnter()`를 순서대로 호출
- 예시: `ProcedureMain` → `ProcedureGameOver` → `ProcedureMain`

# ProcedureBase
- ProcedureMain, ProcedureGameOver같은 Procedure가 공통으로 상속하는 추상 클래스
- 각 Procedure를 FSM의 상태 하나로 취급할 수 있게 함
## ProcedureMain
- 게임 한 판을 진행하는 상태
- HUD와 일시정지, 메뉴 폼을 열고 SurvivalGame을 만들어 초기화
- SurvivalGame.Update를 호출하고 GameOver가 true면 ProcedureGameOver로 전환
- 게임 종료를 하게 되면 해당 판의 엔티티를 회수, SurvivalGame.ShutDown을 통해 게임 종료 
## ProcedureGameOver
- 남아있는 엔티티 수를 확인
- R키를 누르면 ProcedureMain으로 전환
- HUD와 일시정지 메뉴폼 닫음

# SurvivalGame
- 한 핀의 진행과 규칙을 관리
- ProcedureMAin이 한 판을 시작, 끝내는 툴이라면, Survival은 그 판에서 일어나는 일들을 관리
- 점수 초기화 및 이벤트 구독 및 발생
- 게임시간 갱신 및 적, 아군 스폰 및 점수 관리
- 플레이어 사망시 ProcedureMain에서 ProcedureGameOver로 전환 등