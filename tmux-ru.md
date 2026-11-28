# <a name="tmux"></a>Использование tmux со Spck CLI

Tmux сохраняет терминальные сеансы работающими после закрытия окна или обрыва SSH-соединения. С его помощью можно:

- [Работать в одном сеансе с компьютера и с телефона](#use-case-1-sharing-agent-sessions-across-desktop-and-mobile), например с запущенным ИИ-агентом.
- [Держать CLI запущенным на удалённом сервере](#use-case-2-persistent-cli-on-a-remote-server) после отключения SSH.

## <a name="installation"></a>Установка

<div class="ptabs">
  <div class="ptabs-nav">
    <button type="button" class="ptabs-btn" data-tab="mac">macOS</button>
    <button type="button" class="ptabs-btn" data-tab="linux">Linux</button>
    <button type="button" class="ptabs-btn" data-tab="windows">Windows (WSL)</button>
  </div>
  <div class="ptabs-body">
    <div class="ptabs-pane" data-tab="mac">

```bash
brew install tmux
```

</div>
    <div class="ptabs-pane" data-tab="linux">

```bash
sudo apt-get install tmux   # Ubuntu / Debian
sudo dnf install tmux       # Fedora / RHEL
sudo pacman -S tmux         # Arch
```

</div>
    <div class="ptabs-pane" data-tab="windows">

Tmux требует Linux. Установите [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) из PowerShell от имени администратора, затем установите tmux внутри него:

```powershell
wsl --install
```

```bash
sudo apt-get install tmux
```

</div>
  </div>
</div>

## <a name="use-case-1-sharing-agent-sessions-across-desktop-and-mobile"></a>Один сеанс на компьютере и телефоне

1. На компьютере создайте именованный сеанс и запустите в нём нужный инструмент:

   ```bash
   tmux new -s code
   claude
   ```

2. На телефоне подключите Spck Editor к CLI, откройте терминал и подключитесь к сеансу:

   ```bash
   tmux attach -t code
   ```

Оба экрана показывают один и тот же живой сеанс вместе с историей прокрутки. Чтобы вернуться к нему на компьютере, выполните `tmux attach -t code`.

> Чтобы общаться с Claude Code, Codex или Gemini CLI в чате, а не следить за их терминалом, используйте [ACP](./cli-acp).

## <a name="use-case-2-persistent-cli-on-a-remote-server"></a>CLI, который продолжает работать на сервере

При работе через SSH CLI останавливается, когда соединение закрывается. Поэтому запускайте его внутри tmux:

```bash
ssh user@your-server.com
tmux new -s spck
spck
```

Нажмите **Ctrl+B**, затем **D**, чтобы отключиться от сеанса. Теперь SSH можно закрыть: CLI продолжит работать, и Spck Editor по-прежнему сможет к нему подключиться.

Чтобы вернуться к нему позже:

```bash
ssh user@your-server.com
tmux attach -t spck
```

## <a name="linux-service"></a>Альтернатива: запуск как службы Linux

Чтобы CLI запускался при загрузке и перезапускался после сбоя, запустите его как службу systemd. Это может настроить за вас [навык Claude](./claude-skill), или сделайте вручную:

1. Установите CLI глобально (`npm install -g spck`), затем один раз запустите `spck` в папке проекта, чтобы выполнить вход и сохранить настройки.
2. Создайте `/etc/systemd/system/spck-cli.service`. Подставьте своё имя пользователя, путь к проекту и вывод команды `which spck`:

   ```ini
   [Unit]
   Description=Spck CLI
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   User=your-username
   WorkingDirectory=/path/to/your/project
   ExecStart=/usr/local/bin/spck
   Restart=on-failure
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

3. Запустите службу и проверьте, что она работает:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now spck-cli
   sudo systemctl status spck-cli
   journalctl -u spck-cli -f    # live logs
   ```

## <a name="essential-tmux-commands"></a>Команды tmux

| Команда | Действие |
| --- | --- |
| `tmux new -s name` | Создать именованный сеанс |
| `tmux attach -t name` | Подключиться к сеансу |
| `tmux ls` | Список сеансов |
| `tmux kill-session -t name` | Завершить сеанс |
| Ctrl+B, D | Отключиться (сеанс продолжает работать) |
| Ctrl+B, C / N / P | Новое / следующее / предыдущее окно |
| Ctrl+B, [ | Режим прокрутки (Q для выхода) |
