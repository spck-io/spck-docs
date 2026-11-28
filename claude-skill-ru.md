# <a name="claude-skill"></a>Навык Claude: запуск Spck CLI как службы Linux

Этот [навык Claude Code](https://docs.claude.com/en/docs/claude-code/skills) настраивает Spck CLI как службу `systemd`, чтобы CLI запускался при загрузке и перезапускался после сбоя. Попросите Claude Code «запусти spck как службу», и он проверит систему, напишет unit-файл с вашими настоящими путями, установит его и убедится, что служба работает.

Он делает то же, что и [ручная настройка](./tmux#linux-service), плюс проверки, которые легко пропустить вручную.

## <a name="download"></a><a name="installation"></a>Установка

Устанавливайте навык **на тот компьютер с Linux, на котором будет работать `spck`**. Для удалённого сервера запускайте Claude Code на этом сервере через SSH.

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

Или скачайте <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> и сохраните его в эту папку. Затем запустите Claude Code и выполните `/skills`, чтобы убедиться, что `spck-cli-service` есть в списке. Если его нет, перезапустите Claude Code.

Перед использованием навыка один раз запустите `spck` интерактивно, чтобы выполнить вход.

## <a name="usage"></a>Использование

Просите обычными словами, например:

- «Установи spck как службу systemd»
- «Сделай так, чтобы Spck CLI запускался при загрузке»
- «Мой spck-cli.service постоянно перезапускается, можешь разобраться?»

Claude Code спрашивает разрешения перед каждой командой. Просматривайте их, особенно команды `sudo`, которые пишут в `/etc/systemd/system/`.

## <a name="what-the-skill-does"></a>Что он проверяет

<a name="why-a-skill-instead-of-copy-paste"></a>

- На компьютере Linux с `systemd`.
- `ExecStart` использует абсолютный путь к `spck`. `PATH` командной оболочки входа systemd недоступен.
- Node установлен не через `nvm`: его пути меняются при каждом обновлении Node и ломают службу.
- Вы выполнили вход (файл `~/.spck-editor/.credentials.json` существует). Без него служба тихо завершается.
- Папка проекта принадлежит пользователю службы. Иначе CLI падает с `EACCES` и перезапускается по кругу.
- Для пользовательских служб на серверах без графического интерфейса включён `loginctl enable-linger`, чтобы они работали без сеанса входа.

Затем он выбирает **пользовательскую службу** (`~/.config/systemd/user/spck-cli.service`, без `sudo`) или **системную службу** (`/etc/systemd/system/spck-cli.service`), включает её и проверяет журналы, чтобы убедиться, что CLI подключился к ретранслятору. Если служба позже сломается, навык помогает Claude Code найти причину, а не просто переписать файл.

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>Удаление

```bash
# User service
systemctl --user disable --now spck-cli
rm ~/.config/systemd/user/spck-cli.service
systemctl --user daemon-reload

# System service
sudo systemctl disable --now spck-cli
sudo rm /etc/systemd/system/spck-cli.service
sudo systemctl daemon-reload

# The skill itself
rm -rf ~/.claude/skills/spck-cli-service
```
