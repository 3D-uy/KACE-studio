![KACE Studio](../../web/KACE-studio-banner.png)

# KACE Studio

### Preparação do Raspberry Pi para o ecossistema KACE

**Prepare seu Raspberry Pi para o Klipper em um aplicativo Windows.**

[![KACE Studio 0.6.0-rc.1](https://img.shields.io/badge/Studio-0.6.0--rc.1-e88c30?style=flat-square)](../../release-contract.json) [![Status: pre-release](https://img.shields.io/badge/status-pre--release-d29b32?style=flat-square)](#project-status) [![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=flat-square)](#platform-and-requirements) [![Python 3.11 / 3.12](https://img.shields.io/badge/Python-3.11%20%2F%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](../DEVELOPMENT.md) [![CI / tests](https://img.shields.io/github/actions/workflow/status/3D-uy/KACE-studio/ci.yml?branch=main&style=flat-square&label=CI%20%2F%20tests&logo=githubactions&logoColor=white)](https://github.com/3D-uy/KACE-studio/actions/workflows/ci.yml) [![License: GPLv3](https://img.shields.io/badge/license-GPLv3-2d718f?style=flat-square)](../../LICENSE) [![GitHub stars](https://img.shields.io/github/stars/3D-uy/KACE-studio?style=flat-square&logo=github&label=stars&color=e3b341)](https://github.com/3D-uy/KACE-studio) [![WebView2 Runtime](https://img.shields.io/badge/renderer-WebView2-0078D4?style=flat-square)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) [![KACE integration](https://img.shields.io/badge/integration-KACE-e88c30?style=flat-square)](#kace-integration) [![PyWebView](https://img.shields.io/badge/desktop-PyWebView-454545?style=flat-square)](../../requirements.txt)

**KACE Studio 0.6.0-rc.1 para testes controlados em bancada.** Entre no GitHub, baixe o artefato do Actions para Windows x64 e extraia o ZIP. A compilação usa o KACE Core 0.10.0-rc.1. Um segundo ambiente Windows reproduziu o EXE sem assinatura do commit `05c2118`. A qualificação física continua pendente. [Artefato de bancada](https://github.com/3D-uy/KACE-studio/actions/runs/45675094914/artifacts/15050854569) · [CI e compilação independente](https://github.com/3D-uy/KACE-studio/actions/runs/45675094914)

Na pasta extraída, execute `Get-FileHash .\KACE-studio.exe -Algorithm SHA256`. O SHA-256 do EXE deve ser `dcd9f403f5d1aadae97f7c44acf6b3429e975e265f753f0f80d0994eb160568e`.

🌐 [English](../../README.md) · [Español](../es/README.md) · [Português](README.md)

O KACE Studio orienta a escolha de uma imagem Raspberry Pi, a configuração do primeiro boot e a gravação de um cartão SD ou unidade USB. Depois que o Pi iniciar, use descoberta, SSH e SFTP para continuar a instalação com o KACE.

**O KACE Studio prepara o host; o KACE configura a impressora.**

**[⬇ Baixar 0.5.0-rc.3 para Windows x64 (ZIP)](https://github.com/3D-uy/KACE-studio/releases/download/v0.5.0-rc.3/KACE-Studio-0.5.0-rc.3-Windows-x64.zip)** · [Releases](https://github.com/3D-uy/KACE-studio/releases) · [KACE](https://github.com/3D-uy/KACE)

## ✨ O que o Studio faz

| Tarefa | No Studio |
| --- | --- |
| 💾 **Preparar o Pi** | Escolha modelo do Pi, imagem, arquitetura e dashboard Mainsail/Fluidd. |
| 🔧 **Configurar o primeiro boot** | Defina hostname, conta, rede e SSH antes de iniciar. |
| ✅ **Gravar e verificar** | Confira a SD/USB selecionada, grave a imagem, verifique e ejete com segurança. |
| 🔗 **Conectar e continuar** | Encontre o Pi, use SSH/SFTP e acompanhe o bootstrap e a instalação do KACE. |

## 🧭 Da imagem à configuração da impressora

> **Escolher hardware → Escolher imagem → Configurar primeiro boot → Gravar e verificar<br>→ Iniciar o Pi → Conectar por SSH → Continuar com o KACE**

O Imager alinha as configurações em pares e abre as opções do relé GPIO ao ativá-lo. A busca pausa quando novos dispositivos respondem. Escolha Conectar, Continuar buscando (endereços já revisados não pausam novamente) ou Parar busca. Cada período dura até dez minutos; encontrar um dispositivo não verifica uma instalação do KACE.

A leitura posterior está habilitada por padrão. Omiti-la é uma escolha manual da sessão atual e não é salva como preferência. O diálogo final informa explicitamente se a leitura da imagem foi verificada ou omitida. Essa verificação cobre a imagem gravada antes da injeção da configuração de primeiro boot; a instalação do KACE ainda exige sua própria verificação na Pi.

A opção Crowsnest solicita sua instalação durante o provisionamento. Quando desmarcada, preserva os arquivos ou o serviço Crowsnest já presentes na imagem; não os desinstala.

<a id="quick-start"></a>
<a id="download-and-install"></a>

## 🚀 Download e instalação

Requer **Windows 10/11 x64** e [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). Se o Studio não abrir por falta do WebView2, instale o **Evergreen Standalone Installer (x64)** da Microsoft e tente novamente.

1. Abra [Releases](https://github.com/3D-uy/KACE-studio/releases) e selecione **v0.5.0-rc.3** (pre-release).
2. Em **Assets**, baixe **`KACE-Studio-0.5.0-rc.3-Windows-x64.zip`**. Os arquivos automáticos “Source code” são destinados ao desenvolvimento.
3. Clique com o botão direito no ZIP, escolha **Extrair tudo** e abra a pasta extraída.
4. Abra **`KACE-studio.exe`** com um clique duplo. Não é necessário instalar Python nem Git.
5. Se o Windows mostrar **“O Windows protegeu o computador”**, esta prerelease **não tem assinatura digital**. Primeiro confira se o ZIP veio deste repositório e se o SHA-256 corresponde ao publicado. Se corresponder e você decidir continuar, selecione **Mais informações → Executar assim mesmo**. Se essa opção não aparecer em um computador gerenciado, contate seu administrador.
6. Comece em **Smart Imager**. Conecte a SD/USB desejada e confira sua identidade antes de gravar: **a unidade selecionada será apagada**. A operação de disco solicitará autorização de administrador.

<details>
<summary>🔐 Verificar o download</summary>

Compare o resultado com o SHA-256 publicado nas notas da release e em `SHA256SUMS.txt`:

```powershell
Get-FileHash .\KACE-Studio-0.5.0-rc.3-Windows-x64.zip -Algorithm SHA256
```

</details>

## 🖼️ Conheça o Studio

![Smart Imager: seleção de hardware, imagem e unidade de destino.](../assets/studio-imager.png)

*Smart Imager: seleção de hardware, imagem e unidade de destino.*

![Credentials: preparação da conta e da rede para o primeiro boot do Pi.](../assets/studio-credentials.png)

*Credentials: preparação da conta e da rede para o primeiro boot do Pi.*

Capturas reais do aplicativo Windows. Mostram a preparação, não uma gravação concluída nem uma impressora conectada.

<a id="kace-integration"></a>

## 🔗 Integração com o KACE

O Studio cuida da imagem, do primeiro boot e do acesso remoto. O [KACE](https://github.com/3D-uy/KACE/blob/main/docs/pt/README.md) cuida da configuração da impressora, dos fluxos de firmware MCU suportados, da aplicação e da verificação da instalação.

Inicie o bootstrap pelo espaço de trabalho SSH e continue com o assistente do KACE no Pi. Algumas etapas de firmware exigem ação manual; conclua a verificação do KACE antes de colocar a impressora em operação.

Se o servidor SSH for desconhecido, compare a impressão digital SHA-256 exibida com a do Pi por um canal confiável. Aceite somente se coincidir; o Studio pedirá as credenciais novamente antes de conectar. Uma chave alterada bloqueia a conexão e deve ser investigada antes de substituir a identidade salva.

No código atual, o botão com bandeira acima do botão de tema claro/escuro alterna
espanhol, inglês e português e lembra sua escolha na próxima abertura.

<a id="platform-and-requirements"></a>

## 🖥️ Hardware e requisitos

| Área | O que é necessário |
| --- | --- |
| Computador | Windows 10/11 x64 e WebView2; internet para downloads. |
| Host da impressora | Um Raspberry Pi suportado, uma SD/USB e acesso à rede local. |
| Imagens | Raspberry Pi OS Lite ou a base MainsailOS verificada; Mainsail, Fluidd ou ambos como dashboards. |
| Imagens próprias | Uma `.img` descompactada com `.sha256`; imagens próprias pré-configuradas também precisam de `.kace-attestation.json`. |

O [guia de imagens (EN)](../IMAGE_PROVISIONING.md) detalha combinações de Pi/arquitetura e requisitos de imagens próprias. Os testes de CI no Linux não implicam suporte ao desktop Linux.

<a id="project-status"></a>

## 🧪 Estado do projeto

**0.5.0-rc.3 é uma prerelease sem assinatura digital.** Testes automatizados e verificações do pacote não comprovam qualificação física do hardware. Gravação real, primeiro boot e comissionamento da impressora ainda precisam ser validados no seu equipamento.

As distribuições incluem commit de origem, checksums e evidência de reconstrução independente no Windows. Consulte política de assinatura, contratos de build, limites de recuperação e qualificação no [checklist de release (EN)](../../RELEASE_CHECKLIST.md) e no [roadmap](ROADMAP.md).

## 📚 Documentação

| Para | Consulte |
| --- | --- |
| Imagens, provisionamento e recuperação | [Guia de imagens (EN)](../IMAGE_PROVISIONING.md) |
| Arquitetura, execução pelo código e testes | [Desenvolvimento (EN)](../DEVELOPMENT.md) |
| Evidência de build, assinatura e qualificação | [Checklist de release (EN)](../../RELEASE_CHECKLIST.md) |
| Mudanças e trabalho previsto | [Changelog (EN)](../../CHANGELOG.md) · [Roadmap](ROADMAP.md) |

## 🛠️ Desenvolvimento e contribuições

Para executar pelo código, instale Git e Python **3.12** (3.11 também é suportado) e use o PowerShell:

```powershell
git clone https://github.com/3D-uy/KACE-studio.git
cd KACE-studio
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --require-hashes -r requirements.lock
.\.venv\Scripts\python.exe main.py
```

Execute `python -m pytest -q` e `python scripts/check_portability.py` no ambiente virtual. Os testes de frontend exigem Node. Consulte o fluxo completo em [Desenvolvimento (EN)](../DEVELOPMENT.md) e relatos de vulnerabilidades em [Segurança (EN)](../../SECURITY.md).

## ❤️ Comunidade e agradecimentos

**Um agradecimento especial ao Klipper e à sua comunidade** pelo firmware, documentação e conhecimento compartilhado que tornam este ecossistema possível.

O Studio se apoia no [KACE](https://github.com/3D-uy/KACE), [Moonraker](https://moonraker.readthedocs.io/en/latest/), [Mainsail / MainsailOS](https://docs.mainsail.xyz/), [Fluidd](https://docs.fluidd.xyz/), [Raspberry Pi](https://www.raspberrypi.com/software/) e [Crowsnest](https://docs.mainsail.xyz/crowsnest/) opcional. Sua janela desktop utiliza [PyWebView](https://github.com/r0x0r/pywebview) e [WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

O KACE Studio é um projeto independente e não é oficialmente afiliado nem endossado pelo Klipper ou pelos demais projetos de terceiros mencionados aqui.

## 📜 Licença

O KACE Studio é open source sob a [GNU GPL v3](../../LICENSE).

Correções no código-fonte: redirecionamentos do Moonraker são rejeitados. Consulte os [contratos de desenvolvimento](../DEVELOPMENT.md) para operações remotas e limites de validação. O candidato para download não muda até preparar uma nova release. A descoberta exige uma sub-rede real, inequívoca e dentro do limite de 1024 endereços; nos demais casos use conexão manual. Os valores WiFi devem ser preservados pelo parser da imagem; falhas SFTP são exibidas como erros.

## Diagnóstico de reinicializações

Novas execuções do bootstrap configuram um diário persistente do Linux com orçamento de 64 MiB, retenção de sete dias e sincronização a cada 30 segundos. Após uma inicialização interrompida, use `journalctl -b -1`; registros não sincronizados antes de um travamento ou corte podem ser perdidos. Isso não diagnostica nem corrige a causa de um travamento do host.

Em uma perda recuperável de SSH, também após o bootstrap, o Studio mostra a desconexão, desativa os controles da sessão e mantém o último progresso visível. A sessão de terminal ociosa consulta o servidor a cada dez segundos, com limite de cinco segundos por tentativa; uma resposta temporariamente lenta mantém o transporte SSH ativo por até 45 segundos sem resposta. Se o host permanecer silencioso, o Studio desconecta dentro desse limite. Ao reconectar, consulta o checkpoint remoto; a reconexão não comprova a conclusão. Use o novo executável e seu bootstrap correspondente para E2E; abrir o Studio não atualiza uma instalação anterior do Pi.

Atualização no código-fonte: quando o KACE gera a configuração, Baixar configuração no cabeçalho do fluxo salva um ZIP com printer.cfg e o macros.cfg opcional escolhido nesse fluxo. Exporta arquivos gerados; não os instala. Exige a sessão SSH e o checkpoint atuais. Um executável anterior não recebe este botão até ser recompilado.

### Firmware aguardando intervenção manual

Se o firmware aguarda intervenção na placa e o Studio bloqueia o desligamento normal, confira a placa, o método de entrega e o checkpoint. Após perda de SSH, reconecte ao mesmo host e consulte o checkpoint, os aquecedores e o estado do trabalho antes de tentar novamente. Siga na bancada o procedimento da placa. A parada de emergência envia um comando ao Klipper. Se for necessário isolamento físico, aplique o procedimento documentado do equipamento.
