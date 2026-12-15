# Geometry Commander 인수인계 문서

> 작성일: 2026-12-15
> 근거 자료: 이 저장소의 코드·씬·프리팹 파일, git 기록(70개 커밋), 이전 Claude 대화 기록(2026-11-18 ~ 12-14, 포트폴리오 문서 작업)
> 표기 규칙
> - `[확인 필요]`: 코드나 대화에서 확인하지 못한 내용
> - **[결정됨]**: 내가 정했고 코드에 이미 들어간 것
> - **[제안만 함]**: Claude가 제안만 했고 아직 적용하지 않은 것
> - **[코드 분석상 추정]**: 코드를 읽고 판단했지만 Unity에서 실행해 확인하지는 않은 것

**이 문서가 다루는 범위**
이 저장소(`3rd-2D-Project-Gryphon34`)는 수업용 저장소입니다. 수업 예제(`00. Study`), 시험 문제(`50. Assessment`), WebSocket 서버 실습(`Server/`)이 함께 들어 있습니다.
최근(2026-11월) 커밋은 모두 1인 과제 게임 **Geometry Commander**에 대한 것이고, 포트폴리오에도 이 게임이 들어가 있습니다. 그래서 이 문서는 Geometry Commander를 중심으로 쓰고, 나머지 폴더는 2장에서 짧게만 설명합니다.

---

## 0. 요약

| 항목 | 내용 |
|---|---|
| 한 줄 요약 | 방향키 커맨드를 정확히 입력해야 아군 유닛(세모·동그라미·네모·지원 폭격)을 투하할 수 있는 2D 기호 상성 전략 디펜스 (헬다이버즈2의 스트라타젬 입력에서 착안) |
| 현재 완성도 | **1차 버전(v1) 약 90%**: 코어 루프는 완성됐고 빌드도 했지만(2026-07-06), 아래 7장의 버그가 남아 있음<br>**업데이트 기획(v2, `Update.md`) 기준 약 0~5%**: 기획 문서만 있고 구현은 시작하지 않음<br>(두 수치 모두 추정치) |
| **지금 바로 해야 할 일 1가지** | **"재시작 버그"를 직접 확인하기.** Unity에서 `00. MainMenu` 씬을 열고 Play → Start Game → 패배 또는 클리어 → Main Menu → 다시 Start Game을 눌러 보세요. 두 번째 판에서 시간·자원이 멈추거나 콘솔에 에러가 나면 7장 버그 #1입니다. 원인은 매니저 싱글톤이 씬을 넘어 살아남는 것이고, 고치는 방법은 9장 1번에 있습니다. |

---

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트 이름 | Geometry Commander (저장소 이름: `3rd-2D-Project-Gryphon34`) |
| 장르 | 2D 탑다운 전략 디펜스, 1인 기획·개발 |
| 목표 | 제한 시간(현재 씬 값 180초) 동안 베이스(`Base`)의 체력이 0이 되지 않게 버티면 클리어 |
| 핵심 재미 | ① **커맨드 입력의 긴장감**: 유닛 등급이 높을수록 긴 방향키 조합을 틀리지 않고 입력해야 함<br>② **기호 상성 판단**: 세모 > 동그라미 > 네모 > 세모 (가위바위보)<br>③ **자원 관리**: 자원(Cost)·인구수(Supply)·쿨타임 세 가지 제한 안에서 무엇을 언제 투하할지 결정<br>④ **사기(Morale)**: 체력뿐 아니라 사기가 0이 되어도 유닛이 죽음 |
| 개발 기간 | 2026-06-24 첫 커밋 → 07-06 빌드 → 07-07 밸런스 수정 → 11-11 버그 수정 → 11-23 씬 값 변경 |
| Unity 버전 | **6000.3.15f1** (Unity 6) — `ProjectSettings/ProjectVersion.txt` |
| 렌더 파이프라인 | URP 2D (`com.unity.render-pipelines.universal` 17.3.0, 씬에 `Global Light 2D`가 있음) |
| 대상 플랫폼 | PC로 추정. 해상도 1920×1080, 창 모드(`fullscreenMode: 3`). 실제 빌드 타깃(Windows 등)은 `[확인 필요]` |
| 입력 | **새 Input System**(`Keyboard.current`, `Mouse.current`). Player Settings의 입력 처리 방식은 Both(`activeInputHandler: 2`) |
| 코드 편집기 | Rider (2026-07-08 커밋 "Rider로 바꿈") |

### 사용 중인 패키지 / 에셋

| 이름 | 어디서 | 이 게임에서 쓰나? |
|---|---|---|
| Input System 1.19.0 | Unity 패키지 | ✅ 키보드·마우스 입력 |
| TextMeshPro (uGUI 2.0.0 포함) | Unity 패키지 | ✅ UI 텍스트 (`TextMeshProUGUI`) |
| Modern UI Pack | `Assets/99. External Assets/Modern UI Pack` | ✅ 버튼 프리팹(씬의 `Main Button`, `Glow`, `Corner Left` 같은 오브젝트) — `[확인 필요]` 정확히 어떤 프리팹인지 |
| Shift - Complete Sci-Fi UI | `Assets/99. External Assets/` | `[확인 필요]` 네온 SF UI에 썼을 수 있음 |
| `Assets/99. External Assets/GeometryCommander` | 외부 에셋 폴더 | `[확인 필요]` 이 게임용 그림 리소스로 보임 |
| DOTween | `Assets/Plugins/Demigiant` | ❌ 아직 안 씀 (회고에서 "도입하겠다"고만 적음) |
| UniTask | git URL 패키지 | ❌ 이 게임에서는 안 씀 (수업 예제용) |
| LDtk Unity, Newtonsoft Json | OpenUPM·Unity 패키지 | ❌ 수업 예제용 |
| `SingletonBase<T>` (namespace `Jay`) | `Assets/10. Scripts/9. Utils/SingletonBase.cs` | ✅ `GameManager`, `PlayerManager`의 부모 클래스 |
| `SimpleInput` (namespace `Study.Utilities`) | `Assets/10. Scripts/9. Utils/SimpleInput.cs` | ✅ `CommandSystem`이 마우스 위치를 읽을 때 사용 |

---

## 2. 폴더 구조

### 2.1 Geometry Commander 관련 파일 (이것만 보면 됩니다)

```
Assets/
├─ 00. Study/99. HomeWork/GeometryCommander/      ← 씬과 업데이트 기획서
│   ├─ 00. MainMenu.unity        메인 메뉴 (Start Game / 정보 창)
│   ├─ 01. Game.unity            실제 게임 씬
│   └─ Update.md                 v2 업데이트 기획서 (튜토리얼·스테이지·유닛 덱) — 구현 안 함
│
├─ 10. Scripts/1. Unity/99. HomeWork/GeometryCommander/   ← 코드·프리팹 (namespace Geometry)
│   ├─ GeometryCommander.md      기술문서 (저장소 안 버전, 코드보다 오래됨 → 7장 #4)
│   ├─ IfoBackGround.png
│   ├─ Manager/                  게임 전체를 관리하는 스크립트
│   │   ├─ CommandSystem.cs      커맨드 입력 → 유닛 투하
│   │   ├─ GameManager.cs        제한 시간, 클리어/패배 (싱글톤)
│   │   ├─ MainMenu.cs           메인 메뉴 버튼
│   │   ├─ SpawnManager.cs       적 주기적 생성
│   │   └─ UIManager.cs          자원·인구·시간·쿨타임 UI 갱신
│   ├─ Player/                   아군 쪽
│   │   ├─ PlayerManager.cs      자원·인구수·쿨타임 (싱글톤)
│   │   ├─ PlayerUnit.cs         아군 유닛 추상 부모
│   │   ├─ MeleeUnit.cs          근거리 아군 (동그라미·네모 프리팹)
│   │   ├─ RangeUnit.cs          원거리 아군 (세모 프리팹)
│   │   ├─ SupportUnit.cs        지원 폭격
│   │   ├─ DeadState.cs          아군 사망 연출 + 주변 사기 감소
│   │   ├─ Base.cs               지켜야 하는 베이스 (namespace 없음)
│   │   └─ Prefab/  Triangle / Circle / Square / Support .prefab
│   ├─ Enemy/                    적 쪽
│   │   ├─ EnemyUnit.cs          적 추상 부모
│   │   ├─ MeleeEnemy.cs         근거리 적 (동그라미·네모 프리팹)
│   │   ├─ RangeEnemy.cs         원거리 적 (세모 프리팹)
│   │   ├─ EnemyDeadState.cs     적 사망 연출 후 파괴
│   │   └─ Enemy_Triangle / Enemy_Circle / Enemy_Square .prefab
│   ├─ Effect/
│   │   ├─ Bullet.cs + BulletPrefab.prefab   원거리 공격 탄 (보여주기용)
│   │   ├─ BombEffect.cs + Bomb.prefab       지원 폭격 낙하 연출 (클래스명 불일치 → 7장 #5)
│   │   ├─ Ford.prefab, Dead.controller, Effect.png   투하 포드·사망 연출
│   └─ Arrow/  Up / Down / Left / Right .prefab      커맨드 화살표 UI 이미지
│
├─ 10. Scripts/99. Docs/GeometryCommander/       ← 설계 메모
│   ├─ 게임 핵심 루프.md
│   ├─ 사기 시스템 루프.md
│   ├─ 플레이어 유닛 전투 로직 루프.md
│   └─ 새 텍스트 문서.txt         "소환 이펙트(카메라 쉐이크 or 레이저), 전투 이펙트(타격)" 메모
│
└─ 10. Scripts/9. Utils/SingletonBase.cs, SimpleInput.cs   ← 공용 유틸
```

