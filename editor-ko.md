# <a name="getting-started"></a>시작하기

<a name="getting-started-overview"></a>

Spck Editor는 휴대폰과 태블릿을 위해 만든 코드 편집기로, Git, 프로젝트 미리보기, AI가 기본으로 들어 있습니다.

## <a name="versions"></a>앱 받기

| 앱 | 플랫폼 | 설명 |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [브라우저](https://spck.io/editor) | 무료이며, 서포터와 금 구독을 선택해 이용할 수 있음 |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | 프리미엄 편집 및 Git 도구를 잠금 해제하는 일회성 구매 |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Node.js와 npm이 들어 있는 터미널 추가 |

편집기를 내 웹사이트에 넣으려면 [편집기 임베드](./editor-embed)를 참고하세요. 플랜을 비교하고 골드와 AI 크레딧에 대해 알아보려면 [플랜과 골드](./plans)를 참고하세요.

## <a name="getting-started-terminology"></a>이 문서에서 쓰는 용어

| 용어 | 의미 |
| --- | --- |
| 추가 키보드 | 휴대폰 키보드 위에 표시되는 코딩 기호 줄. 키를 길게 누르면 더 많은 기호가 나옵니다. |
| 터치 키보드 | 화살표 키, Tab 등 편집용 키가 있는 줄. |
| 터치 액션 바 | 선택한 텍스트 위에 나타나는 복사 / 잘라내기 / 붙여넣기 바. |
| 터치 커서 | 커서와 선택 영역을 옮기는 화면 위의 핸들. |
| ⌘ / ⌥ 키 | 터치 키보드의 Ctrl(Mac에서는 Command)과 Alt(Mac에서는 Option). **설정 → 터치 기능**에서 켭니다. |
| 파일 메뉴 | 사이드 메뉴의 **파일** 탭. |
| 태블릿 모드 | 큰 화면을 위한 데스크톱 스타일 레이아웃. **설정 → 터치 기능**에 있습니다. |

## <a name="keyboard-shortcuts"></a>키보드 단축키

<a name="keyboard-shortcuts-overview"></a>

물리 키보드나 터치 키보드의 ⌘·⌥ 키로 사용할 수 있습니다. 전체 목록은 **설정 → 편집기 → 키보드 단축키**에서 확인하세요.

### <a name="keyboard-shortcuts-editor"></a>편집

| 단축키 | 동작 |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | 실행 취소 / 다시 실행 |
| ⌘ D | 줄 복제 |
| ⌘ / | 줄 주석 처리 또는 해제 |
| ⌥ F | 코드 서식 지정 |
| ⌘ F | 찾기 |
| ⌘ G / ⌘ ⇧ G | 다음 / 이전 찾기 (선택한 텍스트 사용) |
| ⌘ L | 줄로 이동 |

### <a name="keyboard-shortcuts-quick-actions"></a>앱

| 단축키 | 동작 |
| --- | --- |
| ⌘ O | 최근 파일 |
| ⌘ M | 메뉴 표시 또는 숨기기 |
| ⌘ ⇧ C | Git 커밋 |
| ⌘ ⇧ P | 프로젝트 미리보기 실행 |
| ⌘ ⌥ P | 프로젝트 미리보기 표시 또는 숨기기 |
| ⌘ P | 현재 파일 미리보기 (Markdown, SVG) |
| ⌘ ⇧ B | 브라우저 미리보기 열기 (원격 프로젝트) |
| ⌘ K | 명령 팔레트 (서포터, 금 또는 Lite) |

<a name="screen-reader-support"></a>키보드만 쓰거나 스크린 리더를 사용한다면 [스크린 리더 지원](./screen-reader-support)을 참고하세요.

## <a name="touch-settings"></a>터치 설정

모두 **설정 → 터치 기능**에 있습니다.

| 설정 | 기능 |
| --- | --- |
| <a name="touch-settings-extra"></a>추가 키보드 | 키보드 위에 코딩 기호를 표시합니다. |
| <a name="touch-settings-predictive"></a>예측 키보드 | 추가 키보드 대신, 다음에 입력할 가능성이 높은 순서로 기호를 보여 주어 한 번에 탭할 수 있습니다. Lite에서는 기본으로 켜져 있습니다. 서포터, 금 또는 Lite가 필요합니다. [자세히](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>터치 키보드 | 화살표 키, Tab 등. 키를 사용자 지정할 수 있습니다. |
| ⌘ 키 표시 / ⌥ 키 표시 | 단축키와 다중 커서를 위해 터치 키보드에 Ctrl과 Alt를 추가합니다. |
| <a name="touch-settings-action-bar"></a>터치 액션 바 | 텍스트를 선택하면 나타나는 복사 / 잘라내기 / 붙여넣기 바. |
| <a name="touch-settings-cursors"></a>터치 커서 | 선택 핸들. 마우스나 트랙패드를 쓸 때만 끄세요. |
| 태블릿 모드 | 큰 화면을 위한 데스크톱 스타일 레이아웃. |

## <a name="file-navigation"></a>파일 간 이동

<a name="file-navigation-overview"></a>

- **파일 메뉴:** 프로젝트를 탐색합니다. 위치 아이콘을 탭하면 열려 있는 파일로 이동합니다.
- **브레드크럼:** 현재 파일의 폴더부터 탐색합니다.
- **최근 파일 (⌘ O):** 이름으로 파일을 검색합니다.
- **검색** 및 **소스 제어** 메뉴: 검색 결과나 Git 변경 사항에서 파일을 엽니다.

### <a name="file-navigation-tabs"></a>파일 탭

새로 연 파일의 탭은 편집하기 전까지 임시 탭입니다(**설정 → 외관 → 파일 탭 모드**: *편집 시 고정*). 모든 탭을 유지하려면 *항상 고정*을 선택하세요. 탭은 이름, 확장자, 경로순으로 정렬할 수 있습니다. 탭을 숨기려면 **설정 → 외관 → 파일 탭 표시**를 끄세요.

## <a name="advanced-editing"></a>편집 팁

- **단어 선택:** 단어를 두 번 탭합니다.
- `()`, `[]`, `{}`, `''`, `""`로 **선택 영역 감싸기**: 텍스트를 선택한 다음 여는 문자를 입력합니다.
- **블록 들여쓰기:** 블록을 선택하고 Tab을 누릅니다.
- <a name="multiple-cursors"></a>**다중 커서:** ⌥ 키를 켜고 ⌥와 ⌘를 누른 채, 커서를 둘 위치를 하나씩 탭합니다. 또는 명령 팔레트에서 **Add Cursor Above** / **Add Cursor Below**를 사용하세요.

## <a name="zen-mode"></a>젠 모드: 작은 화면에서 공간 넓히기

코드에 공간을 더 주려면 다음을 끄세요.

1. **설정 → 편집기 → 줄 번호**
2. **설정 → 외관 → 파일 탭 표시** (대신 ⌘ O로 파일 전환)
3. **설정 → 터치 기능 → 터치 액션 바** (대신 추가 키보드나 ⌘ C / ⌘ V 사용)

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

[토큰](./git-support#git-credentials), [풀 리퀘스트](./git-support#pull-request-management), [병합 충돌](./git-support#merge-conflict-resolution), [제한 사항](./git-support#git-limitations)은 [Git 지원](./git-support)을 참고하세요.
