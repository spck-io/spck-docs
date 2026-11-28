# <a name="screen-reader-support"></a>Suporte a leitores de tela (experimental)

O suporte a leitores de tela é **experimental**. Ele cobre os principais fluxos de edição, e os resultados variam conforme o dispositivo, o sistema operacional e o leitor de tela.

## <a name="screen-reader-activation"></a>Ativar

Ative o leitor de tela do seu dispositivo (TalkBack ou VoiceOver). Nos apps para Android e iOS, o Spck percebe e troca o arquivo aberto por um campo de texto acessível. Não há nenhuma configuração a mudar no Spck.

Nesse modo, você pode ler, selecionar e editar texto normalmente. O salvamento automático, desfazer e refazer continuam funcionando, e arquivos somente leitura continuam somente leitura. Desative o leitor de tela para voltar ao editor normal.

## <a name="screen-reader-navigation"></a>O que funciona

- Botões, abas, abas de arquivo, pesquisa e ações do Git têm rótulos no idioma do app.
- As linhas de arquivos e projetos podem ser abertas com o leitor de tela ou com um teclado. As pastas anunciam se estão expandidas.
- As letras de status do Git são lidas junto com os nomes dos arquivos, então você não depende das cores.
- As configurações anunciam seus rótulos e estados. Os formulários anunciam erros.
- As caixas de diálogo mantêm o foco dentro delas enquanto estão abertas e o devolvem ao fechar.

**Com um teclado físico:** **Tab** passa de um controle para outro, **Enter** ou **Espaço** ativa, **Esc** fecha menus, e **←** / **→** recolhem e expandem pastas.

## <a name="screen-reader-limitations"></a>Limitações

- O campo de texto acessível só é ativado nos apps para Android e iOS. O navegador e o editor incorporado não trocam automaticamente.
- Recursos avançados de edição e algumas outras telas podem não funcionar bem com todos os leitores de tela.

## <a name="screen-reader-feedback"></a>Enviar feedback

Se um controle não tiver rótulo, o foco se perder ou a leitura ou a edição não funcionar, envie um e-mail para [support@spck.io](mailto:support@spck.io). Inclua a versão do app, o dispositivo, a versão do sistema, o leitor de tela e os passos para reproduzir o problema.
