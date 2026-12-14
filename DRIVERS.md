# Pacote de drivers ARM64 — NP940XMA-KB1CA

Este documento descreve como obter um pacote de drivers para seu dispositivo Samsung, a fim de criar posteriormente um pendrive inicializável com os drivers pré-instalados. Priorize a exportação dos drivers do próprio notebook enquanto funciona e consulte o [site da Samsung](#usar-o-pacote-de-drivers-da-qualcomm) para obter o pacote oficial do SKU canadense.

## Como encontrar o número do modelo do seu dispositivo

> [!NOTE]  
> Isso não é necessário se você quiser criar um pacote de drivers manualmente.

- O número está impresso em letras pequenas na parte traseira do dispositivo, antes do número de série.

- No dispositivo, no aplicativo `Samsung Settings`, na página `About` (Sobre), na parte superior, ao lado de **Model number** (Número do modelo).

    [<img src="./images/driver_pack/SamsungSettingsAboutPage.png" width="60%" />](./images/driver_pack/SamsungSettingsAboutPage.png)

- No dispositivo, no aplicativo `System Information` (Informações do Sistema), pressione `Win+R`, digite `msinfo32` e pressione Enter.  
    Na página `System Summary` (Resumo do Sistema), você encontrará o número do modelo ao lado de **BaseBoard Product** (Produto da Placa Base).

    [<img src="./images/driver_pack/SystemInformation.png" width="60%" />](./images/driver_pack/SystemInformation.png)

- No dispositivo, na UEFI (pressione a tecla `F2` durante a inicialização), também conhecida como BIOS, clique em `More System Information` na página `SysInfo`.
    Você encontrará o número do modelo ao lado de **BaseBoard Product**.

## Usar o pacote de drivers da Qualcomm

1. Acesse a [Central de Downloads dos Samsung Galaxy Books — Canadá (francês)](https://www.samsung.com/global/galaxybooks-downloadcenter/?siteCode=ca_fr).

2. O link já abre na região Canada/French (`ca_fr`). Confirme essa opção no seletor de país, mesmo que esteja usando o notebook no Brasil. Não selecione France/French, pois o SKU do notebook pertence ao Canadá.

    É possível que você **NÃO** encontre seu dispositivo se o país selecionado não corresponder à origem do aparelho.

    [<img src="./images/driver_pack/DownloadCenter_Step_1.png" width="60%" />](./images/driver_pack/DownloadCenter_Step_1.png)

3. Selecione `Galaxy Book4 Edge` na primeira lista suspensa  
    e selecione exatamente `NP940XMA-KB1CA` na segunda lista, ou pesquise diretamente pelo código. Na interface francesa, procure *Sélectionnez votre produit*.

    [<img src="./images/driver_pack/DownloadCenter_Step_2.png" width="60%" />](./images/driver_pack/DownloadCenter_Step_2.png)

4. Clique no botão para selecionar o dispositivo. Você deverá ser redirecionado à página de downloads do seu modelo.  
    O [suporte oficial NP940XMA-KB1CA — Canadá (francês)](https://www.samsung.com/ca_fr/support/model/NP940XMA-KB1CA/) é a referência para este modelo. As capturas abaixo são ilustrativas, provenientes de outro SKU.

5. Se estiver disponível para este SKU, baixe o **Qualcomm - Windows Driver Pack** ARM64. A página da central francófona foi verificada, mas o endereço direto do pacote deste SKU não pôde ser confirmado; se estiver ausente, utilize a exportação descrita abaixo. Na interface, procure a categoria de pilotes/drivers. Não utilize o pacote do modelo alemão NP750XQA-KB1DE nem de outros SKUs.

    [<img src="./images/driver_pack/DownloadCenter_Step_3.png" width="60%" />](./images/driver_pack/DownloadCenter_Step_3.png)

> [!CAUTION]  
> Não utilize o *PE DriverPack* como substituto do pacote completo de drivers do Windows. O tutorial original não obteve sucesso com ele; a compatibilidade neste SKU não foi testada.

6. Extraia os drivers para `C:\WinIso\DriverPack`  
    <sup>Crie o diretório caso ele não exista</sup>

    [<img src="./images/driver_pack/Drivers.png" width="60%" />](./images/driver_pack/Drivers.png)

> [!WARNING]  
> Você pode utilizar qualquer caminho de diretório, mas lembre-se de que as instruções do tutorial principal pressupõem que os drivers estejam em `C:\WinIso\DriverPack`.

## Criar um pacote de drivers manualmente

Estas instruções devem ser executadas no dispositivo de destino antes da instalação e só são possíveis se você conseguir iniciar e utilizar o Windows nele. Em um dispositivo novo, basta avançar pela instalação padrão do Windows. Ainda é possível utilizar uma conta offline, quando a versão e a configuração permitirem no Windows 11 Home, do qual o script `oobe\bypassnro` foi removido.

A quantidade de drivers exportados varia de acordo com a instalação. O DISM exporta pacotes de terceiros do Driver Store, não aplicativos Samsung nem uma imagem de recuperação completa.

1. Abra o *Prompt de Comando* como administrador.  
    Você pode clicar com o botão direito no menu Iniciar e selecionar `Terminal (Admin)` (Terminal — Administrador).

    [<img src="./images/StartMenuTerminalAsAdmin.png" width="25%" />](./images/StartMenuTerminalAsAdmin.png)

2. Crie uma pasta para os drivers:

    ```bat
    mkdir C:\Drivers
    ```

    Você pode utilizar qualquer caminho de diretório, mas lembre-se de que todas as instruções a partir daqui pressupõem que os drivers estejam em `C:\Drivers`.

3. Exporte os drivers para essa pasta:

    ```bat
    dism /Online /Export-Driver /Destination:"C:\Drivers"
    ```

4. Copie a pasta de drivers `C:\Drivers` para um dispositivo externo antes de formatar. No computador usado para montar a ISO, copie seu conteúdo para `C:\WinIso\DriverPack`.

5. Verifique se há arquivos INF nas subpastas e preserve toda a estrutura. Não misture pacotes de origem desconhecida. Para reinstalar os drivers exportados no Windows já iniciado, execute como administrador, se necessário:

    ```bat
    pnputil /add-driver "C:\Drivers\*.inf" /subdirs /install
    ```

6. Reinicie, execute o Windows Update e confira o Gerenciador de Dispositivos. Use o suporte Samsung Canadá para os aplicativos e firmware específicos do modelo.
