# RHO와 자산 구조

## RHO란?

이 데모의 `Data/*.rho` 파일은 여러 논리 파일을 경로와 함께 담는 게임 자산 컨테이너입니다. 예를 들어 `sound_bgm_main.rho` 안에는 `/title.ogg`, `/prepare.ogg`와 같은 virtual path가 있습니다. 실제 내부 경로는 이름을 추측하기보다 Cone의 `--list`로 확인합니다.

설치본 조사에서는 RHO 65개와 내부 엔트리 1,481개를 확인했습니다. 이는 해당 분석 대상 설치본의 inventory이며 다른 버전에도 같은 수가 적용된다는 뜻은 아닙니다.

## 교체와 추가

### 기존 엔트리 교체

교체는 기존 virtual path를 유지하고 데이터만 바꿉니다. Sorbet의 `rhoEntries`는 엔트리가 없으면 실패하고, 기존 엔트리의 storage property를 유지합니다. 음악·효과음·텍스처처럼 기존 참조를 그대로 쓸 수 있는 변경에 적합합니다.

### 새 엔트리 추가

추가는 container 내부에 새 경로를 저장할 수 있습니다. 그러나 파일이 존재하는 것만으로 게임이 그것을 찾아 쓰지는 않습니다. 플레이어가 디렉터리를 열거하거나 XML·stage·catalog가 그 경로를 참조하는지 별도로 확인해야 합니다.

### 전체 컨테이너 교체

이미 완성된 호환 RHO를 통째로 바꾸면 `assets`로 매핑합니다. RHO key가 파일 stem을 사용하므로 아카이브를 새 이름으로 복사하거나 이름만 바꾸는 방법은 안전하지 않습니다. 새 ID를 만들려면 올바른 stem으로 재암호화하고 모든 catalog 참조도 함께 맞춰야 합니다.

## 저장 property

Sorbet은 다음 property를 지원합니다.

| 이름 | 설명 |
|---|---|
| `none` | 추가 암호화/압축 없이 저장 |
| `compressed` | 압축 저장 |
| `legacyFullEncrypted` | 기존 XML에서 확인한 legacy 값 `0x03` |
| `encrypted` | 암호화 저장 |
| `partialEncrypted` | 부분 암호화 저장; 새 엔트리 기본값 |
| `compressedEncrypted` | 압축 후 암호화 저장 |

새 엔트리 property는 자동으로 주변과 같아지지 않습니다. 같은 유형의 기존 엔트리를 살펴보고 게임 로딩으로 확인해야 합니다.

## Cone으로 내부 경로 확인

```powershell
Cone.exe --list "<게임 설치 폴더>\Data\sound_bgm_main.rho"
Cone.exe --extract "<게임 설치 폴더>\Data\sound_bgm_main.rho" .\extracted\sound_bgm_main
```

`--list`는 virtual path를 보여 주고, `--extract`는 엔트리를 파일로 꺼냅니다. Sorbet은 보통 엔트리 교체와 추가를 직접 적용하므로 사용자는 원본 RHO를 편집할 필요가 없습니다.

## 안전성 경계

Sorbet의 목적은 선택한 변경을 원본 설치본이 아닌 private profile에 적용하는 것입니다. 경로 traversal은 거부되고, RHO 변경 뒤에는 컨테이너를 다시 열어 결과 데이터를 검증합니다. 이 검증은 파일 구조를 확인할 뿐 실제 게임 로딩·시각 결과를 대신하지 않습니다.