**저장소 밖의 관련 파일** (포트폴리오 저장소)
- `C:\Users\vr9th\Documents\Unity\portfolio-test\src\3-strategy-defense\기술문서.md`: 포트폴리오용 최신 기술문서. 스크린샷 13장이 들어 있고, 저장소 안의 `GeometryCommander.md`보다 새 버전입니다.
- `C:\Users\vr9th\Documents\Unity\portfolio-test\src\3-strategy-defense\images\`: 스크린샷·GIF
- 데모 영상: `C:\Users\vr9th\Downloads\GeometryCommander_demo_v3.mp4`

### 2.2 저장소의 나머지 폴더 (게임과 무관, 수업용)

| 폴더 | 역할 |
|---|---|
| `Assets/00. Study/00 ~ 16` | 수업 예제 씬 (UFO 게임, Merge Game, Action Platformer, Mini Defence, Mini Farm 등) |
| `Assets/00. Study/99. HomeWork/Platform`, `UFO(Obstacle)`, `UFOGAME` | 이전 과제 |
| `Assets/10. Scripts/0 ~ 4` | 자료구조, Unity 기초, OOP·디자인 패턴, C# 심화, 서드파티 라이브러리(DOTween·UniTask) 예제 코드 |
| `Assets/10. Scripts/99. Docs` | 수업 정리 문서 (Unity 2D 컴포넌트 등) |
| `Assets/50. Assessment` | 평가 문제 Q1 인벤토리, Q2 근접 전투, Q3 웨이브 풀 |
| `Assets/98. Tools/00. LDTK` | LDtk 맵 툴 |
| `Assets/99. External Assets` | 외부 에셋 모음 |
| `Assets/Resources`, `Assets/StreamingAssets` | Mini Defence·Mini Farm 수업용 데이터(TSV 테이블·맵) |
| `Assets/_Recovery/0*.unity` | Unity가 자동으로 만든 복구 씬. 예전 Game 씬 복사본으로 보임. 지워도 되는지는 `[확인 필요]` |
| `Assets/CharacterPrefabs`, `Assets/Scenes/SampleScene.unity` | 수업 중 만든 것 / 기본 씬 |
| `Server/HelloServer` | .NET WebSocket 서버 실습 (2026-08) |

---

## 3. 아키텍처

### 3.1 주요 클래스와 책임

| 클래스 | 한 줄 책임 | 누구를 참조하나 |
|---|---|---|
| `CommandSystem` | 유닛 버튼 클릭 → 조건 확인 → 무작위 방향키 생성 → 입력 검사 → 마우스 클릭 위치에 유닛 생성 + 소환 구역 아군 사기 +10 | `PlayerManager`(인스펙터 연결), 유닛 프리팹 4종, 화살표 프리팹 4종, `spawnArea`, `supportRadius`, `arrowUI` |
| `PlayerManager` (싱글톤) | 자원·인구수 보관, 초당 자원 회복, 소환 가능 여부(`CanAfford`), 자원 차감(`UseCost`), 유닛별 쿨타임, 유닛 사망 시 인구수 반환·파괴(`Dead`) | 없음 (다른 클래스가 이걸 참조함) |
| `GameManager` (싱글톤) | 제한 시간(`goalTime`) 감소, 시간이 다 되면 `GameClear`, 베이스가 부서지면 `GameOver`, 끝나면 모든 유닛 파괴·시스템 정지(`StopSystem`) | `Base`, `CommandSystem`, `SpawnManager`, `PlayerManager`, `clearUI`, `failUI` |
| `SpawnManager` | 2초 대기 → 적 3마리를 세로로 줄 세워 생성 → 10초 대기, 무한 반복 | 적 프리팹 3종(`spawnList`), `defaultPos` |
| `UIManager` | 매 프레임 자원·인구·남은 시간 텍스트와 쿨타임 슬라이더 4개 갱신. Main Menu 버튼 | `PlayerManager`, `GameManager` |
| `MainMenu` | Start Game(`01. Game` 로드), 정보 창 열기 | `infoWindow` |
| `Base` | 베이스 체력·체력바. 체력이 0 이하가 되면 `GameManager.Instance.GameOver()` 호출 | `GameManager` |
| `PlayerUnit` (추상) | 아군 공통 데이터(체력·사기·사거리·공격력), 매 프레임 사망 검사, 체력바·사기바 갱신 | — |
| `MeleeUnit` / `RangeUnit` | 코루틴 상태 머신(Spawn → Scan → Attack). 근거리는 **가장 가까운 적**, 원거리는 **체력이 가장 낮은 적**을 노림. 상성에 따른 피격 배율 | `EnemyUnit` |
| `SupportUnit` | 3초 동안 반경 안의 적에게 피해(적마다 1번), 폭탄 연출 생성 후 사라짐 | `EnemyUnit`, `Bomb` 프리팹 |
| `EnemyUnit` (추상) | 적 공통 데이터, 앞을 막는 대상 찾기(`CheckPathBlock`, 시야각 180°), 사망 연출 | `Base`(이름 "Base"로 찾음) |
| `MeleeEnemy` / `RangeEnemy` | 코루틴 상태 머신(Forward → Attack). 처치되면 자원 +5(`reward`), 마지막 일격을 한 아군 사기 +10 | `PlayerUnit`, `Base`, `PlayerManager` |
| `DeadState` / `EnemyDeadState` | 사망 연출 오브젝트에 붙음. 켜지면 잠시 기다렸다가 `PlayerManager.Dead()`로 파괴. 아군용은 반경 2 안 아군 사기 −5 | `PlayerManager` |
| `Bullet` | 원거리 탄이 대상을 따라가다 닿으면 사라짐. **피해는 주지 않음** (피해는 공격자가 직접 `TakeDamage` 호출) | — |
| `FallingBomb` (파일명 `BombEffect.cs`) | 폭탄이 위에서 떨어지는 연출 | — |

### 3.2 클래스 의존 관계

```mermaid
flowchart LR
    subgraph UI
        Btn[유닛 버튼 OnClick] --> CS
        UIM[UIManager]
        MM[MainMenu]
    end
    CS[CommandSystem] -->|IsOnCooldown / CanAfford / UseCost| PM[(PlayerManager<br/>싱글톤)]
    CS -->|Instantiate| PU[PlayerUnit 프리팹들]
    UIM -->|읽기: Cost, Supply, UnitCooldownDic| PM
    UIM -->|읽기: goalTime, IsgameOver| GM[(GameManager<br/>싱글톤)]
    GM -->|StopSystem: enabled=false| CS
    GM --> SM[SpawnManager]
    GM --> PM
    SM -->|Instantiate| EU[EnemyUnit 프리팹들]
    EU -->|TakeDamage| PU
    PU -->|TakeDamage| EU
    EU -->|BaseTakeDamage| B[Base]
    B -->|GameOver| GM
    EU -->|AddCost 처치 보상| PM
    DS[DeadState / EnemyDeadState] -->|Dead: 인구 반환 + Destroy| PM
