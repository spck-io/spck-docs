# <a name="git-support"></a>Git 지원

Spck에는 Git이 내장되어 있어 Android, iOS, 브라우저의 로컬 프로젝트와 [Spck CLI](./cli-start)를 통한 원격 프로젝트에서 쓸 수 있습니다.

| 기능 | 무료 | 향상된 Git |
| --- | :---: | :---: |
| 클론, 커밋, 푸시, 풀, 브랜치, 기록 | ✓ | ✓ |
| [병합 충돌 해결](#merge-conflict-resolution) | ✓ | ✓ |
| [풀 리퀘스트](#pull-request-management): 만들기, 검토, 병합, 닫기 | — | ✓ |
| [커밋 diff](#enhanced-git-integration): 모든 커밋에서 변경된 파일 | — | ✓ |

<a name="enhanced-git-integration"></a>**향상된 Git**은 Lite와 서포터, 금, Node 구독에 포함됩니다. [플랜](./plans#feature-access)을 참고하세요.

## <a name="git-credentials"></a>제공업체 토큰 추가

푸시하고 풀 리퀘스트를 쓰려면 개인 액세스 토큰이 필요합니다. 아래 링크에서 토큰을 만든 다음 **Git 메뉴 → Git 자격 증명**에 붙여 넣으세요.

| 제공업체 | 토큰 만들기 | 부여할 권한 |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">토큰 만들기</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">가이드</a> | 저장소를 선택하세요. 링크에 **Contents**와 **Pull requests**(읽기 및 쓰기), **Metadata**(읽기)가 미리 선택되어 있습니다. |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">토큰 만들기</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">가이드</a> | 링크에 `api`가 미리 선택되어 있습니다. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">토큰 만들기</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">가이드</a> | **Create API token with scopes → Bitbucket**을 고른 다음 `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket`, `write:pullrequest:bitbucket`을 선택하세요. 로그인에는 Atlassian 이메일을 사용합니다. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">가이드</a> | **User settings → Personal access tokens → New Token**에서 조직을 고르고 **Code (Read & write)** 권한을 선택하세요. |

## <a name="pull-request-management"></a>풀 리퀘스트

GitHub.com, GitLab.com(머지 리퀘스트), Bitbucket Cloud, Azure DevOps에서 작동합니다. [향상된 Git](#enhanced-git-integration)이 필요합니다.

**만드는 방법:**

1. 브랜치에서 작업을 커밋하고, 대상 브랜치를 가져옵니다(fetch).
2. **Git 메뉴 → 풀 리퀘스트 만들기**를 열고 원격 저장소, 자격 증명, 대상 브랜치를 선택합니다. 브랜치를 아직 푸시하지 않았다면 **푸시**를 탭합니다.
3. 제목과 설명을 쓰거나, **AI로 생성**을 탭해 커밋 내용으로 초안을 만듭니다.
4. **풀 리퀘스트 만들기**를 탭합니다.

**검토하고 병합하는 방법:**

1. **브랜치 메뉴 → 풀 리퀘스트**를 열고 원격 저장소와 자격 증명을 선택합니다.
2. 요청을 선택하면 세부 정보가 표시됩니다. 변경된 파일을 탭하면 diff를 볼 수 있습니다.
3. **병합** 또는 **닫기**를 탭합니다. 필수 리뷰, 검사, 브랜치 보호 같은 제공업체의 규칙은 그대로 적용됩니다. 초안과 충돌이 있는 요청은 여기서 병합할 수 없습니다.

다시 불러오려면 **새로 고침**을 탭하세요. 리뷰와 검사는 링크를 따라 제공업체에서 확인하세요.

권한 문제로 실패하면 토큰을 업데이트한 뒤([위](#git-credentials) 참고) 다시 시도하세요. 작성 중인 초안은 유지됩니다.

> **AI로 생성**은 [AI 크레딧](./plans#ai)을 사용하며, 크레딧이 없으면 골드를 사용합니다. Lite에서는 [로컬 에이전트](./cli-acp)를 사용합니다.

## <a name="commit-diffs"></a>커밋 diff

**Git → 기록**을 열고 커밋을 선택하세요(또는 길게 누른 뒤 **커밋 보기** 선택). 추가, 수정, 삭제된 파일이 표시됩니다. 파일을 탭하면 커밋의 부모와 비교합니다. 작업 중인 파일은 바뀌지 않습니다. 바이너리 파일은 diff로 표시할 수 없습니다.

## <a name="merge-conflict-resolution"></a>병합 충돌 해결

1. Git 변경 목록에서 충돌이 있는 파일을 엽니다.
2. 충돌마다 **수락** 옆의 **현재**, **수신**, **둘 다** 중 하나를 탭하거나, 파일을 직접 편집합니다.
3. 충돌 표시가 모두 사라지면 **해결됨으로 표시**를 탭해 파일을 스테이징합니다.
4. 병합을 커밋합니다.

터치 화면에서는 파일과 Git 항목을 길게 누르면 더 많은 동작이 나옵니다.

## <a name="git-limitations"></a>제한 사항

<a name="git-limitations-overview"></a>

| 프로젝트 위치 | Git 엔진 | 제한 |
| --- | --- | --- |
| Android 또는 iOS 앱 (Lite와 NodeJS 포함) | 네이티브 libgit2 | 프로젝트가 기기 저장소에 있어야 합니다. 아주 큰 저장소는 메모리나 디스크가 부족할 수 있습니다. |
| 브라우저 또는 임베드 편집기 | [isomorphic-git](https://isomorphic-git.org/) | 브라우저 메모리와 저장 공간의 제한을 받습니다. 큰 저장소는 클론에 실패할 수 있습니다. |
| 원격 프로젝트 (Spck CLI) | 해당 컴퓨터에 설치된 Git | Spck 측 제한은 없습니다. 그 컴퓨터의 Git, 디스크, 설정을 사용합니다. |

- <a name="git-limitations-memory"></a>**"Native Git requires a device folder":** 프로젝트가 앱 내부 저장소에 있습니다. 기기 저장소로 옮기세요.
- **큰 저장소:** 얕은 클론(shallow clone)을 쓰거나 Spck CLI로 작업하세요.
- <a name="git-limitations-symlinks"></a>**심볼릭 링크:** 로컬 프로젝트는 심볼릭 링크를 에뮬레이션된 형태로 저장하며, 일부 빌드 도구는 이를 인식하지 못합니다. 실제 심볼릭 링크가 필요하면 원격 프로젝트를 사용하세요.
- **풀 리퀘스트**는 저장된 토큰으로 제공업체의 API에 직접 전송됩니다.

## <a name="git-limitations-cli"></a>큰 저장소에는 Spck CLI 사용

큰 저장소, 실제 심볼릭 링크, 편집기에 없는 Git 명령이 필요하면 [Spck CLI](./cli-start)로 프로젝트를 여세요. 그러면 Git이 그 컴퓨터의 메모리, 디스크, 도구로 실행되고, 휴대폰에서도 계속 사용할 수 있습니다. 무료 Spck 계정은 하루 30분이며, [플랜](./plans#feature-access)을 참고하세요.

<a name="git-related-guides"></a>
