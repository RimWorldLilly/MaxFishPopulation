# MaxFishPopulation - AI_WORK_GUIDE

## 프로젝트 개요

- 모드 이름: Lilly Max Fish Population
- PackageId: `Lilly.MaxFishPopulation`
- 저장소: https://github.com/RimWorldLilly/MaxFishPopulation
- 기본 브랜치: `master`
- 지원 버전: RimWorld 1.7 전용
- 의존성: Harmony 3.0
- 목적: 로드된 바이옴의 최대 물고기 개체 수를 공통 값으로 설정하고 낚시 대상 및 새 낚시 구역의 반복 모드를 조정한다.

## 핵심 파일

| 경로 | 역할 |
|---|---|
| `Source/MaxFishPopulation.csproj` | .NET SDK 10 프로젝트 및 RimWorld 1.7 참조 DLL 설정 |
| `Source/Startup.cs` | 모드 시작 시 최대 물고기 개체 수 적용 진입점 |
| `Source/Settings.cs` | 설정값 저장·복원 및 Harmony 패치 갱신 |
| `Source/Patch.cs` | 바이옴 개체 수 변경과 물고기 목록·낚시 구역 Harmony 패치 |
| `Source/HarmonyX.cs` | Harmony 패치 메서드 검색 및 개별 패치 적용 |
| `Source/ModUI.cs` | 모드 설정 UI |
| `Source/MyLog.cs` | Verse.Log 기반 로그 출력 |
| `About/About.xml` | 모드 메타데이터, 지원 게임 버전 및 사용자 안내 |
| `Build.bat` | 로컬 Release 빌드 |
| `.github/workflows/build.yml` | .NET SDK 10 기반 자동 빌드 및 결과 DLL 반영 |

## 현재 동작

- `Startup`은 `Patch.SetMaxFishPopulation()`을 호출해 로드된 모든 `BiomeDef.maxFishPopulation`을 `Settings.maxFishPopulation` 값으로 설정한다.
- `onPatch`가 켜져 있으면 `WaterBody.SetFishTypes` Prefix가 각 물가의 공통·비일반 물고기 목록을 Fish ThingCategory의 자식 ThingDef로 채운다.
- `onPatch`가 켜져 있으면 새 `Zone_Fishing` 생성 후 반복 모드를 `FishRepeatMode.DoForever`로 설정한다.
- `onPatch`는 Harmony 패치만 제어한다. 최대 개체 수 적용은 이 옵션과 별도로 시작 시 실행된다.
- 설정 기본값은 `onPatch=true`, `onDebug=true`, `maxFishPopulation=1,000,000`이다.

## 주의사항 및 제한

- 낚시 후보는 `ThingCategoryDefOf.Fish.childThingDefs`에서 가져온다. Fish 카테고리에 등록되지 않은 커스텀 물고기는 낚시 목록에 추가되지 않을 수 있다.
- `Debug` 설정값은 저장되지만 현재 `MyLog` 메서드의 출력 필터와 연결되어 있지 않다. 로그 동작을 변경할 때 이 불일치를 확인한다.
- Harmony 패치의 Harmony ID는 PackageId와 동일한 `Lilly.MaxFishPopulation`을 사용한다.
- 게임 API 변경 시 RimWorld 1.7의 실제 참조 DLL에서 타입과 메서드 시그니처를 확인한다. 다른 게임 버전의 DLL 경로를 추가하지 않는다.

## 개발 메모

공통 빌드·문서·버전 규칙은 프로젝트 README 상단의 RimWorldModBase 공통 개발 지침 및 해당 작업별 SKILL.md를 따른다. 공통 규칙을 이 파일에 복사하지 않는다.