```

### 3.3 사용한 디자인 패턴

| 패턴 | 어디에 | 왜 썼나 (문서·코드 근거) | 개념 설명 |
|---|---|---|---|
| **싱글톤** | `PlayerManager`, `GameManager` (`SingletonBase<T>` 상속) | 어디서든 `PlayerManager.Instance`로 자원 상태를 묻기 위해 (기술문서 3.2) | 게임에 하나만 있어야 하는 객체를 `Instance`라는 전역 통로로 꺼내 쓰는 방식. 이 프로젝트의 `SingletonBase`는 **씬이 바뀌어도 파괴되지 않게(`DontDestroyOnLoad`)** 만들어져 있어서 7장 #1 버그의 원인이 됩니다. |
| **상태 머신(FSM) — 코루틴 방식** | `MeleeUnit`, `RangeUnit`, `MeleeEnemy`, `RangeEnemy` | 탐색·공격·이동을 상태별 코루틴으로 나눠 흐름을 단순하게 하려고 | `nextStateCoroutine` 변수에 "다음 상태 코루틴"을 넣어 두면, `FiniteStateMachineCoroutine`이 `while` 문으로 그것을 차례로 실행합니다. 상태 하나 = 코루틴 하나입니다. |
| **상태 머신 — enum + switch 방식** | `CommandSystem` (`CommandState.Idle / Commanding / Spawning`) | 입력 단계 구분 | `Update`에서 `switch(currentState)`로 지금 상태에 맞는 일만 합니다. |
| **템플릿 메서드 / 다형성** | `PlayerUnit.TakeDamage` → `MeleeUnit`·`RangeUnit`이 `override` | 공격하는 쪽은 `TakeDamage`만 부르고, 상성 계산은 맞는 쪽이 알아서 하도록 | 부모가 틀(가상 함수)을 정하고 자식이 내용을 채우는 방식. |
| **이벤트 연결(UnityEvent)** | 버튼 `OnClick` → `CommandSystem.OnTriangleClick()` 등 | UI는 CommandSystem 내부 상태를 몰라도 되게 (기술문서 1.3) | 인스펙터에서 버튼에 함수를 연결하는 방식. 코드에서 `AddListener`를 쓰지 않습니다. |

옵저버 패턴(C# `event`/`Action`)은 쓰지 않습니다. UI는 매 프레임 값을 직접 읽습니다(폴링 방식).

### 3.4 핵심 흐름

**① 유닛 소환 흐름**

```mermaid
sequenceDiagram
    actor P as 플레이어
    participant Btn as 유닛 버튼
    participant CS as CommandSystem
    participant PM as PlayerManager
    Btn->>CS: OnTriangleClick() 등
    CS->>PM: IsOnCooldown(type)? / CanAfford(type)?
    alt 불가
        CS-->>P: Debug.LogWarning 후 종료 (화면 안내 없음)
    else 가능
        CS->>CS: InitialCommand: 길이 = (int)UnitType 인 무작위 방향키
        CS->>CS: currentState = Commanding
        loop 방향키 입력마다
            P->>CS: ↑↓←→
            CS->>CS: CheckCommand: 맞으면 화살표 녹색, 틀리면 입력만 초기화
        end
        CS->>CS: 전부 맞음 → currentState = Spawning
        P->>CS: 마우스 좌클릭
        CS->>CS: spawnArea 안인가? (아니면 무시, 계속 Spawning)
        CS->>PM: UseCost(type): 자원 차감, 인구 증가, 쿨타임 코루틴 시작
        CS->>CS: spawnArea 안 모든 아군 사기 +10, 프리팹 Instantiate
        CS->>CS: currentState = Idle
    end
```

**② 전투·사망 흐름**

```mermaid
stateDiagram-v2
    state "아군 (Melee/RangeUnit)" as A {
        [*] --> Spawn: OnEnable
        Spawn --> Scan: 0.5초 후 포드 숨기고 유닛 표시
        Scan --> Scan: 적 없음 (scanCooldown)
        Scan --> Attack: 타겟 발견
        Attack --> Scan: 타겟 사망/사거리 이탈
    }
    state "적 (Melee/RangeEnemy)" as E {
        [*] --> Forward: OnEnable
        Forward --> EAttack: CheckPathBlock: 앞에 아군 또는 Base
        EAttack --> Forward: 타겟 사망/이탈
    }
    A --> 아군사망: HP<=0 또는 사기<=0 (Update에서 검사)
    아군사망 --> [*]: DeadState 0.3초 → 주변 사기 -5 → PlayerManager.Dead (인구 반환)
    E --> 적사망: HP<=0
    적사망 --> [*]: 자원 +5 → EnemyDeadState 0.5초 → PlayerManager.Dead
