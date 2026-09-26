# 트랙과 맵 분석

## 트랙 catalog 경로

설치본에서 확인한 기본 참조는 다음과 같습니다.

```text
Data/theme.rho:/theme.xml
  └─ theme ID와 폴더
     Data/theme_<theme>.rho:/track.xml
       └─ Track ID, folder, item, laps
          Data/track_<theme>_<id>.rho
```

각 track RHO에는 보통 `/track.1s`, `/skydome.1s`, `/xt_minimap.png`가 있고, 준비 화면용 이미지도 포함될 수 있습니다. `/track.1s` 하나만 바꾸면 다른 자산 참조와 맞지 않을 수 있으므로 전체 컨테이너 교체를 우선 고려합니다.

## 확인된 기존 맵 변경: 슬롯 교체

가장 낮은 위험의 맵 변경은 기존 슬롯 ID와 파일 stem을 유지하고 그 슬롯의 완성된 RHO를 교체하는 방식입니다. catalog와 UI가 이미 같은 ID를 참조하기 때문입니다. 교체 RHO의 minimap, sky, texture 및 scene 참조가 모두 서로 맞는지 확인해야 합니다.

```json
{
  "id": "existing-track-slot",
  "version": "1.0.0",
  "assets": [
    {
      "kind": "map",
      "target": "Data/track_forest_I01.rho",
      "source": "payload/track_forest_I01.rho"
    }
  ]
}
```

이 예제는 입력 payload에 이미 호환되는 RHO가 있다고 가정합니다. 다른 파일 stem으로 만든 컨테이너를 이름만 바꾸어 쓰는 예제가 아닙니다.

## 랩 수 변경

테마의 `/track.xml`에서 `laps`는 게임의 레이스 상태와 HUD가 함께 사용하는 트랙별 값입니다. 일반 트랙은 복수형 `laps`를 사용합니다.

```xml
<Track name="I01" folder="I01" item="1" laps="3" />
```

확인된 HUD 이미지 자산은 1~5랩입니다. 6 이상은 표시 자산의 추가와 화면 검증이 필요할 수 있고, 10 이상은 한 자리 수 UI 폭도 살펴야 합니다. 챌린지 catalog의 rookie 필드는 단수형 `lap`이며 별개 구조입니다.

## 새 챌린지 맵은 왜 더 어려운가?

설치본에는 일반 theme track 목록에 나오지 않고 `Data/track.rho:/challenge.xml`에서 직접 참조되는 C101/C102 트랙이 있습니다. 따라서 challenge entry가 별도 catalog 경로를 가질 수 있다는 근거는 있습니다. 새 항목은 최소한 다음을 함께 맞춰야 합니다.

1. 새 ID stem으로 재키한 track RHO
2. `challenge.xml` 항목과 실제 사용 가능한 ID
3. challenge 선택 화면의 아이콘 및 이미지 등록
4. 필요한 설명·준비 화면·문자열 참조

challenge parser가 행을 읽는 사실만으로 선택 UI에서 목록이 스크롤되고 새 맵이 주행된다고 결론 내릴 수는 없습니다. 첫 시험은 기존 행 교체나 작은 단일 변경으로 시작하는 편이 안전합니다.

## 완전히 새 geometry의 한계

Cone은 K1S scene graph와 트랙 event envelope를 읽고 일부 구조를 손실 없이 round-trip 할 수 있습니다. 현재 기능은 임의 모델·트랙을 완성하는 general `.1s` serializer가 아닙니다. track event body에는 아직 해석되지 않은 부분이 남아 있으며, 새 geometry 외에도 충돌, 재질·texture reference, start/finish, checkpoint, respawn 및 route 데이터가 필요합니다.

따라서 지금 현실적인 범위는 기존 슬롯의 자산 교체와 랩 수 변경입니다. 새 geometry 제작은 별도의 포맷 분석·writer·게임 내 검증 작업입니다.
