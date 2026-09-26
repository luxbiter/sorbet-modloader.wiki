# 모드 작성 안내

모드는 `manifest.json`과 그 파일이 가리키는 `payload/` 파일로 구성합니다. ID는 모드 고유값으로 정하고, 버전과 설명을 적어 두면 목록에서 구분하기 쉽습니다.

```text
My-Mod/
  manifest.json
  payload/
    replacement.ogg
```

## 일반 파일 교체

게임의 상대 경로에 파일 하나를 그대로 교체하려면 `replace`를 씁니다.

```json
{
  "id": "my-file-replacement",
  "version": "1.0.0",
  "replace": {
    "Data/example.bin": "payload/replacement.bin"
  }
}
```

## RHO 내부 파일 하나 교체

RHO를 통째로 패키지에 넣지 않고 내부 파일 하나만 바꾸려면 `rhoEntries`를 사용합니다. 생략된 `operation`은 `replace`이며 기존 경로가 있어야 합니다.

```json
{
  "id": "menu-music",
  "version": "1.0.0",
  "rhoEntries": [
    {
      "container": "Data/sound_bgm_main.rho",
      "path": "/title.ogg",
      "source": "payload/title.ogg"
    }
  ]
}
```

Sorbet은 대상 RHO를 개인 프로필에서 수정하고 결과를 다시 열어 엔트리 데이터를 확인합니다. 이 검증은 게임 안에서 실제로 재생되는지까지 보장하지 않습니다.

## RHO 내부 새 파일 추가

`operation: "add"`는 기존 RHO에 없는 경로를 추가합니다. 필요한 하위 폴더도 만들 수 있습니다.

```json
{
  "id": "extra-race-song",
  "version": "1.0.0",
  "rhoEntries": [
    {
      "container": "Data/sound_bgm_forest.rho",
      "path": "/sorbet/extra.ogg",
      "source": "payload/extra.ogg",
      "operation": "add",
      "property": "partialEncrypted"
    }
  ]
}
```

추가 가능한 property는 `none`, `compressed`, `legacyFullEncrypted`, `encrypted`, `partialEncrypted`, `compressedEncrypted`입니다. 특별한 이유가 없으면 새 OGG에는 주변 엔트리와 호환되는 property를 확인하세요. 기존 엔트리 교체는 원래 property를 유지합니다.

## 완성된 RHO 교체

이미 완성된 전체 컨테이너를 교체할 때는 `assets`를 사용합니다.

```json
{
  "id": "forest-track-replacement",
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

`kind: "map"`은 `Data/track*.rho`, `kind: "music"`은 `Data/sound_*.rho`를 대상으로 합니다. RHO 키가 파일 stem을 사용하므로 컨테이너를 새 이름으로 바꿀 때는 파일 이름만 바꾸면 안 됩니다. 기존 RHO에서 새 ID를 만드는 re-key 작업은 현재 일반 사용자 워크플로에 포함되어 있지 않습니다.

## 텍스트 인코딩

payload를 UTF-8로 작성했지만 게임의 기존 XML이 CP949인 경우 다음처럼 변환을 요청할 수 있습니다.

```json
{
  "container": "Data/theme_forest.rho",
  "path": "/track.xml",
  "source": "payload/track.xml",
  "encoding": "cp949"
}
```

XML의 파일명, 대소문자, ID 및 참조 경로는 실제 설치본과 일치해야 합니다. 파일을 추가하는 것만으로 게임이 그 파일을 자동으로 검색하는 것은 아닙니다.

## 패키지 검증 순서

1. Cone으로 설치본 RHO의 실제 내부 경로를 확인합니다.
2. 파일 형식과 인코딩을 확인하고 manifest의 `container`, `path`, `source`를 맞춥니다.
3. 우선 한 엔트리만 변경해 Sorbet 프로필을 빌드합니다.
4. 게임에서 메뉴·미리보기·실행·저장을 각각 확인합니다.

`source`와 경로는 모드 폴더 안에 있어야 하며, 경로 이동 문자열 `..`은 허용되지 않습니다. 실행 파일 패치는 주소의 예상 바이트와 길이가 일치할 때만 개인 프로필의 `KartRider.exe`에 적용됩니다. 정확히 확인한 코드 분기가 아닌 경우 `binaryPatches`는 사용하지 마세요.
