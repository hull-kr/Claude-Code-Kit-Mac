# Claude Code Kit for Mac (CCKit)

[English](README.md) | **한국어**

<p align="center"><img src="docs/images/icon.png" width="96" alt="Claude Code Kit"></p>

**[Claude Code](https://claude.ai/code) CLI 의 주요 명령·작업을 macOS 메뉴바 패널에서 클릭 한 번에 조작**

터미널에서 `/remote-control`, `/bg`, `/rename`, `claude --resume`, `claude agents` 같은 명령을 일일이 치는 대신, 메뉴바에 상주하는 컨트롤 패널에서 세션을 **열고·닫고·관리하고, 백그라운드로 보내고, 폰/웹에서 원격 조종**할 수 있습니다.

Windows 판: [Claude Code Kit](https://github.com/hull-kr/Claude-Code-Kit) · 📖 자세한 사용법은 [CCKit 사용법 공지](https://hull.kr/cckit_/6)

> 🆕 **v1.4.5 - VS Code 터미널 세션**: VS Code(Cursor · Windsurf 같은 VS Code 계열 포함) 안의 터미널에서 연 세션을 **Terminal 세션과 같게** 다룹니다. 이름 바꾸기 · 리모트 켜기 · 끄기 · 닫기 · 재시작 · 이미지 붙여넣기가 그 VS Code 안에서 그대로 되고, 닫힌 세션은 **「VS Code 에서 열기」** 로 이어 씁니다. 선행 프로그램은 재설치한 뒤 버전이 그대로면 실패로 알려 주고, 처음 설치한 Mac 은 첫 실행 때 환경변수(PATH)를 자동으로 등록합니다. 자세히: [VS Code 터미널 세션](#vscode)
>
> 🆕 **v1.4.3 - 리모트 자동 되살리기 · 명령으로 리모트 켜기와 세션 닫기**: 리모트를 켜 둔 채 닫은 세션을 다시 열면 **리모트가 다시 켜집니다.** 최근 Claude Code 가 다시 열 때 리모트를 붙이지 않는 일이 많아 CCKit 이 대신 켭니다. 앱에서 **「CCKit 으로 ○○ 세션 리모트 켜 줘」**, **「CCKit 으로 ○○ 세션 닫아 줘」** 라고 해도 됩니다(`--remote <이름>`, `--close <이름>`). 세션 목록의 종류 · 상태 칸도 좁아졌습니다. 자세히: [리모트 자동 되살리기 · 명령으로 리모트와 닫기](#remote-revive)
>
> 🆕 **v1.4.2 - 새 세션을 Code Mode 로 열기**: **새 세션 만들기**에서 **Code Mode (실험 기능)** 를 체크하면 그 세션만 Code Mode 로 열립니다(전역 설정은 건드리지 않습니다). 목록에 **모드** 칸(일반 / 코드)이 생겼고, 새 세션 창 항목마다 **?** 설명이 붙었습니다. 로그인 전에 연 새 세션도 그룹 · 관리 · 이름 · 리모트가 빠지지 않습니다. 자세히: [Code Mode](#code-mode)
>
> 🆕 **v1.4.1 - 모바일 · 데스크톱 앱으로 세션 열기 · 데스크톱 앱 세션**: 밖에서 Claude Code 모바일 앱이나 데스크톱 앱에 열려 있는 아무 세션에 **「CCKit 으로 재개발 세션 열어 줘」** 라고만 하면, Mac 에서 닫아 둔 그 세션이 열려 앱 목록에 나타납니다(`--open <세션 이름>`). Claude Code **데스크톱 앱**에서 만든 세션도 목록에 보입니다. 자세히: [세션 이름으로 열기](#open-by-name) · [데스크톱 앱 세션](#desktop-sessions)
>
> 🆕 **v1.4.0 - 공지사항 · 업데이트 알림**: CCKit 새 소식이 **패널 안 공지사항 · 새 소식 팝업 · 아래 공지 띠**로 바로 보입니다. 기능이 크게 바뀐 업데이트는 CCKit 을 켤 때 **팝업으로 알려 주고, 누르면 그 자리에서 설치**됩니다. 자세히: [공지사항](#notice) · [업데이트 알림](#update-alert)
> 버전 번호를 Windows 판과 맞춰 **0.3.1 다음이 1.4.0** 입니다.

<br>

<p align="center">
  <b>⬇️ 설치 - 터미널에 한 줄</b><br>
  <code>curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/install.sh | bash</code>
</p>

<br>

<p align="center">
  <b>🗑️ 삭제 - 터미널에 한 줄</b><br>
  <code>curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/uninstall.sh | bash</code>
</p>

<br>

<p align="center">
  macOS 12 이상 &nbsp;&nbsp;·&nbsp;&nbsp; Apple Silicon · Intel &nbsp;&nbsp;·&nbsp;&nbsp; 무료(Freeware)
</p>

<br>

<p align="center"><img src="docs/images/panel.png" width="860" alt="컨트롤 패널 (다크)"></p>
<p align="center"><img src="docs/images/panel-light.png" width="860" alt="컨트롤 패널 (라이트)"></p>

---

## 🎛️ CLI 명령과 UI 매핑

터미널에서 치던 것을 패널 버튼으로:

| Claude Code CLI | CCKit 패널 |
|---|---|
| `claude` (새 세션) | **＋ 새 세션** 버튼 (폴더·이름·그룹·원격·관리 옵션) |
| `claude --resume <id>` | 닫힌 세션 **열기** / **전체 이어서 열기** |
| `/remote-control` | 세션의 **리모트** 토글 (닫힌 세션도 바로 리모트로 열기) |
| `/bg` (백그라운드) | **bg 전환** |
| `/rename` | **제목 칸 더블클릭** |
| `claude agents` | 상태칸 **● 서브 N** 클릭 (서브에이전트 목록) |
| `claude attach <id>` | 백그라운드 **화면표시** / **화면닫기** |
| `claude stop` / `rm` | 백그라운드 **세션 닫기** |
| 이미지 경로 입력 | **⌃⇧V** (클립보드 이미지 자동 저장·경로 입력) |
| `.claude/settings.local.json` 을 손으로 고쳐 세션마다 다른 키·모델 연결 | 세션 우클릭 후 **세션별 API 설정** |

> ℹ️ **`ccd`** 는 Claude Code 순정 명령이 아니라 **CCKit 이 추가하는 단축 명령**입니다 (`ccd = claude --dangerously-skip-permissions`). 아래 [ccd 단축 명령](#️-ccd-단축-명령) 참고.

---

## 📥 설치

1. **터미널**(응용 프로그램 > 유틸리티 > 터미널, 또는 ⌘+Space 로 "터미널" 검색)을 엽니다.
2. 아래 한 줄을 붙여 넣고 Enter:
   ```bash
   curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/install.sh | bash
   ```
   ```
   ▶ 내려받는 중 (arm64): https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/CCKit-mac-arm64.zip
   ▶ 압축 푸는 중
   ▶ 설치: /Applications/Claude Code Kit.app
   ▶ 실행

   ✅ 설치 완료 - 화면 오른쪽 위 메뉴바의 ✦ 아이콘을 누르세요.
   ```
3. 화면 **오른쪽 위 메뉴바의 ✦ 아이콘**을 누르고 **컨트롤 패널**을 고릅니다.
4. 처음 세션을 열 때 **"Claude Code Kit 이 Terminal 을 제어하려고 합니다"** 라는 창이 뜨면 **[허용]** 을 누릅니다.
   세션 열기·닫기·리모트·이름 바꾸기가 터미널에 명령을 넣는 방식이라 꼭 필요합니다.

- 앱은 **`/Applications/Claude Code Kit.app`**(Finder > 응용 프로그램)에 설치됩니다. **Dock 에 고정**하려면 응용 프로그램 폴더에서 Dock 으로 끌어다 놓으세요.
- 같은 명령을 다시 실행하면 **최신 버전으로 업데이트**됩니다 (앱 안 **설정 > 업데이트 > 지금 업데이트** 로도 됩니다).
- Apple Silicon(M1~) · Intel 은 자동으로 골라 받습니다.

> **왜 .dmg 대신 한 줄 설치인가요?**
> 이 프로그램은 **무료라 Apple 유료 개발자 서명·공증을 하지 않았습니다.** 브라우저로 받은 앱은 macOS 가 "확인할 수 없는 개발자" 로 막고,
> 최신 macOS 에서는 우클릭 후 열기로도 열리지 않습니다. **터미널로 받으면 이 경고 없이 설치됩니다.**
> .dmg 도 [릴리즈](https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest)에 있지만, 그걸 쓰면 설치 후
> **시스템 설정 > 개인정보 보호 및 보안 > "그래도 열기"** 를 누르고 암호를 넣어야 합니다.

### 🧩 선행 프로그램 확인·설치

설정의 **선행 프로그램** 에서 **Node.js · Python · Git · Claude Code** 의 **설치 여부 · 버전 · 최신판인지**를 한눈에 보고, 버튼 하나로 설치/재설치합니다.

- **공식 배포처**로 설치합니다. Node.js · Python · Git 은 **Homebrew**로, Claude Code 는 **Anthropic 공식 설치 스크립트**로 설치합니다
- 최신판은 `nodejs.org` · `python.org` · Git 릴리즈 · npm 에서 자동으로 확인합니다
- Homebrew 가 없으면 먼저 Homebrew 를 설치합니다
- 설치는 **터미널 창에서 진행**되어 어디까지 됐는지 볼 수 있고 암호를 물으면 Mac 로그인 암호를 입력하면 됩니다
- 설치 창의 일이 끝나면 버전을 **다시 재서** 결과를 알려 줍니다(v1.4.5). 새로 깔렸는지, 버전이 올랐는지 보여 주고, 재설치했는데도 버전이 그대로면 **실패로 알립니다.** 이때는 그 프로그램을 쓰는 창(터미널 · VS Code)을 모두 닫고 다시 설치하세요. Homebrew 에 최신판이 아직 올라오지 않았을 수도 있습니다
- 최신판 비교에는 **정식판만** 씁니다. 시험판(rc · beta)은 최신판으로 치지 않습니다

<img src="docs/images/settings-prereq.png" width="760" alt="설정 · 선행 프로그램">

> 💡 **Claude Code 가 없어도 괜찮습니다.** 설정 > 선행 프로그램 > Claude Code **[설치]** 한 번이면 됩니다.

### 명령이 인식되지 않을 때

처음 설치한 Mac 은 Git · Python · Node 를 깔아도 새 터미널에서 명령을 못 찾는 일이 있습니다. 그래서 CCKit 은 **첫 실행 때 아래 「환경변수 등록/복구」를 자동으로 한 번** 합니다(v1.4.5). Homebrew 나 Claude Code 를 나중에 깔아도 둘 다 등록될 때까지는 켤 때마다 다시 확인합니다.

`claude` · `node` 명령을 못 찾는다고 나오면 **터미널을 닫고 새로 여세요.** 그래도 안 되면 **설정 > `환경변수 등록/복구`** 를 누르세요.
Homebrew 와 `~/.local/bin`(claude 설치 위치)을 `~/.zprofile` 에 등록합니다 (기존 파일은 백업).

---

## ⭐ 주요 기능 요약

| 기능 | 한 줄 요약 |
|---|---|
| 🖼️ **이미지 붙여넣기** | `⌃⇧V` 로 클립보드 이미지 저장 + 경로 자동 입력 |
| 🗂️ **컨트롤 패널** | 세션 열기·닫기·관리, 상태 색, 그룹, 다중 선택, 정렬, 다크/라이트 |
| 🖱️ **우클릭 메뉴** | 세션 하나로 할 수 있는 모든 것(재시작·리모트·관리·bg 전환·이름 변경 등)을 그룹으로 |
| ➕ **새 세션** | 폴더·이름·그룹·원격·관리 옵션으로 새 세션 한 번에 생성 |
| ⚡ **Code Mode** | 새 세션을 Code Mode(실험 기능)로 - 그 세션에만 켜고 이어 열기도 자동, 목록 **모드** 칸에 일반 / 코드 |
| 🌙 **bg 전환** | 실행 중 세션을 백그라운드로 (창 닫고 계속 실행) |
| 📱 **리모트 컨트롤** | 폰/웹(claude.ai/code)에서 이 Mac 세션 조종 |
| 🔹 **서브에이전트 표시** | 상태칸 `● 서브 N` 클릭 시 작업 중 에이전트 목록 |
| ★ **관리 / 이어서 열기** | 즐겨찾기 세션 + 한 번에 복원 |
| 🏷️ **그룹** | 강의·개발처럼 세션을 묶고 탭으로 걸러 보기 |
| 🗓️ **세션 보관 기간** | Claude Code 가 오래된 대화를 지우는 기간 확인·변경, 지워진 세션은 `기간만료` 로 표시 |
| 🔑 **로그인 확인** | 구독 로그인을 막는 API 키(셸 환경변수·settings.json) 확인·비우기 + 구독 로그인 상태 + 버튼 하나로 `/login` |
| 🌐 **세션별 API 설정** | 오픈라우터 키(다른 회사 모델) · 앤트로픽 키(Claude 모델)를 **폴더(프로젝트)별로만** 연결·해제, 등록한 모델로 잠금 - 전역 설정은 안 건드림 |
| 🔍 **세션 검색** | 제목·폴더·그룹·세션ID 부분 일치로 지금 탭·그룹 안에서 거르기 - 탭을 옮겨도 검색어 유지 |
| 🔄 **재부팅 자동 복원** | 로그인 시 재부팅 직전 세션 자동 복원 |
| 🧩 **선행 프로그램** | Node.js·Python·Git·Claude Code 확인·설치·최신판 비교 |
| 🔁 **리모트 자동 되살리기** | 리모트를 켜 둔 채 닫은 세션은 다시 열 때 리모트도 다시 켬. 명령으로 리모트 켜기(`--remote`) · 세션 닫기(`--close`) |
| 📲 **앱으로 세션 열기** | 모바일 · 데스크톱 앱에서 열려 있는 아무 세션에 「CCKit 으로 ○○ 세션 열어 줘」 라고 하면 닫아 둔 세션이 열려 앱 목록에 나타남 (`--open <이름>`) |
| 💻 **VS Code 터미널 세션** | VS Code(계열) 터미널에서 연 세션도 이름 · 리모트 · 닫기 · 재시작 · 이미지 붙여넣기를 그 자리에서, 닫힌 세션은 「VS Code 에서 열기」 |
| 🖥️ **데스크톱 앱 세션** | Claude Code 데스크톱 앱 세션도 목록에 표시 · 그룹 · 관리, 「CLI 전환」 = 보관 후 터미널로 이어 쓰는 방법 안내 |
| 📢 **공지사항** | CCKit 새 소식을 패널 공지 화면 · 새 소식 팝업 · 아래 공지 띠로. 「오늘 보지 않기」, 띠 멈춤(기본 3일 뒤 자동 해제) |
| 🔔 **업데이트 알림** | 큰 업데이트(1.3에서 1.4로)는 켤 때마다 팝업, 누르면 바로 설치. 「24시간 보지 않기」. 설치는 마지막에 몇 초만 꺼졌다 다시 켜짐 |
| 🌐 **다국어** | 한국어 / English / 日本語 / 中文 |

---

## ✨ 기능 상세

### 🖼️ 이미지 붙여넣기
캡처 후 터미널에서 **`⌃`+`⇧`+`V`** 를 누르면 방금 찍은 이미지가 **그 세션 폴더의 `.tmp/clipboard/`** 에 저장되고, 그 경로가 입력칸에 자동으로 들어갑니다. (미리보기 팝업이 잠깐 뜹니다)

- 캡처는 **`⌘`+`⇧`+`4`**(파일로 저장, 최근 2분 안에 찍은 스크린샷 파일을 씀)도, **`⌃`+`⌘`+`⇧`+`4`**(클립보드로 복사)도 됩니다.

```
❯ .tmp/clipboard/clip-20260924-153824.png
```

- **Terminal.app** - Claude Code 세션 탭이면 권한 없이 바로 입력됩니다. 경로 뒤에 줄바꿈이 들어가지만 메시지는 보내지 않으니 이어서 질문을 쓰면 됩니다.
- **iTerm2** - 경로만 바로 입력됩니다.
- ⌃⇧V 는 터미널이 맨 앞일 때만 잡습니다. 다른 앱에서는 그 앱의 원래 기능대로 동작합니다.
- 단축키·미리보기 시간/크기·알림은 설정에서 바꿀 수 있습니다.

### 🗂️ 컨트롤 패널
- **탭:** ★관리 / ●열린 / ○닫힌 / ▦모든 세션 / ⚙설정 / ?사용 설명서
- **상태 색:** 작업 중(주황) · 대기(초록) · 닫힘(회색) · 백그라운드(파랑)
- **각 세션 칸:** 관리(★) · 그룹 · 모드(일반/코드) · 리모트(●/○) · 열기(닫기/열기/화면표시·화면닫기) · 동작(bg 전환/삭제/닫기). 여러 개를 선택(⌘/⇧ 클릭)해 한꺼번에 처리할 수도 있습니다
- **폴더 칸 클릭** = Finder 로 그 폴더 열기
- **더블클릭:** 제목칸 = 이름 바꾸기, 상태·종류·시작칸 = 상세 정보
- **모든 세션** 탭에서 열린·닫힌 세션을 한눈에 봅니다 (닫힌 세션 열기/삭제, 빈 세션 정리)
- **세션 검색** - 그룹 탭 줄 바로 아래 검색칸입니다. 제목 · 폴더 · 그룹 · 세션ID 중 하나라도 들어 있으면 보입니다(대소문자 무시, 입력을 0.25초 멈추면 걸러 냄). **지금 탭과 선택한 그룹 안에서만** 거르고, 왼쪽 메뉴로 탭을 옮겨도 검색어는 남습니다. `Esc` 또는 **초기화** 로 비웁니다.

<img src="docs/images/session-search.png" width="860" alt="세션 검색 - 그룹 탭 아래 검색칸">

<img src="docs/images/all-sessions.png" width="860" alt="모든 세션">

### 🖱️ 우클릭 메뉴
세션 행을 **우클릭**하면 그 세션으로 할 수 있는 것이 종류별로 묶여 전부 나옵니다. 지금 상태에 맞는 항목만 보입니다(리모트가 켜져 있으면 "리모트 끄기", 관리 세션이면 "관리 제거").

- **정보** - 상세 정보, 세션ID 복사
- **탐색** - 터미널 창 앞으로, 폴더 열기, 이름 바꾸기
- **그룹** - 그룹 지정 · **세션별 API 설정 `[지금 적용된 것]`** ([아래](#-세션별-api-설정---세션폴더마다-다른-키모델-쓰기) 참고)
- **상태 전환** - 세션 재시작(닫고 바로 다시 열기) · 리모트 켜기/끄기 · 관리 추가/제거 · bg 전환
- **닫기/삭제** - 아래쪽에 따로 구분

<img src="docs/images/context-menu.png" width="860" alt="세션 우클릭 메뉴">

### ➕ 새 세션
하단 **`＋ 새 세션`** 을 누르고 폴더 선택 · 세션명 · 그룹 · **원격 연결** · 관리 추가를 정합니다. 새 폴더의 "이 폴더를 신뢰?" 질문은 자동으로 통과합니다.
원격 연결을 체크하면 세션이 뜨는 대로 리모트까지 켜고, 적용하지 못한 것이 있으면 알려 줍니다.
**세션별 API 프로필**을 고르면 세션을 열기 전에 그 폴더에 적용해 처음부터 그 모델로 엽니다 (기본은 사용 안 함. 클로드 구독제 또는 PC 에 설정한 클로드 API 를 씁니다).

<img src="docs/images/new-session.png" width="860" alt="새 세션">

새 세션 창의 항목 제목마다 보라색 **?** 가 있습니다. 마우스를 올리면 그 항목이 무엇을 하는지 설명합니다.
**로그인 전에 새 세션을 열어도** 지정한 그룹 · 관리 · 이름 · 리모트가 빠지지 않습니다. 세션이 아직 안 보이면 30분 동안 기억해 두었다가 로그인 뒤 세션이 생기면 붙입니다.

<a id="code-mode"></a>
### ⚡ Code Mode 로 새 세션 열기 (v1.4.2)
**새 세션 만들기**에서 **Code Mode (실험 기능)** 를 체크하면 그 세션만 Code Mode 로 열립니다.

<img src="docs/images/codemode-2-new-session.png" width="860" alt="새 세션 만들기 - Code Mode">

Code Mode 는 Claude Code 의 실험 기능입니다(`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`). 보통은 도구를 하나씩 부르고 결과가 나올 때마다 다시 묻지만, Code Mode 는 여러 도구 호출을 담은 코드를 한 번에 써서 실행합니다. 되묻는 횟수가 줄어 토큰이 줄 수 있습니다.
👉 실험 결과: [Claude Code Code Mode - 켜면 한도가 오래 갈까, 같은 일로 세 번씩 비교](https://claudecodelab.tistory.com/32)

- **이 세션에만 켭니다.** 전역 `~/.claude/settings.json` 은 건드리지 않고, 세션을 열 때만 `claude --settings <code-mode.json>` 으로 넘깁니다(파일은 `~/Library/Application Support/CCKit/`). 다른 세션은 그대로 일반 모드입니다.
- **이어 열기도 Code Mode 로.** Code Mode 로 시작한 세션은 Code Mode 를 켠 상태에서만 이어서 열립니다. CCKit 이 그 세션을 기억해 두었다가 열기 · 재시작 · 관리 세션 일괄 열기 · 재부팅 복원 · `--open` 때 자동으로 같은 설정을 붙입니다.
- **처음 한 번 뜨는 확인 질문**(`Yes, turn on Code Mode`)에 CCKit 이 「예」로 답합니다.
- 체크하면 **원격 연결은 꺼지고 막힙니다**. Code Mode 에서는 리모트 컨트롤 · Claude in Chrome · 컴퓨터 사용이 꺼지기 때문입니다.
- 필요 조건: Claude Code **2.1.323 이상**. 로그인이 안 됐거나 조직 설정을 읽지 못하면 Claude Code 가 "Code Mode isn't available" 을 띄우고 일반 모드로 시작합니다. 이때 CCKit 이 그 화면을 보고 목록의 모드를 **일반**으로 되돌립니다(이어 열기도 일반 모드로 합니다).

**세션 목록의 「모드」 칸** - 줄마다 **일반**(회색) / **코드**(보라). **모드** 머리글이나 **코드** 알약에 마우스를 올리면 두 모드의 차이를 설명합니다. 모드는 새 세션을 만들 때만 고를 수 있습니다. 거의 쓰지 않던 **새창** 칸은 목록에서 뺐습니다(이미 켜 둔 값은 그대로 유지됩니다).

<img src="docs/images/codemode-1-list.png" width="860" alt="모드 칸 - 일반 / 코드">

### 🌙 bg 전환
실행 중 세션을 백그라운드로 보냅니다. 터미널 창은 닫히고 세션은 계속 실행됩니다. 이름 앞에 `[MMddHHmm]` 시각이 붙고 리모트가 켜져 있었으면 백그라운드에서도 이어받습니다.
**화면표시**로 언제든 다시 보고, **화면닫기**로 창만 닫아도 계속 돕니다.

### 📱 리모트 컨트롤 - 폰/웹에서 이 Mac 조종
세션의 **리모트**를 켜면 `/remote-control` 이 실행돼, **claude.ai/code 또는 모바일 Claude Code 앱**에서 그 세션을 그대로 보고 조종할 수 있습니다.

1. 패널에서 세션의 **리모트 ○** 를 누름
2. "리모트를 켰습니다" 알림
3. 패널에 **● 켜짐**
4. **claude.ai/code(웹/앱)에서 그 세션 조종**

- 처음 켤 때 claude 가 묻는 동의 질문도 자동으로 통과합니다.
- **닫힌 세션**의 리모트를 누르면 세션을 열고 바로 리모트를 켭니다.
- 켜짐/꺼짐은 세션의 실제 상태로 확인해 표시합니다.
- 설정의 **절전 방지**를 켜 두면 잠자기 때문에 끊기지 않고 **리모트 유휴 유지**는 오래 쉰 세션을 다시 연결해 둡니다.
- 입력칸에 **보내지 않은 글자가 있으면** 섞여서 전송되지 않도록 명령을 넣지 않고 알려 줍니다.

### 🔹 서브에이전트 표시
세션이 Task/Agent 를 돌리면 상태칸에 **`● 서브 N`** 이 표시됩니다(v1.4.3 부터. 마우스를 올리면 「작업 중 - 서브에이전트 N개 작업 중」). 클릭하면 작업 중인 서브에이전트 목록이 팝업으로 나옵니다 (끝나면 자동으로 사라집니다).

<img src="docs/images/agents.png" width="860" alt="서브에이전트">

### ★ 관리 세션 / 이어서 열기 · 🏷️ 그룹
자주 쓰는 세션을 **관리(★ 금색 별)** 에 담아두면 닫혀도 '관리 세션' 탭에 남습니다. **`전체 이어서 열기`** 한 번이면 열어뒀던 폴더에서 대화까지 이어서 한꺼번에 다시 엽니다.

<img src="docs/images/managed.png" width="860" alt="관리 세션">

**그룹**으로 세션을 묶고(`＋ 그룹`, 그룹 칸 클릭), 위쪽 탭으로 걸러 봅니다. 탭은 끌어서 순서를 바꾸고 우클릭으로 이름을 변경하거나 삭제합니다.

<img src="docs/images/groups.png" width="860" alt="그룹으로 거르기">

### 🗓️ 세션 보관 기간 · 기간만료
Claude Code 는 **보관 기간(기본 30일)이 지난 세션의 대화 파일을 스스로 지웁니다.** 관리에 담아 둔 세션이 어느 날 "대화가 없다"며 안 열리는 이유가 이것입니다. CCKit 은 이걸 구분해서 보여주고, 보관 기간을 바로 바꿀 수 있게 합니다.

- **닫힌 세션 · 모든 세션 · 관리 세션** 탭에서 대화 파일이 사라진 관리 세션의 상태 칸이 빨간 글씨로 나옵니다.
  - **기간만료** - 보관 기간이 지나 Claude Code 가 지운 것. 누르면 설정의 보관 기간 칸으로 갑니다.
  - **대화없음** - 보관 기간과 상관없이 CCKit 밖에서 사라진 것. 폴더도 없으면 폴더 칸까지 빨갛게 나옵니다.
- 닫힌 세션의 상태 칸에는 **닫은 시각**(`닫힘 10-27 12:53`)이 나오고, 최근에 닫은 순으로 정렬됩니다.

<img src="docs/images/expired-closed.png" width="860" alt="닫힌 세션 · 기간만료와 대화없음">

- 관리 세션 탭에서도 같은 표시가 나옵니다. 왼쪽 아래 **`세션 보관 30일`** 박스는 지금 보관 기간이며, 누르면 설정으로 갑니다.

<img src="docs/images/expired-managed.png" width="860" alt="관리 세션 · 기간만료와 대화없음">

- **설정 > 세션 보관 기간 (Claude Code)** 에서 일수를 바꾸면 바로 `~/.claude/settings.json` 의 `cleanupPeriodDays` 에 저장됩니다. 다른 설정은 그대로 둡니다.
- 일수를 늘리면 **앞으로** 지워지는 것만 막습니다. 이미 지워진 대화는 되살릴 수 없으므로 계속 `기간만료` 로 표시합니다.

<img src="docs/images/retention-setting.png" width="860" alt="설정 · 세션 보관 기간">

### 🔑 로그인 확인 - 구독 로그인이 안 될 때
예전에 `ANTHROPIC_API_KEY` 를 넣어 둔 채 구독(Claude.ai) 로그인을 하면, **Claude Code 는 키를 우선 씁니다.** 그 키가 만료·무효면 로그인을 몇 번 해도 계속 막힙니다. 왼쪽 메뉴 **로그인 확인** 화면(맨 위 제목 **앤트로픽 API 키 설정** 옆에 키 발급 사이트 [platform.claude.com](https://platform.claude.com) 링크)에서 키가 어디에 남아 있는지 보고 바로 비울 수 있습니다.

- 키가 설정될 수 있는 세 곳을 **한 줄씩 따로** 보여 줍니다 (우선순위 순). 설정 안 됨은 초록, 설정됨은 주황으로 나오고 키는 앞뒤만 보이게 가립니다.
  - **OS 환경변수** - 셸 설정 파일(`~/.zshrc`·`~/.zprofile`·`~/.bash_profile` 등)의 `export ANTHROPIC_API_KEY=…` 와 `launchctl setenv`. 어느 파일 몇째 줄인지도 보여 줍니다.
    **비우기** 를 누르면 그 파일을 먼저 백업(`.cckit-backup-날짜`)한 뒤 그 줄을 지우지 않고 주석으로 바꿉니다. 이미 열린 터미널에는 남아 있으니 새 터미널부터 반영됩니다.
  - **settings.json env** - `~/.claude/settings.json` 의 `env.ANTHROPIC_API_KEY`. 입력칸에 넣고 **저장** 하면 새로 여는 세션부터 반영됩니다.
  - **settings.json apiKeyHelper** - `"apiKeyHelper": "echo 키"` 형태로 저장합니다. 세션을 다시 열지 않아도 **바로 반영**됩니다.
- 저장·비우기는 settings.json 의 **그 키 하나만** 바꾸고 다른 설정은 그대로 둡니다. 파일이 깨져 있으면 덮어쓰지 않습니다. 비우기는 확인 창을 한 번 거칩니다.
- 저장하면 진행 막대가 있는 안내로 **어디에 저장했는지와 언제 반영되는지** 알려 줍니다.

<img src="docs/images/login-check.png" width="860" alt="로그인 확인 - 셸 설정 파일에 남은 예전 키"><br>
<img src="docs/images/login-save.png" width="860" alt="로그인 확인 - 저장 후 안내">

- **구독(Claude.ai) 로그인 상태** - 로그인됨 / 로그인 만료됨 / 로그인 안 됨과 계정·조직·플랜을 보여 줍니다. Mac 의 Claude Code 는 로그인 정보를 키체인에 두므로 `claude auth status` 로 확인합니다 (CCKit 은 키체인 비밀값을 읽지 않습니다).
- **구독 로그인 진행 (새 터미널에서 /login)** - 새 Terminal 창에서 claude 를 띄우고 `/login` 을 자동으로 입력합니다. 로그인 방법(1번 = 구독 계정)·브라우저 인증·팀 선택은 그 창에서 직접 하세요.
  로그인이 끝나면 **그 임시 창은 몇 초 안에 저절로 닫히고**, 세션 목록에도 남지 않습니다.

### 🌐 세션별 API 설정 - 세션(폴더)마다 다른 키·모델 쓰기
세션마다 다른 API 키와 모델을 붙입니다. 등록 칸은 두 가지입니다.

| 종류 | 키 발급 | 키 | 쓰는 모델 |
|---|---|---|---|
| **오픈라우터 API 키 프로필** | [openrouter.ai](https://openrouter.ai) | `sk-or-v1-...` (크레딧 충전 필요) | 다른 회사 모델 - 예: `openai/gpt-5.6-luna` (약 470개) |
| **앤트로픽 API 키 프로필** | [platform.claude.com](https://platform.claude.com) | `sk-ant-...` | Claude 모델 - `claude-opus-5-5` · `claude-sonnet-5-5` · `claude-haiku-5-5` · `claude-fable-5-2` |

**반드시 폴더(프로젝트)별로만** 적용합니다. 그 세션 폴더의 `.claude/settings.local.json` 에만 쓰고 **전역 `~/.claude/settings.json` · OS 환경변수(`~/.zshrc` 등)는 절대 건드리지 않습니다.** 다른 프로젝트는 원래 방식(구독 또는 PC 에 설정한 API 키) 그대로 돌아갑니다.
OpenAI · 구글 키는 프록시 없이는 Claude Code 에 붙지 않아 넣지 않았습니다. GPT · Gemini 모델도 OpenRouter 키로 쓰세요.

**쓰는 순서**
1. 왼쪽 메뉴 **세션별 API 설정** 에서 쓸 종류의 등록 칸에 **이름 · 모델 · API 키** 를 넣고 **추가** 를 누릅니다.
   - **모델** 칸은 **일부만 쳐도 찾습니다** (오픈라우터 = OpenRouter 공개 모델 목록, 앤트로픽 = Claude 모델 4개. 대소문자를 가리지 않고 중간 글자로도 찾습니다). 위아래 화살표 키로 고르고 `Enter` 로 확정합니다. `Esc` 를 누르면 닫힙니다.
   - 흔한 실수는 저장 전에 한 번 묻습니다. 오픈라우터 칸에 `sk-or-` 가 아닌 키나 목록에 없는 모델을 넣었을 때, 앤트로픽 칸에 `sk-ant-` 가 아닌 키나 `claude-` 가 아닌 모델을 넣었을 때입니다.
2. 아래 **프로필 목록** 하나에 두 종류가 다 쌓입니다 (# · 종류 · 이름 · 모델 · 엔드포인트). **수정** 을 누르면 그 종류의 등록 칸으로 불러옵니다. 고친 뒤 **저장** 을 누르세요. 번호(#)로 찾으므로 이름을 바꿔도 같은 프로필이 고쳐집니다.
   **키·모델을 고치면 그 프로필을 쓰던 폴더도 새 값으로 다시 적용**합니다.
3. 세션 목록에서 세션 **우클릭 > 세션별 API 설정 `[지금 적용된 것]`** 에서 프로필을 고릅니다. 지금 적용된 것에 ✓ 가 붙습니다.
   - 새로 만들 세션이면 **＋ 새 세션** 창의 **세션별 API 프로필** 칸에서 고르면 됩니다 (리모트는 쓸 수 없어 원격 연결 체크를 꺼 줍니다).
4. 그 폴더에 **열려 있는 세션**이 있으면 "지금 재시작할까요? (대화는 이어집니다)" 를 묻습니다. **예** 를 누르면 세션을 닫고 `--resume` 으로 다시 열어 바로 그 모델로 이어집니다.
5. 해제하려면 우클릭 > 세션별 API 설정 > **사용 안 함 (클로드 구독제 사용)** 을 고릅니다. 괄호 안은 PC 기본 인증입니다. 셸 환경변수·`~/.claude/settings.json` 에 API 키(`ANTHROPIC_API_KEY` · `ANTHROPIC_AUTH_TOKEN` · `apiKeyHelper`)가 있으면 **(클로드 API 사용)** 으로 나옵니다.
   프로필 목록에서 행을 누르면 **그 프로필이 적용된 세션**이 아래 표에 나오고, **선택 세션에서 해제** 로도 풀 수 있습니다.

<img src="docs/images/thirdparty-tab.png" width="860" alt="세션별 API 설정 - 오픈라우터 · 앤트로픽 등록 칸, 모델 부분 일치 검색, 프로필 목록"><br>
<img src="docs/images/thirdparty-anthropic.png" width="860" alt="앤트로픽 모델 자동완성과 알아둘 것"><br>
<img src="docs/images/thirdparty-menu.png" width="860" alt="세션 우클릭 - 세션별 API 설정 [루나 5.6]"><br>
<img src="docs/images/thirdparty-submenu.png" width="860" alt="하위 메뉴 - 사용 안 함 (클로드 구독제 사용) · 지금 적용된 프로필에 체크"><br>
<img src="docs/images/thirdparty-new.png" width="860" alt="새 세션 만들기 - 세션별 API 프로필 선택">

**실제로 들어가는 값** (`<세션 폴더>/.claude/settings.local.json`)

오픈라우터 - [OpenRouter 공식 Claude Code 연동 방식](https://openrouter.ai/docs/guides/coding-agents/claude-code-integration):
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-...",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "openai/gpt-5.6-luna",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "openai/gpt-5.6-luna",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "openai/gpt-5.6-luna"
  },
  "model": "openai/gpt-5.6-luna",
  "availableModels": ["openai/gpt-5.6-luna"],
  "enforceAvailableModels": true
}
```
앤트로픽:
```json
{
  "env": {
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_MODEL": "claude-sonnet-5-5"
  },
  "apiKeyHelper": "echo sk-ant-...",
  "model": "claude-sonnet-5-5",
  "availableModels": ["claude-sonnet-5-5"],
  "enforceAvailableModels": true
}
```
- 오픈라우터 주소는 **짧은 `https://openrouter.ai/api`** 만 넣습니다. Claude Code 가 뒤에 `/v1/messages` 를 스스로 붙입니다 (전체 주소를 넣으면 404 가 납니다). 표의 엔드포인트 칸에는 실제로 부르는 주소를 보여 줍니다.
- `ANTHROPIC_API_KEY` 는 **빈 값으로 명시**해 다른 곳(셸 환경변수 등)에 남은 키가 먼저 쓰이는 것을 막습니다.
- **앤트로픽 키는 `ANTHROPIC_API_KEY` 가 아니라 `apiKeyHelper` 로 넣습니다.** `ANTHROPIC_API_KEY` 로 넣으면 세션 처음에 "Detected a custom API key… use this API key?" 를 묻고, 한 번 No 를 고르면 그 키가 거부 목록에 남아 이후 그 폴더 세션이 **말없이 구독으로** 돕니다. `apiKeyHelper` 는 묻지 않고 바로 키로 엽니다. 이 값은 셸 명령으로 실행되므로 키에는 영문·숫자·`-`·`_`·`.` 만 받습니다.
- **모델 잠금** - `model` · `availableModels` · `enforceAvailableModels` 로 **등록한 모델로만 열리고** 그 폴더에서는 `/model` · `--model` 로 바꿀 수 없습니다 (`Model '…' is not available. Your organization restricts model selection.`). 잠금이 없으면 `/model` 로 바꿀 때 전역 `~/.claude/settings.json` 에 모델이 저장되는 부작용도 있었습니다.
- 적용할 때마다 **전에 넣은 값(env 의 `ANTHROPIC_*` 7개 · 잠금 3개 · CCKit 이 넣은 `echo sk-…` apiKeyHelper)을 먼저 지우고** 새로 쓰므로 오픈라우터와 앤트로픽 사이를 전환해도 전에 넣은 값이 남지 않습니다. 해제할 때도 이것들만 지우고 **다른 설정·다른 env 항목·직접 넣은 apiKeyHelper 는 그대로** 둡니다. 파일이 깨져 있으면 덮어쓰지 않습니다.
- 프로필 밖에서 손으로 넣은 값이 있으면 메뉴에 `[직접 설정됨 (모델)]` 과 회색 체크 줄로 보여 줍니다.

**이어 열기 모델 자동 보정** - Claude Code 는 이어 열면(`--resume`) 대화 기록의 **마지막 응답 모델을 그대로** 씁니다. 그래서 해제한 뒤 그냥 이어 열면 `openai/gpt-5.6-luna` 가 남아 "There's an issue with the selected model" 오류가 납니다. CCKit 은 이어 열 때 기록의 모델과 지금 폴더 설정을 비교해 맞춰 엽니다.
- 폴더에 설정이 있고 기록 모델과 다르면: `--model <프로필 모델>`
- 폴더에 설정이 없는데 기록 모델이 OpenRouter ID(`/` 포함)면: `--model default` (클로드 기본 모델)
- 그 외는 그대로

**키 보안** - 키는 그 폴더의 `settings.local.json` 에 평문으로 들어갑니다. **git 저장소 폴더면 `.gitignore` 에 `.claude/settings.local.json` 줄이 없을 때 자동으로 추가**해 키가 커밋되지 않게 합니다. 프로필(키 포함)은 `~/Library/Application Support/CCKit/thirdparty.json` 에 저장됩니다.

**알아둘 한계**
- 키로 연결한 세션은 **claude.ai 계정 기능(Artifact · Docs · 리모트 컨트롤 · 커넥터)을 쓸 수 없습니다**. `/remote-control` 은 `Unknown command` 로 나옵니다. **앤트로픽 API 키도 같습니다.** 로컬 스킬·파일 작업은 그대로 됩니다.
- **OpenAI 키(`sk-proj-...`)는 쓸 수 없습니다.** Claude Code 는 Anthropic 방식 주소(`/v1/messages`)를 부르는데 `api.openai.com` 에는 그 주소가 없어 404 가 납니다. OpenRouter 주소에 OpenAI 키를 넣으면 401 이 납니다. 구글도 같습니다.
- 키로 연결한 세션 아래에 나오는 `⚠ claude.ai connectors are disabled because ANTHROPIC_API_KEY or another auth…` 경고는 **정상**입니다. 위의 claude.ai 기능을 못 쓴다는 안내일 뿐, 대화·파일 작업은 그대로 됩니다.
- 앤트로픽 키는 **승인 질문 없이 바로 적용**됩니다 (`apiKeyHelper` 로 넣기 때문입니다. 위 설명 참고). 첫 화면에 `Sonnet 5.5 · API Usage Billing` 처럼 나오면 키로 돌고 있는 것입니다.
- **앤트로픽 키 자체에는 모델 허용 목록이 없습니다.** CCKit 의 모델 잠금은 그 폴더에서만 걸리므로, 키를 다른 데서 쓰면 어떤 모델이든 쓸 수 있습니다. 수업 등에 나눠 줄 키라면 [Claude Console](https://platform.claude.com) 에서 **수업용 워크스페이스를 따로 만들어 지출 한도를 걸고** 그 워크스페이스에서 키를 만드세요 (기본 워크스페이스에는 지출 한도를 걸 수 없습니다).
- 설정은 **폴더 단위**라 그 폴더에서 연 세션이 전부 같은 모델을 씁니다. 사용 요금은 OpenRouter 크레딧 / Anthropic Console 사용량에서 나갑니다.

<a id="desktop-app"></a><a id="desktop-sessions"></a>
### 🖥️ Claude Code 데스크톱 앱 세션 (v1.4.1)

Claude Code **데스크톱 앱**(Claude.app)이 돌리는 세션도 목록에 보입니다. 종류 칸에는 **앱**으로 나옵니다(마우스를 올리면 「데스크톱 앱 - Claude Code 데스크톱 앱에서 연 세션」).

<img src="docs/images/desktop-1-list.png" width="860" alt="데스크톱 앱 세션">

- CCKit 에서 할 수 있는 것은 **그룹 지정 · 관리(★)** 뿐입니다 (CCKit 안의 표시라 데스크톱 앱에는 영향이 없습니다).
- 터미널 창이 없는 세션이라 이름 바꾸기 · 리모트 · bg 전환 · 닫기 · 우클릭 메뉴 · 선택 열기/닫기는 막혀 있고, 누르면 안내가 나옵니다.
- **CLI 전환**은 터미널로 옮기는 방법을 안내합니다. 데스크톱 앱 왼쪽 목록에서 그 세션의 「…」 > 「보관」을 누르면 CCKit 목록에서 「닫힘」이 되고 **열기**로 터미널(CLI)에서 같은 대화를 이어 씁니다.

<img src="docs/images/desktop-2-cli.png" width="560" alt="CLI 전환 안내">

> 데스크톱 앱이 열고 있는 세션을 터미널로 동시에 열면 두 곳의 내용이 맞춰지지 않아 막았습니다. CCKit 은 데스크톱 앱 파일을 건드리지 않습니다.

<a id="open-by-name"></a>
### 📲 모바일 · 데스크톱 앱으로 세션 열기 (v1.4.1)

밖에서 Claude Code 모바일 앱이나 데스크톱 앱으로 작업하다 보면, Mac 에서 닫아 둔 세션은 앱 목록에 없어 이어 쓸 수가 없었습니다. 이제는 앱에서 **열려 있는 아무 세션에** CCKit 으로 열어 달라고 말하면 됩니다.

```
CCKit 으로 재개발 세션 열어 줘
```

Claude Code 가 Mac 에서 아래 명령을 실행하고, CCKit 이 패널의 **열기** 단추와 똑같이 그 세션을 엽니다. 리모트가 켜지면서(Claude Code 에서 리모트를 기본으로 켜 둔 경우) **앱 목록에 그 세션이 나타나니** 눌러서 이어 쓰면 됩니다.

```bash
"/Applications/Claude Code Kit.app/Contents/MacOS/Claude Code Kit" --open 재개발
```

| 적는 것 | 찾는 방법 |
|---|---|
| 세션 이름 | 목록의 **이름**과 글자 하나까지 똑같은 세션 |
| 세션 번호 | 세션 ID 앞 몇 글자(예: `b0d5caab`) - 이름이 같은 세션이 여러 개일 때 |

결과는 알림으로 알려 줍니다.

| 상황 | CCKit 이 하는 일 |
|---|---|
| 닫힌 세션 | Mac 에서 열리고 리모트가 켜져 앱 목록에 나타납니다 |
| 이미 열려 있는 세션 | 새로 열지 않고 그 터미널 창을 앞으로 가져옵니다 |
| 이름이 같은 세션이 여러 개 | 열지 않습니다 - 세션 번호로 다시 지정 |
| 못 찾음 · 폴더 없음 · 데스크톱 앱 세션 | 열지 않고 이유를 알려 줍니다 |

- **데스크톱 앱의 Claude Code 모드에서는 리모트를 쓸 수 없습니다.** 그 모드에서 부탁하면 세션은 Mac 에서 열리지만 데스크톱 앱 목록에는 나타나지 않습니다. 앱 목록에서 이어 쓰려면 모바일 앱이나 claude.ai/code 에서 부탁하세요.
- CCKit 이 Mac 에서 **켜져 있어야** 합니다(메뉴바 ✦). 꺼져 있으면 명령이 CCKit 을 켜면서 세션을 엽니다.
- Mac 에서는 `open -a … --args` 로 부르면 이미 떠 있는 CCKit 에 이름이 전달되지 않습니다. 위처럼 실행 파일을 직접 부르세요.
- 세션 이름은 패널에서 부르기 쉬운 이름으로 바꿔 두면 편합니다.

<a id="remote-revive"></a>
### 🔁 리모트 자동 되살리기 · 명령으로 리모트와 닫기 (v1.4.3)

**리모트 자동 되살리기** - 리모트를 켜 둔 채 닫은 세션을 다시 열면 리모트도 다시 켜집니다.

최근 Claude Code 는 닫은 세션을 다시 열 때 리모트를 다시 붙이지 않는 일이 많습니다. 리모트를 켠 적이 있는 세션이라도 Claude Code 의 리모트 명단에 없으면 꺼진 채 열립니다. CCKit 은 그 세션의 대화 기록에서 **마지막에 리모트가 켜져 있었는지** 봅니다. 꺼진 채 열렸으면 세션이 입력을 기다리는 상태가 되기를 기다렸다가 `/remote-control` 을 대신 넣습니다. 보통 열고 20초쯤 뒤에 켜집니다.

- Claude Code 가 스스로 리모트를 붙이면 CCKit 은 아무것도 하지 않습니다. 한 번 켜진 세션은 다음부터 Claude Code 가 스스로 붙입니다.
- 입력창에 쓰던 글이 있으면 넣지 않습니다. 쓰던 글을 지우지 않습니다. 넣기 직전에 화면이 바뀌었으면(그 사이 글자를 쳤으면) 넣지 않고 다시 기다립니다.
- 작업 중이거나 폴더 신뢰 같은 질문이 떠 있으면 넣지 않습니다.
- 마지막에 리모트를 직접 끈 세션, Code Mode 세션, 세션별 API 세션은 켜지 않습니다.
- 패널 · 관리 세션 일괄 열기 · 재부팅 복원 · 터미널에서 직접 연 세션 모두 같습니다. CCKit 이 켜져 있어야 하고, CCKit 을 켤 때 이미 떠 있던 세션은 건드리지 않습니다.
- Terminal 과 iTerm2 모두 됩니다.

**명령으로 리모트 켜기** - 앱에서 열려 있는 아무 세션에 「CCKit 으로 재개발 세션 리모트 켜 줘」 라고 하면 Claude Code 가 Mac 에서 아래 명령을 실행합니다.

```bash
"/Applications/Claude Code Kit.app/Contents/MacOS/Claude Code Kit" --remote 재개발
```

| 상황 | CCKit 이 하는 일 |
|---|---|
| 열려 있는 세션 | 리모트만 켭니다 |
| 닫힌 세션 | 열고 나서 리모트를 켭니다 |
| 리모트가 이미 켜져 있음 | 그대로 두고 알려 줍니다 |
| 입력창에 쓰던 글이 있음 | 지우지 않고 켜지 않은 채 알려 줍니다 |
| 작업 중이거나 질문에 답을 기다리는 중 | 켜지 못했다고 알려 줍니다 |
| 백그라운드 · Code Mode · 세션별 API 세션 | 켜지 않고 이유를 알려 줍니다 |

**명령으로 세션 닫기** - 「CCKit 으로 재개발 세션 닫아 줘」 라고 하면 아래 명령이 실행됩니다.

```bash
"/Applications/Claude Code Kit.app/Contents/MacOS/Claude Code Kit" --close 재개발
```

- 세션이 **대기 중이고 입력창에 쓰던 글이 없을 때만** 닫습니다. 작업 중이거나 쓰던 글이 있으면 닫지 않고 알려 줍니다.
- 백그라운드 세션과 데스크톱 앱 세션은 이 명령으로 닫지 않습니다. 패널이나 앱에서 닫으세요.
- 세션을 찾는 방법(이름 또는 세션 번호)과 이름이 겹칠 때 처리는 `--open` 과 같습니다. 결과는 알림으로 알려 줍니다.

> **Mac 에서 알아 둘 점** - 답이 끝나면 Claude Code 가 입력창에 다음 질문 제안을 흐린 글씨로 띄울 때가 있습니다. Mac 의 터미널은 글자 색을 알려 주지 않아서 CCKit 이 이 제안과 직접 쓴 글을 구별하지 못합니다. 그래서 제안이 떠 있으면 쓰던 글이 있는 것으로 보고 **닫지 않습니다**(리모트도 켜지 않습니다). 확실하지 않을 때는 하지 않는 쪽을 택했습니다. 이럴 때는 패널에서 닫으세요.

<a id="vscode"></a>
### 💻 VS Code 터미널 세션 (v1.4.5)

VS Code 안의 터미널에서 `claude` 를 켜도 Terminal 세션과 같은 일을 할 수 있습니다. Cursor · Windsurf · VSCodium 같은 VS Code 계열 편집기도 같습니다. 목록의 종류 칸에는 `fg` 로 나오고, 마우스를 올리면 「VS Code 터미널에서 연 세션」이라고 알려 줍니다.

<img src="docs/images/vscode-menu.png" width="560" alt="VS Code 세션 우클릭 메뉴">

| 기능 | VS Code 세션에서 |
|---|---|
| 이름 바꾸기 · 리모트 켜기 · 끄기 | 그 VS Code 터미널에 명령을 넣어 그 자리에서 |
| 닫기 | 세션을 끝내고 **그 터미널 탭도 닫습니다.** 탭에서 다른 작업이 돌고 있으면 탭은 남깁니다 |
| 재시작 | 닫은 뒤 **같은 편집기**(Cursor 세션은 Cursor)에서 다시 엽니다 |
| 이미지 붙여넣기 `⌃⇧V` | VS Code 터미널 위에서 누르면 그 터미널로 들어갑니다. 편집기 위에서 누르면 VS Code 의 원래 단축키로 넘깁니다 |
| bg 전환 · 터미널 창 앞으로 | 쓸 수 없습니다(VS Code 터미널은 따로 띄울 창이 없습니다) |

<img src="docs/images/vscode-remote.png" width="760" alt="VS Code 터미널에서 리모트 켜기">

**닫힌 세션을 VS Code 에서 열기** - 닫힌 목록에서 세션을 우클릭하고 **「VS Code 에서 열기」** 를 누르면 그 폴더를 VS Code 로 열고 새 터미널에서 대화를 이어 갑니다. VS Code 를 껐다 켜서 되살아난 빈 터미널이 있으면 새로 만들지 않고 그 터미널을 씁니다.

<img src="docs/images/vscode-open.png" width="560" alt="닫힌 세션 메뉴의 VS Code 에서 열기">

<img src="docs/images/vscode-reopen.png" width="760" alt="VS Code 터미널에서 이어 연 세션">

<img src="docs/images/vscode-paste.png" width="760" alt="VS Code 터미널에 이미지 붙여넣기">

- 처음 쓸 때 CCKit 이 VS Code 에 작은 확장 **CCKit Bridge** 를 자동으로 설치합니다. 맥에서는 다른 프로그램이 VS Code 터미널에 글자를 넣을 방법이 없어서, CCKit 은 이 확장을 거쳐 터미널을 찾고 명령을 넣습니다. 확장은 이 Mac 안에서만 파일로 주고받고 인터넷에 연결하지 않습니다.
- 확장과 연결되지 않으면 「VS Code 와 연결하지 못했습니다」 안내가 나옵니다. 그 VS Code 창을 닫았다가 다시 열거나, 확장 목록에서 **CCKit Bridge** 가 켜져 있는지 확인하세요.
- 키보드 입력을 흉내 내지 않으므로 다른 창이나 다른 탭에 잘못 들어가지 않고, 작업 중인 앱도 바뀌지 않습니다.
- 입력창에 쓰던 글이 있으면 명령을 넣지 않습니다(Terminal 세션과 같습니다).
- 이미지 붙여넣기는 마우스 아래가 터미널인지 확인하느라 편집기 위에서 누르면 1~2초 늦게 넘어갈 수 있습니다.

<a id="notice"></a>
### 📢 공지사항 - 새 소식 팝업 · 공지 띠

CCKit 새 소식과 업데이트 안내는 [hull.kr CCKit 소식 게시판](https://hull.kr/cckit_)에 올라오고, CCKit 이 알아서 받아 보여 줍니다. Windows 판과 같은 게시판입니다.

**1) 공지사항 화면** - 패널 왼쪽 **공지사항** 메뉴입니다. 글마다 **구분**(공지 · 소식)과 **상태**(새 글 · 읽음)가 보이고, 제목을 누르면 브라우저로 그 글이 열립니다. 안 본 글이 있으면 메뉴에 `공지사항 (2)` 처럼 개수가 붙습니다.

<img src="docs/images/notice-1-page.png" width="860" alt="공지사항 화면">

**2) 새 소식 팝업** - 새 글이 있으면 패널을 띄울 때 알려 줍니다.

<img src="docs/images/notice-2-popup.png" width="560" alt="새 소식 팝업">

| 단추 | 하는 일 |
|---|---|
| **공지 보기** | 공지 화면과 브라우저로 글을 열고, 그 글은 다시 띄우지 않습니다 |
| **오늘 보지 않기** | 지금 나온 글은 다음 날에도 다시 띄우지 않습니다(그 뒤에 올라온 새 글만 다시 알림) |
| **닫기** | 다음에 패널을 띄우면 다시 알려 줍니다 |

**3) 공지 띠** - 게시판에서 「공지」로 고정한 글의 제목과 내용 일부가 패널 맨 아래에 나옵니다. 글이 여러 개면 4초마다 위로 롤링합니다. 마우스를 올리면 멈추고 누르면 그 글이 열립니다.

<img src="docs/images/notice-3-ticker.png" width="860" alt="공지 띠">

- `공지` 옆 **⏸ 멈춤** 단추로 롤링을 멈출 수 있습니다. 멈춘 뒤 정한 일수(기본 **3일**)가 지나면 저절로 다시 돌아갑니다.
- 옆의 **⚙ 톱니바퀴**를 누르면 설정의 「공지사항」 칸으로 바로 갑니다. 일수는 원하는 대로 바꿀 수 있습니다.

<img src="docs/images/notice-4-settings.png" width="860" alt="설정 - 공지사항">

> 인터넷이 안 되거나 게시판을 못 읽어도 CCKit 실행에는 영향이 없습니다. 공지 화면에는 마지막으로 받아 둔 목록이 보입니다. 게시판의 비밀글은 목록 · 팝업 · 띠 어디에도 나오지 않습니다.

<a id="update-alert"></a>
### 🔔 업데이트 알림

**기능이 크게 바뀐 업데이트**(1.3에서 1.4로처럼 앞자리 · 가운데 자리가 오르는 버전)가 나오면, CCKit 을 켤 때마다 팝업으로 알려 드립니다.

<img src="docs/images/update-1-popup.png" width="560" alt="업데이트 팝업">

| 단추 | 하는 일 |
|---|---|
| **지금 업데이트** | 바로 내려받아 설치합니다 |
| **나중에** | 지금 버전으로 그대로 씁니다(다음에 켤 때 다시 알림) |
| **24시간 보지 않기** | 하루 동안 알리지 않습니다(그 사이 더 새 버전이 나오면 바로 다시 알림) |

**지금 업데이트**를 누르면 설정 화면에서 내려받기 진행률(받은 용량 · 속도)이 보이고, 이어서 설치 진행률이 보입니다.

<img src="docs/images/update-2-progress.png" width="860" alt="업데이트 - 내려받기 진행률"><br>
<img src="docs/images/update-3-install.png" width="860" alt="업데이트 - 설치 진행률">

- 설치하는 동안 CCKit 은 **켜진 채로** 새 앱을 옆 폴더에 풀어 두고, **마지막에 잠깐** 꺼졌다가(옛 앱 끄기, 바꿔 넣기, 새 앱 띄우기 순서) 새 버전으로 다시 켜집니다.
- 다시 켜지면 **패널이 바로 열리고** 「v1.4.0 으로 업데이트했습니다.」 같은 알림이 뜹니다 (메뉴바 앱이라 아이콘만 다시 생기면 꺼진 것처럼 보이기 때문입니다).

<img src="docs/images/update-4-done.png" width="860" alt="업데이트 뒤 패널">

- 작은 수정(1.4.0에서 1.4.1로처럼 끝자리만 오르는 버전)은 팝업 없이 알림만 띄웁니다. 업데이트는 선택입니다.
- 설정의 「업데이트」 칸에서 지금 버전 확인 · 새 버전 알림 · 자동 설치를 켜고 끌 수 있습니다.

### 📋 상세 정보 · ⚙ 설정 · 메뉴바

<img src="docs/images/detail.png" width="860" alt="세션 상세"><br>
<img src="docs/images/settings.png" width="860" alt="설정 · 언어 · 이미지 붙여넣기 · 터미널"><br>
<img src="docs/images/settings-remote-update.png" width="860" alt="설정 · 세션 복원 · 리모트 · 업데이트">

- **상세 정보**(상태칸 더블클릭): 경로/세션ID 확인·복사 + 폴더 열기·그룹 변경 + 그 세션의 모든 동작
- **설정:** 언어(한/영/일/중) · 라이트/다크 · 이미지 붙여넣기(단축키·미리보기·알림) · 터미널(Terminal.app / iTerm2, 탭 모드) ·
  로그인 시 자동 실행/자동 복원 · ccd · 절전 방지 · 리모트 유휴 유지 · 공지 띠 멈춤 자동 해제(일) · 업데이트(알림/자동 설치) · 선행 프로그램 · 전체 초기화
- **메뉴바 ✦ 메뉴:**
  ```
  컨트롤 패널
  ──────────
  세션 이어서 열기  ▸  (관리 세션 목록 · 관리 세션 이어서 열기 · 현재 세션 저장 · 관리 세션에서 제거)
  열린 세션         ▸  (누르면 그 터미널 창 앞으로)
  ──────────
  설정 · 사용법 · 업데이트 확인 · 다시 시작
  ──────────
  종료
  ```

### 📖 사용 설명서
패널 왼쪽 **? 사용 설명서** (또는 메뉴바 > 사용법)를 4개 언어로 볼 수 있습니다.

<img src="docs/images/guide.png" width="860" alt="사용 설명서">

### 🔄 재부팅 자동 복원
설정에서 켜두면 **재부팅 직전 열려 있던 세션들을 로그인할 때 자동으로 다시** 엽니다. (로그인 항목에 자동으로 등록됩니다)

### ⌨️ ccd 단축 명령
```
ccd = claude --dangerously-skip-permissions
```
어느 폴더에서든 `ccd` 만 치면 **권한 확인을 건너뛰고(bypass permissions on)** 바로 Claude Code 가 실행됩니다.

```
$ ccd
 ▐▛███▜▌   Claude Code
 ...
  ⏵⏵ bypass permissions on (shift+tab to cycle)
```

**설정 > 세션 복원 > `ccd 명령 사용`** 체크로 설치/해제합니다 (`~/.local/bin/ccd`).

> ⚠️ **이 설정은 기본으로 켜져 있습니다.** 켜져 있으면 `ccd` 명령뿐 아니라 **CCKit 이 여는 모든 세션**이 `--dangerously-skip-permissions` 로 열립니다. Claude Code 가 확인 없이 명령을 실행하고 파일을 고치므로, 이 위험을 받아들일 수 있는 폴더에서만 쓰세요. 매번 확인을 받으려면 이 체크를 끄세요.

---

## 📋 요구사항
- **macOS 12 이상** (Apple Silicon · Intel)
- **Terminal.app**(기본) 또는 **iTerm2**
- **Claude Code CLI** - 없으면 설정 > 선행 프로그램에서 설치
- 리모트 컨트롤은 Claude 구독(Pro · Max · Team · Enterprise) 계정 로그인이 필요합니다

## 🗑️ 삭제
```bash
curl -fsSL https://github.com/hull-kr/Claude-Code-Kit-Mac/releases/latest/download/uninstall.sh | bash
```
- 지우는 것: 앱, CCKit 설정·데이터(`~/Library/Application Support/CCKit`), 로그인 항목, CCKit 이 만든 `ccd` 명령, 이 앱의 macOS 권한 기록
- 세션·대화 기록(`~/.claude`)은 Claude Code 의 것이라 **건드리지 않습니다.**

## 📄 라이선스 / 제작
- **제작:** [hull.kr](https://hull.kr) · **문의:** kimkap10@gmail.com
- **무료 소프트웨어(Freeware)** - 자유롭게 받아 쓰세요. Apple 개발자 서명·공증은 하지 않았습니다.
- © 2026 hull.kr