```

**③ 상성표 (현재 코드 기준, 2026-11-11 수정 후)**
순환: **세모 > 동그라미 > 네모 > 세모**. 숫자는 "맞는 쪽이 받는 피해 배율"입니다.

| 공격자 ↓ / 맞는 쪽 → | 세모 | 동그라미 | 네모 |
|---|---|---|---|
| 세모 | 1.0 | **2.0** | 0.5 |
| 동그라미 | 0.5 | 1.0 | **2.0** |
| 네모 | **2.0** | 0.5 | 1.0 |

- 이 배율은 한곳에 있지 않고 4곳에 흩어져 있습니다: `MeleeUnit.TakeDamage`, `RangeUnit.TakeDamage`, `MeleeEnemy.TakeDamage`, `RangeEnemy.TakeDamage`.
- `RangeUnit`·`RangeEnemy`는 자기 타입을 검사하지 않고 "나는 세모"라고 가정합니다. 그래서 원거리 동그라미 같은 유닛을 만들면 상성이 틀어집니다.
- 사기 피해: `MeleeUnit`만 맞을 때 사기가 `5 × 배율`만큼 깎입니다. `RangeUnit`(세모)은 맞아도 사기가 줄지 않습니다. 의도인지는 `[확인 필요]`.

---

## 4. 핵심 스크립트 목록

경로의 앞부분 `Assets/10. Scripts/1. Unity/99. HomeWork/GeometryCommander/`는 `GC/`로 줄여 씁니다.

| 파일 경로 | 클래스 | 역할 | 상태 |
|---|---|---|---|
| `GC/Manager/CommandSystem.cs` | `CommandSystem` | 커맨드 입력·유닛 투하 | 완료 (11-11 버그 수정). 책임이 너무 많아서 분리 예정 |
| `GC/Player/PlayerManager.cs` | `PlayerManager` | 자원·인구·쿨타임 | 완료. `Dead(EnemyUnit)`에 "누가 죽였는지 어떻게 알리지?"라는 고민 주석이 남아 있음 |
| `GC/Manager/GameManager.cs` | `GameManager` | 시간·클리어·패배 | 완료. 재시작 버그 의심 (7장 #1) |
| `GC/Manager/SpawnManager.cs` | `SpawnManager` | 적 생성 | 임시 수준. 웨이브 개념이 없고 12초마다 3마리를 고정 생성 |
| `GC/Manager/UIManager.cs` | `UIManager` | HUD 갱신 | 완료 |
| `GC/Manager/MainMenu.cs` | `MainMenu` | 메인 메뉴 | 완료 |
| `GC/Player/Base.cs` | `Base` | 베이스 체력 | 완료 (namespace 없음) |
| `GC/Player/PlayerUnit.cs` | `PlayerUnit` | 아군 부모 | 완료. `using UnityEngine.UIElements` 미사용 |
| `GC/Player/MeleeUnit.cs` | `MeleeUnit` | 근거리 아군 | 완료. `RangeUnit`과 상태 머신 코드가 중복 |
| `GC/Player/RangeUnit.cs` | `RangeUnit` | 원거리 아군 | 완료 (11-11 사거리 판정 수정) |
| `GC/Player/SupportUnit.cs` | `SupportUnit` | 지원 폭격 | 동작하지만 구조가 임시. `Awake`를 비워 둬서 부모 초기화를 건너뜀 (7장 #6) |
| `GC/Player/DeadState.cs` | `DeadState` | 아군 사망 처리 | 완료 |
| `GC/Enemy/EnemyUnit.cs` | `EnemyUnit` | 적 부모 | 완료 |
| `GC/Enemy/MeleeEnemy.cs` | `MeleeEnemy` | 근거리 적 | 완료 (11-11 상성 수정) |
| `GC/Enemy/RangeEnemy.cs` | `RangeEnemy` | 원거리 적 | 수정 필요: 죽어도 공격 코루틴이 멈추지 않음 (7장 #7) |
| `GC/Enemy/EnemyDeadState.cs` | `EnemyDeadState` | 적 사망 처리 | 완료 |
| `GC/Effect/Bullet.cs` | `Bullet` | 탄 연출 | 완료 (연출 전용) |
| `GC/Effect/BombEffect.cs` | `FallingBomb` | 폭탄 낙하 연출 | **수정 필요**: 파일명과 클래스명이 다름 (7장 #5) |
| `Assets/10. Scripts/9. Utils/SingletonBase.cs` | `Jay.SingletonBase<T>` | 싱글톤 부모 | 공용 유틸. 무조건 `DontDestroyOnLoad`를 함 |

---

## 5. 씬 / 프리팹 / ScriptableObject

### 5.1 씬

| 씬 (경로: `Assets/00. Study/99. HomeWork/GeometryCommander/`) | Build Settings 순서 | 역할 | 주요 오브젝트 |
|---|---|---|---|
| `00. MainMenu.unity` | 0 | 시작 화면. Start Game, 정보 창(01 상성 / 02 사기 / 03 클리어 조건) | `MainMenu` 스크립트, Canvas, EventSystem |
| `01. Game.unity` | 1 | 실제 게임 | `GameManager`, `PlayerManager`, `CommandSystem`(자식 `supportRadius`), `SpawnManager`(자식 `spawnPos`), `UIManager`, `Base`, `SpawnArea`, `GameClear`/`GameFail` 패널, 쿨타임 슬라이더 4개, 유닛 정보 패널(`TriangleInfo` 등), `CommandPanelImage` |

씬 이름은 코드에 문자열로 들어 있습니다: `MainMenu.cs`의 `"01. Game"`, `UIManager.cs`의 `"00. MainMenu"`. 씬 이름을 바꾸면 코드도 같이 바꿔야 합니다.

### 5.2 프리팹

| 프리팹 | 스크립트 | 꼭 있어야 하는 자식 오브젝트 |
|---|---|---|
| `Player/Prefab/Triangle` | `RangeUnit` (myType=Triangle) | `helathBar`, `moraleBar`, `DeadState`(`DeadState.cs`) |
| `Player/Prefab/Circle`, `Square` | `MeleeUnit` | `helathBar`, `moraleBar`, `Effect`, `DeadState` |
| `Player/Prefab/Support` | `SupportUnit` | `Radius`, `DeadState` |
| `Enemy/Enemy_Triangle` | `RangeEnemy` | `helathBar`, `DeadState`(`EnemyDeadState.cs`) |
| `Enemy/Enemy_Circle`, `Enemy_Square` | `MeleeEnemy` | `helathBar`, `Effect`, `DeadState` |
| `Effect/BulletPrefab` | `Bullet` | — |
| `Effect/Bomb` | `BombEffect.cs`(클래스 `FallingBomb`) | — |
| `Arrow/Up·Down·Left·Right` | 없음 (Image) | — |

> ⚠️ 체력바 자식 이름은 오타가 난 **`helathBar`** 그대로여야 합니다. 코드가 `transform.Find("helathBar")`로 찾기 때문입니다(`PlayerUnit.cs:42`, `EnemyUnit.cs:46`). 이름을 고치려면 코드와 모든 프리팹을 함께 바꿔야 합니다.

### 5.3 현재 수치 (프리팹·씬에 저장된 값)

**아군** (공격 쿨타임 2초, 공격 딜레이 0.5초, 최대 사기 100은 공통)

| 유닛 | 사거리 | 공격력 | 체력 | 커맨드 길이 | 쿨타임 |
|---|---|---|---|---|---|
| 세모 (원거리) | 2.8 | 7 | 70 | 5 | 5초 |
| 동그라미 (근거리) | 1.8 | 8 | 100 | 7 | 7초 |
| 네모 (근거리) | 1.4 | 7 | 150 | 9 | 9초 |
| 지원 폭격 | 반경 3 | 100 (적마다 1번) | — | 12 | 15초 |

**적** (이동속도 1, 시야각 180°, 공격 쿨타임 1.5초, 처치 보상 5는 공통)

| 적 | 사거리 | 공격력 | 체력 |
|---|---|---|---|
| 세모 (원거리) | 2 | 6 | 60 |
| 동그라미 (근거리) | 1.3 | 8 | 90 |
| 네모 (근거리) | 1 | 7 | 130 |

**경제** (`01. Game.unity`의 `PlayerManager`, 2026-11-23 커밋 값)

| 항목 | 세모 | 동그라미 | 네모 | 지원 폭격 |
|---|---|---|---|---|
| 자원 비용 | 8 | 10 | 18 | 25 |
| 인구수 | 4 | 6 | 8 | 0 |

- 최대 자원 50, 시작 자원 50, 초당 자원 +2, 최대 인구 20, 제한 시간 180초. 적은 3마리씩, 간격 2.5로 생성됩니다.
- ⚠️ **코드에 적힌 기본값과 씬 값이 다릅니다.** 코드 기본값은 10/15/20/25, 인구 2/4/6입니다. **실제 게임은 씬 값을 씁니다.** 인스펙터 값이 코드 기본값보다 우선하기 때문입니다.
- ⚠️ 커맨드 길이와 쿨타임은 인스펙터가 아니라 **enum의 숫자**입니다: `PlayerManager.UnitType`(Triangle=5, Circle=7, Square=9, Support=12)과 `PlayerManager.CoolDown`. 프리팹에는 `myType: 5`처럼 **숫자로 저장**돼 있어서, enum 숫자를 바꾸면 프리팹의 유닛 타입이 깨집니다.

### 5.4 인스펙터에서 꼭 연결해야 하는 참조

| 컴포넌트 | 필드 | 연결할 대상 |
|---|---|---|
| `CommandSystem` | `playerManager` | 씬의 `PlayerManager` |
| | `trianglePre`, `circlePre`, `squarePre`, `supportPre` | 아군 프리팹 4종 |
| | `arrowPre[0..3]` | **순서 중요: Up, Down, Left, Right** (enum `Arrow` 순서와 같아야 함) |
| | `spawnArea` | `SpawnArea` 오브젝트의 Collider2D (투하 가능 구역) |
| | `supportRadius` | `CommandSystem`의 자식 `supportRadius`(SpriteRenderer). 비어 있으면 `Awake`에서 에러 |
| | `arrowUI` | 화살표가 생성될 UI 부모 Transform |
| `GameManager` | `playerBase`, `commandSystem`, `spawnManager`, `playerManager`, `clearUI`(GameClear), `failUI`(GameFail) | 씬 오브젝트들 |
| `SpawnManager` | `defaultPos` | 자식 `spawnPos` |
| | `spawnList` | 적 프리팹 3종 (**3개 이상 필요**, `Random.Range(0,3)`) |
| `UIManager` | `playerManager`, `gameManager`, 텍스트 4개, 슬라이더 4개 | 씬 UI |
| `Base` | `hpBar` | 베이스 체력바 |
| 유닛 버튼 4개 | `OnClick` | `CommandSystem.OnTriangleClick / OnCircleClick / OnSquareClick / OnSupportClick` |
| 각 유닛 프리팹 | `targetLayer` | 아군 → `Enemy` 레이어, `DeadState.unitLayer` → `Unit` 레이어 `[확인 필요: 실제 선택된 레이어]` |
| 각 유닛·적 프리팹 | `unitRenderer`, `fordRenderer`, `enemyRenderer`, `deadState`, `attackEffect`, `bulletPrefab`, `bombPrefab` | 프리팹 안의 자식 |

**이름으로 찾는 오브젝트**: 적은 `GameObject.Find("Base")`로 베이스를 찾습니다(`EnemyUnit.cs:49`). 씬의 베이스 오브젝트 이름은 반드시 **`Base`**여야 합니다.

**사용 레이어** (`ProjectSettings/TagManager.asset`): `Enemy`, `Unit`(그 밖에 `Player`, `Ground`, `Interaction`은 수업용).

### 5.5 ScriptableObject

**쓰지 않습니다.** 모든 수치는 프리팹·씬 인스펙터 값이나 코드의 enum에 있습니다. (SO로 옮기자는 것은 Claude의 제안 → 8장)

---

## 6. 진행 현황

### ✅ 완료
- 메인 메뉴 → 게임 씬 이동, 정보 창
- 커맨드 입력 소환: 버튼 → 조건 검사 → 무작위 커맨드 → 실시간 검증(틀리면 입력만 초기화) → 구역 클릭 투하
- 자원·인구·쿨타임 시스템, 초당 자원 회복, 처치 보상
- 아군 3종 + 지원 폭격, 적 3종의 코루틴 상태 머신 전투
- 기호 상성(순환형), 사기 시스템(피격 감소, 주변 아군 사망 시 −5, 투하 시 +10, 처치 시 +10)
- 체력바·사기바, 쿨타임 슬라이더, 지원 폭격 반경 커서
- 게임 클리어(시간 생존)/패배(베이스 파괴) 화면
- 2026-07-06 빌드, 07-07 밸런스 수정
- **2026-11-11 버그 4개 수정** (포트폴리오 문서를 정리하며 코드와 대조하다 발견)

  | 위치 | 고치기 전 문제 | 고친 내용 |
  |---|---|---|
  | `CommandSystem.CheckCommand` | 틀리면 정답 리스트까지 비워서, 다음 입력 때 인덱스 범위 초과 예외 | 정답은 유지하고 입력 기록·화살표 색만 초기화 |
  | `PlayerManager.CanAfford` | 지원 폭격이 자원 검사까지 건너뛰어 자원이 음수가 될 수 있음 | 지원 폭격도 자원은 검사 |
  | `MeleeUnit`·`MeleeEnemy.TakeDamage` | 네모의 배율이 반대로 들어가 동그라미와 네모가 서로에게 강했음 | 세모 > 동그라미 > 네모 > 세모로 통일 |
  | `RangeUnit.AttackCoroutine` | 원거리 아군만 중심점 거리로 사거리를 판정 | `ClosestPoint`(외곽선) 기준으로 통일 |
  | `CommandSystem.OnXxxClick` (함께 수정) | 지원 폭격을 눌렀다가 조건이 안 되면 `IsSupport`가 true로 남음 | 조건 통과 뒤에 `IsSupport` 설정 |

- 포트폴리오 기술문서: 스크린샷 13장, 표·다이어그램 추가(11-23), 넘버링 수정(11-25)

### 🔧 진행 중 / 어중간하게 남은 것
- **밸런스 값**: 11-23에 씬 값을 8/10/18/25, 초당 2, 180초로 바꿔 커밋함. 그런데 게임 안 UI 글자와 포트폴리오 문서는 예전 값(12/15/22/30)입니다. 어느 값이 최종인지 `[확인 필요]`
- **포트폴리오 반영**: 기술문서를 고친 뒤 `/portfolio-build 3-strategy-defense`를 다시 실행했는지 `[확인 필요]`
- **에디터 스크린샷 3장** (11-23에 Claude가 요청): 사거리 기즈모가 보이는 씬 뷰, `PlayerManager` 인스펙터, 유닛 버튼 `OnClick` 연결 화면. 찍었는지 `[확인 필요]`

### ⬜ 아직 시작 안 함
- 리팩토링 (회고 4.3에서 직접 세운 계획): `CombatManager`·`UnitSpawner` 분리, 상태 머신을 `PlayerUnit`으로 통합, 타겟팅만 인터페이스로 분리
- DOTween 연출 (포드 낙하, 타격, 파괴), 카메라 쉐이크, 베이스 피격 시 빨간 테두리
- 사운드 전체 (현재 사운드 없음)
- v2 업데이트(`Update.md`): 튜토리얼, 스테이지 확장, 신규 유닛(해킹·은신 적), 클리어 보상·유닛 덱 교환 UI, 등고선·그리드 배경

---

## 7. 알려진 버그와 제약 사항

심각도: 🔴 게임 진행에 영향 / 🟡 눈에 띄는 문제 / ⚪ 사소함

| # | 심각도 | 증상 | 재현 방법 | 원인 | 지금까지 시도한 것 |
|---|---|---|---|---|---|
| 1 | 🔴 | **두 번째 판이 제대로 안 돌아갈 가능성이 높음** (시간이 안 줄거나, 클리어·패배가 안 되거나, HUD가 멈추거나, 자원이 안 참) **[코드 분석상 추정, 실행 확인 안 함]** | `00. MainMenu`에서 Play → Start Game → 끝까지 진행 → Main Menu → 다시 Start Game | `SingletonBase.Awake`(`SingletonBase.cs:55`)가 무조건 `DontDestroyOnLoad`를 합니다. 그래서 첫 판의 `GameManager`·`PlayerManager`가 메뉴를 거쳐 다음 판까지 살아남습니다. 두 번째 판의 새 매니저는 "중복"으로 파괴됩니다. 살아남은 옛 `GameManager`는 `IsgameOver/IsgameClear=true` 상태이고, 옛 `PlayerManager`는 `StopSystem`이 `enabled=false`로 꺼 둔 상태입니다. 씬 오브젝트들(`UIManager.gameManager`, `CommandSystem.playerManager`)은 파괴된 새 매니저를 가리킵니다. | 없음 |
| 2 | 🟡 | **게임 안 글이 실제와 다름** (씬 파일에서 확인함) | 메인 메뉴 정보 창, 게임 화면 유닛 패널 | 정보 창의 "01. Unit Counters"에는 `Triangle>Square>Circle>Triangle...`로 적혀 있지만, 실제는 세모 > 동그라미 > 네모입니다. 유닛 패널에는 `Cost : 12/15/22/30`, `Sup = 2/4/6`으로 적혀 있지만, 실제는 8/10/18/25, 인구 4/6/8입니다. | 11-23에 Claude가 "Unity에서 고쳐야 한다"고 알렸지만 아직 안 고침 |
| 3 | 🟡 | 포트폴리오 기술문서의 비용 표(12/15/22/30)가 현재 씬 값(8/10/18/25, 초당 2)과 다름 | `portfolio-test/src/3-strategy-defense/기술문서.md` §2.3 | 11-23 오전에 문서를 그때의 "게임 값"으로 맞춘 뒤, 같은 날 씬 값을 다시 바꿔 커밋함 | 없음. **어느 값으로 맞출지 결정 필요** |
| 4 | ⚪ | 저장소 안 `GeometryCommander.md`가 코드보다 오래됨 | 문서 1.3의 `CheckCommand` 예시, 2.3의 네모 상성, 3.3의 `CanAfford` 예시 | 11-11 버그 수정 전 코드가 그대로 남아 있음. 최신 문서는 포트폴리오 쪽 | 포트폴리오 문서만 갱신함 |
| 5 | 🟡 | 지원 폭격의 폭탄이 위에서 떨어지는 연출이 안 나올 수 있음 **[확인 필요]** | 지원 폭격 사용 후 콘솔에서 "The referenced script ... could not be loaded" 같은 경고 확인 | `BombEffect.cs`의 클래스 이름이 `FallingBomb`입니다(`BombEffect.cs:6`). Unity는 MonoBehaviour의 **파일 이름과 클래스 이름이 같아야** 컴포넌트로 인식합니다. | 없음 |
| 6 | 🟡 | 지원 폭격이 끝날 때 주변 아군 사기가 −5씩 깎임 (의도인지 `[확인 필요]`) | 아군 근처에 지원 폭격 → 3초 뒤 사기바 확인 | `Support.prefab`의 `DeadState` 자식에 아군용 `DeadState.cs`가 붙어 있어서, 폭격이 "사망"할 때 주변 사기 감소가 실행됨. 또 `SupportUnit.Update`는 `isDead` 뒤 매 프레임 `DeadState()`를 다시 부름 | 없음 |
| 7 | 🟡 | 원거리 적(세모)이 죽은 뒤 0.5초 동안 계속 공격할 수 있음 [코드 분석상 추정] | 세모 적을 아군 사거리 안에서 처치 | `RangeEnemy.Update`(`RangeEnemy.cs:10-19`)에 `StopAllCoroutines()`가 없음. `MeleeEnemy`에는 있음 | 없음 |
| 8 | ⚪ | 투하할 때 사기 +10이 "투하 위치 주변"이 아니라 **소환 구역 전체** 아군에게 들어감 | 소환 구역 양 끝에 아군을 두고 한쪽에 투하 | `CommandSystem.cs:249`가 `spawnArea.bounds` 전체로 `OverlapBoxAll`을 함. 기술문서는 "낙하 위치 반경 내"로 설명 | 없음 |
| 9 | ⚪ | 투하한 뒤에도 녹색 화살표가 다음 커맨드 전까지 화면에 남음 [코드 분석상 추정] | 유닛 하나 투하 후 화살표 UI 확인 | `SetSpawnPosition`이 `arrowUI` 자식을 지우지 않음 | 없음 |
| 10 | ⚪ | 조건이 안 돼 소환을 못 할 때 화면 안내 없음 (콘솔 경고만 나옴) | 자원 부족 상태에서 버튼 클릭 | `CheckCondition`이 `Debug.LogWarning`만 함 | 없음 |
| 11 | ⚪ | 탄이 닿는 순간 대상이 이미 파괴됐다면 NullReferenceException이 날 수 있음 | 드묾 | `Bullet.OnTriggerEnter2D`가 `targetObj`의 null을 검사하지 않음 | 없음 |
| 12 | ⚪ | 적 생성 위치가 기준점에서 위쪽으로만 줄 섬 | — | 주석("y ±3.5")과 달리 `startY + gap*i` | 의도일 수 있음 |

**제약 사항 (건드릴 때 조심할 것)**
- enum 숫자(`UnitType` 5/7/9/12)가 커맨드 길이이고, 프리팹에도 숫자로 저장돼 있음 → 5.3 참고
- 체력바 자식 이름 `helathBar`, 베이스 이름 `Base`를 코드가 문자열로 찾음
- 씬 이름 `"00. MainMenu"`, `"01. Game"`이 코드에 문자열로 들어 있음
- 원거리 유닛·원거리 적 클래스는 "세모"라고 가정함 (자기 타입을 검사하지 않음)
- 피해는 탄(`Bullet`)이 아니라 공격자가 `attackDelay` 뒤에 직접 줌 → 탄이 빗나가도 피해가 들어감
- `ProjectSettings`의 `productName`이 `Unity_Basic_2D`(수업용 이름) → 빌드한 exe 이름도 이 이름이 됨

---

## 8. 주요 결정 기록

### 8.1 내가 결정해서 적용한 것 **[결정됨]**

| 결정 | 이유 | 버린 대안 |
|---|---|---|
| 클릭 즉시 소환 대신 **방향키 커맨드 입력 소환** (스트라타젬식) | 실시간 압박 속에서 "오타 없이 조작하는" 긴장감과 성취감 | 일반적인 클릭 즉시 소환 |
| 커맨드를 **입력할 때마다 바로 검증**하고, 틀리면 유닛 선택은 유지한 채 입력만 초기화 | 빠른 판단이 중요한데 끝까지 다 쳐야 실패를 알면 플레이어가 납득하지 못함 | 다 입력한 뒤 한 번에 검증 (로직은 더 단순) |
| 커맨드 길이는 유닛 등급에 비례 (5/7/9/12) | 강한 유닛일수록 입력 부담을 키움 | — |
| 탐지는 `Physics2D.OverlapCircleAll` + `LayerMask`, 사거리 판정은 `Collider2D.ClosestPoint`(**외곽선 기준**)로 통일 | 중심점 거리를 쓰면 큰 유닛을 탐지하고도 공격하지 않는 버그가 났음. 모든 객체를 도는 방식은 비효율적 | 모든 유닛을 순회하며 `Vector3.Distance` (중심점 기준) |
| 아군은 **제자리 고정**, 적은 베이스로 돌격 (비대칭) | 후퇴할 수 없게 해서 "어디에 무엇을 놓을지" 판단을 강제 | — |
| 근거리 아군은 **가장 가까운 적**, 원거리 아군은 **체력이 가장 낮은 적**을 노림 | 병종마다 역할을 다르게 | — |
| 상성 **세모 > 동그라미 > 네모 > 세모**, 유리 2배 / 불리 0.5배 | 가위바위보식 카운터 배치 | (11-11 전에는 네모 배율이 반대로 된 버그 상태였음) |
| 자원·인구·쿨타임 **세 가지 제한** | 한 유닛만 물량으로 뽑는 전략을 막음 | — |
| `PlayerManager`를 **싱글톤**으로, 묻기(`CanAfford`)와 쓰기(`UseCost`)를 분리 | 외부에서 자원을 직접 깎지 못하게 중앙에서 통제 | — |
| 쿨타임 상태를 **Dictionary 2개**로 관리 (`IsCooldownDic` 잠금용, `UnitCooldownDic` UI 진행률 0~1용) | 유닛이 4종으로 고정이라 메모리보다 직관성이 중요. UI는 키만 조회하면 돼서 결합도가 낮음 | — |
| 지원 폭격은 **인구를 차지하지 않지만 자원은 검사** | 11-11 버그 수정 때 정함 | 자원 검사도 건너뛰기 (자원 음수 버그) |
| 유닛 체력뿐 아니라 **사기가 0이 되어도 사망** | 주변 아군의 죽음과 투하가 전선 유지에 영향을 주게 | — |
| 포트폴리오 문서 작업 범위 (11-23) | "게임 값으로 바꾸고, GeometryDefence 문서만 바꿔" / 다른 프로젝트 문서에 한 수정은 "그대로 둬" | — |

### 8.2 직접 세운 계획 — 아직 안 함 (기술문서 회고 4.3, `Update.md`)
- `CombatManager`를 만들어 상성 계산·광역 피해·사망 보상을 모으고, 유닛은 "타겟 지정과 타격"만 하게 하기
- `CommandSystem`의 소환 로직을 `UnitSpawner`로 분리
- `MeleeUnit`/`RangeUnit`의 중복 상태 머신을 `PlayerUnit`으로 올리고, 타겟팅(`Scan`)만 인터페이스로 분리
- DOTween으로 포드 낙하·타격·파괴 연출
- v2: 튜토리얼(UI 하이라이트), 스테이지 확장, 신규 적(해킹·은신), 클리어 보상 → 유닛 덱 교환(드래그 앤 드롭), 사운드(SF 기계음·무전음), 카메라 쉐이크, 등고선·그리드 배경

### 8.3 Claude가 제안만 하고 적용하지 않은 것 **[제안만 함]**

| 제안 | 언제·어디서 | 상태 |
|---|---|---|
| 게임 안 글(정보 창 상성 순서, 유닛 패널 Cost/Sup) 고치기 | 2026-11-23 대화 | 안 고침 (씬 파일에서 확인) |
| 에디터 스크린샷 3장(기즈모, `PlayerManager` 인스펙터, 버튼 `OnClick`) 직접 찍기 | 2026-11-23 대화 | `[확인 필요]` |
| 기술문서를 고친 뒤 `/portfolio-build` 다시 실행 | 11-23, 11-25 대화 | `[확인 필요]` |
| 포트폴리오 템플릿 기준에 맞게 "AI 활용 방식" 장의 번호를 빼고 회고를 앞으로 당기기 | 2026-11-25 대화 | `[확인 필요]` |
| 상성 배율을 4곳에 흩어 두지 말고 **3×3 표 하나**로, 유닛 수치는 **ScriptableObject**로 | 2026-12-14, 다른 프로젝트 대화에서 GC의 약점으로 정리 | 적용 안 함 |
| (이 문서에서 새로 제안) 7장 버그 #1·#5·#7 수정 방법 | 9장 | 적용 안 함 |

---

## 9. 다음 할 일 (우선순위순)

### 1. 재시작 버그 확인·수정 🔴 — 난이도: 하~중
- **먼저 확인**: 0장 "지금 바로 해야 할 일" 순서대로 재현하세요.
- **열 파일**: `Assets/10. Scripts/9. Utils/SingletonBase.cs`
- **방법 (택 1)** — Claude 제안
  - (권장) `SingletonBase`에 `protected virtual bool DontDestroy => true;`를 추가하고, `Awake`에서 `if (DontDestroy) DontDestroyOnLoad(gameObject);`로 바꿉니다. 그다음 `GameManager.cs`와 `PlayerManager.cs`에 `protected override bool DontDestroy => false;`를 넣습니다. 이 매니저들은 게임 씬 안에서만 살면 됩니다.
  - 주의: `SingletonBase`는 수업 예제(Mini Defence 등)도 쓰므로, 기본값은 `true`로 두어 다른 예제가 깨지지 않게 합니다.
- **확인**: 두 판 연속으로 했을 때 시간·자원·HUD·클리어/패배가 모두 정상인지 봅니다.

### 2. 밸런스 값 최종 결정 + 게임 안 글 맞추기 🟡 — 난이도: 하
- **결정할 것**: 비용을 현재 씬 값(8/10/18/25, 초당 2)으로 할지, 포트폴리오 문서 값(12/15/22/30, 초당 1)으로 할지
- **할 일**
  1. `01. Game.unity`에서 `PlayerManager` 인스펙터 값을 확정합니다.
  2. 같은 씬의 `TriangleInfo`/`CircleInfo`/`SquareInfo`/`SupportInfo` 텍스트를 실제 값으로 고칩니다.
  3. `00. MainMenu.unity` 정보 창의 `01. Unit Counters` 글을 `Triangle>Circle>Square>Triangle...`로 고칩니다.
  4. (선택) `PlayerManager.cs`의 코드 기본값도 같은 숫자로 맞춥니다.
  5. 포트폴리오 `기술문서.md`의 표를 맞추고 `/portfolio-build`를 실행합니다.
- **더 나아가기**: UI 글을 `Start()`에서 `PlayerManager.GetCost()`로 채우면 숫자가 다시 어긋나지 않습니다.

### 3. 작은 버그 3개 🟡 — 난이도: 하
- `GC/Effect/BombEffect.cs`: 클래스 이름을 `BombEffect`로 바꿉니다. 또는 **Unity 에디터 안에서** 파일 이름을 `FallingBomb.cs`로 바꿉니다(.meta GUID가 유지되도록 탐색기에서 바꾸지 마세요). 그다음 `Bomb.prefab`에 스크립트가 붙어 있는지 확인합니다.
- `GC/Enemy/RangeEnemy.cs` `Update`: `IsDead = true;` 다음 줄에 `StopAllCoroutines();`를 넣습니다 (`MeleeEnemy`와 같게).
- `GC/Player/SupportUnit.cs`: 폭격이 끝날 때 사기 감소를 원하지 않으면, `Support.prefab`의 `DeadState` 자식에서 `DeadState` 컴포넌트를 빼고 `SupportUnit.DeadState()`에서 바로 `PlayerManager.Instance.Dead(this)`를 부릅니다. 또 `Update`가 매 프레임 `DeadState()`를 부르지 않도록 한 번만 실행되게 bool로 막습니다.

### 4. 저장소 안 기술문서 정리 ⚪ — 난이도: 하
- `GC/GeometryCommander.md`를 포트폴리오 쪽 최신 `기술문서.md` 내용으로 바꾸거나, 맨 위에 "최신본은 portfolio-test 쪽"이라고 한 줄 적습니다.

### 5. 리팩토링 (회고 계획) — 난이도: 중~상
순서대로 하면 부담이 적습니다.
1. **상성 표 하나로 모으기**: 새 static 클래스 `Counter`(예: `GC/Manager/Counter.cs`)에 `float GetMultiplier(Shape attacker, Shape defender)`를 만듭니다. 4개 `TakeDamage`가 이것만 부르게 합니다. 이때 `PlayerManager.UnitType`과 `EnemyUnit.EnemyType`을 공통 `Shape` enum(Triangle/Circle/Square)으로 묶어야 합니다. **프리팹에 숫자로 저장된 `myType` 값이 깨지지 않게** 기존 enum은 남겨 두고 변환 함수를 쓰세요.
2. **상태 머신 중복 제거**: `MeleeUnit`/`RangeUnit`의 `FiniteStateMachineCoroutine`·`SpawnCoroutine`·`ScanCoroutine`을 `PlayerUnit`으로 옮깁니다. 서로 다른 부분인 타겟 고르기(`GetClosestEnemy` / `GetLowHealthEnemy`)와 공격 방식은 `protected abstract`로 남깁니다.
3. **`UnitSpawner` 분리**: `CommandSystem.SetSpawnPosition`의 Instantiate·사기 회복 부분을 새 클래스로 옮깁니다.
4. **유닛 수치를 ScriptableObject로**: `UnitData : ScriptableObject`(비용, 인구, 쿨타임, 커맨드 길이, 프리팹)를 만들면 enum 숫자 꼼수(5/7/9/12)를 없앨 수 있습니다. v2의 "유닛 덱" 기능의 기반이 됩니다.

### 6. 연출·사운드 — 난이도: 중
- DOTween(이미 `Assets/Plugins/Demigiant`에 있음): 포드 낙하(`PlayerUnit`의 `SpawnCoroutine` 0.5초 대기 부분), 피격 시 흔들림, 카메라 쉐이크(`Camera.main.DOShakePosition`)
- 사운드: `AudioSource` + 효과음. 커맨드 입력 성공/실패는 `CommandSystem.CheckCommand`에서 재생합니다.

### 7. v2 업데이트 (`Update.md`) — 난이도: 상
- 튜토리얼 → 스테이지 데이터화(웨이브 정의를 SO 또는 TSV로; 수업 Mini Defence의 TSV 리더를 참고) → 클리어 보상 → 유닛 덱 UI(드래그 앤 드롭) 순서를 권장합니다. 5번의 ScriptableObject 작업을 먼저 해 두면 훨씬 쉽습니다.

---

## 10. 실행 및 빌드 방법

### 처음 열 때
1. **Unity Hub**에서 Unity **6000.3.15f1**을 설치합니다. 같은 버전을 권장합니다. 다른 버전으로 열면 업그레이드 창이 뜹니다.
2. Hub → Add → `C:\Users\vr9th\Documents\Unity\3rd-2D-Project-Gryphon34` 폴더를 추가하고 엽니다.
3. 첫 실행 때 패키지를 내려받으므로 **인터넷이 필요**합니다.
   - UniTask는 git URL 패키지라 **Git이 설치돼 있어야** 합니다. 없으면 패키지 오류가 나지만, 이 게임은 UniTask를 쓰지 않습니다.
   - LDtk는 OpenUPM 레지스트리(`Packages/manifest.json`의 `scopedRegistries`)에서 받습니다.
4. 다른 PC에서 새로 받는 경우: `git clone https://github.com/KooHoo-Dev/3rd-2D-Project-Gryphon34.git`
5. 콘솔에 빨간 컴파일 에러가 없는지 확인합니다. 다른 수업 예제 코드가 같은 어셈블리(`Assembly-CSharp`)에 있어서, 예제 하나만 깨져도 게임 전체가 실행되지 않습니다.

