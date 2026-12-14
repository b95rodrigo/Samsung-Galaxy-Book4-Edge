# Windows 11 ARM64 — NP940XMA-KB1CA

Para o Samsung Galaxy Book4 Edge 14″ (NP940XMA-KB1CA), use uma ISO ARM64 (AArch64), não x64. O modelo foi vendido com Windows 11 Home; mantenha a edição correspondente à licença. Escolha Português (Brasil), independentemente da região de origem do hardware.

## Baixar uma ISO do Windows

> [!TIP]  
> Prefira a ISO ARM64 oficial da Microsoft, em Português (Brasil), de uma versão estável. Uma chave genérica não concede licença de outra edição. As fontes alternativas abaixo são apenas referências históricas e não foram homologadas neste modelo.

> [!NOTE]  
> O UUP dump não fornece diretamente um arquivo ISO. Você receberá um script que criará o arquivo ISO automaticamente. É possível personalizar o script até certo ponto, por exemplo, para integrar as atualizações disponíveis.

> [!WARNING]  
> No tutorial original, o instalador gerado pelo UUP dump falhou. Não há validação prática neste SKU. Se realmente quiser experimentar o UUP dump, certifique-se de editar o arquivo `ConvertConfig.ini` incluído. Defina `wim2swm=1`, `UpdtBootFiles=1` e `vwim2swm=1` para tornar a ISO final compatível com um pendrive FAT32 e utilizar os novos arquivos de inicialização UEFI CA 2023 (consulte KB5053484).

> [!TIP]  
> Você pode utilizar o script do *UUP dump* para instalar drivers automaticamente. Edite o arquivo `ConvertConfig.ini` incluído e defina `AddDrivers=1`. Crie o subdiretório `Drivers\ALL` e copie o conteúdo do seu pacote de drivers para ele.

- [Microsoft: Baixar o Windows 11 para computadores baseados em ARM](https://www.microsoft.com/pt-br/software-download/windows11arm64)  
    <sup>Download oficial do Windows 11 ARM64 pela Microsoft.</sup>

- [UUP dump: Build mais recente da versão pública](https://uupdump.net/fetchupd.php?arch=arm64&ring=retail)  
    <sup>Build atualizada mais recente para usuários comuns.</sup>

- [UUP dump: Build mais recente do canal Release Preview](https://uupdump.net/fetchupd.php?arch=arm64&ring=rp)  
    <sup>Builds confiáveis para experimentar antecipadamente a próxima versão. Ideais para testar lançamentos futuros.</sup>

- [UUP dump: Build mais recente do canal Beta](https://uupdump.net/fetchupd.php?arch=arm64&ring=wis)  
    <sup>Builds confiáveis com a maioria dos recursos futuros disponíveis. Ideais para quem deseja adotá-los antecipadamente.</sup>

- [UUP dump: Build mais recente do canal Dev](https://uupdump.net/fetchupd.php?arch=arm64&ring=wif)  
    <sup>Builds um pouco menos confiáveis, com novas ideias e recursos previstos para o longo prazo. Ideais para entusiastas.</sup>

- [UUP dump: Build mais recente do canal Canary](https://uupdump.net/fetchupd.php?arch=arm64&ring=canary)  
    <sup>Builds um pouco instáveis, com as alterações mais recentes da plataforma e recursos em estágio inicial. Ideais para usuários altamente técnicos.</sup>

- [archive.isdn.network](https://archive.isdn.network/artifacts/)  
    <sup>Aqui você encontra o Windows 11 IoT Enterprise LTSC 2024 para ARM64 e outros arquivos *.iso.</sup>

- [macOS: CrystalFetch](https://github.com/TuringSoftware/CrystalFetch)  
    <sup>Interface gráfica para macOS que permite criar uma ISO de instalação do Windows a partir do UUPDump.</sup>

## Conferir a mídia

Após extrair, confira `EFI\BOOT\BOOTAA64.EFI` e `sources\boot.wim`. O procedimento e o script deste repositório exigem `sources\install.wim`. Se a ISO contiver apenas `install.esd` ou arquivos `install*.swm`, não execute o script sem preparar um WIM ARM64 compatível. Verifique a arquitetura e os índices com DISM.

## Extrair os arquivos de uma ISO do Windows

- Utilizando o Explorador de Arquivos do Windows:

    1. Monte o arquivo Windows.iso utilizando o Explorador de Arquivos.

        Você pode clicar com o botão direito no arquivo ISO e selecionar `Open with > Windows Explorer` (Abrir com > Windows Explorer) no menu de contexto.

    2. Copie todos os arquivos da unidade montada para o diretório de destino.

- Utilizando o [7-Zip](https://www.7-zip.org):

    1. Abra o arquivo Windows.iso utilizando o Gerenciador de Arquivos do 7-Zip.

        Você pode clicar com o botão direito no arquivo ISO e selecionar `Open with > 7-Zip File Manager` no menu de contexto.  
        Você também pode utilizar `7-Zip > Open archive` (Abrir arquivo) ou `7-Zip > Extract files...` (Extrair arquivos...).
    
    2. Extraia os arquivos para o diretório de destino.
