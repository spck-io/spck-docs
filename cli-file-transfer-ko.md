# <a name="cli-file-transfer"></a>모바일과 데스크톱 간 파일 전송

<a name="overview"></a><a name="how-it-works"></a>

[Spck CLI](./cli-start)가 실행 중이면 컴퓨터의 폴더가 Spck Editor에서 휴대폰의 프로젝트 옆에 나타납니다. 파일이나 폴더 전체를 어느 방향으로든 복사해 붙여 넣을 수 있습니다. 케이블, AirDrop, 클라우드 저장소가 필요 없습니다.

폴더는 안의 내용까지 모두 복사됩니다.

## <a name="desktop-to-mobile"></a>컴퓨터 → 휴대폰

1. 컴퓨터에서 복사할 폴더를 루트로 CLI를 시작합니다: `spck --root ~/projects`
2. Spck Editor를 CLI에 연결합니다.
3. 원격 프로젝트에서 파일이나 폴더를 길게 누르고 **복사**를 탭합니다.
4. 휴대폰에서 프로젝트를 열고(또는 새로 만들고) 대상 폴더를 길게 누른 다음 **붙여넣기**를 탭합니다.

## <a name="mobile-to-desktop"></a>휴대폰 → 컴퓨터

1. 컴퓨터에서 파일을 받을 폴더를 루트로 CLI를 시작합니다: `spck --root ~/Desktop/from-phone`
2. Spck Editor를 CLI에 연결합니다.
3. 휴대폰의 프로젝트에서 파일이나 폴더를 길게 누르고 **복사**를 탭합니다.
4. 원격 프로젝트를 열고 대상 폴더를 길게 누른 다음 **붙여넣기**를 탭합니다.

<a name="transferring-projects"></a>프로젝트 전체를 복사하려면 루트 폴더를 복사하세요.

## <a name="tips"></a>팁

- **큰 파일:** CLI는 기본적으로 10 MB까지의 파일을 받습니다. `filesystem.maxFileSize`로 늘릴 수 있습니다(예: `"200MB"`). [구성](./cli-config#options)을 참고하세요.
- **속도:** 파일은 하나씩 복사되므로, 작은 파일이 많으면 큰 파일 몇 개보다 오래 걸립니다. 소스 파일 수백 개는 가정용 Wi-Fi에서 보통 몇 초면 됩니다.
- **여러 폴더:** CLI 하나는 폴더 하나만 제공합니다. 다른 `--root`로 CLI를 하나 더 실행하면 두 폴더를 동시에 쓸 수 있습니다.
- **보안:** 전송은 다른 모든 CLI 트래픽처럼 암호화되고 서명됩니다. [보안](./cli-config#security)을 참고하세요.
