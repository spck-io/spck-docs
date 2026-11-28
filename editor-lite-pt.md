# <a name="editor-lite"></a>Spck Editor Lite

<a name="overview"></a>

O Spck Editor Lite é um app separado para [Android](https://play.google.com/store/apps/details?id=io.spck.lite) e [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286). Uma única compra desbloqueia de vez as ferramentas premium de edição e Git, sem conta nem assinatura.

Ele inclui tudo o que o app grátis oferece, mais:

- [Teclado Preditivo](#predictive-keyboard): símbolos de um toque, ordenados conforme a posição do cursor
- [Snippets personalizados](#custom-snippets): seus próprios modelos de código no autocompletar
- **Paleta de comandos** (⌘ K): encontre e execute qualquer ação do editor
- [Pull requests e diffs de commits](#enhanced-git-integration)
- [Tema Neon](#neon-theme) e o plano de fundo animado Flow, exclusivos do Lite
- [Suporte ao iPhone Duo](./iphone-duo) no iOS

## <a name="comparison"></a>Lite vs. app completo

| | Lite | App completo |
| --- | --- | --- |
| Preço | Compra única | Grátis, ou um plano mensal |
| Teclado Preditivo, Paleta de comandos | ✓ | Torcedor ou Ouro |
| Snippets personalizados | ✓ | Ouro |
| Pull requests e diffs de commits | ✓ | Torcedor, Ouro ou Node |
| Tema Neon, plano de fundo Flow | ✓ | — |
| Chat de IA | Apenas [agentes locais](./cli-acp) | IA na nuvem com créditos, e agentes locais |
| Labs (projetos da comunidade) e moedas de ouro | — | ✓ |
| [Projetos remotos](#remote-projects) | Grátis 30 min/dia, ou ilimitado com um plano na conta da CLI | Grátis 30 min/dia, ou ilimitado com um plano |

Veja [Planos e Ouro](./plans) para os planos do app completo.

## <a name="remote-projects"></a>Projetos remotos

O Lite pode editar projetos no seu computador ou em um servidor pelo [Spck CLI](./cli-start). O Lite não tem login, então os limites vêm da conta Spck **em que a CLI está conectada**. Uma conta grátis tem 30 minutos por dia. Para ter tempo ilimitado e a Via Rápida, essa conta precisa de Torcedor ou Ouro, comprado no app Spck Editor completo. Veja [Planos: projetos remotos no Lite](./plans#remote-projects).

## <a name="predictive-keyboard"></a>Teclado Preditivo

Em vez de manter teclas pressionadas no Teclado Extra, o Teclado Preditivo mostra os símbolos de que você provavelmente precisa agora, com base na posição do cursor. Ele aprende com a frequência com que cada símbolo aparece nessa posição em código real.

Linguagens suportadas: JavaScript, TypeScript, Python, HTML, CSS, JSON, Java, C++, Go, Markdown e texto simples.

Ele vem ativado por padrão no Lite. Desative-o em **Preferências → Toque → Teclado Preditivo** para voltar ao Teclado Extra padrão. Ele só aparece com o teclado na tela, não com um teclado físico.

## <a name="custom-snippets"></a>Snippets personalizados

Snippets são modelos que aparecem no autocompletar quando você digita o nome deles. Cada um pertence a uma linguagem, então snippets de JavaScript não aparecem em arquivos Python.

**Adicionar um:**

1. Abra **Preferências → Editor → Snippets personalizados**.
2. Escolha a linguagem e toque em **+**.
3. Informe o **gatilho** que você vai digitar e o **corpo** a ser inserido.

Os **placeholders** permitem percorrer o snippet com Tab:

| Sintaxe | Significado |
| --- | --- |
| `$1`, `$2`, … | Paradas de tabulação, em ordem |
| `${1:text}` | Parada de tabulação com um texto padrão selecionado |
| `$0` | Onde o cursor termina |

Por exemplo, o gatilho `forloop` com este corpo:

```
for (let ${1:i} = 0; ${1:i} < ${2:array}.length; ${1:i}++) {
  $0
}
```

Você pode exportar seus snippets para um arquivo e importá-los em outro dispositivo. Para pacotes prontos de React, Vue, Django e mais, veja [Snippets personalizados](./custom-snippets).

## <a name="neon-theme"></a>Tema Neon e plano de fundo Flow

O Neon é um tema escuro com destaques vibrantes e o padrão no Lite. Mude-o em **Preferências → Aparência → Temas**. Defina o plano de fundo animado Flow em **Preferências → Aparência → Fundo**.

## <a name="enhanced-git-integration"></a>Pull requests e diffs de commits

O Lite inclui o Git aprimorado para projetos locais:

- Crie, revise, mescle e feche pull requests no GitHub, GitLab, Bitbucket Cloud e Azure DevOps.
- Veja os arquivos alterados em qualquer commit, e os diffs deles.

Você ainda precisa de um token do seu provedor Git. Veja [Suporte ao Git](./git-support#git-credentials) para configurar. No Lite, os rascunhos de **Gerar com IA** usam um [agente local](./cli-acp) pelo Spck CLI.

## <a name="iphone-duo"></a>iPhone Duo

No iPhone Duo, o Lite se adapta à dobra, à rotação e ao teclado, e adiciona uma barra de ações. Veja [Suporte ao iPhone Duo](./iphone-duo).
