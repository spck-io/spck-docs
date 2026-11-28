# <a name="cli-advanced-usage"></a>Uso avanzado de la CLI

<a name="cli-commands"></a>Para ver todos los comandos y las teclas del panel, consulta la [Referencia CLI](./cli#commands).

## <a name="advanced-usage"></a>Varios proyectos

Ejecuta una CLI por proyecto, cada una en su propio terminal. Cada una mantiene su propia configuración y su propia conexión, y cada una ocupa uno de los [huecos de CLI](./cli#connection-limits) de tu plan.

```bash
cd ~/projects/app && spck     # terminal 1
cd ~/projects/api && spck     # terminal 2
```

Las dos aparecen en el panel **Proyectos** de Spck Editor. Así también puedes [copiar archivos entre carpetas](./cli-file-transfer).

## <a name="custom-config"></a>Archivos de configuración personalizados

Guarda configuraciones separadas para distintos entornos y elige una con `-c`:

```bash
spck -c ~/configs/dev.json
spck -c ~/configs/server.json
```

Por ejemplo, en un servidor expuesto a internet podrías desactivar los terminales y activar la [verificación de usuario](./cli-config#user-authentication):

```json
{
  "security": { "userAuthenticationEnabled": true },
  "terminal": { "enabled": false }
}
```

## <a name="high-cpu"></a>Reducir el uso de CPU

Si la CLI usa mucha CPU, normalmente es porque vigila demasiados archivos. Añade las carpetas generadas a `watchIgnorePatterns`:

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

También puedes reducir `terminal.maxTerminals`.

## <a name="mobile-prompt"></a>Prompt corto en la shell

Los prompts largos ocupan varias líneas en la pantalla de un teléfono. La CLI ya usa un [prompt compacto](./cli-config#compact-prompt) (`folder $`) en Bash, Zsh, Fish y PowerShell. Para otras shells, o para un prompt propio, configúralo tú:

| Shell | Añade esto | Aplícalo con |
| --- | --- | --- |
| Bash (`~/.bashrc`) | `export PS1='\$ '` | `source ~/.bashrc` |
| Zsh (`~/.zshrc`) | `PROMPT='$ '` | `source ~/.zshrc` |
| PowerShell (`$PROFILE`) | `function prompt { "$ " }` | `. $PROFILE` |
| Símbolo del sistema | `PROMPT $$` | Solo en la sesión actual. Para conservarlo, añade una variable de entorno `PROMPT` con el valor `$$`. |

Si configuras tu propio prompt, desactiva el integrado con `p` en el panel.

## <a name="ai-coding-agents"></a>Agentes de IA y sesiones largas

- [Agentes de IA para programar (ACP)](./cli-acp): ejecuta Claude Code, Codex o Gemini CLI desde el Chat de IA de Spck Editor.
- [Usar Tmux](./tmux): mantén la CLI y los agentes en marcha después de desconectarte.
- [Skill de Claude: servicio de Linux](./claude-skill): inicia la CLI automáticamente al arrancar.