### 테스트할 때
- **처음부터**: `Assets/00. Study/99. HomeWork/GeometryCommander/00. MainMenu.unity`를 열고 Play
- **게임만 빨리**: `01. Game.unity`를 열고 Play. 메뉴를 거치지 않아도 동작합니다.
- 조작: 화면의 유닛 버튼 클릭 → **키보드 방향키**로 화살표 입력 → 소환 구역(`SpawnArea`) 안을 **마우스 좌클릭**
- 빠른 테스트 팁: `GameManager.goalTime`을 줄이면 클리어를, `PlayerManager`의 `maxCost`·`costPerSecond`를 늘리면 소환을 빠르게 시험할 수 있습니다.
- 유닛을 선택하면 Scene 뷰에 사거리 기즈모(아군 파랑, 적 빨강)가 그려집니다.

### 빌드
- File → Build Profiles (또는 Build Settings)에 이미 `00. MainMenu`(0번), `01. Game`(1번)이 들어 있습니다.
- 플랫폼: PC로 추정, `[확인 필요]`. 해상도 1920×1080, 창 모드.
- 빌드 결과물 위치·exe 이름: `[확인 필요]`. Product Name이 `Unity_Basic_2D`이므로 필요하면 Player Settings에서 `Geometry Commander`로 바꾸세요.

