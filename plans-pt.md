# <a name="plans"></a>Planos e Ouro

O Spck Editor é grátis. As assinaturas adicionam recursos, créditos de IA e ouro diário. Você as compra no app Spck Editor para iOS ou Android; elas renovam todo mês e você cancela na sua loja de aplicativos. Veja os preços em [spck.io/pricing](https://spck.io/pricing).

> **"Ouro" tem dois sentidos.** **Ouro** é o plano de assinatura mais alto. **Ouro** também é a moeda do app (moedas de ouro), que toda conta tem. Esta página trata dos dois.

## <a name="feature-access"></a>O que cada plano inclui

Cada plano inclui tudo o que o plano à esquerda oferece.

| | Grátis | Torcedor | Ouro |
| --- | :---: | :---: | :---: |
| Edição, autocompletar, Git, pesquisa, projetos ilimitados | ✓ | ✓ | ✓ |
| [Pull requests e diffs de commits](./git-support#enhanced-git-integration) | — | ✓ | ✓ |
| [Teclado Preditivo](./editor-lite#predictive-keyboard) e Paleta de comandos | — | ✓ | ✓ |
| [Snippets personalizados](./custom-snippets) | — | — | ✓ |
| [Créditos de IA](#ai) por mês | — | 500 | 1.250 |
| [Moedas de ouro](#gold) por dia | — | +15 | +40 |
| Tempo de [Spck CLI](./cli-start) | 30 min/dia | Ilimitado | Ilimitado |
| CLIs conectadas ao mesmo tempo | 1 | 2 | 5 |
| [Via Rápida](./cli#fast-lane) | — | ✓ | ✓ |

Seu plano pertence à sua conta Spck, então funciona em todos os dispositivos em que você entrar.

### <a name="other-apps"></a>Lite e Spck for NodeJS

Estes são apps separados:

- **[Spck Editor Lite](./editor-lite)** (compra única): pull requests, diffs de commits, Teclado Preditivo, Paleta de comandos e Snippets personalizados, além do tema Neon e do plano de fundo Flow. Não precisa de conta nem de assinatura para projetos locais. O Lite não tem créditos de IA nem ouro; o Chat de IA dele funciona apenas com [agentes locais](./cli-acp).
- **Spck for NodeJS** (Android, mensal ou vitalício): um terminal com Node.js e npm, além de pull requests e diffs de commits. A assinatura Node também dá tempo de CLI ilimitado, com 1 CLI por vez.

### <a name="remote-projects"></a>Projetos remotos no Lite

O Lite pode abrir projetos no seu computador ou em um servidor pelo [Spck CLI](./cli-start). O Lite não tem login, então os limites vêm da conta Spck **em que a CLI está conectada**:

- **Conta grátis:** 30 minutos por dia, 1 CLI por vez.
- **Torcedor ou Ouro** (comprado no app Spck Editor completo): tempo ilimitado, mais CLIs e Via Rápida.

Os projetos locais e o Git no Lite continuam incluídos na compra única.

## <a name="ai"></a>Créditos de IA

Os recursos de IA na nuvem (Chat de IA, Criar com IA, rascunhos de PR) usam créditos. Existem dois tipos:

| | Créditos mensais | Créditos extras |
| --- | --- | --- |
| Como obter | Torcedor: 500, Ouro: 1.250 por mês | Compre com [moedas de ouro](#gold): 1 moeda de ouro = 1 crédito |
| Créditos não usados | Voltam à sua cota a cada renovação; não acumulam | Nunca expiram |
| Sem assinatura | Não podem ser usados | Continuam funcionando |

O painel da conta mostra os dois saldos e quando os créditos mensais são renovados. Os [agentes locais](./cli-acp) (Claude Code, Codex, Gemini CLI) não usam créditos; quem cobra é o seu provedor de IA.

## <a name="gold"></a>Moedas de ouro

O ouro é a moeda do Spck dentro do app. Você tem um único saldo, vinculado à sua conta e igual em todos os dispositivos. Ele aparece no painel da conta.

### <a name="earn-gold"></a>Ganhar ouro

| Como | Quantidade |
| --- | --- |
| Criar uma conta | 30 moedas de ouro |
| Assinatura Torcedor | +15 moedas de ouro por dia (cerca de 450 por mês) |
| Assinatura Ouro | +40 moedas de ouro por dia (cerca de 1.200 por mês) |
| Gorjetas em comentários nos seus labs | Metade de cada gorjeta. Resgate na página do lab aceitando os comentários. |
| Clones pagos dos seus labs | 1 moeda de ouro cada, quando você ativa **Exigir ouro para clonar** |

O ouro diário é adicionado quando você abre o Spck Editor com a assinatura ativa. Os dias perdidos são adicionados na próxima vez, até 30 dias para trás.

O ouro não pode ser comprado com dinheiro.

### <a name="spend-gold"></a>Gastar ouro

| Com | Custo |
| --- | --- |
| Um comentário com gorjeta no lab de alguém | 2, 10, 30, 50 ou 100 (você escolhe) |
| Promover um lab | 25 (1 dia), 60 (3 dias) ou 120 (7 dias) |
| Publicar uma cópia de outro lab ou um projeto importado | 40 |
| Clonar um lab que exige ouro | 2 |
| Mudar seu nome de usuário | 50 |
| Créditos de IA extras | 1 por crédito |
| Criar com IA ou rascunho de PR, quando seus créditos acabam | Cobrado por solicitação, conforme o modelo. Reembolsado se a solicitação falhar. |

Metade de cada gorjeta e taxa de clone vai para o autor; a outra metade é removida para limitar o spam.

## <a name="subscription-ends"></a>Quando uma assinatura termina

| | O que acontece |
| --- | --- |
| **Moedas de ouro** | **Você mantém seu saldo** e ainda pode gastá-lo. O ouro diário para. |
| Créditos de IA extras | Mantidos, e continuam funcionando. |
| Créditos de IA mensais | Param de funcionar. |
| Recursos do plano | São desativados: pull requests e diffs de commits, Teclado Preditivo, Paleta de comandos, adicionar ou editar Snippets personalizados e Via Rápida. |
| Snippets personalizados | Os snippets que você salvou ficam no seu dispositivo e continuam aparecendo no autocompletar. |
| Spck CLI | Volta aos limites grátis: 30 minutos por dia, 1 CLI por vez. |
| Projetos e arquivos | Não são afetados. |

Abra o Spck Editor antes de a assinatura terminar para receber o ouro diário que ficou para trás. Se você assinar de novo depois, o ouro diário recomeça a partir desse dia; os dias sem assinatura não são pagos.

Excluir sua conta Spck exclui o seu ouro.

## <a name="faq"></a>Perguntas frequentes

**Meu ouro é mantido depois que a assinatura termina?** Sim. As moedas de ouro nunca expiram, e você pode gastá-las sem assinatura. Só o ouro diário para.

**Os créditos de IA mensais acumulam?** Não. Eles voltam à cota do seu plano todo mês. Para guardar créditos, converta ouro em créditos extras, que nunca expiram.

**O ouro funciona em todos os meus dispositivos?** Sim. Ele fica guardado na sua conta. Entre com a mesma conta.

**Posso comprar ouro?** Não. Você o recebe de uma assinatura ou de gorjetas e clones dos seus labs.

**A compra do Lite inclui uma assinatura?** Não. O Lite é uma compra única. Os projetos remotos usam o plano da conta em que a CLI está conectada: contas grátis têm 30 minutos por dia. Veja [acima](#remote-projects).
