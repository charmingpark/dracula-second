<!--
  CHARMINGPARK README SYSTEM
  구성 순서: 소개 → 메뉴 → 개요 → 디자인 → 설치 → 가이드 → 진행 현황 → 크레딧
  GitHub 호환 Markdown, HTML 및 Shields.io 배지만 사용합니다.
-->

<div align="center">

  <img src="https://raw.githubusercontent.com/charmingpark/dracula-second/main/icon.png" alt="Dracula Second — 뱀파이어 프린세스 마스코트" width="128" height="128" />

  <h1>Dracula Second</h1>

  <p><strong>조금 더 어둡게, 조금 더 부드럽게. 핑크는 조금 더 넉넉하게.</strong></p>
  <p>또렷한 문법 색감에 3px 파스텔 레인보우 들여쓰기 가이드를 더한 VS Code 테마입니다.</p>

  <a href="https://github.com/charmingpark/dracula-second"><img alt="GitHub repository" src="https://img.shields.io/badge/GitHub-Source%20code-282A36?style=for-the-badge&amp;logo=github&amp;logoColor=F8F8F2" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=charmingpark.dracula-second"><img alt="Get Dracula Second on VS Code Marketplace" src="https://img.shields.io/badge/VS%20Code-Install-FF79C6?style=for-the-badge&amp;logoColor=282A36" /></a>
  <a href="https://github.com/charmingpark/dracula-second/issues"><img alt="Report an issue" src="https://img.shields.io/badge/Feedback-Welcome-BD93F9?style=for-the-badge&amp;logo=github&amp;logoColor=282A36" /></a>

  <br />

  <img alt="Theme" src="https://img.shields.io/badge/Theme-Dark-282A36?style=flat-square" />
  <img alt="Palette" src="https://img.shields.io/badge/Palette-Pastel-FF79C6?style=flat-square" />
  <img alt="Version 0.0.4" src="https://img.shields.io/badge/Version-0.0.4-8BE9FD?style=flat-square&amp;logoColor=282A36" />
  <img alt="VS Code requirement" src="https://img.shields.io/badge/VS%20Code-%5E1.150.0-BD93F9?style=flat-square" />

  <br /><br />

  <a href="#소개">소개</a>&nbsp; · &nbsp;
  <a href="#디자인">디자인</a>&nbsp; · &nbsp;
  <a href="#설치">설치</a>&nbsp; · &nbsp;
  <a href="#레인보우-가이드">레인보우 가이드</a>&nbsp; · &nbsp;
  <a href="#진행-현황">진행 현황</a>&nbsp; · &nbsp;
  <a href="#크레딧">크레딧</a>

</div>

---

## 소개

**코드는 진지하게 짜더라도, 에디터까지 무거울 필요는 없잖아요.**

Dracula Second는 Dracula 특유의 또렷한 대비를 바탕으로, 조금 더 부드러운 파스텔 톤과 장난기 있는 뱀파이어 프린세스 콘셉트를 입힌 개인 VS Code 테마입니다.

방향은 단순합니다. 문법 구분은 선명하게 살리고, Dracula만의 개성인 핑크 포인트는 그대로 두되, 코드를 오래 볼수록 눈이 피로해지는 반복적인 형광색만 살짝 눌러 주었어요.

Dracula theme 을 애정하지만, HTML과 CSS에서 자꾸 눈에 걸리는 강한 형광색은 설치 할 때 마다 마음에 안들어서 다시 만들었습니다.

## 디자인

<div align="center">

  <img alt="Midnight #282A36" src="https://img.shields.io/badge/Midnight-%23282A36-282A36?style=for-the-badge" />
  <img alt="Pink #FF79C6" src="https://img.shields.io/badge/Pink-%23FF79C6-FF79C6?style=for-the-badge" />
  <img alt="Lavender #BD93F9" src="https://img.shields.io/badge/Lavender-%23BD93F9-BD93F9?style=for-the-badge" />
  <img alt="Sky #8BE9FD" src="https://img.shields.io/badge/Sky-%238BE9FD-8BE9FD?style=for-the-badge" />
  <img alt="Peach #FFB86C" src="https://img.shields.io/badge/Peach-%23FFB86C-FFB86C?style=for-the-badge" />
  <img alt="Ivory #F8F8F2" src="https://img.shields.io/badge/Ivory-%23F8F8F2-F8F8F2?style=for-the-badge" />

  <br />
  <sub>Dracula Second 컬러 팔레트 · 실제 에디터 캡처가 아닌 색상 견본입니다.</sub>

</div>

### 디자인 기준

| 영역 | 배색 방향 |
| :--- | :--- |
| **HTML** | 태그는 핑크, 속성은 스카이 블루, 속성값은 피치 톤으로 구분합니다. |
| **CSS** | 선택자는 라벤더, 속성은 스카이 블루, 문자열은 눈이 덜 피로한 톤으로 맞췄습니다. |
| **JavaScript** | 기존 Dracula 테마가 가진 문법 배색의 느낌을 그대로 살렸습니다. |
| **들여쓰기** | indent-rainbow 확장을 연결해 3px 파스텔 가이드(핑크·라벤더·스카이·피치)를 입힙니다. |
| **전체 화면** | 짙고 어두운 배경 위에 화사하면서도 장난기 있는 포인트 색상을 얹었습니다. |

