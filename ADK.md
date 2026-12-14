# Como instalar o Windows ADK para preparar a mídia ARM64

Este guia utiliza as ferramentas de implantação em um computador Windows x64 para preparar a mídia do NP940XMA-KB1CA. Use uma versão do ADK compatível com a versão do Windows de destino, com as correções de segurança aplicáveis. Não confunda a arquitetura do computador de preparação com a da ISO.

1. Acesse a documentação oficial em português do Brasil: [Baixar e instalar o Windows ADK](https://learn.microsoft.com/pt-br/windows-hardware/get-started/adk-install).

2. Baixe apenas o *Windows ADK* (o *complemento do Windows PE* não é necessário).  
    <sup>Captura ilustrativa do tutorial original: o complemento PE não é necessário neste fluxo.</sup>

    [<img src="./images/windows_adk/Download.png" width="50%" />](./images/windows_adk/Download.png)

3. Inicie o instalador do Windows ADK (adksetup.exe), utilize as configurações padrão  
    e instale apenas o recurso *Deployment Tools* (Ferramentas de Implantação) na quarta etapa.

    [<img src="./images/windows_adk/Step_1.png" width="40%" />](./images/windows_adk/Step_1.png)
    [<img src="./images/windows_adk/Step_2.png" width="40%" />](./images/windows_adk/Step_2.png)
    [<img src="./images/windows_adk/Step_3.png" width="40%" />](./images/windows_adk/Step_3.png)
    [<img src="./images/windows_adk/Step_4.png" width="40%" />](./images/windows_adk/Step_4.png)
    [<img src="./images/windows_adk/Step_5.png" width="40%" />](./images/windows_adk/Step_5.png)

4. A instalação está concluída, mas você pode verificar se tudo ocorreu corretamente
    conferindo se o arquivo `dism.exe` existe no local correto, supondo que o Windows ADK tenha sido instalado no caminho padrão.

    ```
    C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\DISM\dism.exe
    ```
