# 확인 상태와 제한

이 페이지는 분석 결과를 과장하지 않기 위한 기준입니다.

## 확실히 확인한 내용

- Sorbet은 입력 모드를 private profile에 복사 적용하고 원본 게임 설치를 보존하는 방향으로 설계되어 있습니다.
- Sorbet은 ZIP overlay, 일반 파일 교체, RHO 내부 엔트리 교체·추가, 전체 자산 컨테이너 매핑을 지원합니다.
- RHO 작업 결과를 다시 열어 수정된 내부 데이터를 검증합니다.
- RHO key와 컨테이너 stem 사이에 관계가 있어 파일 이름만 바꾸는 새 ID 생성은 충분하지 않습니다.
- 기존 theme catalog의 `laps`는 HUD/레이스 완료 판정에서 사용됩니다.
- 확인한 데모의 레이스 BGM 경로는 theme archive의 OGG 선택을 이용합니다.
- K1S reader는 구조 분석에 유용하지만 임의 geometry 전체를 생성하는 writer와는 다릅니다.

## 유력하지만 추가 게임 시험이 필요한 내용

- 새 theme/track ID를 문자열 조합형 asset loader로 로드할 수 있는 경우가 있지만, 선택 UI와 profile 연결까지 보장하지 않습니다.
- challenge catalog는 여러 행을 읽지만 화면 목록 길이와 신규 entry 선택 가능성은 별도 확인이 필요합니다.
- 새 RHO 내부 파일 저장은 가능하지만, 게임이 그 경로를 참조하거나 탐색하는지는 자산별로 확인해야 합니다.
- 기존 호환 모델을 슬롯에 이식할 수 있어도 geometry, collision, material, route 및 checkpoint 적합성은 별개입니다.

## 미구현 또는 검증되지 않은 범위

- 일반적인 OBJ/DAE를 완전한 게임용 `.1s`로 변환하는 serializer
- 완전한 새로운 트랙의 collision, checkpoint, respawn, AI/route 생성
- 임의 새 character/kart ID를 UI, profile, preview, 주행에 모두 등록하는 turnkey 도구
- 설치본 버전 전체에 동일한 signature를 보장하는 executable patch

실행 파일 patch는 주소뿐 아니라 예상 바이트 서명이 맞을 때만 개인 프로필에 적용됩니다. 이는 잘못된 버전에서의 오수정을 줄이지만, 알려지지 않은 실행 파일에서 안전하다는 보장은 아닙니다.

## 재현 가능한 분석 원칙

- 어떤 설치본과 파일을 대상으로 했는지 기록합니다.
- 파일이 있다는 사실, parser가 읽는다는 사실, UI에서 선택된다는 사실, 실제 주행된다는 사실을 구분합니다.
- 안전한 기존 ID 교체부터 시작하고, 한 번에 하나씩 변경합니다.
- 파일 구조 검증과 게임 내 결과 확인을 별도 단계로 기록합니다.
- 게임 원본, 외부에서 받은 캐릭터/코스 데이터, 개인 경로 및 실행 로그는 공개 Wiki에 포함하지 않습니다.
