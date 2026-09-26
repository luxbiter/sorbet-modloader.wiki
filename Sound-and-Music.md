# 음악 모드 예제

KartRider Demo의 음악 변경은 기존 OGG 경로를 교체하는 방식이 가장 단순합니다. 아래 예제는 manifest 구조만 보여 줍니다. 실제 OGG 파일은 모드 작성자가 준비해야 합니다.

## 메뉴 음악 교체

확인된 메뉴 음악 엔트리는 `Data/sound_bgm_main.rho` 안의 `/title.ogg`, `/prepare.ogg` 등입니다. 아래 예제는 타이틀 곡 하나만 교체합니다.

```json
{
  "id": "custom-title-music",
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

싱글플레이 진입 후 준비 화면 음악을 바꾸려면 경로를 `/prepare.ogg`로 지정합니다. payload 이름은 자유지만 manifest의 `source`와 실제 파일명이 같아야 합니다.

## 기존 테마에 레이싱 곡 추가

확인된 레이스 경로는 테마 BGM RHO의 root 파일을 무작위로 고릅니다. 따라서 기존 테마 archive의 root에 OGG를 추가하면 새 랜덤 후보가 됩니다.

```json
{
  "id": "forest-extra-song",
  "version": "1.0.0",
  "rhoEntries": [
    {
      "container": "Data/sound_bgm_forest.rho",
      "path": "/sorbet_forest.ogg",
      "source": "payload/sorbet_forest.ogg",
      "operation": "add",
      "property": "partialEncrypted"
    }
  ]
}
```

레이스 플레이어는 root 파일 중 OGG가 아닌 항목을 만나면 다시 선택하며 재시도 횟수는 제한됩니다. 그러므로 root에는 OGG만 두는 구성이 안전합니다. 이 방식은 특정 트랙에 특정 곡을 고정하지 않습니다.

## 인트로 한 번, 본체 반복

`audioLoops`는 인트로와 루프 본체를 하나의 Vorbis 스트림으로 생성하고 로더가 첫 재생 이후 인트로 프레임을 건너뛰며 루프만 반복합니다. `repeatCount`는 과거 manifest와의 호환 필드이며 유한 횟수 복사를 제어하지 않습니다.

```json
{
  "id": "custom-looping-menu-song",
  "version": "1.0.0",
  "audioLoops": [
    {
      "container": "Data/sound_bgm_main.rho",
      "path": "/prepare.ogg",
      "intro": "payload/intro.ogg",
      "loop": "payload/loop.ogg",
      "repeatCount": 64
    }
  ]
}
```

또는 완성된 원본 곡에서 샘플 범위를 지정합니다.

```json
{
  "audioLoops": [
    {
      "container": "Data/sound_bgm_main.rho",
      "path": "/prepare.ogg",
      "source": "payload/full_song.ogg",
      "loopStartSample": 242000,
      "loopEndSample": 735000
    }
  ]
}
```

샘플 값은 파일 오프셋이 아니라 디코딩된 오디오 샘플 위치입니다. 한 항목에서 `intro`/`loop` 형식과 `source`/샘플 범위 형식을 섞지 않습니다. FFmpeg가 필요하고 출력은 입력 바이트·루프 정의를 기준으로 캐시됩니다.

## 확인할 점

- OGG는 유효한 Ogg Vorbis 스트림이어야 합니다.
- 시작·끝 경계에 클릭음이 없는지 실제 게임에서 긴 시간 재생해 확인합니다.
- sample loop는 인코더 delay와 source sample rate도 고려해야 합니다.
- 재생 성공과 루프 경계의 청감 품질은 별도 검증 항목입니다.