### Git
- 브랜치 `main` 하나만 씀. 커밋 메시지는 대부분 `.` 또는 날짜
- `.gitignore`가 Library 등을 제외함. `Server/HelloServer`의 `bin/`·`obj/`는 커밋돼 있음

---

## 11. 학습 노트

### 이 프로젝트로 배운 핵심 개념
- **코루틴 상태 머신**: `IEnumerator nextStateCoroutine` 변수에 다음 상태를 넣고, 바깥 루프가 `yield return StartCoroutine(nextStateCoroutine)`으로 하나씩 실행합니다. 상태를 바꾸려면 변수만 바꾸고 `yield break`하면 됩니다.
- **`StopAllCoroutines()`**: 그 MonoBehaviour에서 실행 중인 코루틴을 모두 멈춥니다. 사망 처리에서 공격 루프를 끊는 데 썼습니다. 빠뜨리면 7장 #7 같은 버그가 납니다.
- **`Physics2D.OverlapCircleAll(위치, 반경, LayerMask)`**: 원 안의 Collider2D를 모두 가져옵니다. LayerMask로 적만, 아군만 거를 수 있습니다.
- **`Collider2D.ClosestPoint(점)`**: 콜라이더 외곽에서 그 점과 가장 가까운 지점을 줍니다. 크기가 다른 유닛 사이의 거리를 "겉면 기준"으로 잴 때 씁니다.
- **`Vector3.Angle(앞방향, 대상방향) < 시야각/2`**: 시야각(부채꼴) 판정에 씁니다.
- **싱글톤과 `DontDestroyOnLoad`**: 씬이 바뀌어도 살아남게 하는 기능입니다. 편하지만, "게임 한 판" 단위로 초기화돼야 하는 매니저에 쓰면 재시작 버그가 납니다.
- **Unity의 null**: 파괴된 오브젝트는 `== null`이 true가 되지만, C# 객체는 남아 있어서 일부 메서드는 계속 호출됩니다. 그래서 "에러는 안 나는데 이상하게 동작하는" 버그가 생깁니다.
- **인스펙터 값과 코드 기본값**: `[SerializeField] int x = 10;`의 10은 처음 붙일 때만 쓰입니다. 그 뒤로는 씬·프리팹에 저장된 값이 우선입니다.
- **enum은 숫자로 저장됨**: 프리팹에는 `myType: 5`처럼 저장됩니다. enum 순서나 숫자를 바꾸면 기존 프리팹 값이 다른 의미가 됩니다.
- **`[field: SerializeField] public int maxCost { get; private set; }`**: 외부에서는 읽기만 되고, 인스펙터에서는 수정되는 프로퍼티입니다.
- **새 Input System**: `Keyboard.current.upArrowKey.wasPressedThisFrame`, `Mouse.current.leftButton.wasPressedThisFrame`
- **`Camera.main.ScreenToWorldPoint`**: 마우스 화면 좌표를 월드 좌표로 바꿉니다.
- **MonoBehaviour 파일명 규칙**: 파일 이름 = 클래스 이름이어야 컴포넌트로 붙습니다.
- **AI 결과물 검수**: AI가 쓴 문서·코드는 그럴듯해 보여도 실제 동작과 다를 수 있습니다. 반드시 코드와 대조하고 플레이로 검증합니다. 11-11 버그 4개가 이렇게 발견됐습니다.

