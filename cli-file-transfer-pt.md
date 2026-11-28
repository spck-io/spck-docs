# <a name="cli-file-transfer"></a>Transferência de Arquivos entre celular e computador

<a name="overview"></a><a name="how-it-works"></a>

Com o [Spck CLI](./cli-start) em execução, a pasta do seu computador aparece no Spck Editor ao lado dos projetos do celular. Copie e cole arquivos ou pastas inteiras entre eles, em qualquer direção. Sem cabo, AirDrop ou armazenamento em nuvem.

As pastas são copiadas com tudo o que há dentro delas.

## <a name="desktop-to-mobile"></a>Computador → celular

1. No computador, inicie a CLI na pasta de origem da cópia: `spck --root ~/projects`
2. Conecte o Spck Editor a ela.
3. No projeto remoto, mantenha pressionado um arquivo ou uma pasta e toque em **Copiar**.
4. Abra um projeto no celular (ou crie um), mantenha pressionada a pasta de destino e toque em **Colar**.

## <a name="mobile-to-desktop"></a>Celular → computador

1. No computador, inicie a CLI na pasta de destino da cópia: `spck --root ~/Desktop/from-phone`
2. Conecte o Spck Editor a ela.
3. Em um projeto no celular, mantenha pressionado um arquivo ou uma pasta e toque em **Copiar**.
4. Abra o projeto remoto, mantenha pressionada a pasta de destino e toque em **Colar**.

<a name="transferring-projects"></a>Para copiar um projeto inteiro, copie a pasta raiz dele.

## <a name="tips"></a>Dicas

- **Arquivos grandes:** por padrão, a CLI aceita arquivos de até 10 MB. Aumente o limite com `filesystem.maxFileSize`, por exemplo `"200MB"`. Veja [Configuração](./cli-config#options).
- **Velocidade:** os arquivos são copiados um de cada vez, então muitos arquivos pequenos demoram mais que alguns grandes. Algumas centenas de arquivos de código costumam levar segundos em um Wi-Fi doméstico.
- **Várias pastas:** a CLI serve uma pasta. Execute uma segunda CLI com outro `--root` para ter as duas disponíveis ao mesmo tempo.
- **Segurança:** as transferências são criptografadas e assinadas como todo o tráfego da CLI. Veja [Segurança](./cli-config#security).
