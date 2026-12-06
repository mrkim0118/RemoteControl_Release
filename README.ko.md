<p align="center">
  <img src="Assets/icon.png" width="128" alt="RemoteControl icon">
</p>

<h1 align="center">RemoteControl</h1>

<p align="center">같은 LAN이나 VPN에서 쓰는 암호화된 1:1 Windows 원격 제어 프로그램</p>

<p align="center">Author: <b>Manggdy</b></p>

<p align="center"><a href="README.md">English</a> | <b>한국어</b></p>

![Screenshot](Assets/screenshot.png)

한 PC에서 호스트를 실행하면 IP 주소와 일회용 비밀번호가 표시되고, 다른 PC가 클라이언트로 접속해 그 화면을 보고 제어합니다. 비밀번호는 네트워크로 전송되지 않으며, 화면·키 입력·클립보드 텍스트는 모두 AES-256-GCM으로 암호화됩니다.

## 다운로드

[Releases](https://github.com/mrkim0118/RemoteControl_Release/releases/latest) 페이지에서 최신 버전을 받으세요.

- `RemoteControl-Setup-x.y.z.exe`: 설치 프로그램 (모든 사용자용으로 `C:\Program Files\RemoteControl`에 설치)

## 주요 기능

- **호스트와 클라이언트를 한 앱에서**: "호스트"를 고르면 이 PC를 공유하고, "클라이언트"를 고르면 다른 PC를 제어합니다.
- **일회용 비밀번호**: 호스트를 실행할 때마다 새 숫자 비밀번호(4~12자리)를 만듭니다. 무인 접속용으로 8자 이상의 고정 비밀번호도 쓸 수 있습니다.
- **암호화 세션**: ECDH 키 교환과 비밀번호를 함께 써서 키를 만들고, 모든 데이터를 AES-256-GCM으로 암호화합니다. 키는 연결마다 새로 만듭니다.
- **무차별 대입 차단**: 인증 실패나 시간 초과가 반복되면 그 IP를 일정 시간 차단합니다 (기본 5회 / 300초).
- **바뀐 부분만 전송**: 화면을 64px 타일로 나눠 바뀐 타일만 보냅니다. 타이핑이나 마우스 이동은 화면 전체 대신 프레임당 몇 KB만 보냅니다.
- **GPU 캡처와 H.264 영상**: 호스트는 DXGI Desktop Duplication으로 화면을 캡처하고, 스크롤·영상·창 끌기 같은 큰 변화는 GPU 하드웨어 인코더(Media Foundation을 통한 NVIDIA·Intel·AMD, 없으면 소프트웨어)로 H.264를 만들어 최대 60fps로 보냅니다. 작은 변화는 계속 선명한 JPEG 타일로 보내고, 화면이 멈추면 0.5초 뒤 선명한 전체 화면으로 바꿉니다. 설정에서 끄면 JPEG만 씁니다.
- **화질 프리셋**: 연결 중에 최고화질·고화질·균형·속도우선을 바꿀 수 있습니다.
- **전체화면**: 보기 메뉴·입력 전환·창 모드·최소화·종료 버튼이 있는 얇은 상단 막대와 함께 전체화면으로 봅니다.
- **보기 메뉴**: 맞춤·늘이기·실제 크기(1:1, 원격 화면이 창보다 크면 스크롤)를 고르고, 아래 옵션을 켜고 끕니다.
- **미니 창**: 화면 구석에 항상 위에 뜨는 작은 창으로 봅니다. 불투명도를 조절할 수 있습니다.
- **시스템 단축키 전달**: 뷰어가 앞에 있을 때 Alt+Tab, Win, Alt+F4, Ctrl+Esc 같은 키를 이 PC 대신 원격 PC로 보냅니다(보기 메뉴에서 끌 수 있음).
- **커서 방식**: 영상에 그려진 원격 커서(모양 정확)와 내 커서(지연 없음) 중에서 고릅니다.
- **파일 전송**: 원격 화면에 파일을 끌어다 놓거나 **파일 보내기**를 누르면 호스트 바탕화면의 `RemoteControl 받은 파일` 폴더로 복사합니다.
- **모니터 선택**: 호스트의 여러 모니터 중 볼 모니터를 고릅니다. 해상도와 배율이 다른 모니터도 물리 픽셀 기준으로 캡처하고 조작합니다.
- **원격 소리**: 호스트에서 나는 소리를 클라이언트에서 듣습니다. 툴바의 **소리** 체크박스로 켜고 끕니다.
- **연결 정보**: 제목 표시줄과 원격 화면 오른쪽 아래의 작은 패널에 경과 시간, 해상도, fps, 받는 전송량, 왕복 지연, 호스트의 캡처·인코딩 시간을 표시합니다.
- **호스트의 세션 관리**: 호스트 창에 누가 얼마 동안 접속해 있는지 표시하고, **연결 끊기**로 그 클라이언트만 끊습니다. 호스트는 다음 접속을 계속 기다립니다.
- **특수키**: Alt+Tab, Win, Win+D, Win+E, Alt+F4, Esc를 메뉴에서 보내고, 원격 PC를 잠글 수 있습니다(Win+L).
- **클립보드 동기화**: 연결한 뒤 한쪽에서 복사한 텍스트가 다른 쪽에 들어갑니다.
- **최근 접속**: 최근에 접속한 호스트를 주소와 별칭으로 다시 불러옵니다. 비밀번호는 저장하지 않습니다.
- **자동 재연결**: 연결이 끊기면 최대 5번 다시 시도합니다.
- **업데이트 확인**: 실행할 때 GitHub 최신 릴리스를 확인하고, 새 버전이 있으면 내려받아 설치할지 묻습니다.

### 보안

- 클라이언트는 새로 만든 ECDH 비밀에 묶인 HMAC으로 비밀번호를 안다는 것을 증명합니다. 그래서 통신을 녹화만 한 사람은 비밀번호를 대입해 볼 수도, 세션을 복호화할 수도 없습니다.
- 방향마다 키가 따로 있고 패킷 카운터를 nonce로 쓰므로, 재전송·순서 변경·변조된 패킷은 세션을 끊습니다.
- 고정 비밀번호는 현재 Windows 사용자의 DPAPI로 암호화해 저장합니다.
- 클라이언트는 일반 권한으로 실행됩니다. 관리자 권한 창도 조작할 수 있도록 호스트만 관리자 권한을 요청합니다.

프로토콜과 남은 한계는 [SECURITY.md](SECURITY.md)에 있습니다.

## 요구 사항

- Windows 10 또는 11 (x64)
- .NET 런타임이 포함되어 있어 따로 설치할 것이 없습니다.
- 두 PC가 같은 LAN이나 VPN에 있고, 호스트의 TCP 7777 포트(변경 가능)에 접속할 수 있어야 합니다.

## 사용법

### 이 PC 공유하기 (호스트)

1. RemoteControl을 실행하고 **호스트**를 고릅니다. 관리자 권한 확인 창에서 허용해야 관리자 권한 창에도 원격 입력이 들어갑니다.
2. 창에 표시된 **IP 주소**와 **비밀번호**를 상대방에게 알려줍니다. **새 비밀번호**를 누르면 새로 발급합니다. [Tailscale](https://tailscale.com)이 연결되어 있으면 **Tailscale IP**도 함께 표시되며, 다른 네트워크에 있는 상대는 이 주소로 접속합니다.
3. 클라이언트가 연결되어 있는 동안 상태 배지가 초록색이 되고 접속한 IP와 경과 시간을 보여 줍니다. **연결 끊기**는 그 클라이언트만 끊고, **서버 종료**는 호스트를 끝냅니다.

### 다른 PC 제어하기 (클라이언트)

1. **클라이언트**를 고르고 호스트의 IP 주소·포트·비밀번호를 입력한 뒤 **연결**을 누릅니다.
2. 원격 화면 위에서 마우스와 키보드로 조작합니다. 툴바에서 화질 프리셋과 모니터를 고릅니다. **보기** 메뉴에는 보기 방식(맞춤·늘이기·실제 크기), 전체화면, 미니 창, 커서 방식, 단축키·연결 정보 옵션이 있습니다.
3. 호스트로 파일을 보내려면 원격 화면에 끌어다 놓거나 **파일 보내기**를 누릅니다. 호스트 바탕화면의 `RemoteControl 받은 파일` 폴더에 저장되며, 같은 이름이 있으면 `report (1).pdf`처럼 번호가 붙습니다.
4. **연결 해제**를 누르면 세션이 끝납니다. 눌린 채 남은 키는 호스트에서 자동으로 뗍니다.

### 단축키

| 키 | 동작 |
|---|---|
| `Ctrl+Alt+F` | 전체화면 전환 |
| `Ctrl+Alt+U` | 미니 창 전환 (미니 창 제목 표시줄을 두 번 눌러도 원래 창으로 돌아감) |
| `Pause` | 입력 전송 일시정지 / 재개 (원격 앱에 포커스가 있어도 동작) |

### 화질 프리셋

| 프리셋 | FPS | JPEG 품질 | 배율 |
|---|---|---|---|
| 최고화질 | 30 | 95 | 100% |
| 고화질 (기본) | 30 | 88 | 100% |
| 균형 | 40 | 65 | 100% |
| 속도우선 | 60 | 55 | 75% |

긴 변이 1920px보다 큰 화면은 자동으로 줄여서 보냅니다 (설정에서 끌 수 있음).

H.264를 켜면 프리셋과 관계없이 최대 60fps로 보내고, 프리셋은 영상 비트레이트를 정합니다: 최고화질 20Mbps, 고화질 12Mbps, 균형 8Mbps, 속도우선 5Mbps.

## 데이터와 설정

| Data | Location |
|---|---|
| 설정 (포트, 화질, 보안, 암호화된 고정 비밀번호) | `%AppData%\RemoteControl\settings.json` |
| 최근 접속 (주소와 별칭만) | `%AppData%\RemoteControl\recents.json` |
| 호스트가 받은 파일 | `바탕화면\RemoteControl 받은 파일` |

## 제한 사항

- 한 번에 클라이언트 하나만 접속할 수 있습니다. 세션 중에 다른 클라이언트가 접속하면 10초 뒤 시간 초과됩니다.
- 한 번에 모니터 하나만 볼 수 있습니다. 툴바에서 고릅니다.
- 파일은 클라이언트에서 호스트로만 보낼 수 있고, 폴더는 보낼 수 없습니다.
- **원격 PC 잠금** 뒤에는 잠금 화면을 원격으로 조작할 수 없어서, 그 PC에서 직접 잠금을 풀어야 합니다.
- 같은 PC에 접속하면 클라이언트가 재생한 소리가 다시 잡히므로 원격 소리는 꺼집니다.
- Ctrl+Alt+Del과 보안 데스크톱의 UAC 확인 창은 Windows 정책상 캡처하거나 조작할 수 없습니다.
- 호스트의 신원을 인증서로 확인하지 않으므로, 연결 중간에 끼어들 수 있는 공격자는 비밀번호를 오프라인으로 대입해 볼 수 있습니다. 신뢰할 수 있는 LAN이나 VPN에서 쓰고, 비밀번호는 길게 쓰세요.
- 호스트가 처음 연결을 기다릴 때 Windows 방화벽이 허용 여부를 묻습니다.
- 1.3 버전에서 프로토콜이 바뀌어 1.2 이하 버전과는 접속되지 않습니다.
- 설치 프로그램은 자체 서명 인증서로 서명되어 있어 Windows SmartScreen 경고가 나올 수 있습니다.

## 소스에서 빌드

.NET 8 SDK가 필요합니다.

### Build

```powershell
dotnet build RemoteControl.csproj
```

### Test

```powershell
dotnet test Tests/RemoteControl.Tests.csproj
```

루프백 접속 테스트는 화면을 캡처하므로 데스크톱 세션에서 실행해야 합니다.

### Release

```powershell
powershell -ExecutionPolicy Bypass -File scripts\Build-Installer.ps1
```

스크립트는 앱을 self-contained로(PDB 제외) `artifacts\publish`에 게시하고, `RemoteControl.exe`를 `CN=Manggdy` 인증서로 서명한 뒤, [Inno Setup 6](https://jrsoftware.org/isinfo.php)으로 `artifacts\installer\RemoteControl-Setup-<version>.exe`와 포터블 zip을 만듭니다. 버전은 `RemoteControl.csproj`의 `<Version>`을 따릅니다. 인증서 없이 빌드하려면 `-NoSign`을 붙이세요.

## 프로젝트 구조

| Path | Contents |
|---|---|
| `Program.cs` | 진입점. `--host`는 호스트 창을 바로 엽니다 (관리자 권한 재실행에 사용) |
| `Forms/MainForm.cs` | 시작 창과 업데이트 확인 |
| `Forms/HostForm.cs` | 호스트 창 |
| `Forms/ClientForm.cs` | 클라이언트(뷰어) 창 |
| `Forms/SettingsForm.cs` | 설정 창 |
| `Forms/Theme.cs` | 다크 테마 색·글꼴과 사용자 지정 컨트롤 |
| `Core/HostServer.cs` | 호스트: 인증, 화면 전송, 입력 처리 |
| `Core/RemoteClient.cs` | 클라이언트 연결 |
| `Core/SessionCrypto.cs` | 키 교환, 키 유도, AES-GCM |
| `Core/Protocol.cs` | 패킷 종류와 프레이밍 |
| `Core/ScreenCapture.cs` | 화면 캡처와 축소 |
| `Core/FrameEncoder.cs`, `Core/FrameCanvas.cs` | 호스트의 바뀐 타일 인코딩과 클라이언트의 화면 합성 |
| `Core/InputSimulator.cs` | 호스트의 마우스·키보드 입력 |
| `Core/Monitors.cs` | 모니터 목록과 물리 픽셀 좌표 |
| `Core/FileReceiver.cs` | 호스트의 받은 파일 저장 |
| `Core/Audio.cs` | 호스트 소리 캡처와 클라이언트 재생 |
| `Core/DxgiCapture.cs` | GPU 화면 캡처 (DXGI Desktop Duplication) |
| `Core/VideoCodec.cs` | H.264 인코더·디코더 (Media Foundation)와 NV12 색 변환 |
| `Core/AppSettings.cs`, `Core/RecentConnections.cs` | 설정과 최근 접속 |
| `Core/GitHubUpdater.cs` | GitHub 릴리스 업데이트 확인 |
| `Tests/` | 테스트 |
| `Assets/` | 앱 아이콘과 스크린샷 |
| `installer/RemoteControl.iss` | Inno Setup 설치 스크립트 |
| `installer/sign.ps1` | 코드 서명 |
| `scripts/Build-Installer.ps1` | 릴리스 빌드와 설치 파일 생성 |

## 사용한 라이브러리

- [NAudio](https://github.com/naudio/NAudio): 소리 캡처와 재생
- [Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows): Direct3D 11·DXGI·Media Foundation 바인딩
- [Inno Setup](https://jrsoftware.org/isinfo.php): 설치 프로그램
- [xUnit](https://xunit.net/): 테스트
