<!--
  CHARMINGPARK README SYSTEM
  Reusable layout: Identity → Navigation → Overview → Design → Usage → Status → Credits
  All visual elements use GitHub-compatible Markdown, HTML and trusted Shields.io badges.
-->

<div align="center">

  <img src="https://raw.githubusercontent.com/charmingpark/dracula-second/main/icon.png" alt="Dracula Second — vampire princess mascot" width="128" height="128" />

  <h1>Dracula Second</h1>

  <p><strong>A little darker. A little softer. A lot more pink.</strong></p>
  <p>A pastel-inspired VS Code theme project for a softer, more expressive coding experience.</p>

  <a href="https://github.com/charmingpark/dracula-second"><img alt="GitHub repository" src="https://img.shields.io/badge/GitHub-Source%20code-282A36?style=for-the-badge&amp;logo=github&amp;logoColor=F8F8F2" /></a>
  <a href="https://marketplace.visualstudio.com/search?term=Dracula%20Second&amp;target=VSCode"><img alt="Search VS Code Marketplace" src="https://img.shields.io/badge/VS%20Code-Find%20theme-FF79C6?style=for-the-badge&amp;logoColor=282A36" /></a>
  <a href="https://github.com/charmingpark/dracula-second/issues"><img alt="Report an issue" src="https://img.shields.io/badge/Feedback-Welcome-BD93F9?style=for-the-badge&amp;logo=github&amp;logoColor=282A36" /></a>

  <br />

  <img alt="Theme" src="https://img.shields.io/badge/Theme-Dark-282A36?style=flat-square" />
  <img alt="Palette" src="https://img.shields.io/badge/Palette-Pastel-FF79C6?style=flat-square" />
  <img alt="Status" src="https://img.shields.io/badge/Status-Early%20development-8BE9FD?style=flat-square&amp;logoColor=282A36" />
  <img alt="VS Code requirement" src="https://img.shields.io/badge/VS%20Code-%5E1.150.0-BD93F9?style=flat-square" />

  <br /><br />

  <a href="#about">About</a>&nbsp; · &nbsp;
  <a href="#design">Design</a>&nbsp; · &nbsp;
  <a href="#installation">Install</a>&nbsp; · &nbsp;
  <a href="#project-status">Status</a>&nbsp; · &nbsp;
  <a href="#credits">Credits</a>

</div>

---

## About

**Coding is serious. Your editor doesn't have to look serious.**