<details>
<summary><strong>컬러 코드 한눈에 보기</strong></summary>

| 색상 | HEX | 주로 쓰는 곳 |
| :--- | :--- | :--- |
| Midnight | `#282A36` | 배경 |
| Pink | `#FF79C6` | 태그 및 대표 포인트 |
| Lavender | `#BD93F9` | 선택자 및 보조 포인트 |
| Sky | `#8BE9FD` | 속성 및 프로퍼티 |
| Peach | `#FFB86C` | 속성값 및 문자열 |
| Ivory | `#F8F8F2` | 기본 텍스트 |

</details>

HTML과 CSS에 맞춘 색 규칙은 테마 JSON 안에 바로 들어 있고, JavaScript는 기존 Dracula 계열 배색을 그대로 둡니다. 대신 알록달록한 들여쓰기 선까지 테마 혼자 다 처리하진 못합니다.
이 부분은 별도로 관리되는 indent-rainbow 확장을 함께 연결해서 써주세요.

## 설치

### VS Code 마켓플레이스에서 설치하기

1. `Ctrl+Shift+X`(macOS는 `Cmd+Shift+X`)를 눌러 확장(Extensions) 탭을 엽니다.
2. 검색창에 **Dracula Second**를 입력합니다.
3. 제작자가 **charmingpark**인 Dracula Second를 찾아 설치를 누릅니다.
4. `Ctrl+Shift+P`(macOS는 `Cmd+Shift+P`)로 명령 팔레트를 엽니다.
5. **Preferences: Color Theme**를 실행해 **Dracula Second**를 골라 주면 적용 끝입니다.

