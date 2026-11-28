# <a name="git-support"></a>Suporte ao Git

O Spck tem Git integrado para projetos locais no Android, no iOS e no navegador, e para projetos remotos pelo [Spck CLI](./cli-start).

| Recurso | Grátis | Git aprimorado |
| --- | :---: | :---: |
| Clone, commit, push, pull, branches, histórico | ✓ | ✓ |
| [Resolver conflitos de merge](#merge-conflict-resolution) | ✓ | ✓ |
| [Pull requests](#pull-request-management): criar, revisar, mesclar, fechar | — | ✓ |
| [Diffs de commits](#enhanced-git-integration): arquivos alterados em qualquer commit | — | ✓ |

<a name="enhanced-git-integration"></a>O **Git aprimorado** está incluído no Lite e nos planos Torcedor, Ouro ou Node. Veja [Planos](./plans#feature-access).

## <a name="git-credentials"></a>Adicione o token do seu provedor

Você precisa de um token de acesso pessoal para fazer push e usar pull requests. Crie um pelo link abaixo e cole-o em **menu Git → Credenciais**.

| Provedor | Criar um token | Permissões a conceder |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">Criar token</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">Guia</a> | Escolha o repositório. O link já seleciona **Contents** e **Pull requests** (leitura e escrita) e **Metadata** (leitura). |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">Criar token</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">Guia</a> | O link já seleciona `api`. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">Criar token</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">Guia</a> | Escolha **Create API token with scopes → Bitbucket** e selecione `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket` e `write:pullrequest:bitbucket`. Entre com o e-mail da sua conta Atlassian. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">Guia</a> | Em **User settings → Personal access tokens → New Token**, escolha a organização e selecione **Code (Read & write)**. |

## <a name="pull-request-management"></a>Pull requests

Funciona com GitHub.com, GitLab.com (merge requests), Bitbucket Cloud e Azure DevOps. Requer o [Git aprimorado](#enhanced-git-integration).

**Criar uma:**

1. Faça commit do seu trabalho em uma branch. Faça fetch da branch de destino.
2. Abra **menu Git → Criar pull request** e escolha o remoto, as credenciais e a branch de destino. Se a branch ainda não foi enviada, toque em **Empurrar (Push)**.
3. Escreva um título e uma descrição, ou toque em **Gerar com IA** para redigi-los a partir dos seus commits.
4. Toque em **Criar pull request**.

**Revisar e mesclar:**

1. Abra **menu de branches → Pull Requests** e escolha o remoto e as credenciais.
2. Selecione uma solicitação para ver os detalhes. Toque em um arquivo alterado para ver o diff dele.
3. Toque em **Mesclar** ou **Fechar**. As regras do seu provedor continuam valendo: revisões obrigatórias, verificações e proteção de branch. Rascunhos e solicitações com conflitos não podem ser mesclados aqui.

Toque em **Atualizar** para recarregar. Para revisões e verificações, siga o link para o provedor.

Se algo falhar por causa de permissões, atualize seu token (veja [acima](#git-credentials)) e tente de novo. Seu rascunho é mantido.

> **Gerar com IA** usa seus [créditos de IA](./plans#ai), ou ouro se seus créditos acabarem. No Lite, usa um [agente local](./cli-acp).

## <a name="commit-diffs"></a>Diffs de commits

Abra **Git → Histórico** e selecione um commit (ou mantenha-o pressionado e escolha **Ver commit**). Você verá os arquivos adicionados, modificados e excluídos. Toque em um arquivo para compará-lo com o commit pai. Isso não altera seus arquivos de trabalho. Arquivos binários não podem ser mostrados como diffs.

## <a name="merge-conflict-resolution"></a>Resolver conflitos de merge

1. Abra um arquivo em conflito na lista de alterações do Git.
2. Em cada conflito, toque em **Aceitar Atual**, **Aceitar Recebida** ou **Aceitar Ambas**, ou edite o arquivo manualmente.
3. Quando não restarem marcadores de conflito, toque em **Marcar como resolvido** para adicionar o arquivo ao stage.
4. Faça o commit do merge.

Em telas de toque, mantenha pressionados os arquivos e as entradas do Git para ver mais ações.

## <a name="git-limitations"></a>Limitações

<a name="git-limitations-overview"></a>

| Onde está o seu projeto | Engine do Git | Limites |
| --- | --- | --- |
| App Android ou iOS (incluindo Lite e NodeJS) | libgit2 nativo | O projeto precisa estar no armazenamento do dispositivo. Repositórios muito grandes podem esgotar a memória ou o disco. |
| Navegador ou editor incorporado | [isomorphic-git](https://isomorphic-git.org/) | Limitado pela memória e pelo armazenamento do navegador. Repositórios grandes podem falhar ao clonar. |
| Projeto remoto (Spck CLI) | O Git instalado naquele computador | Nenhum imposto pelo Spck. Usa o Git, o disco e as configurações daquele computador. |

- <a name="git-limitations-memory"></a>**"Native Git requires a device folder":** o projeto está no armazenamento interno do app. Mova-o para o armazenamento do dispositivo.
- **Repositórios grandes:** use um clone raso (shallow clone) ou trabalhe pelo Spck CLI.
- <a name="git-limitations-symlinks"></a>**Links simbólicos:** projetos locais guardam links simbólicos em uma forma emulada, que algumas ferramentas de build não entendem. Use um projeto remoto se você precisa de links simbólicos reais.
- **Pull requests** vão direto para a API do seu provedor com o token que você salvou.

## <a name="git-limitations-cli"></a>Use o Spck CLI para repositórios grandes

Para repositórios grandes, links simbólicos reais ou comandos Git que o editor não oferece, abra o projeto pelo [Spck CLI](./cli-start). O Git passa a rodar naquele computador, com a memória, o disco e as ferramentas dele, e você continua usando tudo pelo celular. Uma conta Spck grátis tem 30 minutos por dia; veja [Planos](./plans#feature-access).

<a name="git-related-guides"></a>
