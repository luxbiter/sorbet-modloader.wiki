# 시작하기

## 준비물

- Windows
- .NET 10 SDK (소스 빌드 시)
- 사용자가 소유한 2004 KartRider Demo 설치본
- `audioLoops` 모드를 사용할 때 FFmpeg

Sorbet은 서버 접속이나 멀티플레이 기능을 제공하지 않습니다. 게임 설치본은 이 저장소에 포함되지 않습니다.

## 빌드

저장소를 받은 뒤 프로젝트 루트에서 실행합니다.

```powershell
dotnet build Sorbet.csproj -c Release
dotnet publish Sorbet.csproj -c Release -r win-x86 --self-contained true -p:PublishSingleFile=true -o dist
```

배포용 파일은 `dist\Sorbet.exe`입니다. 빌드는 프로그램 파일을 생성하지만 게임 설치본이나 예제 모드 payload를 생성하지는 않습니다.

## 첫 실행

1. `Sorbet.exe`를 실행하고 로컬 게임 설치 폴더를 선택합니다.
2. Sorbet이 만든 `Mods` 폴더에 모드 폴더나 ZIP 패키지를 넣습니다.
3. Mods 화면에서 사용할 모드를 체크하고 순서를 확인합니다.
4. **Build + Launch**를 선택합니다.

Sorbet은 설치본을 개인 프로필로 복사하고 선택한 모드만 적용합니다. 원본 설치 폴더를 수정하지 않습니다. 게임이 이미 실행 중이면 새 프로필 빌드를 막습니다.

## 모드 적용 순서

체크된 asset mod는 목록 위에서 아래 순서로 overlay됩니다. 같은 경로를 여러 모드가 바꾸면 나중에 적용된 모드가 최종 파일을 덮습니다. 충돌을 찾을 때는 한 번에 하나의 모드만 활성화해 비교하세요.

## 언어와 음악 도구

Sorbet UI 번역 파일은 실행 파일 옆 `Locales\*.json`에서 읽습니다. 영어와 한국어가 포함되어 있으며, 새 언어는 `translation-template.json`을 복사해 추가할 수 있습니다.

일반 음악 교체에는 FFmpeg가 필요하지 않습니다. `audioLoops`는 입력 곡을 디코딩하고 하나의 Vorbis 스트림으로 다시 인코딩하므로 FFmpeg가 필요합니다. `ffmpeg.exe`를 Sorbet 옆에 두거나 `PATH`에 넣고, 필요하면 `SORBET_FFMPEG`에 경로를 지정합니다.
