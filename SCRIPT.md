# Recriar o Windows.iso ARM64 — NP940XMA-KB1CA

Este documento descreve como utilizar o script Batch [rebuild-iso-with-drivers.cmd](rebuild-iso-with-drivers.cmd) incluído para recriar um arquivo Windows.iso com drivers pré-instalados e, em seguida, gravá-lo em um pendrive.

> [!TIP]  
> Se você tiver o [7-Zip](https://7zip.rnbastos.com/) instalado, também poderá deixar que o script extraia os arquivos, colocando a ISO no diretório raiz, ao lado do script: `C:\WinIso\Source.iso`. Assim, não será necessário extrair a ISO manualmente. Observe que o script excluirá primeiro o subdiretório `Setup`.

## Criar um pendrive inicializável

Utilize a ISO oficial ARM64 em PT-BR e o pacote de drivers do SKU canadense, preferencialmente exportado do próprio notebook. O script exige arquivos WIM e os arquivos de boot UEFI ARM64 da ISO original. Execute no Ambiente de Ferramentas de Implantação e Imagem em um Windows x64. O script não foi executado em hardware real neste projeto.

1. Crie o diretório `C:\WinIso`  
    <sup>Use este caminho para seguir os exemplos; reserve 30 GB livres ou mais</sup>

2. Crie os subdiretórios `DriverPack` e `Setup` dentro de `C:\WinIso`

3. Copie o conteúdo do seu [pacote de drivers](DRIVERS.md) para `C:\WinIso\DriverPack`  
    <sup>A estrutura de diretórios dentro desse subdiretório não importa</sup>

4. Copie o conteúdo da sua [ISO do Windows](WINDOWS.md) para `C:\WinIso\Setup`  
    <sup>Dentro do subdiretório, você deverá encontrar, por exemplo, `sources\install.wim`</sup>

5. Copie [rebuild-iso-with-drivers.cmd](rebuild-iso-with-drivers.cmd) para `C:\WinIso`

6. Inicie `Deployment and Imaging Tools Environment` (Ambiente de Ferramentas de Implantação e Imagem) como administrador  
    <sup>Você deverá encontrá-lo no menu Iniciar</sup>

    [<img src="./images/windows_adk/RunAsAdmin.png" width="50%" />](./images/windows_adk/RunAsAdmin.png)

    Se tiver dificuldade para encontrar esse atalho, execute o comando correspondente:
    ```bat
    cmd.exe /k "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\DandISetEnv.bat" 
    ```

7. Acesse `C:\WinIso`

    ```bat
    cd /d C:\WinIso
    ```

8. Execute `rebuild-iso-with-drivers.cmd` e confira se concluiu sem erros. O script verifica os arquivos de boot ARM64, usa saída DISM em inglês para identificar os índices em qualquer idioma e cria uma ISO UEFI. Se o arquivo `efisys.bin` estiver ausente, utilize o fluxo manual com a mídia ARM64 original.

> [!CAUTION]  
> Se o script falhar, recrie o subdiretório `Setup` para realizar uma reconstrução limpa. Isso não é necessário se você utilizar `Source.iso` em conjunto com o `7-Zip`.

9. Grave a ISO

    Não é obrigatório utilizar o [Rufus](https://rufus.ie/pt_BR/). Você também pode tentar gravar o pendrive manualmente, utilizando o diskpart e copiando os arquivos. Consulte [este manual](MANUAL-FLASH.md) para conhecer as etapas.

    1. Abra o Rufus
    2. Clique em `SELECT` (Selecionar) e abra `C:\WinIso\Windows.iso`
    3. Selecione `Standard Windows Installation` (Instalação padrão do Windows) em *Image option* (Opção da imagem)
    4. Selecione `GPT` e `UEFI (non CSM)` em *Partition scheme* (Esquema de partição) e *Target system* (Sistema de destino), respectivamente
    5. Selecione `FAT32` em *File system* (Sistema de arquivos)
    6. Clique em `START` (Iniciar)
    7. Se aparecer uma janela de opções `Windows User Experience` (Experiência do usuário do Windows), ajuste as opções conforme sua preferência e prossiga clicando em `OK`
    8. Clique em `OK` na janela de confirmação, caso o pendrive correto esteja selecionado
    9. Concluído

10. Concluído. Agora você pode [instalar o Windows](README.md#instalar-o-windows)
