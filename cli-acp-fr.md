# <a name="ai-coding-agents-acp"></a>Agents IA de code sur mobile (ACP)

Lancez **Claude Code**, **OpenAI Codex** ou **Gemini CLI** sur votre ordinateur et pilotez-le depuis le **chat IA** de Spck Editor sur votre téléphone. L’agent travaille sur vos vrais fichiers, avec votre propre abonnement IA. Spck CLI transporte les messages grâce au protocole ouvert [Agent Client Protocol (ACP)](https://agentclientprotocol.com/).

![Pilotage de Claude Code depuis un téléphone via le chat IA de Spck Editor](https://docs.spck.io/assets/gifs/acp-ai.gif)

<a name="acp-overview"></a>

## <a name="acp-installation"></a>Configuration

1. **Installez et démarrez [Spck CLI](./cli-start)** dans le dossier de votre projet (version 0.8.0 ou ultérieure).
2. **Connectez-vous à l’agent** sur le même ordinateur, avec le même compte utilisateur que celui qui exécute la CLI :

   | Agent | Installation | Connexion |
   | --- | --- | --- |
   | Claude Code | Inclus avec Spck CLI | `claude` |
   | OpenAI Codex | Inclus avec Spck CLI | `codex login` |
   | Gemini CLI | [Installer `gemini`](https://github.com/google-gemini/gemini-cli) | `gemini` |

3. **Connectez Spck Editor** à la CLI, ouvrez le **chat IA** et choisissez l’agent dans le sélecteur.

Le tableau de bord liste les agents qu’il a trouvés. Appuyez sur `l` pour plus de détails s’il en manque un.

<a name="acp-supported-agents"></a><a name="acp-authentication"></a>

Chaque agent conserve sa propre connexion sur votre ordinateur. Spck Editor ne voit jamais ces identifiants. Si vous changez de machine, reconnectez-vous sur la nouvelle.

## <a name="acp-billing"></a>Facturation et limites

L’utilisation des agents est facturée par votre fournisseur d’IA (Anthropic, OpenAI ou Google), pas par Spck. Spck ne facture rien de plus et n’utilise pas votre quota IA Spck pour les chats ACP.

> **Claude Code :** quand Claude Code est piloté par un outil tiers comme Spck Editor, Anthropic le décompte sur une **limite d’utilisation distincte** de celle de vos sessions `claude` interactives. Vous pouvez épuiser l’une alors que l’autre a encore de la marge. Consultez `/usage` dans `claude`, la [console Anthropic](https://platform.claude.com/usage) et les [coûts de Claude Code](https://code.claude.com/docs/en/costs).

- **Codex :** utilise votre connexion ChatGPT ou votre clé d’API OpenAI, avec les mêmes limites que lorsque vous lancez `codex` vous-même.
- **Gemini CLI :** utilise votre compte Google ou votre clé d’API Gemini. Consultez les [limites de débit de Gemini](https://ai.google.dev/gemini-api/docs/rate-limits).

**Formule Spck :** un compte gratuit (30 minutes de CLI par jour) suffit, dans l’application complète comme dans Lite. Consultez [Formules](./plans#feature-access).

## <a name="acp-vs-server-routed"></a>Agent local ou chat IA dans le cloud

| | Chat IA dans le cloud (sans CLI) | Agent local (ACP) |
| --- | --- | --- |
| S’exécute sur | Les serveurs de Spck | Votre ordinateur |
| Fichiers | Le projet de l’éditeur | Les vrais fichiers sous la racine de la CLI |
| Payé avec | Le quota IA de votre formule Spck | Votre compte chez le fournisseur d’IA |
| Nécessite que la CLI tourne | Non | Oui |
| Demandes d’autorisation sur votre téléphone | Si nécessaire | Oui |

Les deux lisent un fichier `AGENTS.md` à la racine du projet : vous pouvez ainsi donner des instructions permanentes au chat. Les agents locaux le lisent eux-mêmes ; le chat dans le cloud l’ajoute à chaque prompt (jusqu’à 20 000 caractères).

Vous pouvez passer de l’un à l’autre à tout moment dans le chat IA.

## <a name="acp-configuration"></a>Désactiver ACP

ACP est activé par défaut. Pour empêcher Spck Editor d’exécuter des agents sur un ordinateur, appuyez sur `a` dans le tableau de bord ou définissez :

```json
{ "acp": { "enabled": false } }
```

Les agents sont détectés à chaque démarrage de la CLI. Gemini CLI n’apparaît que si `gemini` est installé.

## <a name="acp-tmux"></a>Sessions de longue durée

Si la connexion est coupée, l’agent continue de tourner et le chat se met à jour quand vous vous reconnectez. En revanche, fermer le terminal de la CLI arrête tout. Pour les tâches longues, démarrez la CLI dans [tmux](./tmux), ou exécutez-la comme [service Linux](./claude-skill).

## <a name="acp-faq"></a>FAQ

**Puis-je utiliser Claude Code sur mon téléphone ?** Oui. Connectez-vous avec `claude` sur votre ordinateur, lancez `spck`, connectez-vous depuis Spck Editor et choisissez Claude Code dans le chat IA.

**Puis-je exécuter l’agent sur un serveur plutôt que sur mon ordinateur portable ?** Oui. Toute machine Linux ou macOS qui exécute Spck CLI convient.

**Est-ce que cela fonctionne avec Lite ?** Oui. Dans Lite, le chat IA n’utilise que des agents locaux. Laissez la [vérification de l’utilisateur](./cli-config#user-authentication) désactivée : Lite ne peut pas se connecter quand elle est activée.

## <a name="acp-troubleshooting"></a>Dépannage

| Problème | Solution |
| --- | --- |
| Agent absent du chat IA | Installez-le (Gemini uniquement), connectez-vous à celui-ci et vérifiez qu’ACP est activé (`a` dans le tableau de bord). Redémarrez la CLI. |
| « ACP agent requires authentication » | Lancez la connexion de l’agent sur l’ordinateur de la CLI : `claude`, `codex login` ou `gemini`. |
| La session ne démarre pas | Même chose que ci-dessus. Vérifiez ensuite les journaux dans `.spck-editor/logs/`. |
| Erreurs de limite de débit | Le message vient de votre fournisseur d’IA. Consultez sa page d’utilisation. Pour Claude Code, pensez à la [limite distincte](#acp-billing). |
| La CLI plante pendant un chat | Lancez `tail -f .spck-editor/logs/spck-*.log` pendant que vous reproduisez le problème, et envoyez la sortie à [support@spck.io](mailto:support@spck.io). |
| L’agent modifie des fichiers hors du projet | Les agents sont limités au dossier racine de la CLI. Signalez-le-nous, et restreignez l’accès avec `spck --root`. |
