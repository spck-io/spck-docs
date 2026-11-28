# <a name="git-support"></a>Поддержка Git

В Spck встроен Git для локальных проектов на Android, iOS и в браузере, а также для удалённых проектов через [Spck CLI](./cli-start).

| Функция | Бесплатно | Расширенный Git |
| --- | :---: | :---: |
| Клонирование, коммиты, push, pull, ветки, история | ✓ | ✓ |
| [Разрешение конфликтов слияния](#merge-conflict-resolution) | ✓ | ✓ |
| [Пул-реквесты](#pull-request-management): создание, просмотр, слияние, закрытие | — | ✓ |
| [Различия коммитов](#enhanced-git-integration): файлы, изменённые в любом коммите | — | ✓ |

<a name="enhanced-git-integration"></a>**Расширенный Git** входит в Lite, а также в тарифы «Сторонник», «Золото» и Node. См. [Тарифы](./plans#feature-access).

## <a name="git-credentials"></a>Добавьте токен провайдера

Для push и работы с пул-реквестами нужен персональный токен доступа. Создайте его по ссылке ниже и вставьте в **меню Git → Удостоверение**.

| Провайдер | Создание токена | Какие права выдать |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">Создать токен</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">Руководство</a> | Выберите репозиторий. Ссылка заранее отмечает **Contents** и **Pull requests** (чтение и запись) и **Metadata** (чтение). |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">Создать токен</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">Руководство</a> | Ссылка заранее отмечает `api`. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">Создать токен</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">Руководство</a> | Выберите **Create API token with scopes → Bitbucket**, затем отметьте `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket` и `write:pullrequest:bitbucket`. Входите с адресом электронной почты Atlassian. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">Руководство</a> | В **User settings → Personal access tokens → New Token** выберите организацию и отметьте **Code (Read & write)**. |

## <a name="pull-request-management"></a>Пул-реквесты

Работают с GitHub.com, GitLab.com (merge requests), Bitbucket Cloud и Azure DevOps. Нужен [расширенный Git](#enhanced-git-integration).

**Как создать:**

1. Закоммитьте работу в ветке. Выполните fetch целевой ветки.
2. Откройте **меню Git → Создать пул-реквест** и выберите удалённый репозиторий, учётные данные и целевую ветку. Если ветка ещё не отправлена, нажмите **Отправить (Push)**.
3. Напишите заголовок и описание или нажмите **Сгенерировать с ИИ**, чтобы составить черновик по вашим коммитам.
4. Нажмите **Создать пул-реквест**.

**Просмотр и слияние:**

1. Откройте **меню веток → Запросы на слияние** и выберите удалённый репозиторий и учётные данные.
2. Выберите запрос, чтобы увидеть подробности. Нажмите на изменённый файл, чтобы посмотреть его различия.
3. Нажмите **Объединить** или **Закрыть запрос**. Правила провайдера по-прежнему действуют: обязательные ревью, проверки и защита веток. Черновики и запросы с конфликтами здесь слить нельзя.

Нажмите **Обновить**, чтобы перезагрузить список. Для ревью и проверок перейдите по ссылке к провайдеру.

Если что-то не получается из-за прав доступа, обновите токен (см. [выше](#git-credentials)) и повторите попытку. Ваш черновик сохраняется.

> **Сгенерировать с ИИ** расходует ваши [кредиты ИИ](./plans#ai), а если они закончились — золото. В Lite используется [локальный агент](./cli-acp).

## <a name="commit-diffs"></a>Различия коммитов

Откройте **Git → Сообщения** (история коммитов) и выберите коммит (или удерживайте его и выберите **Фиксации (Commit)**). Вы увидите добавленные, изменённые и удалённые в нём файлы. Нажмите на файл, чтобы сравнить его с родителем коммита. Ваши рабочие файлы при этом не меняются. Двоичные файлы нельзя показать как различия.

## <a name="merge-conflict-resolution"></a>Разрешение конфликтов слияния

1. Откройте файл с конфликтом из списка изменений Git.
2. Для каждого конфликта после метки **Принять** нажмите **Текущее**, **Входящее** или **Оба** либо отредактируйте файл вручную.
3. Когда маркеров конфликтов не останется, нажмите **Пометить как разрешённый**, чтобы проиндексировать файл.
4. Закоммитьте слияние.

На сенсорных экранах удерживайте файлы и записи Git, чтобы увидеть больше действий.

## <a name="git-limitations"></a>Ограничения

<a name="git-limitations-overview"></a>

| Где находится проект | Движок Git | Ограничения |
| --- | --- | --- |
| Приложение для Android или iOS (включая Lite и NodeJS) | Нативный libgit2 | Проект должен находиться в хранилище устройства. Очень большим репозиториям может не хватить памяти или места на диске. |
| Браузер или встроенный редактор | [isomorphic-git](https://isomorphic-git.org/) | Ограничен памятью и хранилищем браузера. Большие репозитории могут не клонироваться. |
| Удалённый проект (Spck CLI) | Git, установленный на том компьютере | Со стороны Spck ограничений нет. Используются Git, диск и настройки того компьютера. |

- <a name="git-limitations-memory"></a>**«Native Git requires a device folder»:** проект находится во внутреннем хранилище приложения. Перенесите его в хранилище устройства.
- **Большие репозитории:** используйте поверхностное клонирование (shallow clone) или работайте через Spck CLI.
- <a name="git-limitations-symlinks"></a>**Символические ссылки:** локальные проекты хранят символические ссылки в эмулированном виде, который понимают не все инструменты сборки. Если нужны настоящие символические ссылки, используйте удалённый проект.
- **Пул-реквесты** отправляются напрямую в API провайдера с вашим сохранённым токеном.

## <a name="git-limitations-cli"></a>Spck CLI для больших репозиториев

Для больших репозиториев, настоящих символических ссылок или команд Git, которых нет в редакторе, откройте проект через [Spck CLI](./cli-start). Тогда Git работает на том компьютере, с его памятью, диском и инструментами, а вы по-прежнему управляете им с телефона. Бесплатный аккаунт Spck получает 30 минут в день; см. [Тарифы](./plans#feature-access).

<a name="git-related-guides"></a>
