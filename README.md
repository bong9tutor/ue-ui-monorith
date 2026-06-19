# UE UI Monolith Guide

언리얼 엔진(Unreal Engine)에서 **Monolith 플러그인**을 사용해 UI 위젯을 생성·수정하는 과정을 다루는 **가이드 + 샘플 프로젝트** 레포지토리입니다.

AI 도구(ChatGPT 이미지 생성, Claude)와 Monolith 플러그인을 조합하여, **컨셉 이미지 기획 → UI 컴포넌트 이미지 제작 → 에셋 가공 → 위젯 생성**까지 이어지는 전체 파이프라인을 단계별 프롬프트와 함께 제공합니다.

> 📦 Monolith 플러그인: <https://github.com/tumourlove/monolith>

---

## 목차

- [개요](#개요)
- [사전 요구사항](#사전-요구사항)
- [위젯 생성 자동화 프로세스](#위젯-생성-자동화-프로세스)
- [단계별 가이드](#단계별-가이드)
  - [1. 컨셉 이미지 생성 (ChatGPT)](#1-컨셉-이미지-생성-chatgpt)
  - [2. Component 이미지 생성 (ChatGPT)](#2-component-이미지-생성-chatgpt)
  - [3. 투명 이미지로 변환 (Claude)](#3-투명-이미지로-변환-claude)
  - [4. 개별 이미지로 분리 (Claude)](#4-개별-이미지로-분리-claude)
  - [5. Monolith 플러그인 설치 (Claude)](#5-monolith-플러그인-설치-claude)
  - [6. 위젯 생성 (Claude + Monolith)](#6-위젯-생성-claude--monolith)
- [레포지토리 구성](#레포지토리-구성)
- [팁 & 트러블슈팅](#팁--트러블슈팅)
- [참고 링크](#참고-링크)
- [라이선스](#라이선스)

---

## 개요

게임 UI를 만들 때 가장 많은 시간이 드는 부분은 **디자인 에셋 제작**과 **위젯 블루프린트 구성**입니다.
이 레포지토리는 AI 도구를 사용하여 디자인 에셋과 위젯 블루프린트를 자동으로 생성하는 방법을 안내합니다.

| 도구 | 역할 |
| --- | --- |
| **ChatGPT (이미지 생성)** | UI 컨셉 이미지와 버튼·아이콘 등 컴포넌트 이미지 생성 |
| **Claude** | 이미지 투명화·분리 가공, Monolith 플러그인 설치, 위젯 생성 지시 |
| **Monolith 플러그인** | 언리얼 MCP 서버 - Claude가 UMG/CommonUI 위젯을 직접 생성·수정 |

핵심 흐름은 **"이미지는 ChatGPT로 만들고, Claude로 가공한 뒤, Monolith MCP를 통해 Claude가 언리얼 위젯을 직접 만든다"** 입니다.

---

## 사전 요구사항

- **Unreal Engine 5.7+** (Monolith 요구 버전, UMG / CommonUI 사용)
- **Monolith 플러그인** - <https://github.com/tumourlove/monolith>
- **ChatGPT** (이미지 생성 가능한 플랜)
- **Claude Code**

---

## 위젯 생성 자동화 프로세스

![위젯 생성 자동화 프로세스](docs/workflow.svg)

1. **[컨셉 이미지 생성](#1-컨셉-이미지-생성-chatgpt)** (ChatGPT) - 전체 UI 무드를 정하는 컨셉 이미지 생성 → 컨셉 이미지
2. **[Component 이미지 생성](#2-component-이미지-생성-chatgpt)** (ChatGPT) - 컨셉을 레퍼런스로 버튼/아이콘 컴포넌트 시트 생성 → 컴포넌트 시트
3. **[투명 이미지로 변환](#3-투명-이미지로-변환-claude)** (Claude) - 단색 배경을 제거해 투명 PNG로 변환 → 투명 PNG
4. **[개별 이미지로 분리](#4-개별-이미지로-분리-claude)** (Claude) - 시트를 버튼/로고 등 개별 에셋으로 분리 → 개별 에셋
5. **[Monolith 플러그인 설치](#5-monolith-플러그인-설치-claude)** (Claude) - 플러그인 클론 + `.mcp.json` 으로 MCP 서버(포트 9316) 연결 → MCP 연결
6. **[위젯 생성](#6-위젯-생성-claude--monolith)** (Claude + Monolith) - UI/CommonUI 네임스페이스로 UMG 위젯 생성/수정 → UMG 위젯

> 1-4단계는 이미지 제작/가공 파이프라인, 5-6단계는 Monolith MCP를 통한 위젯 생성 단계입니다.
> 각 단계의 프롬프트는 해당 상세 섹션에 정리되어 있습니다.

---

## 단계별 가이드

> 프롬프트의 `[ ]` 부분은 프로젝트에 맞게 교체하세요.

### 1. 컨셉 이미지 생성 (ChatGPT)

**설명**

게임의 톤앤매너를 정의하는 **전체 UI 컨셉 이미지**를 먼저 만듭니다.
이후 모든 컴포넌트가 이 컨셉의 색감·재질·분위기를 따르므로 UI 전반의 스타일 기준점이 됩니다.
결과물은 `assets/concept/` 에 저장합니다.

**프롬프트**

```text
[게임 장르: 예) 다크 판타지 RPG] 모바일/PC 게임의 메인 UI 컨셉 이미지를 만들어줘.

요구사항:
- 전체 화면 UI 목업 (메인 메뉴 화면 기준)
- 분위기: [예) 어둡고 고급스러운, 금속 + 마법 글로우]
- 메인 컬러: [예) 딥 네이비 + 골드 포인트]
- 포함 요소: 타이틀 로고, 메인 버튼 3~4개(시작/설정/상점/종료),
  체력/재화 같은 상단 HUD, 장식용 프레임/테두리
- 스타일: [예) 세미 리얼리스틱, 정교한 디테일]
- 해상도: 16:9, 고해상도
- 조명: 화면 중앙에서 은은하게 빛나는 포컬 포인트

UI 컴포넌트들이 명확하게 구분되도록, 깔끔하게 배치해줘.
```

---

### 2. Component 이미지 생성 (ChatGPT)

**설명**

1단계 컨셉 이미지를 **레퍼런스로 첨부**하여, 실제 UI에 쓸 **버튼·아이콘·프레임 컴포넌트**를 컨셉과 일관된 하나의 시트(sheet)로 생성합니다.
결과물은 `assets/components/` 에 저장합니다.

**프롬프트** (컨셉 이미지를 첨부한 뒤 입력)

```text
첨부한 컨셉 이미지의 스타일(색감·재질·테두리·글로우)을 그대로 유지하면서,
UI에 사용할 컴포넌트들을 하나의 이미지 시트로 만들어줘.

생성할 컴포넌트:
- 버튼: 기본(Normal) / 마우스오버(Hovered) / 눌림(Pressed) / 비활성(Disabled) 4가지 상태
- 아이콘: [예) 설정, 상점, 인벤토리, 닫기(X), 화살표]
- 프레임/패널 배경 (9-slice 로 늘릴 수 있도록 모서리 장식이 균일하게)
- 진행바(프로그레스 바) 배경 + 채움(fill) 이미지
- 타이틀 로고 (배경과 분리된 형태)

조건:
- 각 컴포넌트는 서로 충분히 간격을 두고 배치 (분리하기 쉽게)
- 배경은 단색(예: 마젠타 #FF00FF 또는 순수 흰색)으로 깔끔하게 → 추후 투명화 용이
- 그림자/글로우가 컴포넌트 경계 밖으로 너무 번지지 않게
- 일관된 라이팅 방향 유지
```

---

### 3. 투명 이미지로 변환 (Claude)

**설명**

2단계 컴포넌트 시트의 **단색 배경을 제거해 투명(알파) PNG**로 변환합니다.
언리얼 UI 텍스처는 알파 채널이 필수입니다.
정교한 처리가 필요하면 `rembg`, Photoshop의 *Select Subject*, Krita 등으로 후처리하거나 Claude Code로 변환 스크립트(Python + Pillow/`rembg`)를 작성·실행하게 할 수 있습니다.
결과물은 `assets/transparent/` 에 저장합니다.

**프롬프트** (컴포넌트 이미지를 첨부)

```text
첨부한 UI 컴포넌트 이미지의 배경을 제거하고 투명 배경 PNG로 변환해줘.

요구사항:
- 단색 배경([예) 마젠타 / 흰색])만 완전히 투명 처리
- 컴포넌트의 외곽선·글로우·반투명 부분의 알파는 자연스럽게 보존
- 경계의 색 번짐(fringe/halo) 제거
- 원본 해상도 유지, PNG-32 (RGBA) 로 저장
- 결과 파일명: components_transparent.png
```

---

### 4. 개별 이미지로 분리 (Claude)

**설명**

투명화된 시트를 **버튼·로고·아이콘 등 개별 PNG**로 분리합니다.
위젯에서는 컴포넌트별 단일 텍스처가 필요합니다.
Claude Code라면 분리 스크립트를 작성·실행해 한 번에 출력할 수 있습니다.
결과물은 `assets/separated/` 에 저장한 뒤 언리얼 `Content/UI/Textures/` 로 임포트합니다.

**프롬프트** (투명 PNG를 첨부)

```text
첨부한 투명 배경 UI 시트를 개별 컴포넌트 PNG 파일로 분리해줘.

분리 기준:
- 각 컴포넌트(버튼 상태별, 아이콘 각각, 프레임, 로고, 프로그레스 바)를
  독립된 PNG로 잘라줘
- 여백(투명 영역)은 적당히 트림하되, 9-slice 대상(프레임/패널/버튼)은
  늘어나는 중앙 영역을 위해 균일한 여백 유지
- 파일명 규칙:
    btn_primary_normal.png / btn_primary_hovered.png / btn_primary_pressed.png / btn_primary_disabled.png
    icon_settings.png / icon_shop.png / icon_close.png ...
    panel_frame.png / progressbar_bg.png / progressbar_fill.png / logo_title.png
- 2의 거듭제곱 크기 권장(언리얼 텍스처 최적화). 가능하면 패딩으로 맞춰줘.

Pillow(PIL) 기반 분리 스크립트로 자동화해도 좋아. 스크립트도 같이 줘.
```

---

### 5. Monolith 플러그인 설치 (Claude)

**설명**

언리얼 프로젝트에 **Monolith MCP 플러그인을 설치**하고 Claude Code와 연결합니다.
Monolith는 Unreal Editor 안에서 HTTP 서버(기본 포트 **9316**)로 동작합니다.
설치는 아래 순서로 진행하며, 이어지는 프롬프트로 Claude Code에게 맡길 수 있습니다.

1. 프로젝트의 `Plugins/` 폴더에 플러그인 클론

   ```bash
   cd YourProject/Plugins
   git clone https://github.com/tumourlove/monolith.git Monolith
   ```

2. 프로젝트 루트에 `.mcp.json` 작성 (프록시 모드 권장 - 에디터를 재시작해도 MCP 세션 유지)

   ```json
   {
     "mcpServers": {
       "monolith": {
         "command": "Plugins/Monolith/Binaries/monolith_proxy.exe",
         "args": []
       }
     }
   }
   ```

   > 직접 HTTP로 연결하려면 `{ "type": "http", "url": "http://localhost:9316/mcp" }` 를 사용합니다. (에디터 재시작 시 Claude Code 재연결 필요)

3. Unreal Editor 실행 → 인덱싱(30~60초) 대기 → Output Log에 `Monolith MCP server listening on port 9316` 가 보이면 연결 성공

**프롬프트**

```text
이 언리얼 프로젝트에 Monolith MCP 플러그인을 설치하고 연결해줘.

1. Plugins/ 폴더에 git clone https://github.com/tumourlove/monolith.git Monolith
2. 프로젝트 루트에 .mcp.json 생성 - 프록시 모드 권장
   ("command": "Plugins/Monolith/Binaries/monolith_proxy.exe")
3. .uproject 의 Plugins 배열에 Monolith(Enabled: true) 추가가 필요하면 추가
4. 설치 후 점검 체크리스트 출력:
   - .mcp.json 내용
   - .uproject 변경 사항(diff)
   - Output Log 에서 "Monolith MCP server listening on port 9316" 확인 방법

엔진 버전: UE 5.7+, 프로젝트 경로: [경로]
```

---

### 6. 위젯 생성 (Claude + Monolith)

**설명**

연결된 Monolith MCP를 통해 Claude가 **UMG/CommonUI 위젯을 직접 생성·수정**합니다.
4단계에서 분리한 에셋을 버튼/배경/로고에 연결합니다.
Monolith UI 네임스페이스는 위젯 CRUD, 템플릿(HUD·메뉴·설정·다이얼로그·로딩·인벤토리), 스타일/애니메이션, `build_ui_from_spec`(스펙 기반 위젯 생성), CommonUI 통합(스택·포커스·내비게이션·접근성)을 제공합니다.
결과물은 `Content/UI/Widgets/` 에 생성됩니다.

**프롬프트** (Claude Code에서)

```text
Monolith MCP를 사용해 메인 메뉴 위젯을 만들어줘.
먼저 monolith_discover() 로 UI / CommonUI 네임스페이스 액션을 확인한 뒤 진행해.

위젯 사양:
- 위젯 이름: WBP_MainMenu (CommonUI 기반이면 적절한 베이스 사용)
- 루트: 풀스크린 Canvas, 배경에 panel_frame.png 9-slice 적용
- 상단 중앙: logo_title.png (타이틀 로고)
- 중앙 세로 버튼 리스트(VerticalBox), 각 버튼:
    상태별 텍스처 연결 (btn_primary_normal / _hovered / _pressed / _disabled)
    버튼 항목: [시작 / 설정 / 상점 / 종료], 각 버튼 좌측에 아이콘(icon_*.png)
- 우상단: 닫기 버튼(icon_close.png)
- 하단: 진행바(progressbar_bg + progressbar_fill) - 로딩 표시용
- 버튼 클릭 이벤트(OnClicked) 바인딩 스텁 생성

추가 요구:
- 텍스처 경로: Content/UI/Textures/ 기준으로 연결
- CommonUI 의 ActivatableWidget / 포커스·내비게이션을 활용
- 생성 후 위젯 계층 구조(트리)와 바인딩 목록 요약 출력
- 블루프린트 컴파일 로그 확인까지 진행
```

**프롬프트 - 위젯 수정 예시**

```text
WBP_MainMenu 의 버튼 호버 시 0.1초 스케일 1.05 애니메이션을 추가하고,
진행바를 0~100% 로 채우는 함수 SetLoadingProgress(float)를 만들어줘.
변경 후 컴파일하고, 포커스/내비게이션 감사(audit)도 돌려줘.
```

---

## 레포지토리 구성

> 아래는 권장 디렉터리 구조입니다.
> 작업을 진행하며 채워 나가세요.

```
ue-ui-monorith/
├── README.md                  # 본 가이드
├── docs/                      # 단계별 상세 문서 / 다이어그램
│   └── workflow.svg           # 위젯 생성 자동화 프로세스 다이어그램
├── prompts/                   # 단계별 프롬프트 원본(.txt)
│   ├── 1_concept.txt
│   ├── 2_components.txt
│   ├── 3_transparent.txt
│   ├── 4_separate.txt
│   ├── 5_install_plugin.txt
│   └── 6_create_widget.txt
├── assets/                    # AI 생성/가공 이미지
│   ├── concept/               # 1단계 컨셉 이미지
│   ├── components/            # 2단계 컴포넌트 시트
│   ├── transparent/           # 3단계 투명 PNG
│   └── separated/             # 4단계 개별 에셋
├── scripts/                   # 투명화/분리 등 가공 스크립트
└── MonolithUISample/          # 언리얼 샘플 프로젝트
    ├── MonolithUISample.uproject
    ├── .mcp.json              # Monolith MCP 연결 설정
    ├── Plugins/Monolith/      # Monolith 플러그인 (git clone)
    └── Content/UI/
        ├── Textures/          # 임포트된 UI 텍스처
        └── Widgets/           # 생성된 UMG 위젯
```

---

## 팁 & 트러블슈팅

- **일관성:** 2단계 이후 모든 이미지 생성 시 1단계 컨셉 이미지를 레퍼런스로 첨부하면 톤이 흐트러지지 않습니다.
- **투명화 품질:** 단색 배경(마젠타/흰색)으로 컴포넌트를 생성하면 3단계 투명화가 훨씬 깔끔합니다.
- **9-slice:** 버튼·패널처럼 크기가 변하는 요소는 모서리 장식이 균일해야 언리얼의 *Box/Border* 9-slice가 자연스럽습니다.
- **텍스처 설정:** 언리얼 임포트 후 UI 텍스처는 `Texture Group = UI`, `Compression = UserInterface2D`, `Mip Gen = NoMipmaps` 권장.
- **MCP 연결 안 됨:** 에디터 Output Log에 `Monolith MCP server listening on port 9316` 이 떴는지 확인. 안 떴다면 인덱싱(30~60초) 대기 또는 플러그인 활성화/엔진 버전(5.7+)을 점검하세요.
- **에디터 재시작 시 세션 끊김:** 직접 HTTP 연결은 에디터 재시작마다 Claude Code 재연결이 필요합니다. **프록시 모드(`monolith_proxy.exe`)** 를 쓰면 세션이 유지됩니다.
- **무엇을 할 수 있는지 모를 때:** Claude에게 `monolith_discover()` 를 먼저 호출하게 하면 사용 가능한 네임스페이스/액션과 파라미터 스키마를 알려줍니다.
- **프롬프트 버전 관리:** `prompts/` 에 실제 사용한 프롬프트를 저장해두면 재현·개선이 쉽습니다.

---

## 참고 링크

- Monolith 플러그인 저장소: <https://github.com/tumourlove/monolith>
- Monolith 위키(설치·설정·툴 레퍼런스): <https://github.com/tumourlove/monolith/wiki>
- Model Context Protocol(MCP): <https://modelcontextprotocol.io>
- Claude Code: <https://claude.com/claude-code>

---

## 라이선스

- **이 레포지토리(가이드/샘플):** 추후 정의 예정.
- **Monolith 플러그인:** MIT License (저작권은 원 저장소 <https://github.com/tumourlove/monolith> 참고).
- AI로 생성한 이미지 에셋의 사용 권리는 각 도구(ChatGPT 등)의 이용 약관을 확인하세요.
