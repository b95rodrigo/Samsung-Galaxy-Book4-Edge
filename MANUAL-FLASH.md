# Como preparar manualmente o pendrive ARM64 — NP940XMA-KB1CA

Este documento descreve como formatar manualmente seu pendrive para copiar o conteúdo de um arquivo Windows.iso para ele.

Use um pendrive USB-C (ou adaptador de dados), de 16 GB ou mais. O notebook utiliza UEFI ARM64; o pendrive precisa conter o arquivo de boot ARM64 e não pode usar arquivos x64.

## Formatar o pendrive

> [!CAUTION]
> O comando `clean` apaga a tabela de partições do disco selecionado. Faça backup do pendrive, desconecte outros discos externos e confirme o disco por tamanho e pelo comando `detail disk` antes de continuar. Nunca selecione o armazenamento interno.

1. Abra o *Prompt de Comando* como administrador.  
    Você pode clicar com o botão direito no menu Iniciar e selecionar `Terminal (Admin)` (Terminal — Administrador).

    [<img src="./images/StartMenuTerminalAsAdmin.png" width="25%" />](./images/StartMenuTerminalAsAdmin.png)

2. Formate o pendrive manualmente:

    ```bat
    diskpart
    list disk
    select disk x
    detail disk
    clean
    convert GPT
    create partition primary
    format fs=fat32 quick
    assign letter=X
    exit
    ```

> [!IMPORTANT]  
> Utilize `create partition primary size=30000` acima se a capacidade do seu pendrive for superior a 32 GB.

> [!CAUTION]  
> Execute as linhas individualmente. `list disk` mostra os discos; substitua `x` pelo número do pendrive em `select disk x`. Confira `detail disk` antes de executar `clean`. Se X estiver em uso, atribua outra letra.

## Copiar os arquivos para o pendrive

> [!IMPORTANT]  
> O sistema de arquivos FAT32 só permite armazenar arquivos de até 4 GB. Se você seguiu o tutorial principal, poderá continuar, pois o arquivo `sources\install.wim` já foi dividido anteriormente.

> [!TIP]  
> Seu pendrive será montado como `X:\` se você tiver executado os comandos acima.

### A partir de um diretório

1. Abra o diretório que contém os arquivos da ISO.  
    <sup>Se você seguiu o tutorial principal, eles estarão em `C:\WinIso\Setup`</sup>

2. Copie todos os arquivos desse diretório para o pendrive.

### A partir de uma ISO

- Utilizando o Explorador de Arquivos do Windows:

    1. Monte o arquivo Windows.iso utilizando o Explorador de Arquivos.

        Você pode clicar com o botão direito no arquivo ISO e selecionar `Open with > Windows Explorer` (Abrir com > Windows Explorer) no menu de contexto.

    2. Copie todos os arquivos da unidade montada para o pendrive.

- Utilizando o [7-Zip](https://7zip.rnbastos.com/):

    1. Abra o arquivo Windows.iso utilizando o Gerenciador de Arquivos do 7-Zip.

        Você pode clicar com o botão direito no arquivo ISO e selecionar `Open with > 7-Zip File Manager` no menu de contexto.  
        Você também pode utilizar `7-Zip > Open archive` (Abrir arquivo) ou `7-Zip > Extract files...` (Extrair arquivos...).
    
    2. Extraia os arquivos para o pendrive.

## Verificação final

Confirme que o pendrive contém `EFI\BOOT\BOOTAA64.EFI`, `sources\boot.wim` e `sources\install.swm` (e demais segmentos, se houver). Caso tenha usado uma imagem WIM não dividida, ela precisa caber no limite FAT32. Ejete o pendrive com segurança e siga [a instalação](README.md#instalar-o-windows).
