# Pacote de drivers para Windows

Este documento descreve como obter um pacote de drivers para seu dispositivo Samsung, a fim de criar posteriormente um pendrive inicializável com os drivers pré-instalados. Recomendo obter o pacote de drivers no [site da Samsung](#usar-o-pacote-de-drivers-da-qualcomm), mas também vale a pena criar um pacote adicional diretamente no dispositivo de destino antes de restaurar o Windows.

## Como encontrar o número do modelo do seu dispositivo

> [!NOTE]  
> Isso não é necessário se você quiser criar um pacote de drivers manualmente.

- O número está impresso em letras pequenas na parte traseira do dispositivo, antes do número de série.

- No dispositivo, no aplicativo `Samsung Settings`, na página `About` (Sobre), na parte superior, ao lado de **Model number** (Número do modelo).

    [<img src="./images/driver_pack/SamsungSettingsAboutPage.png" width="60%" />](./images/driver_pack/SamsungSettingsAboutPage.png)

- No dispositivo, no aplicativo `System Information` (Informações do Sistema), pressione `CTRL+R`, digite `msinfo32` e pressione Enter.  
    Na página `System Summary` (Resumo do Sistema), você encontrará o número do modelo ao lado de **BaseBoard Product** (Produto da Placa Base).

    [<img src="./images/driver_pack/SystemInformation.png" width="60%" />](./images/driver_pack/SystemInformation.png)

- No dispositivo, na UEFI (pressione a tecla `F2` durante a inicialização), também conhecida como BIOS, clique em `More System Information` na página `SysInfo`.
    Você encontrará o número do modelo ao lado de **BaseBoard Product**.

## Usar o pacote de drivers da Qualcomm

1. Acesse a [Central de Downloads dos Samsung Galaxy Books](https://www.samsung.com/global/galaxybooks-downloadcenter/).

2. Na parte superior da página, selecione o país onde você comprou o dispositivo.

    É possível que você **NÃO** encontre seu dispositivo se o país selecionado não corresponder à origem do aparelho.

    [<img src="./images/driver_pack/DownloadCenter_Step_1.png" width="60%" />](./images/driver_pack/DownloadCenter_Step_1.png)

3. Selecione `Galaxy Book4 Edge` na primeira lista suspensa  
    e o modelo específico do seu dispositivo na segunda lista.

    [<img src="./images/driver_pack/DownloadCenter_Step_2.png" width="60%" />](./images/driver_pack/DownloadCenter_Step_2.png)

4. Clique no botão para selecionar o dispositivo. Você deverá ser redirecionado à página de downloads do seu modelo.  
    No meu caso, o dispositivo era o [NP750XQA-KB1DE](https://www.samsung.com/global/galaxybooks-downloadcenter/model/?modelCode=NP750XQA-KB1DE&siteCode=de).

5. Baixe o arquivo **Qualcomm - Windows Driver Pack**.

    [<img src="./images/driver_pack/DownloadCenter_Step_3.png" width="60%" />](./images/driver_pack/DownloadCenter_Step_3.png)

> [!CAUTION]  
> **NÃO** baixe o *PE DriverPack*. Ele **NÃO** vai funcionar. Não perca seu tempo como eu perdi.

6. Extraia os drivers para `C:\WinIso\DriverPack`  
    <sup>Crie o diretório caso ele não exista</sup>

    [<img src="./images/driver_pack/Drivers.png" width="60%" />](./images/driver_pack/Drivers.png)

> [!WARNING]  
> Você pode utilizar qualquer caminho de diretório, mas lembre-se de que as instruções do tutorial principal pressupõem que os drivers estejam em `C:\WinIso\DriverPack`.

## Criar um pacote de drivers manualmente

Estas instruções devem ser executadas no dispositivo de destino antes da instalação e só são possíveis se você conseguir iniciar e utilizar o Windows nele. Em um dispositivo novo, basta avançar pela instalação padrão do Windows. Ainda é possível [utilizar uma conta offline](https://ss64.com/nt/syntax-oobe.html) no Windows 11 Home, do qual o script `oobe\bypassnro` foi removido.

O *comando dism* de exportação encontrou 340 drivers no meu dispositivo de destino.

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

4. Copie a pasta de drivers `C:\Drivers` para um local de backup, que também pode estar em um disco rígido externo ou pendrive.
