# 드롭다운 선택 도우미 · Dropdown Search Helper

[한국어](#한국어) · [English](#english)

현재 버전 / Version: **1.0**

---

## 한국어

항목이 많은 `<select>` 드롭다운에 **검색란**을 붙여 주는 크롬 확장 프로그램입니다.
사이트마다 대한민국이 "한국", "대한민국", "Korea", "South Korea", "Korea, Republic of"처럼 제각각이어도 한 번에 찾을 수 있습니다.

<p align="center">
  <img src="images/ko.png" width="720" alt="드롭다운 선택 도우미 사용 화면">
</p>

### 사용법

**Shift+클릭** — 항목이 많은 선택칸(국가 목록은 8개 이상, 그 외는 15개 이상)을 Shift를 누른 채 클릭하면 검색란이 열립니다.
그냥 클릭하면 사이트 기본 드롭다운이 그대로 열립니다. (설정에서 *그냥 클릭해도 열기*를 켜면 일반 클릭으로도 열 수 있습니다.)

1. 선택칸을 **Shift+클릭**
2. 검색어 입력
3. `↑` `↓` 로 이동, `Enter` 로 선택, `Esc` 로 닫기 (마우스로 항목을 눌러도 됩니다)

키보드 단축키는 없습니다.

### 검색 방법

| 입력 | 예시 |
| --- | --- |
| 한글 이름 / 일부만 입력 | `한국`, `대한민국`, `대한` |
| 초성 | `ㄷㅎㅁㄱ`, `ㅎㄱ` |
| 영어 이름 (대소문자·띄어쓰기 무관) | `Korea`, `South Korea`, `Korea, Republic of`, `Korea (South)` |
| 국가 코드 / 전화 국가번호 | `KR`, `+82`, `82` |
| 숫자·일반 텍스트 | 연도, 시·도, 직업 등 항목이 많은 모든 선택칸 |

국가 목록은 사이트가 어떤 표기를 쓰든(`Korea, Republic of`, `대한민국 +82`, 국기 이모지 등) 같은 나라로 인식해 한글·영어·코드로 찾을 수 있게 합니다.

### 지원하는 선택칸

- 일반 `<select>` 와 `<optgroup>` (React 등으로 제어되는 선택칸 포함 — 선택 시 `input`/`change` 이벤트가 정상적으로 발생합니다)
- 모달(`<dialog>`) 안의 선택칸
- 직접 그린 드롭다운(`role="listbox"` / `role="option"`, react-select 계열): 목록 옆에 검색란을 띄우고 맞지 않는 항목을 숨깁니다

항목이 적은 선택칸(국가 목록 8개 미만, 그 외 15개 미만)은 동작하지 않고 기본 드롭다운이 그대로 열립니다. 사이트마다 구현이 달라 일부 드롭다운은 잘 동작하지 않을 수 있습니다.

### 설정

도구 모음의 확장 프로그램 아이콘을 누르면 설정창이 열립니다.

- **켜기 / 끄기** — 끄면 Shift+클릭을 포함해 어떤 방식으로도 열리지 않으며, 이미 열린 페이지에도 바로 적용됩니다.
- **그냥 클릭해도 열기** — 켜면 Shift 없이 클릭해도 검색란이 열립니다. (기본값: 꺼짐)

설정은 `chrome.storage.sync` 에 저장됩니다.

### 설치

Chrome 웹 스토어에는 올라가 있지 않으며, 압축해제된 확장 프로그램으로 설치합니다.

1. 이 저장소를 내려받습니다. (`Code → Download ZIP` 후 압축 해제, 또는 `git clone`)
2. 크롬에서 `chrome://extensions` 를 엽니다.
3. 오른쪽 위 **개발자 모드**를 켭니다.
4. **압축해제된 확장 프로그램을 로드합니다**를 누르고 [`extension-ko`](extension-ko) 폴더를 선택합니다.

영어 화면을 쓰려면 [`extension-en`](extension-en) 폴더를 선택하세요. 두 버전은 화면 문구만 다르므로 **하나만** 켜 두세요.

업데이트할 때는 새 파일로 덮어쓴 뒤 `chrome://extensions` 에서 새로고침하고, 이미 열려 있는 페이지도 새로고침합니다.

### 개인정보

- 방문 기록이나 입력값을 수집하거나 외부로 보내지 않습니다.
- 권한은 `storage`(설정 저장)와 `activeTab` 뿐이며, 모든 사이트에서 선택칸 감지를 위해 콘텐츠 스크립트가 실행됩니다.
- 검색란의 글꼴로 [Pretendard](https://github.com/orioncactus/pretendard)를 쓰며, 검색란을 처음 열 때 jsDelivr CDN에서 글꼴 CSS를 불러옵니다. 로드되지 않으면 시스템 글꼴로 표시됩니다. 오프라인에서도 쓰려면 `PretendardVariable.woff2` 를 `fonts/` 폴더에 넣을 수 있습니다. ([안내](extension-ko/fonts/README.txt))

---

## English

A Chrome extension that adds a **search box** to long `<select>` dropdowns.
Country names differ from site to site ("United States", "USA", "United States of America", "U.S."…) — now you can just type and find them.

<p align="center">
  <img src="images/en.png" width="720" alt="Dropdown Search Helper in action">
</p>

### Usage

**Shift+click** — hold Shift and click a long dropdown (8+ options for country lists, 15+ for anything else) to open the search box.
A plain click opens the site's normal dropdown as usual. (Turn on *Open on plain click too* in the settings to open it with a normal click.)

1. **Shift+click** the dropdown
2. Type to search
3. `↑` `↓` to move, `Enter` to select, `Esc` to close (clicking an item works too)

There are no keyboard shortcuts.

### What you can search

| Input | Examples |
| --- | --- |
| English names (case and spacing don't matter, partial input works) | `United States`, `USA`, `America`, `united st` |
| Other names and spellings of the same country | `United States of America`, `U.S.` |
| Country codes / dial codes | `US`, `+1`, `1` |
| Numbers and plain text | years, states, job titles — any long dropdown |

Country lists are recognised whichever format a site uses (`United States of America`, `United States +1`, flag emoji…), so the same country can be found by any of its names or codes.

### Supported dropdowns

- Native `<select>` and `<optgroup>`, including React-controlled selects (`input` / `change` events are dispatched correctly)
- Dropdowns inside modal `<dialog>` elements
- Custom dropdowns (`role="listbox"` / `role="option"`, react-select style): a search bar appears next to the list and hides non-matching options

Short dropdowns (under 8 options for country lists, under 15 for anything else) are left alone and open normally. Implementations vary widely, so some custom dropdowns may not work.

### Settings

Click the extension icon in the toolbar.

- **On / Off** — when Off, nothing opens, not even with Shift+click. It takes effect immediately in pages that are already open.
- **Open on plain click too** — opens the search box without Shift. (Default: off)

Settings are stored with `chrome.storage.sync`.

### Installation

The extension is not on the Chrome Web Store; install it as an unpacked extension.

1. Download this repository (`Code → Download ZIP` and unzip, or `git clone`).
2. Open `chrome://extensions` in Chrome.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the [`extension-en`](extension-en) folder.

For the Korean UI, select [`extension-ko`](extension-ko) instead. The two differ only in UI text, so enable **only one**.

To update, overwrite the files, click reload on `chrome://extensions`, and refresh any pages that are already open.

### Privacy

- It does not collect or transmit your browsing history or input.
- Permissions are `storage` (saving settings) and `activeTab`. A content script runs on all sites to detect dropdowns.
- The search box uses the [Pretendard](https://github.com/orioncactus/pretendard) font. The first time the search box opens, the font CSS is loaded from the jsDelivr CDN; if it can't be loaded, the system font is used. For offline use, put `PretendardVariable.woff2` in the `fonts/` folder ([instructions](extension-en/fonts/README.txt)).

---

## 폴더 구성 / Layout

```
extension-ko/   한국어 화면 / Korean UI (Manifest V3)
extension-en/   English UI (Manifest V3)
images/         README 이미지 / README images
```

각 확장 프로그램 폴더에는 `manifest.json`, `content.js`, `popup.html`, `popup.js`, `icons/`, `fonts/` 가 있습니다.
Each extension folder contains `manifest.json`, `content.js`, `popup.html`, `popup.js`, `icons/` and `fonts/`.
