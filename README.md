# Samsung Galaxy Book4 Edge 14″ — NP940XMA-KB1CA

Guia em português do Brasil para reinstalar o Windows 11 ARM64 no Samsung Galaxy Book4 Edge 14″ (NP940XMA-KB1CA), versão canadense. Adaptado do tutorial original para Snapdragon X Plus. A instalação neste SKU ainda precisa de validação prática.

## Especificações do modelo

| Componente | Especificação |
| --- | --- |
| Modelo | NP940XMA-KB1CA (Canadá) |
| Processador | Snapdragon X Elite X1E-80-100, 12 núcleos, até 3,4 GHz e boost de até 4,0 GHz |
| Arquitetura | ARM64 |
| GPU / NPU | Qualcomm Adreno / Hexagon |
| Memória | 16 GB LPDDR5X integrada |
| Armazenamento | 512 GB eUFS |
| Tela | 14″ Dynamic AMOLED 2X, 2880 × 1800, touch |
| Portas | 2 USB4 (USB-C), HDMI 2.1 e áudio de 3,5 mm |
| Rede | Wi-Fi 7 e Bluetooth 5.3 |
| Teclado | Canadense bilíngue (inglês/francês) |
| Sistema de fábrica | Windows 11 Home ARM64 |

Fontes: [ficha técnica Samsung Canadá (francês)](https://www.samsung.com/ca_fr/business/computers/galaxy-book/galaxy-book4-edge-14-inch-x-elite-80-16gb-512gb-np940xma-kb1ca/) e [suporte oficial do modelo (francês canadense)](https://www.samsung.com/ca_fr/support/model/NP940XMA-KB1CA/).

> [!IMPORTANT]  
> Se você estiver procurando a edição anterior deste tutorial, ou seja, a primeira edição,
> que exigia dois pendrives e uma configuração do WinPE, acesse a [branch winpe](../../tree/winpe).

> ESTE TUTORIAL É FORNECIDO "NO ESTADO EM QUE SE ENCONTRA", SEM GARANTIA DE QUALQUER TIPO, EXPRESSA OU IMPLÍCITA, INCLUINDO, SEM LIMITAÇÃO, AS GARANTIAS DE COMERCIABILIDADE, ADEQUAÇÃO A UMA FINALIDADE ESPECÍFICA E NÃO VIOLAÇÃO DE DIREITOS. EM NENHUMA CIRCUNSTÂNCIA OS AUTORES OU TITULARES DOS DIREITOS AUTORAIS SERÃO RESPONSÁVEIS POR QUALQUER RECLAMAÇÃO, DANO OU OUTRA RESPONSABILIDADE, SEJA EM AÇÃO CONTRATUAL, EXTRACONTRATUAL OU DE OUTRA NATUREZA, DECORRENTE DESTE TUTORIAL, DE SEU USO OU DE OUTRAS INTERAÇÕES COM ELE, OU A ELES RELACIONADA.

## Idioma e região dos links

As ferramentas e os documentos gerais são vinculados à versão em português do Brasil quando disponível. Para suporte, firmware, drivers e especificações deste SKU, utilize o Canadá em francês (Canada/French, `ca_fr`), e não a França nem o Brasil. Quando não houver uma versão localizada verificável, mantenha o endereço original do fornecedor.

- [Central de drivers Samsung — Canadá (francês)](https://www.samsung.com/global/galaxybooks-downloadcenter/?siteCode=ca_fr)
- [Suporte e manuais NP940XMA-KB1CA — Canadá (francês)](https://www.samsung.com/ca_fr/support/model/NP940XMA-KB1CA/)

## Requisitos

- Um computador funcional com Windows 11 x64 para preparar a mídia (o uso das ferramentas no próprio ARM64 ainda não foi testado neste projeto)

- 1 pendrive de 16 GB ou mais (32 GB recomendado), USB-C ou com adaptador de dados

- [Mídia de instalação do Windows](WINDOWS.md)

- [Pacote de drivers para Windows](DRIVERS.md)

- [Windows Assessment and Deployment Kit](ADK.md) (Windows ADK)  

- [Rufus](https://rufus.ie/pt_BR/) para criar um pendrive inicializável  
    <sup>Opcional; a cópia manual em FAT32 é uma alternativa. O Ventoy não foi homologado neste SKU.</sup>

> [!CAUTION]  
> O modelo NP940XMA-KB1CA de 14″ possui duas portas USB4 (USB-C), sem USB-A integrada. Utilize um pendrive USB-C ou adaptador USB-A para USB-C com suporte a dados. Mantenha o carregador na outra porta; se a mídia não for reconhecida, teste a outra porta ou outro adaptador.

## Antes de formatar

> [!CAUTION]
> Faça backup dos arquivos pessoais, exporte os drivers conforme [DRIVERS.md](DRIVERS.md) e guarde a chave de recuperação da criptografia de dispositivo/BitLocker fora do notebook. Excluir partições pode eliminar a recuperação de fábrica. Se disponível, avalie o Samsung Recovery antes de optar por instalação limpa.

- Confira a edição e a ativação em Configurações > Sistema > Ativação. Reinstale a edição licenciada (Home de fábrica).
- Confirme o código NP940XMA-KB1CA no produto da placa base em `msinfo32`.
- Utilize uma ISO oficial ARM64 em Português (Brasil). Na instalação, escolha o layout que corresponde às teclas físicas do teclado canadense; idioma de exibição e layout são independentes.

## Criar um pendrive inicializável

> [!TIP]  
> O repositório inclui um script Batch para automatizar este processo. Ele adiciona os drivers ao arquivo `boot.wim` e a todas as imagens do Windows dentro de `install.wim`. Se você instalou o [7-Zip](https://7zip.rnbastos.com/) no diretório padrão, ele também extrairá os arquivos da ISO de origem. Mais informações podem ser encontradas no documento [SCRIPT.md](SCRIPT.md).

1. Crie o diretório `C:\WinIso`  
    <sup>Os comandos usam este caminho; reserve pelo menos 30 GB livres, preferencialmente 40 GB</sup>

2. Crie os subdiretórios `DriverPack`, `Setup` e `Mount` dentro de `C:\WinIso`

3. Copie o conteúdo do seu [pacote de drivers](DRIVERS.md) para `C:\WinIso\DriverPack`  
    <sup>A estrutura de diretórios dentro desse subdiretório não importa</sup>

4. Copie o conteúdo da sua [ISO do Windows](WINDOWS.md) para `C:\WinIso\Setup`  
    <sup>Confira `sources\install.wim`, `sources\boot.wim` e `EFI\BOOT\BOOTAA64.EFI`. Não utilize mídia x64.</sup>

5. Inicie `Deployment and Imaging Tools Environment` (Ambiente de Ferramentas de Implantação e Imagem) como administrador  
    <sup>Você deverá encontrá-lo no menu Iniciar</sup>

    [<img src="./images/windows_adk/RunAsAdmin.png" width="50%"/>](./images/windows_adk/RunAsAdmin.png)

    Se tiver dificuldade para encontrar esse atalho, execute o comando correspondente:
    ```bat
    cmd.exe /k "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\DandISetEnv.bat" 
    ```

6. Adicione os drivers à imagem de instalação do Windows dentro de `sources\boot.wim`, no índice 2

    ```bat
    dism /Mount-Wim /WimFile:"C:\WinIso\Setup\sources\boot.wim" /Index:2 /MountDir:"C:\WinIso\Mount"

    dism /Image:"C:\WinIso\Mount" /Add-Driver /Driver:"C:\WinIso\DriverPack" /Recurse

    dism /Unmount-Wim /MountDir:"C:\WinIso\Mount" /Commit
    ```

7. Verifique os índices das imagens do Windows dentro de `sources\install.wim`  
    <sup>Você precisará do índice para a próxima etapa</sup>
    
    ```bat
    dism /English /Get-WimInfo /WimFile:"C:\WinIso\Setup\sources\install.wim"
    ```

    Esse comando deverá retornar uma saída semelhante a esta:

    ```
    Index : 1
    Name : Windows 11 Home
    Description : Windows 11 Home
    Size : 20.666.349.645 bytes
    ```

8. Adicione os drivers às imagens do Windows dentro de `sources\install.wim`  
    <sup>Você pode adicionar drivers a todos os índices, sem limitação</sup>

    Substitua `/Index:1` pelo índice real da edição licenciada (o exemplo acima é ilustrativo). Confirme também a arquitetura ARM64 na saída detalhada de DISM com `/Index:N`.

    ```bat
    dism /Mount-Wim /WimFile:"C:\WinIso\Setup\sources\install.wim" /Index:1 /MountDir:"C:\WinIso\Mount"

    dism /Image:"C:\WinIso\Mount" /Add-Driver /Driver:"C:\WinIso\DriverPack" /Recurse

    dism /Unmount-Wim /MountDir:"C:\WinIso\Mount" /Commit
    ```

9. Divida o arquivo `sources\install.wim` em vários arquivos `sources\install<N>.swm`  
    <sup>Adicionar drivers ao install.wim pode facilmente ultrapassar o limite de 4 GB por arquivo do FAT32</sup>

    Exclua o arquivo `install.wim` original somente após o DISM concluir a divisão com sucesso e confirmar a presença de `install*.swm`.

    ```bat
    dism /Split-Image /ImageFile:"C:\WinIso\Setup\sources\install.wim" /SWMFile:"C:\WinIso\Setup\sources\install.swm" /FileSize:3800

    del /s "C:\WinIso\Setup\sources\install.wim"
    ```

10. Recrie a ISO UEFI (opcional se copiar diretamente a pasta Setup ao pendrive)

    Confirme que `efi\microsoft\boot\efisys.bin` existe na mídia ARM64 original; caso contrário, utilize a cópia manual. Consulte as [opções do Oscdimg](https://learn.microsoft.com/pt-br/windows-hardware/manufacture/desktop/oscdimg-command-line-options?view=windows-11).

    ```bat
    oscdimg -m -o -u2 -udfver102 -pEF -e -b"C:\WinIso\Setup\efi\microsoft\boot\efisys.bin" -h "C:\WinIso\Setup" "C:\WinIso\Windows.iso"
    ```

11. Grave a ISO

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

12. Concluído

## Instalar o Windows

1. Desligue o computador de destino

2. Conecte o pendrive e outros dispositivos opcionais, como teclado e mouse

> [!CAUTION]  
> O modelo NP940XMA-KB1CA de 14″ possui duas portas USB4 (USB-C), sem USB-A integrada. Utilize um pendrive USB-C ou adaptador USB-A para USB-C com suporte a dados. Mantenha o carregador na outra porta; se a mídia não for reconhecida, teste a outra porta ou outro adaptador.

3. Ligue o computador e acesse o menu UEFI/BIOS pressionando repetidamente a tecla F2 quando aparecer o logotipo de inicialização da Samsung

> [!TIP]  
> Se o dispositivo continuar iniciando diretamente no Windows, existem duas maneiras de acessar o menu UEFI:  
> **1ª opção: Desativar a Inicialização Rápida do Windows**
> - Abra uma linha de comando como administrador
> - Execute `powercfg /h off` para desativar o recurso de hibernação
> - Volte à [etapa 1](#instalar-o-windows) acima
>
> **2ª opção: Reiniciar no menu de solução de problemas**
> - Abra o menu Iniciar
> - Clique no ícone de energia
> - Mantenha a tecla `Shift` pressionada e clique em `Reboot` (Reiniciar)
> - Aguarde até que o dispositivo reinicie no menu azul de solução de problemas.
> - Utilize as teclas de seta para selecionar `Troubleshoot` (Solução de Problemas — *Restaurar o PC ou ver opções avançadas*) e pressione Enter.
> - Selecione `Advanced options` (Opções avançadas) e pressione Enter.
> - Selecione `UEFI Firmware Settings` (Configurações de Firmware UEFI) e pressione Enter.
> - Pressione Enter novamente para reiniciar

4. No menu UEFI, configure o pendrive ARM64 como primeira opção de inicialização. Mantenha o Secure Boot ativado inicialmente:

    - Acesse o menu `Boot`
    - Clique em `Boot Device Priority >`
    - Selecione seu pendrive de instalação ARM64 ao lado de `Boot Option #1`
    - Clique no botão *Save* (Salvar) à direita
    - Confirme as alterações clicando em *OK*

5. O dispositivo deverá iniciar o instalador do Windows. Se houver erro de assinatura, recrie a mídia com ISO oficial atualizada e drivers assinados. Se desativar Secure Boot temporariamente para diagnóstico, tenha a chave de recuperação do BitLocker e reative-o depois.

6. Se tudo tiver ocorrido corretamente, o instalador não solicitará drivers adicionais e pedirá que você selecione o idioma e o layout do teclado

7. Em uma versão mais recente do instalador, deverá ser possível retornar à versão antiga por meio de um link de texto azul no canto inferior esquerdo da janela de instalação

8. Prossiga com a instalação e certifique-se de selecionar a imagem/edição com os drivers pré-instalados

9. Concluído

## Após instalar o Windows

1. Execute o Windows Update, inclusive as atualizações opcionais de drivers pertinentes ao modelo.
2. Consulte o [suporte Samsung Canadá (francês)](https://www.samsung.com/ca_fr/support/model/NP940XMA-KB1CA/) e instale Samsung Settings e Samsung Update, quando disponíveis para ARM64.
3. Confira o Gerenciador de Dispositivos e teste Wi-Fi, Bluetooth, áudio, webcam, leitor de digitais, tela touch, brilho, suspensão, carregamento, HDMI e USB4.
4. Confirme a ativação do Windows e a configuração de segurança. Não considere o processo homologado antes desses testes.

## Solução de problemas

### Problemas com `dism /Mount-Wim`

Se encontrar problemas com os comandos DISM ou se tentar excluir o diretório *Mount*, mas o Windows impedir a exclusão, execute os comandos abaixo para desmontar o diretório e realizar uma limpeza.

```bat
dism /Unmount-Wim /MountDir:"C:\WinIso\Mount" /Discard

dism /Cleanup-Wim
```

### Está enfrentando algum outro problema?

Crie uma nova issue no GitHub e explique o problema. Talvez eu possa ajudar e adicionar o problema a esta lista.

## Créditos

As informações apresentadas neste tutorial são baseadas principalmente em:

- [Acercandr0/Snapdragon-X-Windows-ARM-reinstall](https://github.com/Acercandr0/Snapdragon-X-Windows-ARM-reinstall), de [Acercandr0](https://github.com/Acercandr0)
- [caccialdo/article.adoc](https://gist.github.com/caccialdo/3b0d0113489ecee456d94c1e9462d755), de [caccialdo](https://github.com/caccialdo), incluindo os comentários de outros usuários abaixo desse Gist
