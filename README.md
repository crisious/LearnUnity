# LearnUnity

**Unity 5 2D 액션 플랫포머 및 프로젝트 아키텍처 초기 학습 기록**

Unity 5 엔진의 2D 물리·애니메이션·파티클·크로스플랫폼 입력 체계를 익히며 2D 횡스크롤 슈팅 플랫포머를 구현하고, Doxygen 문서 생성 연동을 실험한 2016년 초기 학습 아카이브입니다.

[구현 스크립트 구성](#구현-스크립트-구성) · [디렉터리 구조](#디렉터리-구조) · [개발 환경](#개발-환경)

## 구현 스크립트 구성

[`Assets/Scripts/`](Assets/Scripts/)에서 2D 아케이드 플랫포머의 핵심 게임플레이 루프를 구성하는 스크립트를 확인할 수 있습니다.

- **플레이어 조작 및 전투**: [`PlayerControl.cs`](Assets/Scripts/PlayerControl.cs) · [`PlayerHealth.cs`](Assets/Scripts/PlayerHealth.cs) · [`Gun.cs`](Assets/Scripts/Gun.cs) · [`Rocket.cs`](Assets/Scripts/Rocket.cs) · [`LayBombs.cs`](Assets/Scripts/LayBombs.cs) · [`Bomb.cs`](Assets/Scripts/Bomb.cs)
- **적 스폰 및 아이템 드롭**: [`Enemy.cs`](Assets/Scripts/Enemy.cs) · [`Spawner.cs`](Assets/Scripts/Spawner.cs) · [`PickupSpawner.cs`](Assets/Scripts/PickupSpawner.cs) · [`HealthPickup.cs`](Assets/Scripts/HealthPickup.cs) · [`BombPickup.cs`](Assets/Scripts/BombPickup.cs)
- **카메라·배경 연출 및 UI**: [`CameraFollow.cs`](Assets/Scripts/CameraFollow.cs) · [`BackgroundParallax.cs`](Assets/Scripts/BackgroundParallax.cs) · [`BackgroundPropSpawner.cs`](Assets/Scripts/BackgroundPropSpawner.cs) · [`Score.cs`](Assets/Scripts/Score.cs) · [`Pauser.cs`](Assets/Scripts/Pauser.cs)
- **에디터 도구 연동**: [`Assets/Editor/Doxygen/DoxygenWindow.cs`](Assets/Editor/Doxygen/DoxygenWindow.cs)를 통해 Unity 에디터 내부에서 C# 스크립트 API 문서를 생성하도록 구성했습니다.

## 디렉터리 구조

- [`Assets/Scenes/Level.unity`](Assets/Scenes/Level.unity): 메인 2D 스테이지 씬
- [`Assets/Prefabs/`](Assets/Prefabs/) · [`Assets/Sprites/`](Assets/Sprites/) · [`Assets/Animation/`](Assets/Animation/) · [`Assets/Audio/`](Assets/Audio/): 캐릭터·적·투사체 프리팹과 시청각 리소스
- [`Assets/Standard Assets/`](Assets/Standard%20Assets/): 2D 캐릭터 보조 컨트롤러 및 `CrossPlatformInput` 모바일/데스크톱 입력 추상화 계층
- [`Docs/`](Docs/) · [`CSSDK/`](CSSDK/): 문서 산출물 및 보조 SDK 자료

## 개발 환경

| 항목 | 사양 |
| --- | --- |
| **Unity 버전** | `5.3.2f1` (레거시 Unity 5 프로젝트 — 최신 LTS에서 열 경우 자동 업그레이드 거침) |
| **프로젝트 루트** | 저장소 루트 |
