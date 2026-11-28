# <a name="getting-started"></a>Primeiros passos

<a name="getting-started-overview"></a>

O Spck Editor é um editor de código feito para celulares e tablets, com Git, pré-visualização de projetos e IA integrados.

## <a name="versions"></a>Baixe o app

| App | Plataformas | O que é |
| --- | --- | --- |
| **Spck Editor** | [Android](https://play.google.com/store/apps/details?id=io.spck) · [iOS](https://apps.apple.com/us/app/spck-editor/id1507309511) · [Navegador](https://spck.io/editor) | Grátis, com assinaturas opcionais Torcedor e Ouro |
| **[Spck Editor Lite](./editor-lite)** | [Android](https://play.google.com/store/apps/details?id=io.spck.lite) · [iOS](https://apps.apple.com/us/app/spck-editor-lite/id6479564286) | Compra única que desbloqueia ferramentas premium de edição e Git |
| **Spck for NodeJS** | [Android](https://play.google.com/store/apps/details?id=io.spck.editor.node) | Adiciona um terminal com Node.js e npm |

Para colocar o editor no seu próprio site, veja [Incorporar o editor](./editor-embed). Para comparar planos e entender o ouro e os créditos de IA, veja [Planos e Ouro](./plans).

## <a name="getting-started-terminology"></a>Termos usados nesta documentação

| Termo | Significado |
| --- | --- |
| Teclado Extra | Fileira de símbolos de programação acima do teclado do celular. Mantenha uma tecla pressionada para ver mais símbolos. |
| Teclado de Toque | Fileira com setas, Tab e outras teclas de edição. |
| Barra de Ação | Barra de Copiar / Recortar / Colar que aparece acima do texto selecionado. |
| Cursores de Toque | Alças na tela para mover o cursor e a seleção. |
| Teclas ⌘ / ⌥ | Ctrl (Command no Mac) e Alt (Option no Mac) no Teclado de Toque. Ative-as em **Preferências → Toque**. |
| Menu Arquivos | A aba **Arquivos** no menu lateral. |
| Modo Tablet | Layout estilo desktop para telas grandes, em **Preferências → Toque**. |

## <a name="keyboard-shortcuts"></a>Atalhos de teclado

<a name="keyboard-shortcuts-overview"></a>

Eles funcionam com um teclado físico ou com as teclas ⌘ e ⌥ do Teclado de Toque. Veja todos em **Preferências → Editor → Atalhos do Teclado**.

### <a name="keyboard-shortcuts-editor"></a>Edição

| Atalho | Ação |
| --- | --- |
| ⌘ Z / ⌘ ⇧ Z | Desfazer / Refazer |
| ⌘ D | Duplicar linha |
| ⌘ / | Comentar ou descomentar linha |
| ⌥ F | Formatar código |
| ⌘ F | Localizar |
| ⌘ G / ⌘ ⇧ G | Localizar próximo / anterior (usa o texto selecionado) |
| ⌘ L | Ir para a linha |

### <a name="keyboard-shortcuts-quick-actions"></a>App

| Atalho | Ação |
| --- | --- |
| ⌘ O | Arquivos recentes |
| ⌘ M | Mostrar ou ocultar o menu |
| ⌘ ⇧ C | Commit do Git |
| ⌘ ⇧ P | Executar a pré-visualização do projeto |
| ⌘ ⌥ P | Mostrar ou ocultar a pré-visualização do projeto |
| ⌘ P | Pré-visualizar o arquivo atual (Markdown, SVG) |
| ⌘ ⇧ B | Abrir a pré-visualização no navegador (projetos remotos) |
| ⌘ K | Paleta de comandos (Torcedor, Ouro ou Lite) |

<a name="screen-reader-support"></a>Para usar só o teclado ou um leitor de tela, veja [Suporte a leitores de tela](./screen-reader-support).

## <a name="touch-settings"></a>Configurações de toque

Todas ficam em **Preferências → Toque**:

| Configuração | O que faz |
| --- | --- |
| <a name="touch-settings-extra"></a>Teclado Extra | Símbolos de programação acima do teclado. |
| <a name="touch-settings-predictive"></a>Teclado Preditivo | Substitui o Teclado Extra por símbolos de um toque, ordenados pelo que você provavelmente vai digitar em seguida. Ativado por padrão no Lite. Requer Torcedor, Ouro ou Lite. [Saiba mais](./editor-lite#predictive-keyboard) |
| <a name="touch-settings-touch"></a>Teclado de Toque | Setas, Tab e mais. As teclas podem ser personalizadas. |
| Mostrar tecla ⌘ / Mostrar tecla ⌥ | Adiciona Ctrl e Alt ao Teclado de Toque para atalhos e múltiplos cursores. |
| <a name="touch-settings-action-bar"></a>Barra de Ação | Barra de Copiar / Recortar / Colar ao selecionar. |
| <a name="touch-settings-cursors"></a>Cursores de Toque | Alças de seleção. Desative-as só se você usa mouse ou trackpad. |
| Modo Tablet | Layout estilo desktop para telas grandes. |

## <a name="file-navigation"></a>Navegar entre arquivos

<a name="file-navigation-overview"></a>

- **Menu Arquivos:** navegue pelo projeto. Toque no ícone de localizar para ir até o arquivo aberto.
- **Breadcrumb:** navegue a partir da pasta do arquivo atual.
- **Arquivos recentes (⌘ O):** pesquise arquivos pelo nome.
- Menus **Procurar** e **Controle de Versão:** abra arquivos a partir dos resultados da pesquisa ou das alterações do Git.

### <a name="file-navigation-tabs"></a>Abas de arquivo

A aba de um arquivo recém-aberto é temporária até você editá-lo (**Preferências → Aparência → Modo de Abas de Arquivo**: *Fixar em Editar*). Escolha *Sempre fixar* para manter todas as abas. As abas podem ser ordenadas por nome, extensão ou caminho. Para ocultá-las, desative **Preferências → Aparência → Abas de arquivo**.

## <a name="advanced-editing"></a>Dicas de edição

- **Selecionar uma palavra:** toque duas vezes nela.
- **Envolver uma seleção** com `()`, `[]`, `{}`, `''` ou `""`: selecione o texto e digite o caractere de abertura.
- **Indentar um bloco:** selecione-o e pressione Tab.
- <a name="multiple-cursors"></a>**Múltiplos cursores:** ative a tecla ⌥, segure ⌥ e ⌘ e toque onde quiser cada cursor. Ou use **Add Cursor Above** / **Add Cursor Below** na Paleta de comandos.

## <a name="zen-mode"></a>Modo Zen: mais espaço em telas pequenas

Desative estas opções para dar mais espaço ao código:

1. **Preferências → Editor → Números de Linha**
2. **Preferências → Aparência → Abas de arquivo** (use ⌘ O para trocar de arquivo)
3. **Preferências → Toque → Barra de Ação** (use o Teclado Extra ou ⌘ C / ⌘ V)

## <a name="enhanced-git-integration"></a>Git

<a name="git-credentials"></a><a name="pull-request-management"></a><a name="merge-conflict-resolution"></a><a name="git-limitations"></a><a name="git-limitations-overview"></a><a name="git-limitations-memory"></a><a name="git-limitations-symlinks"></a><a name="git-limitations-cli"></a>

Veja [Suporte ao Git](./git-support) para [tokens](./git-support#git-credentials), [pull requests](./git-support#pull-request-management), [conflitos de merge](./git-support#merge-conflict-resolution) e [limitações](./git-support#git-limitations).