### 막혔을 때 검색 키워드
- `Unity singleton DontDestroyOnLoad scene reload duplicate`
- `Unity coroutine state machine IEnumerator`
- `Unity StopAllCoroutines vs StopCoroutine`
- `Physics2D.OverlapCircleAll LayerMask`
- `Collider2D.ClosestPoint distance`
- `Unity "script class cannot be found" file name must match`
- `Unity MissingReferenceException destroyed object`
- `Unity serialized enum value change prefab`
- `Unity ScriptableObject unit data`
- `Unity new Input System Keyboard.current wasPressedThisFrame`
- `DOTween DOShakePosition camera shake`
- `Unity drag and drop UI IDragHandler IDropHandler` (v2 유닛 덱용)
- `Unity UI tutorial highlight mask` (v2 튜토리얼용)

---

## 12. 다음 AI용 컨텍스트 복원 프롬프트

아래를 통째로 복사해서 새 AI 도구에 붙여 넣으세요. 이어서 이 문서 파일도 함께 첨부하면 더 좋습니다.

```text
너는 Unity 2D 프로젝트를 이어서 개발하는 나(초보 개발자)를 돕는 조수야. 추측하지 말고, 모르는 건 파일을 보여 달라고 해. 설명은 초보자 기준으로 짧게 해 줘.

[프로젝트]
- 이름: Geometry Commander (1인 과제, 포트폴리오용). Unity 6000.3.15f1, URP 2D, 새 Input System, PC 1920x1080.
- 장르: 2D 탑다운 전략 디펜스. 헬다이버즈2 스트라타젬처럼, 유닛 버튼 클릭 → 무작위 방향키 커맨드를 틀리지 않고 입력 → 소환 구역을 마우스 클릭해 유닛 투하. 180초 동안 베이스(Base)를 지키면 클리어, 베이스 HP 0이면 패배.
- 유닛: 세모(원거리, RangeUnit), 동그라미·네모(근거리, MeleeUnit), 지원 폭격(SupportUnit). 적도 세모(RangeEnemy)·동그라미·네모(MeleeEnemy).
- 상성: 세모 > 동그라미 > 네모 > 세모. 유리하면 2배, 불리하면 0.5배 피해. 배율은 MeleeUnit/RangeUnit/MeleeEnemy/RangeEnemy의 TakeDamage 4곳에 흩어져 있음. Range 계열은 자신을 세모로 가정함.
- 사기(Morale): 0이 되면 아군 사망. 근거리 아군은 피격 시 -5×배율, 주변 아군 사망 시 -5(반경 2), 투하 시 소환 구역 전체 +10, 적 처치 시 +10.
- 경제: 자원 비용 8/10/18/25, 인구 4/6/8/0(세모/동그라미/네모/지원), 최대 자원 50, 초당 +2, 최대 인구 20, 적 처치 +5. 쿨타임 5/7/9/15초. 커맨드 길이는 enum PlayerManager.UnitType 숫자(5/7/9/12)를 그대로 씀. 프리팹엔 myType이 숫자로 저장됨.

[파일 위치]
- 코드(namespace Geometry): Assets/10. Scripts/1. Unity/99. HomeWork/GeometryCommander/
  - Manager/: CommandSystem(입력·투하, enum 상태 Idle/Commanding/Spawning), GameManager(싱글톤, 시간·클리어·패배·StopSystem), SpawnManager(12초마다 적 3마리), UIManager(HUD 폴링), MainMenu
  - Player/: PlayerManager(싱글톤, CanAfford/UseCost/IsOnCooldown/UnitCooldownDic/Dead), PlayerUnit(추상), MeleeUnit, RangeUnit, SupportUnit, DeadState, Base
  - Enemy/: EnemyUnit(추상, CheckPathBlock 시야각), MeleeEnemy, RangeEnemy, EnemyDeadState
  - Effect/: Bullet(연출만, 피해는 공격자가 직접 줌), BombEffect.cs(안의 클래스명은 FallingBomb — 불일치)
- 씬: Assets/00. Study/99. HomeWork/GeometryCommander/00. MainMenu.unity, 01. Game.unity (Build Settings 0, 1번)
- 싱글톤 부모: Assets/10. Scripts/9. Utils/SingletonBase.cs (namespace Jay, 무조건 DontDestroyOnLoad)
- 유닛 AI는 코루틴 FSM: nextStateCoroutine에 다음 상태를 넣고 FiniteStateMachineCoroutine이 실행. 아군 Spawn→Scan→Attack, 적 Forward→Attack. 탐지는 OverlapCircleAll+LayerMask, 사거리 판정은 Collider2D.ClosestPoint(외곽선 기준).
- 문자열 의존: transform.Find("helathBar")(오타 그대로), GameObject.Find("Base"), 씬 이름 "00. MainMenu"/"01. Game".
- 저장소에는 수업 예제(00. Study, 50. Assessment, Server/)도 같이 있음. 같은 어셈블리라 예제 컴파일 에러도 게임을 막음.

[알려진 문제 / 할 일 우선순위]
1. (추정, 미확인) 재시작 버그: SingletonBase가 GameManager/PlayerManager를 DontDestroyOnLoad로 남겨서 메인메뉴→게임 재진입 시 옛 매니저(IsgameOver=true, enabled=false)가 남고 새 매니저는 파괴됨. 해결안: SingletonBase에 virtual bool DontDestroy를 두고 두 매니저만 false.
2. 게임 안 글 불일치: 메인메뉴 정보창 상성 글이 반대(Triangle>Square>Circle), 유닛 패널 Cost 12/15/22/30·Sup 2/4/6이 실제 값과 다름. 포트폴리오 기술문서 표도 12/15/22/30이라 어느 값이 최종인지 결정 필요.
3. BombEffect.cs 클래스명 불일치, RangeEnemy.Update에 StopAllCoroutines 없음, Support 프리팹이 아군용 DeadState를 써서 폭격 종료 시 주변 사기 -5.
4. 리팩토링 계획(내가 세운 것): CombatManager로 상성·피해·보상 모으기, UnitSpawner 분리, FSM을 PlayerUnit으로 통합하고 타겟팅만 분리, 유닛 데이터 ScriptableObject화, DOTween 연출(이미 Plugins/Demigiant에 있음), 사운드.
5. v2 기획(Update.md, 미구현): 튜토리얼, 스테이지 확장, 신규 적(해킹·은신), 클리어 보상과 유닛 덱 교환 UI.

[이미 고친 것 (2026-11-11)]
CheckCommand 오입력 시 정답 리스트까지 비우던 인덱스 예외 버그, 지원 폭격 CanAfford 자원 미검사, 네모 상성 배율 반대, RangeUnit 사거리 중심점 판정 → 모두 수정 완료.

[작업 방식]
- 코드를 바꾸기 전에 어떤 파일의 어디를 왜 바꾸는지 먼저 말해 줘.
- 프리팹/씬 인스펙터에서 해야 하는 작업은 클릭 순서로 알려 줘.
- enum 숫자, 문자열로 찾는 이름, 씬 이름을 바꿀 땐 영향 범위를 꼭 알려 줘.
```
