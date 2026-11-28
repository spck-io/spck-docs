# <a name="cli-advanced-usage"></a>Расширенное использование CLI

<a name="cli-commands"></a>Все команды и клавиши панели управления описаны в [справочнике CLI](./cli#commands).

## <a name="advanced-usage"></a>Несколько проектов

Запускайте по одному CLI на проект, каждый в своём терминале. У каждого своя конфигурация и своё подключение, и каждый занимает один из [слотов CLI](./cli#connection-limits) вашего тарифа.

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

Оба появятся на панели **Проекты** в Spck Editor. Так же можно [копировать файлы между папками](./cli-file-transfer).

## <a name="custom-config"></a>Собственные файлы конфигурации

Храните отдельные конфигурации для разных сценариев и выбирайте нужную через `-c`:

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

Например, на сервере, доступном из интернета, можно отключить терминалы и включить [проверку пользователя](./cli-config#user-authentication):

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>Снижение нагрузки на процессор

Если CLI сильно нагружает процессор, обычно он следит за слишком большим числом файлов. Добавьте генерируемые папки в `watchIgnorePatterns`:

```json
{
  "filesystem": {
    "watchIgnorePatterns": [
      "**/.git/**", "**/.spck-editor/**", "**/node_modules/**",
      "**/dist/**", "**/build/**", "**/.next/**", "**/coverage/**", "**/.cache/**"
    ]
  }
}
```

Можно также уменьшить `terminal.maxTerminals`.

## <a name="mobile-prompt"></a>Короткое приглашение оболочки

Длинные приглашения переносятся на экране телефона. CLI уже использует [компактное приглашение](./cli-config#compact-prompt) (`folder $`) в Bash, Zsh, Fish и PowerShell. Для других оболочек или если нужно своё приглашение, задайте его сами:

| Оболочка | Что добавить | Как применить |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| Командная строка (Command Prompt) | `PROMPT $$` | Только для текущего сеанса. Чтобы сохранить, добавьте переменную среды `PROMPT` со значением `$$`. |

Если вы задали своё приглашение, отключите встроенное клавишей `p` на панели управления.

## <a name="ai-coding-agents"></a>ИИ-агенты и долгие сеансы

- [ИИ-агенты для кода (ACP)](./cli-acp): запускайте Claude Code, Codex или Gemini CLI из чата ИИ в Spck Editor.
- [Использование tmux](./tmux): CLI и агенты продолжают работать после отключения.
- [Навык Claude: служба Linux](./claude-skill): автоматический запуск CLI при загрузке системы.
