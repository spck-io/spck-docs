# <a name="git-support"></a>Git-Unterstützung

Spck hat Git integriert: für lokale Projekte auf Android, iOS und im Browser sowie für Remote-Projekte über [Spck CLI](./cli-start).

| Funktion | Kostenlos | Erweitertes Git |
| --- | :---: | :---: |
| Klonen, Commit, Push, Pull, Branches, Verlauf | ✓ | ✓ |
| [Merge-Konflikte auflösen](#merge-conflict-resolution) | ✓ | ✓ |
| [Pull Requests](#pull-request-management): erstellen, prüfen, zusammenführen, schließen | — | ✓ |
| [Commit-Diffs](#enhanced-git-integration): geänderte Dateien in jedem Commit | — | ✓ |

<a name="enhanced-git-integration"></a>**Erweitertes Git** ist in Lite enthalten sowie in Fan, Gold oder Node. Siehe [Tarife](./plans#feature-access).

## <a name="git-credentials"></a>Token Ihres Anbieters hinzufügen

Zum Pushen und für Pull Requests brauchen Sie ein persönliches Zugriffstoken. Erstellen Sie eines über den Link unten und fügen Sie es dann unter **Git-Menü → Git-Zugangsdaten** ein.

| Anbieter | Token erstellen | Zu erteilende Berechtigungen |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">Token erstellen</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">Anleitung</a> | Wählen Sie das Repository. Der Link wählt **Contents** und **Pull requests** (Lesen und Schreiben) sowie **Metadata** (Lesen) vor. |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">Token erstellen</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">Anleitung</a> | Der Link wählt `api` vor. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">Token erstellen</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">Anleitung</a> | Wählen Sie **Create API token with scopes → Bitbucket** und dann `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket` und `write:pullrequest:bitbucket`. Melden Sie sich mit der E-Mail-Adresse Ihres Atlassian-Kontos an. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">Anleitung</a> | Wählen Sie unter **User settings → Personal access tokens → New Token** die Organisation und dann **Code (Read & write)**. |

## <a name="pull-request-management"></a>Pull Requests

Funktioniert mit GitHub.com, GitLab.com (Merge Requests), Bitbucket Cloud und Azure DevOps. Erfordert [Erweitertes Git](#enhanced-git-integration).

**Pull Request erstellen:**

1. Committen Sie Ihre Arbeit auf einem Branch. Fetchen Sie den Zielbranch.
2. Öffnen Sie **Git-Menü → Pull Request erstellen** und wählen Sie Remote, Zugangsdaten und Zielbranch. Ist der Branch noch nicht gepusht, tippen Sie auf **Push**.
3. Schreiben Sie Titel und Beschreibung, oder tippen Sie auf **Mit KI generieren**, um beides aus Ihren Commits entwerfen zu lassen.
4. Tippen Sie auf **Pull Request erstellen**.

**Prüfen und zusammenführen:**

1. Öffnen Sie **Branch-Menü → Pull Requests** und wählen Sie Remote und Zugangsdaten.
2. Wählen Sie eine Anfrage, um ihre Details zu sehen. Tippen Sie auf eine geänderte Datei, um ihren Diff anzuzeigen.
3. Tippen Sie auf **Zusammenführen** oder **Schließen**. Die Regeln Ihres Anbieters gelten weiterhin: erforderliche Reviews, Prüfungen und Branch-Schutz. Entwürfe und Anfragen mit Konflikten lassen sich hier nicht zusammenführen.

Tippen Sie auf **Aktualisieren**, um neu zu laden. Für Reviews und Prüfungen folgen Sie dem Link zum Anbieter.

Schlägt etwas wegen fehlender Berechtigungen fehl, aktualisieren Sie Ihr Token (siehe [oben](#git-credentials)) und versuchen Sie es erneut. Ihr Entwurf bleibt erhalten.

> **Mit KI generieren** verbraucht Ihre [KI-Credits](./plans#ai) oder Gold, wenn Ihre Credits aufgebraucht sind. In Lite verwendet es einen [lokalen Agenten](./cli-acp).

## <a name="commit-diffs"></a>Commit-Diffs

Öffnen Sie **Git → Protokollverlauf** und wählen Sie einen Commit (oder drücken Sie lange darauf und wählen Sie **Commit Ansehen**). Sie sehen seine hinzugefügten, geänderten und gelöschten Dateien. Tippen Sie auf eine Datei, um sie mit dem Eltern-Commit zu vergleichen. Ihre Arbeitsdateien bleiben dabei unverändert. Binärdateien können nicht als Diff angezeigt werden.

## <a name="merge-conflict-resolution"></a>Merge-Konflikte auflösen

1. Öffnen Sie eine Datei mit Konflikten aus der Liste der Git-Änderungen.
2. Tippen Sie bei jedem Konflikt hinter **Übernehmen** auf **Aktuelle**, **Eingehende** oder **Beide**, oder bearbeiten Sie die Datei von Hand.
3. Wenn keine Konfliktmarkierungen mehr übrig sind, tippen Sie auf **Als gelöst markieren (Resolve)**, um die Datei zu stagen.
4. Committen Sie den Merge.

Auf Touchscreens drücken Sie lange auf Dateien und Git-Einträge, um weitere Aktionen zu sehen.

## <a name="git-limitations"></a>Einschränkungen

<a name="git-limitations-overview"></a>

| Wo Ihr Projekt liegt | Git-Engine | Grenzen |
| --- | --- | --- |
| Android- oder iOS-App (einschließlich Lite und NodeJS) | Natives libgit2 | Das Projekt muss im Gerätespeicher liegen. Bei sehr großen Repos können Arbeitsspeicher oder Speicherplatz knapp werden. |
| Browser oder eingebetteter Editor | [isomorphic-git](https://isomorphic-git.org/) | Begrenzt durch Arbeitsspeicher und Speicher des Browsers. Große Repos lassen sich eventuell nicht klonen. |
| Remote-Projekt (Spck CLI) | Auf diesem Computer installiertes Git | Keine Grenzen durch Spck. Verwendet Git, Festplatte und Einstellungen dieses Computers. |

- <a name="git-limitations-memory"></a>**„Native Git requires a device folder“:** Das Projekt liegt im internen Speicher der App. Verschieben Sie es in den Gerätespeicher.
- **Große Repos:** Verwenden Sie einen Shallow Clone oder arbeiten Sie über Spck CLI.
- <a name="git-limitations-symlinks"></a>**Symlinks:** Lokale Projekte speichern Symlinks in emulierter Form, die manche Build-Werkzeuge nicht verstehen. Verwenden Sie ein Remote-Projekt, wenn Sie echte Symlinks brauchen.
- **Pull Requests** gehen mit Ihrem gespeicherten Token direkt an die API Ihres Anbieters.

## <a name="git-limitations-cli"></a>Spck CLI für große Repos

Für große Repos, echte Symlinks oder Git-Befehle, die der Editor nicht anbietet, öffnen Sie das Projekt über [Spck CLI](./cli-start). Git läuft dann auf diesem Computer mit dessen Arbeitsspeicher, Festplatte und Werkzeugen, und Sie nutzen es trotzdem von Ihrem Smartphone aus. Ein kostenloses Spck-Konto erhält 30 Minuten pro Tag; siehe [Tarife](./plans#feature-access).

<a name="git-related-guides"></a>