[Visual Studio Marketplace에서 Dracula Second 바로 열기](https://marketplace.visualstudio.com/items?itemName=charmingpark.dracula-second)

터미널에서 한 번에 설치하고 싶다면 아래 명령어를 입력해 보세요.

```bash
code --install-extension charmingpark.dracula-second
```

### 소스 코드로 직접 빌드하기

직접 패키징해서 써 보고 싶다면 Git, Node.js, npm, 그리고 호환되는 버전의 VS Code가 준비되어 있어야 합니다. 현재 설정 파일(`package.json`) 기준 요구 버전은 VS Code `^1.150.0`입니다.

```bash
git clone https://github.com/charmingpark/dracula-second.git
cd dracula-second
npm install -g @vscode/vsce
vsce package
```

빌드가 끝나고 `.vsix` 파일이 만들어지면 **Extensions → More Actions(…) → Install from VSIX** 메뉴에서 불러와 설치하면 됩니다.

로컬에서 테마 색을 직접 수정해 보실 때는 VS Code로 프로젝트를 연 뒤 `F5`를 누르세요. 새로 뜨는 Extension Development Host 창에서 테마를 선택하면 바로 확인해 볼 수 있습니다.

## 레인보우 가이드

<div align="center">

  <img alt="Width 3px" src="https://img.shields.io/badge/Width-3px-FF79C6?style=for-the-badge" />
  <img alt="Opacity 35 percent" src="https://img.shields.io/badge/Opacity-35%25-BD93F9?style=for-the-badge" />
  <a href="https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow"><img alt="Get indent-rainbow" src="https://img.shields.io/badge/Companion-indent--rainbow-8BE9FD?style=for-the-badge" /></a>

</div>

Dracula Second는 자체 색상 테마에 별도 확장인 [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)를 조합해서 완성되는 구성입니다.

v0.0.4부터는 indent-rainbow를 함께 설치하는 의존성으로 묶어 두고, 파스텔 가이드 기본값도 미리 넣어 두었어요. 그래서 설치할 때 VS Code가 관련 확장을 같이 설치할지 물어볼 수 있습니다. 다만 지금 쓰고 계신 프로필이나 기존 사용자 설정에 따라 기본값이 바로 덮이지 않을 때도 있거든요. 그럴 땐 아래 프리셋을 직접 한 번 넣어 주시면 됩니다.

### 시그니처 3px 프리셋 직접 적용하기

1. VS Code 확장 탭에서 **oderwat**의 indent-rainbow가 현재 프로필에 설치되고 활성화되어 있는지 확인합니다.
2. 명령 팔레트를 열고 **Preferences: Open User Settings (JSON)**를 실행합니다.
3. 아래 항목을 기존 설정 파일에 합쳐서 넣어 주세요. 기존에 쓰던 다른 설정까지 덮어쓰지 않도록 주의하시면 됩니다.
4. 저장했는데도 선이 바뀌지 않는다면 명령 팔레트에서 **Developer: Reload Window**를 한 번 실행해 보세요.

```json
{
  "editor.guides.indentation": false,
  "indentRainbow.indicatorStyle": "light",
  "indentRainbow.lightIndicatorStyleLineWidth": 3,
  "indentRainbow.colors": [
    "rgba(255, 121, 198, 0.35)",
    "rgba(189, 147, 249, 0.35)",
    "rgba(139, 233, 253, 0.35)",
    "rgba(255, 184, 108, 0.35)"
  ]
}
```

| 가이드 색상 | HEX | 투명도 |
| :--- | :--- | :---: |
| Pink | `#FF79C6` | 35% |
| Lavender | `#BD93F9` | 35% |
| Sky | `#8BE9FD` | 35% |
| Peach | `#FFB86C` | 35% |

> [!TIP]
> 선 굵기를 더 얇거나 굵게 바꾸고 싶다면 `indentRainbow.lightIndicatorStyleLineWidth` 숫자만 조절하시면 됩니다. Dracula Second 기본값은 3px예요. VS Code 기본 들여쓰기 선(`editor.guides.indentation`)을 꺼 두는 이유는 단순합니다. 켜 두면 두 줄이 겹쳐 보여서 화면이 지저분해지거든요.

<details>
<summary><strong>가이드가 안 보이거나 색이 다르게 나올 때 확인해 볼 것</strong></summary>

- indent-rainbow가 다른 프로필에만 깔려 있고 지금 쓰는 프로필에서는 꺼져 있지 않은지 확인해 보세요.
- 확장 탭 검색창에 `@id:oderwat.indent-rainbow`를 치면 정확한 확장을 바로 찾을 수 있습니다.
- 아직 설치되어 있지 않다면 터미널에서 `code --install-extension oderwat.indent-rainbow`를 실행해 주세요.
- 기존 사용자 설정이나 워크스페이스 설정이 테마 기본값보다 우선 적용될 수 있습니다. 이 경우 위 JSON 프리셋을 직접 넣어 주셔야 합니다.
- 에디터에 설정된 들여쓰기 칸 수(스페이스 2칸 또는 4칸)가 실제 파일과 맞는지 한번 확인해 보세요.
- 설정을 고친 뒤에는 VS Code 창을 새로고침(Reload)해 주셔야 깔끔하게 반영됩니다.

</details>

## 진행 현황

| 상태 | 작업 항목 |
| :---: | :--- |
| ✅ | VS Code 컬러 테마 확장 기본 구조 구성 |
| ✅ | 오리지널 뱀파이어 공주 마스코트와 프로젝트 아이덴티티 제작 |
| ✅ | GitHub 소스 저장소 공개 |
| ✅ | 커스텀 Dracula 파스텔 팔레트 반영 |
| ⏳ | 초기 프로필 환경에서 HTML·CSS·JavaScript 문법 배색 점검 |
| ✅ | indent-rainbow 의존성 등록 및 3px 파스텔 프리셋 정리 |
| ⏳ | 초기 프로필 환경에서 프리셋 자동 적용 여부 확인 |
| ⏳ | 실제 사용 스크린샷 추가 및 배포 최종 점검 |

혼자 천천히 만들어 가는 개인 프로젝트라 업데이트 주기가 일정하지 않을 수 있습니다. 기능 제안이나 재현 가능한 버그 제보는 언제든 반갑지만, 반영 일정까지 미리 약속드리기는 어렵다는 점만 참고해 주세요.

## 피드백 및 제보

직접 써 보시다가 글자가 잘 안 읽히거나 어색한 색 조합을 발견하셨나요? 사용 중인 언어, VS Code 버전, 해당 코드 예시와 함께 스크린샷을 남겨 주시면 확인하고 고치는 데 큰 도움이 됩니다.

<a href="https://github.com/charmingpark/dracula-second/issues"><img alt="Open an issue" src="https://img.shields.io/badge/Open%20an%20issue-FF79C6?style=for-the-badge&amp;logo=github&amp;logoColor=282A36" /></a>

## 크레딧

- **기획·제작 및 마스코트:** [CharmingPark](https://github.com/charmingpark) (개인 독립 프로젝트)
- **색상 영감:** Zeno Rocha와 기여자들이 만든 [Dracula Theme](https://github.com/dracula/visual-studio-code)
- **들여쓰기 가이드 확장:** [indent-rainbow](https://github.com/oderwat/vscode-indent-rainbow)

Dracula Second는 비공식 개인 프로젝트이며, 공식 Dracula Theme 팀과는 별개로 운영됩니다.

### 라이선스

기반이 된 원본 Dracula VS Code 테마는 MIT 라이선스로 배포됩니다. 원본 테마 코드를 파생해 배포할 때는 기존 저작권 및 라이선스 고지를 그대로 남겨 두어야 합니다. Dracula Second 자체의 라이선스 파일은 아직 저장소에 올라가 있지 않으니, 내용을 재배포하거나 재사용하시기 전에 저장소의 최신 라이선스 상태를 먼저 확인해 주세요.

---

<div align="center">

  <img src="https://raw.githubusercontent.com/charmingpark/dracula-second/main/icon.png" alt="Dracula Second 마스코트" width="48" height="48" />

  <p><strong>내 취향에 맞는 색으로 코딩해 보세요.</strong></p>
  <sub>장난기 한 스푼 얹어 만든 테마 · <a href="https://github.com/charmingpark">CharmingPark</a></sub>

</div>
