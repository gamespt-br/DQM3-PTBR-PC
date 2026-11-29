# Instalação e restauração — DQM3 PT-BR v1.0

## Requisitos

- Windows 64 bits.
- Uma cópia legítima de DRAGON QUEST MONSTERS: The Dark Prince para PC/Steam.
- Conexão com a Steam e instalação do jogo em uma biblioteca local.

O usuário final não precisa instalar Python, .NET, WiX ou bibliotecas de desenvolvimento. Esses componentes não são pré-requisitos para executar o MSI distribuído.

## Instalar o gerenciador

1. Baixe `DQM3_PTBR_Tradutor_v1.0.msi` na página [Releases](https://github.com/gamespt-br/DQM3-PTBR-PC/releases).
2. (Recomendado) Confira o hash SHA-256 usando o arquivo `DQM3_PTBR_Tradutor_v1.0_SHA256.txt` disponibilizado com o MSI.
3. Execute o MSI e leia o aviso de projeto comunitário, independência e direitos autorais.
4. Conclua o assistente do Windows Installer.
5. Na tela final, mantenha selecionada a opção para abrir o gerenciador DQM3 PT-BR.

O MSI instala o gerenciador em Arquivos de Programas e cria um atalho no Menu Iniciar. A instalação do gerenciador, por si só, ainda não modifica os arquivos do jogo.

## Instalar a tradução

1. Feche o jogo.
2. Abra **DQM3 PT-BR — Gerenciador** pelo Menu Iniciar (ou pela opção de abertura no final do MSI).
3. Clique em **Instalar tradução PT-BR**.
4. O gerenciador localiza a instalação Steam, verifica a compatibilidade e cria ou valida o backup dos arquivos originais.
5. Aguarde o progresso e a mensagem de conclusão. Não feche o gerenciador nem desligue o computador durante a operação.
6. Ao iniciar um **jogo novo**, selecione **Espanhol (Español)** na tela de idioma. Essa seleção é necessária para a tradução funcionar.

O backup original é guardado em `Documentos\\DQM3_PTBR_Backups`, usando a pasta Documentos configurada no Windows para a conta atual (inclusive quando ela é redirecionada para o OneDrive). O caminho pode variar de computador para computador.

## Desinstalar somente a tradução e restaurar o jogo original

1. Feche o jogo.
2. Abra o gerenciador DQM3 PT-BR.
3. Clique em **Desinstalar tradução (Restaurar arquivos originais Steam)**.
4. Confirme a operação.
5. Aguarde a validação do backup, a restauração dos arquivos originais e a conferência final dos hashes.
6. Só considere a restauração concluída quando o gerenciador informar sucesso.

Essa operação remove a tradução do jogo, mas mantém o gerenciador instalado. Os backups pessoais são preservados.

## Desinstalar o gerenciador

Depois de restaurar os arquivos originais do jogo, abra **Configurações do Windows → Aplicativos → Aplicativos instalados**, localize **DQM3 PT-BR — Tradutor v1.0** e selecione **Desinstalar**.

**Importante:** remover o gerenciador pelo Windows não é a mesma coisa que remover a tradução. Se a tradução ainda estiver aplicada, abra o gerenciador e use primeiro **Desinstalar tradução**. Não apague a pasta `Documentos\\DQM3_PTBR_Backups` até confirmar que a restauração foi concluída e que não precisa mais dos backups.

## Problemas comuns

- **O gerenciador não encontra o jogo:** confirme que a Steam está instalada, que o jogo está instalado pela Steam e que não há várias instalações compatíveis em bibliotecas diferentes. Se o gerenciador detectar ambiguidade ou versão não suportada, ele interrompe a operação para evitar alterar a instalação errada.
- **A instalação/restauração informa que o jogo está em execução:** feche o jogo e tente novamente.
- **A tradução não aparece:** confirme que, ao iniciar um jogo novo, foi escolhido **Espanhol (Español)**.
- **A restauração não concluiu:** não apague os backups. Guarde o registro da operação e procure ajuda na área de Issues do repositório.

## Aviso de direitos e independência

O tradutor é um projeto comunitário, gratuito, independente e não oficial. Não é afiliado, patrocinado, aprovado ou endossado pela Square Enix e não possui autorização ou licença oficial para a tradução ou distribuição de recursos de localização modificados. O MSI não inclui o jogo completo. Os direitos autorais, marcas e demais direitos sobre o jogo e seus elementos originais permanecem com a Square Enix e/ou os respectivos titulares e licenciantes. A gratuidade e este aviso não significam, por si só, autorização dos titulares nem eliminam eventuais questões de direitos autorais.
