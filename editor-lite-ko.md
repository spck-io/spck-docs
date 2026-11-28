# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

Spck Editor Lite는 [Android](https://play.google.com/store/apps/details?id=io.spck.lite)와 [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286)용 별도 앱입니다. 한 번 구매하면 계정이나 구독 없이 프리미엄 편집 및 Git 도구를 계속 쓸 수 있습니다.

무료 앱의 모든 기능에 더해 다음이 포함됩니다.

- [예측 키보드](#predictive-keyboard): 커서 위치에 맞춰 순위를 매긴 기호를 한 번에 탭
- [커스텀 스니펫](#custom-snippets): 자동 완성에 나타나는 나만의 코드 템플릿
- **명령 팔레트** (⌘ K): 편집기의 모든 동작을 찾아 실행
- [풀 리퀘스트와 커밋 diff](#enhanced-git-integration)
- [네온 테마](#neon-theme)와 애니메이션 플로우 배경 (Lite 전용)
- iOS의 [iPhone Duo 지원](./iphone-duo)

## <a name="comparison"></a>Lite와 전체 앱 비교

| | Lite | 전체 앱 |
| --- | --- | --- |
| 가격 | 일회성 구매 | 무료 또는 월간 플랜 |
| 예측 키보드, 명령 팔레트 | ✓ | 서포터 또는 금 |
| 커스텀 스니펫 | ✓ | 금 |
| 풀 리퀘스트와 커밋 diff | ✓ | 서포터, 금 또는 Node |
| 네온 테마, 플로우 배경 | ✓ | — |
| AI 채팅 | [로컬 에이전트](./cli-acp)만 | 크레딧을 쓰는 클라우드 AI와 로컬 에이전트 |
| Labs(커뮤니티 프로젝트)와 골드 코인 | — | ✓ |
| [원격 프로젝트](#remote-projects) | 무료는 하루 30분, CLI 계정에 플랜이 있으면 무제한 | 무료는 하루 30분, 플랜이 있으면 무제한 |

전체 앱의 플랜은 [플랜과 골드](./plans)를 참고하세요.

## <a name="remote-projects"></a>원격 프로젝트

Lite는 [Spck CLI](./cli-start)를 통해 컴퓨터나 서버의 프로젝트를 편집할 수 있습니다. Lite에는 로그인이 없으므로, 한도는 **CLI가 로그인한** Spck 계정을 따릅니다. 무료 계정은 하루 30분입니다. 무제한 시간과 패스트 레인을 쓰려면 그 계정에 전체 Spck Editor 앱에서 구매한 서포터 또는 금 플랜이 있어야 합니다. [플랜: Lite의 원격 프로젝트](./plans#remote-projects)를 참고하세요.

## <a name="predictive-keyboard"></a>예측 키보드

추가 키보드에서 키를 길게 누르는 대신, 예측 키보드는 커서 위치를 바탕으로 지금 가장 필요할 만한 기호를 보여 줍니다. 실제 코드에서 그 위치에 각 기호가 얼마나 자주 나오는지를 학습한 결과입니다.

지원 언어: JavaScript, TypeScript, Python, HTML, CSS, JSON, Java, C++, Go, Markdown, 일반 텍스트.

Lite에서는 기본으로 켜져 있습니다. 기존 추가 키보드로 돌아가려면 **설정 → 터치 기능 → 예측 키보드**를 끄세요. 화면 키보드를 쓸 때만 나타나며, 물리 키보드에서는 나타나지 않습니다.

## <a name="custom-snippets"></a>커스텀 스니펫

스니펫은 이름을 입력하면 자동 완성에 나타나는 템플릿입니다. 스니펫마다 언어가 정해져 있어서, JavaScript 스니펫은 Python 파일에 나타나지 않습니다.

**추가하는 방법:**

1. **설정 → 편집기 → 커스텀 스니펫**을 엽니다.
2. 언어를 고르고 **+** 버튼을 탭합니다.
3. 입력할 **트리거**와 삽입할 **본문**을 입력합니다.

**자리표시자**를 쓰면 Tab으로 스니펫 안을 이동할 수 있습니다.

| 구문 | 의미 |
| --- | --- |
| `$1`, `$2`, … | 순서대로 이동하는 탭 정지 위치 |
| `${1:text}` | 기본 텍스트가 선택된 탭 정지 위치 |
| `$0` | 마지막에 커서가 놓이는 위치 |

예를 들어 트리거 `forloop`와 다음 본문을 쓰면:

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

스니펫을 파일로 내보내 다른 기기에서 가져올 수 있습니다. React, Vue, Django 등을 위한 기성 팩은 [커스텀 스니펫](./custom-snippets)을 참고하세요.

## <a name="neon-theme"></a>네온 테마와 플로우 배경

네온은 선명한 강조 색을 쓰는 다크 테마로, Lite의 기본 테마입니다. **설정 → 외관 → 테마**에서 바꿀 수 있습니다. 애니메이션 플로우 배경은 **설정 → 외관 → 배경**에서 설정합니다.

## <a name="enhanced-git-integration"></a>풀 리퀘스트와 커밋 diff

Lite에는 로컬 프로젝트용 향상된 Git이 포함됩니다.

- GitHub, GitLab, Bitbucket Cloud, Azure DevOps에서 풀 리퀘스트를 만들고, 검토하고, 병합하고, 닫을 수 있습니다.
- 모든 커밋에서 변경된 파일과 그 diff를 볼 수 있습니다.

Git 제공업체의 토큰은 여전히 필요합니다. 설정 방법은 [Git 지원](./git-support#git-credentials)을 참고하세요. Lite에서 **AI로 생성** 초안은 Spck CLI를 통한 [로컬 에이전트](./cli-acp)를 사용합니다.

## <a name="iphone-duo"></a>iPhone Duo

iPhone Duo에서 Lite는 접기, 회전, 키보드에 맞춰 화면을 조정하고 액션 바를 추가합니다. [iPhone Duo 지원](./iphone-duo)을 참고하세요.
