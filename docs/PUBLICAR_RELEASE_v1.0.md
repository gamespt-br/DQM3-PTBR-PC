# Checklist de publicação — GitHub Release v1.0

Repositório: `gamespt-br/DQM3-PTBR-PC`

## Antes de publicar

- [ ] Revisar e mesclar o pull request de documentação para `main`.
- [ ] Confirmar que a página README descreve o MSI (e não o antigo ZIP manual).
- [ ] Confirmar o SHA-256 do MSI local antes do upload.
- [ ] Não anexar o arquivo `.wixpdb`.
- [ ] Não incluir arquivos originais do jogo Steam, backups pessoais, logs ou diretórios de build.

## Criar a Release

1. Abra `https://github.com/gamespt-br/DQM3-PTBR-PC/releases`.
2. Selecione **Draft a new release**.
3. Escolha/crie a tag `v1.0` apontando para `main`.
4. Use o título `DQM3 PT-BR — Tradutor v1.0`.
5. Copie o conteúdo de `RELEASE_NOTES_v1.0.md` para a descrição da Release.
6. Anexe **somente** `DQM3_PTBR_Tradutor_v1.0.msi` e `DQM3_PTBR_Tradutor_v1.0_SHA256.txt`.
7. Não anexe `DQM3_PTBR_Tradutor_v1.0.wixpdb`.
8. Publique a Release.
9. Depois de publicar, teste os links de download e confira o hash do arquivo baixado.

## Arquivos verificados para a Release v1.0

- MSI: `DQM3_PTBR_Tradutor_v1.0.msi`
- SHA-256: `323a4b7b3867b2706ceed693e3b471e7bc794b03963924abd3f35aa9df361a4d`
- Arquivo auxiliar não publicado: `DQM3_PTBR_Tradutor_v1.0.wixpdb`

O `.wixpdb` pode permanecer no arquivo privado de desenvolvimento para diagnóstico e recompilações.
