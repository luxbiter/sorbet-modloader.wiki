# Sorbet Mod Loader Wiki

Sorbet은 2004 KartRider Demo를 오프라인에서 모딩하기 위한 Windows 도구입니다. 게임 설치본을 개인 프로필로 복사한 다음 선택한 모드와 검증된 패치를 복사본에 적용합니다. 원본 설치 폴더는 수정하지 않습니다.

이 Wiki는 모드를 처음 만드는 방법, 확인된 RHO/게임 데이터 구조, 실제로 가능한 변경과 아직 실험 단계인 변경을 구분해 설명합니다. 게임 파일이나 다른 사용자의 모드 payload는 배포하지 않습니다.

## 시작하기

- [시작하기](Getting-Started): 빌드, 실행, 첫 프로필
- [모드 작성 안내](Mod-Authoring): manifest와 payload 구성
- [음악 모드 예제](Sound-and-Music): 기존 곡 교체, 새 곡 추가, intro/loop 구성

## 분석 자료

- [RHO와 자산 구조](RHO-and-Assets): 컨테이너, 내부 경로, 교체와 추가의 차이
- [트랙과 맵](Tracks-and-Maps): 테마 목록, 챌린지 catalog, 랩 수, 맵 제작 한계
- [캐릭터와 카트](Characters-and-Karts): 기존 슬롯 교체와 새 선택 항목의 차이
- [확인 상태와 제한](Evidence-and-Limits): 확인된 결과, 유력한 추정, 미구현 기능

## 확인 상태 읽기

- **확인됨**: 설치본 파일, 실행 경로 또는 Sorbet의 검증 코드에서 직접 확인한 동작
- **유력**: 데이터 형식과 로더 경로가 맞지만 실제 게임 플레이 시험이 끝나지 않은 동작
- **미구현/미확인**: 지금 제공된 도구로 만들 수 없거나 결과를 확인하지 못한 동작

Wiki의 예제는 구조를 설명하기 위한 manifest입니다. payload 파일은 사용자가 직접 만들고, 권리를 가진 자산만 사용해야 합니다.Welcome to the sorbet-modloader wiki!
