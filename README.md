# Nabi

[English](#english) · [한국어](#한국어)

![Nabi new tab page in the Stone style / 돌 모양의 Nabi 새 탭 페이지](images/stone.png)

## English

**Nabi is a small web browser for Windows that looks like computers used to.**
Its name means "butterfly" in Korean.

Nabi draws its own pixel-art windows, icons and pictures, and shows web pages with Microsoft Edge WebView2, the engine that comes with Windows 11. Modern websites work inside a window that looks like the 1990s.

> The interface is currently in Korean only.

### Features

- **Three window styles**: Stone, Paper and Metal, each with its own color themes. You can adjust the colors, fonts and scale, or write your own CSS.
- **Tabs your way**: on top, at the side or hidden. You can also view two pages side by side.
- **Light on memory**: tabs you are not using go to sleep, and are later unloaded.
- **Extensions**: install them from the Chrome Web Store, or make your own from the included template. Some extensions may not work.
- **Password vault**: encrypted with your master password, with a recovery code and optional encrypted backups to a folder or cloud drive you choose.
- **Safer browsing**: tries HTTPS first, limits trackers, and lets you manage permissions for each site.
- **Easy to move in**: imports bookmarks from Chrome, Edge, Naver Whale and Firefox, and passwords from a CSV file.
- **A helper butterfly**: shows you around the first time and speaks up when there is something to tell you.
- **Pictures that follow the calendar**: the new tab page can change its picture with the seasons and holidays.

| Paper | Metal |
|---|---|
| ![Paper style](images/paper.png) | ![Metal style](images/metal.png) |

### Requirements

- 64-bit Windows 10 (version 1809 or later) or Windows 11
- 700 MB of free disk space
- Microsoft Edge WebView2 Runtime (included in Windows 11; the installer tells you if it is missing)

### Install

1. Download `Nabi-Setup-<version>.exe` from the [latest release](../../releases/latest).
2. Run it and follow the steps. The installer fills the screen, as old ones did.

The installer is not code-signed yet, so Windows may show **"Windows protected your PC"**. If you downloaded it from this page, choose **More info**, then **Run anyway**. If Smart App Control blocks it, Nabi cannot be installed on that PC for now. Please do not turn that protection off for Nabi.

Nabi tells you when a new version is out. To update, run the new installer. Your bookmarks and settings are kept.

### Your data

Bookmarks, history and passwords are stored on your PC. Nabi has no accounts and no server that collects your data. The websites you visit, the search engine you choose, the Chrome Web Store (for extensions) and Microsoft services built into WebView2, such as SmartScreen, are still contacted as needed. Nabi also checks GitHub once a day for a new version. It sends no information about you beyond what any connection reveals, such as your IP address, and you can turn it off in **Settings → About Nabi** (설정 → Nabi 정보).

### Good to know

- Nabi is made by one person. Please keep another browser installed as well.
- Banking, government and payment sites have not been tested.
- If you forget your master password and lose the recovery code, nobody can recover your passwords.

### Copyright

Copyright © 2026 Nabi. All rights reserved. The source code is not published. Licenses for the included software and fonts are in **Settings → About Nabi** (설정 → Nabi 정보).

Nabi is an independent project. It is not affiliated with, endorsed or sponsored by Apple, Google, Microsoft, Mozilla or NAVER.

---

## 한국어

**Nabi(나비)는 옛 컴퓨터의 모습을 한 작은 Windows용 웹 브라우저입니다.**

창과 아이콘, 그림은 모두 도트로 새로 그렸습니다. 웹페이지는 Windows 11에 들어 있는 Microsoft Edge WebView2 엔진으로 보여 줍니다. 1990년대 같은 창에서 지금의 웹사이트를 그대로 볼 수 있습니다.

### 기능

- **세 가지 창 모양**: 돌, 종이, 금속이 있고 저마다 색 테마가 따로 있습니다. 색과 글꼴, 배율을 바꾸거나 CSS를 직접 쓸 수도 있습니다.
- **원하는 탭 배치**: 탭을 위나 옆에 두거나 숨길 수 있습니다. 두 페이지를 나란히 볼 수도 있습니다.
- **메모리 절약**: 쓰지 않는 탭은 절전 상태로 바꾸고, 더 지나면 메모리에서 내립니다.
- **확장 프로그램**: Chrome 웹 스토어에서 설치하거나, 들어 있는 예제로 직접 만들 수 있습니다. 일부 확장은 작동하지 않을 수 있습니다.
- **비밀번호 보관함**: 마스터 비밀번호로 암호화합니다. 복구 코드가 있고, 원하는 폴더나 클라우드에 암호화된 채로 백업할 수 있습니다.
- **보안**: HTTPS로 먼저 연결하고, 추적을 줄이고, 사이트마다 권한을 관리합니다.
- **가져오기**: Chrome, Edge, 네이버 웨일, Firefox의 북마크와 CSV 파일의 비밀번호를 가져옵니다.
- **나비 도우미**: 처음 켤 때 기능을 소개하고, 알릴 일이 있으면 말을 겁니다.
- **날짜에 맞는 그림**: 새 탭 페이지의 그림이 계절과 기념일에 따라 바뀌게 할 수 있습니다.

### 필요한 것

- 64비트 Windows 10(버전 1809) 이상 또는 Windows 11
- 빈 디스크 공간 700MB
- Microsoft Edge WebView2 런타임(Windows 11에는 들어 있습니다. 없으면 설치할 때 알려 줍니다.)

### 설치

1. [최신 릴리스](../../releases/latest)에서 `Nabi-Setup-<버전>.exe`를 다운로드합니다.
2. 파일을 실행하고 안내를 따릅니다. 옛 설치 프로그램처럼 화면 전체에 열립니다.

아직 코드 서명을 하지 않아서 **"Windows의 PC 보호"** 화면이 나타날 수 있습니다. 이 페이지에서 다운로드한 파일이라면 **추가 정보**를 클릭한 다음 **실행**을 클릭하세요. 스마트 앱 컨트롤이 차단하는 PC에는 아직 설치할 수 없습니다. Nabi 때문에 이 보호 기능을 끄지는 마세요.

새 버전이 나오면 Nabi가 알려 줍니다. 업데이트하려면 새 설치 파일을 실행하세요. 북마크와 설정은 그대로 유지됩니다.

### 내 데이터

북마크, 방문 기록, 비밀번호는 내 PC에 저장됩니다. Nabi에는 계정이 없고, 사용자 정보를 모으는 서버도 없습니다. 다만 방문한 웹사이트, 선택한 검색 엔진, Chrome 웹 스토어(확장 프로그램), SmartScreen처럼 WebView2에 들어 있는 Microsoft 서비스에는 필요할 때 연결합니다. 새 버전이 있는지도 하루에 한 번 GitHub에서 확인합니다. 이때 IP 주소처럼 연결에 꼭 필요한 것 말고는 사용자 정보를 보내지 않으며, **설정 → Nabi 정보**에서 끌 수 있습니다.

### 알아 두기

- 혼자 만드는 프로그램입니다. 다른 브라우저도 함께 남겨 두세요.
- 은행, 관공서, 결제 사이트에서는 아직 확인하지 못했습니다.
- 마스터 비밀번호를 잊고 복구 코드까지 잃어버리면 아무도 비밀번호를 되살릴 수 없습니다.

### 저작권

Copyright © 2026 Nabi. 모든 권리를 보유합니다. 소스 코드는 공개하지 않습니다. 함께 배포하는 소프트웨어와 글꼴의 라이선스는 **설정 → Nabi 정보**에서 볼 수 있습니다.

Nabi는 독립적으로 만든 프로그램이며 Apple, Google, Microsoft, Mozilla, NAVER와 제휴하거나 이들의 승인, 후원을 받지 않았습니다.