Dracula Second is an independently developed VS Code theme project inspired by the bold contrast of [Dracula](https://draculatheme.com/), with a softer pastel direction and its own playful vampire-princess identity.

The idea is straightforward: preserve readable syntax contrast, keep the pink accents that make Dracula expressive, and reduce distracting neon colors where they appear repeatedly.

> 코드를 읽는 시간이 길어질수록 에디터의 색감은 중요해집니다. Dracula Second는 선명한 문법 구분을 유지하면서 HTML과 CSS의 반복적인 형광색을 부드러운 색으로 바꾸는 것을 목표로 합니다.

## Design

<div align="center">
  <img alt="Midnight #282A36" src="https://img.shields.io/badge/Midnight-%23282A36-282A36?style=for-the-badge" />
  <img alt="Pink #FF79C6" src="https://img.shields.io/badge/Pink-%23FF79C6-FF79C6?style=for-the-badge" />
  <img alt="Lavender #BD93F9" src="https://img.shields.io/badge/Lavender-%23BD93F9-BD93F9?style=for-the-badge" />
  <img alt="Sky #8BE9FD" src="https://img.shields.io/badge/Sky-%238BE9FD-8BE9FD?style=for-the-badge" />
  <img alt="Peach #FFB86C" src="https://img.shields.io/badge/Peach-%23FFB86C-FFB86C?style=for-the-badge" />
  <img alt="Ivory #F8F8F2" src="https://img.shields.io/badge/Ivory-%23F8F8F2-F8F8F2?style=for-the-badge" />
  <br /><sub>Target identity palette · intended design, not a screenshot of the current build.</sub>
</div>

### Design principles

| Area | Design direction |
| :--- | :--- |
| **HTML** | Pink tags, sky-blue attributes, peach attribute values |
| **CSS** | Lavender selectors, sky-blue properties, softer string colors |
| **JavaScript** | Preserve the original Dracula syntax-color character |
| **Indentation** | Optional 2 px pastel rainbow guides: pink, lavender, sky and peach |
| **Interface** | Deep, dark background with a feminine, playful accent palette |

<details>
<summary><strong>View palette values</strong></summary>

| Color | HEX | Intended role |
| :--- | :--- | :--- |
| Midnight | `#282A36` | Background |
| Pink | `#FF79C6` | Tags and signature accents |
| Lavender | `#BD93F9` | Selectors and accents |
| Sky | `#8BE9FD` | Attributes and properties |
| Peach | `#FFB86C` | Attribute values and strings |
| Ivory | `#F8F8F2` | Main text |

</details>

> [!NOTE]
> The palette and language-specific rules above describe the intended Dracula Second design. The repository's current early build still contains the starter theme colors. The custom rules and optional indentation preset are not bundled in the inspected source version yet.

## Installation

### VS Code Marketplace

1. Open the Extensions view with `Ctrl+Shift+X` (`Cmd+Shift+X` on macOS).
2. Search for **Dracula Second**.
3. Select the matching publisher's extension and install it if available.
4. Open the Command Palette with `Ctrl+Shift+P` or `Cmd+Shift+P`.
5. Run **Preferences: Color Theme** and select **Dracula Second**.

[Search on the Visual Studio Marketplace](https://marketplace.visualstudio.com/search?term=Dracula%20Second&target=VSCode)

### Build from source

Requires Git, Node.js, npm and a compatible VS Code installation. The inspected manifest specifies VS Code `^1.150.0`.

```bash
git clone https://github.com/charmingpark/dracula-second.git
cd dracula-second
npm install -g @vscode/vsce
vsce package
```

Install the generated `.vsix` through **Extensions → More Actions → Install from VSIX**.

For local theme development, open the project in VS Code, press `F5`, and select the theme in the Extension Development Host.

### Optional pastel indentation preset

To try the intended indentation colors before they are bundled, install [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow) separately and merge these settings into your existing user settings JSON:

```json
{
  "indentRainbow.indicatorStyle": "light",
  "indentRainbow.lightIndicatorStyleLineWidth": 2,
  "indentRainbow.colors": [
    "rgba(255, 121, 198, 0.35)",
    "rgba(189, 147, 249, 0.35)",
    "rgba(139, 233, 253, 0.35)",
    "rgba(255, 184, 108, 0.35)"
  ]
}
```

This preset is optional and does not require replacing your other settings.

## Project status

| Status | Milestone |
| :---: | :--- |
| ✅ | VS Code color theme extension scaffold |
| ✅ | Original vampire-princess mascot and project identity |
| ✅ | GitHub source repository |
| ⏳ | Export and integrate the final customized color palette |
| ⏳ | Verify HTML, CSS and JavaScript syntax in a clean profile |
| ⏳ | Package the optional pastel indentation configuration |
| ⏳ | Add genuine screenshots and complete distribution checks |

Development is independent and updates may be occasional. Feature requests and reproducible bug reports are welcome; no update schedule is guaranteed.

## Contributing & feedback

Found something that is difficult to read? Please report it with the language, VS Code version, a code example, and a screenshot if possible.

<a href="https://github.com/charmingpark/dracula-second/issues"><img alt="Open an issue" src="https://img.shields.io/badge/Open%20an%20issue-FF79C6?style=for-the-badge&amp;logo=github&amp;logoColor=282A36" /></a>

## Credits

- **Project & mascot:** CharmingPark (independent project).
- **Color inspiration:** [Dracula Theme](https://github.com/dracula/visual-studio-code) by Zeno Rocha and contributors.
- **Optional indentation extension:** [indent-rainbow](https://github.com/oderwat/vscode-indent-rainbow).

Dracula Second is **unofficial** and is not affiliated with or endorsed by the Dracula Theme project.

### License

The upstream Dracula VS Code theme is distributed under the MIT license. Its original copyright and license notices must be retained when distributing derived upstream code. The repository's own license file has not yet been added in the inspected source; consult the repository for its current license before redistributing or reusing its contents.

---

<div align="center">
  <img src="https://raw.githubusercontent.com/charmingpark/dracula-second/main/icon.png" alt="Dracula Second mascot" width="48" height="48" />
  <p><strong>Code in your own colors.</strong></p>
  <sub>Made with a little mischief by <a href="https://github.com/charmingpark">CharmingPark</a>.</sub>
</div>
