# Atalaia NVR

*Atalaia* (substantivo): torre de vigia; sentinela que observa de um ponto alto.

Gravador de vídeo em rede (NVR) para uso pessoal. É leve, multiusuário e importa a configuração e o acervo de gravações do **Agent DVR**.

## O que já funciona

| Recurso | Como |
|---|---|
| **Gravação em qualidade original** | FFmpeg em *stream copy* (`-c:v copy`): grava exatamente o que a câmera envia, sem recodificar, e quase não usa CPU. Arquivos MP4 fragmentados em segmentos de 5 min, que continuam reproduzíveis mesmo se a energia cair. Áudio G.711 é convertido para AAC. |
| **Ao vivo** | go2rtc abre uma só conexão por câmera e redistribui para os gravadores e para o navegador (MSE). O mosaico usa o substream e a tela cheia usa o stream principal. Funciona em celular e iPhone (iOS 17.1+), com MJPEG como alternativa. |
| **Quem vê o quê** | Usuários com papéis (admin, operador e visualizador). As permissões valem **por câmera e por microfone**: ao vivo, gravações, exportar, PTZ, áudio e falar. Também há janelas de horário por usuário, 2FA (TOTP), bloqueio após tentativas erradas e log de auditoria. O servidor filtra o áudio de quem não tem permissão para ouvir. |
| **Pastas antigas** | Em *Pastas → Adicionar pasta existente* você aponta qualquer pasta e o Atalaia reconhece as gravações: <br>• **Agent DVR**: `video/<DIR>/`, `audio/<DIR>/` e `archive/`. Se a pasta XML estiver junto, usa o `fileDB.db3` para duração, alertas e tags.<br>• **Atalaia**: pastas de outra instalação, reconhecidas pelo `atalaia.json`.<br>• **Arquivos genéricos**: data tirada do nome (vários padrões de DVR) ou da data de modificação.<br>Pastas do tipo *Acervo* são somente leitura: nada é apagado nelas. |
| **Importar Agent DVR** | Lê `objects.json`, `config.json`, `layouts.json` e `fileDB.db3`, a partir da pasta `Media/XML` ou do .zip de backup. Traz câmeras (URLs, login, ONVIF e perfis), microfones (inclusive o microfone local, reconhecido pelo mesmo identificador), o pareamento câmera-microfone, o SMTP, a detecção de movimento e som, as **zonas de movimento** e as configurações de alerta (intervalo, e-mail, pré e pós-gravação). Pode ser repetido sem duplicar. |
| **Recepção do stream (igual ao Agent DVR)** | Mesma estratégia do Agent DVR: FFmpeg com transporte RTSP **automático (TCP, cai para UDP)**, TCP, UDP ou túnel HTTP, timeout de conexão e opções extras do FFmpeg por câmera. Esses valores (`rtspmodenew`, `autoswitchtransport`, `timeout`, `ffmpegoptions`) vêm na importação do Agent DVR. |
| **Procurar links automaticamente** | Como o "testar URLs" do Agent DVR ao adicionar câmera: informe IP, usuário e senha e o Atalaia varre portas, pergunta via ONVIF, testa os modelos de ~40 fabricantes e ~80 caminhos comuns (RTSP com DESCRIBE + Basic/Digest, HTTP MJPEG/JPEG/HLS) e mostra os que funcionam, com codec, resolução e fps. Um clique define principal e secundário. Tudo local, sem banco de URLs na internet. |
| **Compatibilidade de câmeras** | • ONVIF com descoberta automática na rede (Profile S, a maioria das câmeras IP).<br>• Cerca de 40 modelos de URL por fabricante: Hikvision, Dahua, Intelbras, Reolink, Tapo, Uniview, Axis, Foscam, Xiongmai, Yoosee e outros.<br>• Qualquer fonte que o go2rtc ou o FFmpeg aceitem: RTSP/RTSPS, RTMP, HTTP MJPEG/JPEG, HLS, `onvif://`, `dvrip://`, `tapo://`, `kasa://`, `isapi://`, `homekit://`, webcam USB. |
| **Microfones** | Áudio da câmera (gravado dentro do MP4), microfone de rede (RTSP/HTTP) ou microfone do próprio servidor (USB, entrada de linha, placa de som: ALSA, DirectShow ou AVFoundation), com gravação em `.m4a`. No Windows o microfone é guardado pelo identificador do dispositivo, o mesmo que o Agent DVR usa, então continua reconhecido se o Windows renumerar o nome ("Microfone (2- ...)"). O botão **Testar microfone** escuta 4 s e mostra o nível, avisando se só chega silêncio. |
| **Detecção e alertas** | Vários jeitos de gerar um alerta e iniciar uma gravação:<br>• **Movimento**: analisa o substream em 160×90 a 4 quadros/s, com zonas desenhadas sobre a imagem; streams pesados (acima de 720p ou H.265) são decodificados na GPU quando há (NVIDIA, VAAPI, D3D11, VideoToolbox); substreams pequenos ficam na CPU, que gasta menos memória.<br>• **Som**: nível em dB do microfone ou do áudio da câmera.<br>• **Eventos da própria câmera (ONVIF)**: movimento, pessoa, veículo, linha cruzada, invasão de área e sabotagem, analisados na câmera, sem custo para o servidor.<br>• **Gatilho externo**: uma URL secreta por câmera/microfone (GET ou POST) para Home Assistant, sensor de porta, campainha ou script.<br>• **Manual**: botão *Disparar alerta* na tela ao vivo.<br>• **Sem sinal**: câmera ou microfone caiu.<br>Ações: aviso na tela com foto, som e notificação do navegador; e-mail com a foto (SMTP próprio ou o do Agent DVR); webhook; e marcação na linha do tempo. **Armado/Desarmado** no topo e horários de alerta por câmera. |
| **IA de objetos** | Reconhece pessoa, carro, moto, caminhão/ônibus, bicicleta, cachorro, gato, pássaro e mochila/mala no mesmo FFmpeg da análise de movimento (a imagem é decodificada uma vez só). Dois modos: **confirmar movimento** (a IA só olha quando há movimento e só ela gera o alerta, cortando os alarmes falsos de sombra, chuva e folhas) ou **detectar sempre**. Classes, confiança mínima e zonas por câmera. O alerta mostra a foto do quadro analisado com as caixas desenhadas. Roda na GPU via **Vulkan** (NVIDIA desde a GTX 750 Ti, AMD e Intel), com a CPU como reserva. O modelo só é carregado se alguma câmera usar a IA. |
| **Notificações** | **Telegram** (foto com as caixas), **push no celular** via ntfy (servidor público ou próprio) e **MQTT** com descoberta automática no **Home Assistant**: sensores por câmera e tipo de alerta, objetos vistos, foto do último alerta, chave *Armado* e botão *Disparar alerta*. Cada câmera escolhe os canais. |
| **Acesso seguro (HTTPS)** | Pela rede, o Atalaia só abre por **HTTPS** e só em aparelhos com o **certificado do usuário** instalado, além da senha (TLS mútuo). O Atalaia tem a própria autoridade certificadora. O certificado do servidor leva o nome e os IPs da máquina e se refaz sozinho quando o IP muda. Cada usuário ganha um certificado quando o administrador o cria, e em *Usuários → Certificado* há o pacote pronto para **Windows** (instalador `.cmd`), **macOS e iPhone/iPad** (perfil `.mobileconfig`), **Android** (`.p12` + autoridade) e **Linux** (script para Chrome e Firefox), cada um com senha gerada na hora e o passo a passo. Usuário bloqueado, removido ou com certificado refeito perde o acesso **na hora**, sem reiniciar. Nomes extras (DDNS para acesso de fora) em *Sistema → Acesso seguro*. Na própria máquina, `http://127.0.0.1:8089` atende sem certificado e nunca sai do computador. |
| **Aplicativo leve (sem navegador)** | No computador do servidor, o atalho **Atalaia** abre um aplicativo próprio em vez do navegador: ao vivo em 1, 4, 9 ou 16 câmeras, gravações com linha do tempo e velocidade, e alertas com foto. O vídeo é decodificado pela placa de vídeo (libmpv), então ocupa uma fração da memória do Chrome. As configurações continuam na interface web (botão *Configurar*). |
| **Interface ao vivo** | As telas de Sistema, Câmeras, Microfones, Pastas e Usuários se atualizam sozinhas, só nos cartões que mudaram e sem perder o que você está digitando. Depois de uma atualização do Atalaia, a interface recarrega sozinha. |
| **Modos de gravação** | **Contínua**; **Só eventos**, com pré e pós-gravação (grava em pedaços de 10 s e guarda só o que um evento cobre, unido num arquivo); **Agenda**, contínua nos horários escolhidos e só eventos fora deles; ou **Não gravar**. |
| **Linha do tempo** | Zoom de 24 h, 6 h, 1 h ou 15 min, e miniatura do instante ao passar o mouse. Clique para assistir e arraste para selecionar um trecho. Cada arquivo da lista tem miniatura. As miniaturas são geradas sob demanda a partir de quadros-chave (leve mesmo em CPU fraca), ficam em cache limitado e reaproveitam as que o Agent DVR já tinha gerado. |
| **Várias câmeras no mesmo instante** | Em *Gravações → Várias câmeras*: até 9 câmeras tocando juntas, com um relógio só e uma linha do tempo por câmera. Velocidade de 0,5x a 8x, saltos de 10 s, alerta anterior e próximo, som de uma câmera à escolha e clique para ampliar. Pula sozinho os períodos em que nenhuma gravou. Usa os arquivos originais, sem recodificar; a precisão entre câmeras é de cerca de 1 s (e depende do relógio de cada arquivo). |
| **Perfis: Em casa, Fora, Noite** | No topo da tela você escolhe o perfil, e cada um diz quais câmeras e microfones **avisam** e como **gravam** (contínua, só eventos ou nada). Pode entrar sozinho em um horário e ser trocado pelo Home Assistant (MQTT) ou pelo aplicativo local. O que você não mudar segue a configuração da câmera; os três perfis vêm vazios. O relatório do dia não conta como falha o período em que o perfil mandou não gravar. |
| **Zoom digital e quadro a quadro** | No ao vivo em tela cheia, nas gravações e em *Várias câmeras*: rode o mouse (ou pince com dois dedos) para ampliar até 10x e arraste para mover. Nas gravações, com o vídeo ainda sem zoom, use Ctrl + roda ou os botões. As teclas `,` e `.` andam um quadro para trás e para frente. |
| **Grupos de câmeras** | Em *Ao vivo → Grupos*: escolha as câmeras, a ordem e o tamanho de cada quadro e salve com um nome. Cada usuário tem os seus; o administrador pode deixar um grupo para todos, e cada pessoa vê nele só as câmeras liberadas para ela. Também aparece no aplicativo local e em *Várias câmeras*. |
| **Máscara de privacidade** | Em *Câmeras → Editar → Desenhar máscara*: cobre partes da imagem (a janela do vizinho, por exemplo) no ao vivo, nas fotos, nos avisos, no relatório, na reprodução, na exportação e no timelapse. Quem cobre é o servidor: quem não é administrador nunca recebe o original. A gravação no disco fica inteira, e só o administrador pode vê-la, baixá-la ou exportá-la sem máscara. O que acontece na área coberta não gera alerta nem reconhecimento. Custo: o vídeo dessas câmeras é recodificado (placa NVIDIA ou CPU) enquanto alguém que não é administrador assiste, e a primeira reprodução de cada arquivo espera a cópia coberta ficar pronta. |
| **Exportar trecho** | Junta os segmentos do intervalo num único MP4 sem recodificar, em qualidade original. Roda em fila (uma exportação por vez), mostra o progresso e fica disponível por 24 h. Respeita a permissão "Exportar" e entra na auditoria. |
| **Baixar o dia** | Um ZIP com todos os arquivos do dia, montado durante o download: não ocupa espaço extra no disco. |
| **Retenção** | Por pasta: idade máxima, tamanho máximo e espaço livre mínimo no disco. Gravações **com alerta** podem ter um prazo próprio, maior que o da gravação contínua, e ser as últimas a sair quando falta espaço. Cada câmera e microfone pode ter seus próprios prazos. Gravações protegidas (lock) nunca são apagadas. |
| **Proteção contra falha de disco** | Se o disco de gravação for desconectado, travar, encher ou passar a só leitura, o Atalaia avisa (tela, notificação, Telegram, MQTT e e-mail, conforme o que estiver configurado) e continua gravando em outra pasta de gravação; sem outra, usa um espaço de emergência limitado no disco do sistema. Quando o disco volta, a gravação volta para ele sozinha. Cada pasta leva uma marca: um ponto de montagem vazio ou um disco trocado não é confundido com o verdadeiro, e o histórico é mantido. |
| **Backup da configuração** | Em *Sistema → Backup*: um arquivo com câmeras, usuários, permissões, certificados, agentes e celulares vinculados, criptografado (AES-256) com uma senha sua. Na hora ou automático, em outro disco ou pasta de rede. Num servidor novo, a primeira tela oferece *Já tenho um backup: restaurar*. As gravações não entram no arquivo. **Sem a senha do backup não há como abri-lo.** |
| **Senhas cifradas** | As senhas das câmeras, do e-mail e dos avisos ficam cifradas no banco de dados. Isso protege uma cópia solta do banco; quem tiver acesso à pasta de dados inteira, onde fica a chave, consegue abri-las. |
| **Atualizações automáticas** | O Atalaia procura uma versão nova nas releases deste repositório (20 s depois de iniciar e a cada 6 h) e avisa os administradores no topo da tela e em *Sistema*, com as novidades. Com um clique, ou sozinho de madrugada se você ativar, ele baixa o instalador oficial, confere o SHA-256 publicado e instala. Configuração e gravações são mantidas.<br>• **Windows, .deb, .rpm e AppImage**: instala sozinho. No Linux, o serviço roda sem privilégios e só pede a versão; um ajudante do sistema (`atalaia-update.path`) baixa o pacote oficial dessa versão e instala.<br>• **macOS e FreeBSD**: avisa e oferece o link de download.<br>A verificação pode ser desligada em *Sistema → Atualizações*. A consulta ao GitHub é anônima. |
| **Atalaia Agente** | Um programa à parte para outros computadores (notebook, PC da recepção...): acha sozinho as **webcams e microfones** (Windows, Linux e macOS), grava em H.264 na placa de vídeo quando há (NVENC, Quick Sync, AMF, VideoToolbox) e envia para o servidor e/ou **direto para a nuvem** (Google Drive, OneDrive, Dropbox ou S3, pelo rclone). Sem rede, guarda tudo numa fila local com limite de tamanho e envia quando a conexão volta. O pareamento é por **código de 10 letras** gerado em *Agentes* no servidor: o agente confere que fala com o servidor certo e ganha um certificado próprio (TLS mútuo), revogado na hora se você remover o agente. No servidor, as webcams do agente aparecem no ao vivo (foto a cada 10 s) e nas gravações, e lá se escolhe o que gravar, a resolução, o fps e a qualidade. Se o agente sumir por mais de 90 s, gera alerta de *sem sinal*. O intervalo de envio é configurável (imediato até 24 h), há botão *Enviar agora* no agente e no servidor, o rodapé mostra o último envio (arquivos e tamanho) e o agente pode se **atualizar sozinho**. |
| **PTZ, WebRTC e falar pela câmera** | Na tela cheia: setas, zoom, posições salvas (ONVIF), vídeo ao vivo por WebRTC com menos atraso e áudio bidirecional para falar pela câmera, respeitando as permissões de cada usuário. |
| **Leitura de placas e reconhecimento facial** | Opcional, por câmera. A IA de objetos acha o veículo ou a pessoa no stream secundário; só então o Atalaia pega o quadro em resolução cheia do stream principal e lê a placa (inclusive Mercosul) ou compara o rosto com as pessoas cadastradas por foto. Listas *Conhecida*, *Alertar* e *Ignorar*, alertas de *Placa* e *Rosto* com foto, busca por placa, câmera e período, e retenção própria (padrão 30 dias). Roda em ncnn, na GPU (Vulkan) ou em CPU sem AVX. Os modelos (assinados) só são baixados quando você liga o recurso. Rostos são dados biométricos: ficam só no seu servidor. |
| **Saúde das gravações** | Cada gravação nova é conferida logo que fecha, tudo no próprio servidor e leve no hardware mínimo (só os quadros-chave do vídeo). **Vídeo:** arquivo ilegível ou vazio, imagem corrompida, preta ou congelada, resolução que mudou, áudio que sumiu. **Áudio:** silêncio digital (microfone sem sinal), saturação, zumbido de 60/50 Hz, nível muito baixo. Cada problema tem o horário exato, gera o alerta *Gravação com problema* e vira marca na lista de gravações. Também há conferência *a fundo* (todos os quadros, na GPU quando houver) e *Remontar* para arquivo cortado ou com índice quebrado, que só substitui o original se a cópia ficar boa. |
| **Relatório do dia** | Tudo o que aconteceu no dia em ordem, com o horário exato: eventos e alertas, períodos sem sinal, buracos na gravação contínua, arquivos com problema, placas, rostos e logins. Resumo por câmera e microfone, versão para imprimir ou salvar em PDF e envio diário opcional por e-mail (pelo seu SMTP, por padrão sem fotos). Cada usuário só vê o que tem permissão para ver. Nenhuma imagem ou áudio sai do servidor. |
| **Revisão rápida** | Um evento por vez, com o vídeo começando 5 s antes, de 1x a 8x. Teclado: setas para navegar, Enter marca como visto e passa ao próximo. *Marcar todos como vistos*. |
| **Timelapse** | O dia inteiro ou um trecho, de 60x a 3600x, até 7 dias. Usa só os quadros-chave (leve em CPU fraca) e codifica na GPU NVIDIA quando houver. |
| **Aplicativo Android** | Mostra no celular o que está no servidor: ao vivo, gravações, alertas, revisão e relatório. **Só assiste**: não usa a câmera nem o microfone do celular, e configurar é no computador. O vínculo é por **código de uso único**, como no agente: cada celular ganha um certificado próprio, com a chave presa ao aparelho, e entra sem senha. Remover o celular corta o acesso na hora. |
| **Hardware** | Roda em Linux, Windows e macOS, em x86-64, ARM64 e ARMv7 (Raspberry Pi). Detecta GPU NVIDIA, Intel QSV/VAAPI e Raspberry Pi, e dá recomendações. Não exige AVX. |

## Próximas versões

- Correções e melhorias a partir do uso no dia a dia. Sugestões e problemas: abra uma *issue* neste repositório.

## Instalação (pacote offline, já vem tudo)

Baixe o instalador do seu sistema em **[Releases](../../releases/latest)**. Ao lado de cada arquivo há um `.sha256` para conferir o download.

Os pacotes trazem **tudo** o que o Atalaia usa: Python próprio, bibliotecas, FFmpeg estático (com NVENC/NVDEC), go2rtc e os modelos de IA *Leve* e *Preciso*. A instalação funciona sem internet. O único download opcional é o modelo de IA *Equilibrado*, quando o hardware pede (veja abaixo). O programa vem **zerado**: sem câmeras, sem usuários e sem imagens. No primeiro acesso um assistente cria o administrador e leva à importação do Agent DVR.

| Sistema | Arquivo | Como instalar |
|---|---|---|
| **Debian, Ubuntu, Mint** (recomendado no servidor) | `atalaia_1.3.1_amd64.deb` | `sudo apt install ./atalaia_1.3.1_amd64.deb` |
| **Fedora, RHEL, Rocky, openSUSE** | `atalaia-1.3.1-1.x86_64.rpm` | `sudo dnf install ./atalaia-1.3.1-1.x86_64.rpm` |
| **Qualquer Linux, sem instalar** | `Atalaia-1.3.1-x86_64.AppImage` | `chmod +x` e abrir. Roda como programa comum, com dados em `~/.local/share/atalaia` |
| **FreeBSD 14** (amd64) | `atalaia-1.3.1-freebsd14-amd64.pkg` | `pkg add atalaia-1.3.1-freebsd14-amd64.pkg` |
| **macOS 11 ou mais novo** | `Atalaia-1.3.1-macos-apple-silicon.dmg` / `-intel.dmg` | Abrir o .dmg e arrastar para Aplicativos. Na 1ª vez: botão direito → Abrir (o app não tem assinatura Apple) |
| **Windows 10/11** (64 bits) | `atalaia-1.3.1-windows-x64-setup.exe` | Assistente de instalação; pergunta a porta e configura o serviço e o firewall |
| **Android 7 ou mais novo** (cliente) | `Atalaia-1.3.1-android.apk` | Abrir o arquivo no celular e autorizar a instalação. Veja *Aplicativo Android* abaixo |

- **.deb / .rpm:** programa em `/opt/atalaia`, dados em `/var/lib/atalaia`, serviço `atalaia` (systemd) iniciando com o computador. A porta fica em `/etc/default/atalaia`. Para atualizar, instale o pacote novo: configuração e gravações são mantidas. Para remover: `sudo apt remove atalaia` (`purge` apaga também a configuração; gravações nunca são apagadas).
- **FreeBSD:** o pacote leva um runtime próprio (Python e FFmpeg dos pacotes oficiais do FreeBSD), então instala sem internet. Serviço `atalaia` (rc.d), dados em `/var/db/atalaia`, porta em `sysrc atalaia_port=8090`. Não há NVENC no FreeBSD.
- **macOS:** ao abrir o app ele registra um serviço do usuário (inicia com o login) e abre a interface. Dados em `~/Library/Application Support/Atalaia`. No .dmg há o `Desinstalar Atalaia.command`.
- **Windows:** programa em `C:\Program Files\Atalaia`, dados em `C:\ProgramData\Atalaia`, inicia com o Windows mesmo sem ninguém logado. Remova em *Configurações → Aplicativos*.

### Atalaia Agente (outros computadores)

Instaladores à parte, sem configuração dentro: `atalaia-agente-<versão>-windows-x64-setup.exe` (por usuário, sem pedir administrador), `atalaia-agente_<versão>_amd64.deb`, `atalaia-agente-<versão>-1.x86_64.rpm`, `Atalaia-Agente-<versão>-x86_64.AppImage` e `Atalaia-Agente-<versão>-macos-*.dmg` (o Mac pede permissão de câmera e microfone na primeira vez).

1. No servidor: *Agentes → Gerar código de pareamento*.
2. No outro computador: abra o *Atalaia Agente*, digite o endereço do servidor (como aparece na tela, com a porta se não for a 8090) e o código.
3. As webcams e microfones aparecem no servidor. Para mandar também à nuvem: escolha o serviço no agente e clique em *Conectar conta*.

O pareamento usa a porta seguinte à do HTTPS (8091 por padrão; os instaladores do servidor já liberam no firewall). Fechar a janela do agente não para a gravação; ele inicia junto com o computador. Pelo terminal: `atalaia-agente --parear IP CODIGO` e `atalaia-agente --sem-janela`.

### Aplicativo Android

1. No computador: botão *Celular* no alto da tela → *Vincular um celular* (para outra pessoa: *Usuários → Celular*).
2. No celular, na mesma rede ou pela VPN: abra o aplicativo e digite o endereço do servidor e o código (vale 15 minutos).

O vínculo usa a mesma porta do agente (8091 por padrão).

### Primeiro acesso e HTTPS

- **No próprio servidor:** abra o aplicativo *Atalaia* ou o navegador em `http://127.0.0.1:8089`.
- **De outro aparelho:** `https://IP-DO-SERVIDOR:8090`. Numa instalação nova, enquanto não existe usuário, a rede aceita o navegador sem certificado para criar o administrador. Logo em seguida a tela oferece o certificado dele. Baixe e instale: daí em diante só entra quem tiver o certificado.
- **Quem vem da 0.5:** o endereço de rede passa a ser `https://`. Entre pelo servidor (`http://127.0.0.1:8089`), baixe em *Usuários → Certificado* o pacote de cada pessoa e instale nos aparelhos. Os usuários existentes já ganham certificado na atualização.

### Trocar o servidor de sistema (Windows para Linux, por exemplo)

Use a versão 1.3.1 ou mais nova no servidor novo.

1. No servidor antigo: *Sistema → Backup*, com o histórico. Guarde o arquivo e a senha fora dele.
2. Leve a pasta de gravações inteira, com o arquivo `.atalaia-pasta.json` da raiz (o mesmo disco ou uma cópia). No Linux, o usuário `atalaia` precisa poder gravar nela.
3. No servidor novo, na primeira tela: *Já tenho um backup: restaurar*.
4. Em *Pastas*, a pasta antiga aparece como **corrigir caminho**: clique em *Editar* e informe onde ela está agora. Gravações, alertas e marcas de protegida acompanham.

### Migrando do Agent DVR

1. Copie para o servidor a pasta de mídia do Agent DVR e a pasta `C:\Program Files\Agent\Media\XML` (ou o .zip de backup do Agent DVR).
2. No primeiro acesso, depois de criar o administrador, o assistente pede a pasta XML (passo 1) e a pasta de mídia, que entra como **Acervo** (passo 2).
3. As gravações antigas aparecem na linha do tempo de cada câmera. O acervo é somente leitura: nada é apagado nele.
4. Em *Importar Agent DVR*, o **Checklist da migração** mostra o que falta antes de desligar o Agent DVR: tudo gravando, acervo ligado às câmeras, limite de espaço, conferência das gravações, canais de aviso e usuários.
5. Os dois sistemas podem rodar em paralelo durante a transição. Atenção: algumas câmeras baratas aceitam só 1 ou 2 conexões.

### Hardware suportado

Na instalação o Atalaia mede o processador e a GPU (`atalaia --setup-hardware`) e escolhe sozinho o modelo de IA que cabe na máquina (8 câmeras a 2 quadros/s como referência). Dá para trocar depois em *Sistema → IA*.

| | Mínimo | Recomendado |
|---|---|---|
| **CPU Intel** | Celeron 847 / Pentium G620 (Sandy Bridge, sem AVX) | qualquer Core i3 ou mais novo, até as gerações atuais (Core Ultra) |
| **CPU AMD** | Athlon II / Phenom II (K10, sem SSE4.1 nem AVX) | Ryzen, até os atuais |
| **GPU NVIDIA** | GTX 750 Ti (Maxwell, driver 580) | GTX 1050 ou mais nova, até as RTX atuais |
| **GPU AMD / Intel** | qualquer uma com driver Vulkan (Radeon GCN, Intel HD 500 em diante) | |
| **RAM** | 4 GB | 8 GB |

| Modelo de IA | Quando é escolhido | Onde fica |
|---|---|---|
| **Leve** (NanoDet-Plus-m 416) | CPUs antigas sem GPU com Vulkan, ou muitas câmeras | no instalador |
| **Equilibrado** (NanoDet-Plus-m 1.5x 416) | máquinas intermediárias | baixado da base de pacotes na hora, só se precisar |
| **Preciso** (YOLOX-S 640) | GPU dedicada que dá conta | no instalador |

**Base de pacotes:** os componentes opcionais ficam na release [`pacotes`](../../releases/tag/pacotes) deste repositório, em arquivos `.atpk` (formato próprio do Atalaia: compactado e com assinatura Ed25519). O Atalaia só instala pacotes assinados pela chave oficial e confere o SHA-256 de cada arquivo. Hoje a base tem o modelo *Equilibrado* e a biblioteca Vulkan para Linux que não tem `libvulkan1`. Sem internet na instalação, o Atalaia usa o modelo *Leve* e tenta de novo a cada 6 horas. No FreeBSD não há IA (falta o ncnn para essa plataforma); todo o resto funciona.

### Hardware modesto

- A gravação em *stream copy* grava muitas câmeras mesmo num processador antigo, sem AVX e com 4 GB de RAM.
- GPUs NVIDIA antigas (ex.: Maxwell, GTX 750 Ti) decodificam e codificam apenas **H.264**, não H.265. Configure o **substream** das câmeras em H.264 para a análise de movimento e IA rodar na GPU.
- No Linux, placas Maxwell usam o driver NVIDIA da série **580**, a última com suporte a elas.
- Sem AVX tudo funciona, inclusive a IA: as bibliotecas escolhem as instruções da CPU em tempo de execução. Numa CPU sem GPU com Vulkan, a IA usa o modelo *Leve*; com uma GTX 750 Ti ela roda na placa.
- A IA e seu modelo só ocupam memória se alguma câmera usar a IA. Sem IA o serviço usa cerca de 70 MB de RAM.
- Com pouca RAM, prefira Linux sem interface gráfica (Debian ou Ubuntu Server). Se for usar a tela do próprio servidor, use o aplicativo *Atalaia* em vez do navegador.
- Listas grandes de gravações (mais de um milhão de arquivos) abrem em milissegundos: índices e contagens em cache.

## Privacidade e estatísticas de uso

Imagens, sons e gravações ficam no seu servidor. O Atalaia pergunta, uma vez em cada aparelho, se pode enviar ao desenvolvedor estatísticas de uso pelo Google Analytics: telas abertas, funções usadas, papel do usuário (administrador, operador ou visualizador), versão, idioma, tamanho da tela, tempo de uso e um identificador aleatório do aparelho. Como em qualquer conexão, o Google vê o IP de internet de quem envia. **Sem permissão, nada é enviado.** Nunca vão imagens, sons, nomes de câmeras ou usuários, nem o endereço do servidor. Dá para mudar em *Alertas*, e o administrador pode desligar para todos em *Sistema → Estatísticas de uso*.

## Esqueci a senha

Para redefinir a senha de um administrador, no servidor: `atalaia --data PASTA --reset-admin USUARIO` (no Linux: `sudo -u atalaia atalaia --data /var/lib/atalaia --reset-admin admin`).

O Atalaia é um software independente. Ele só **lê** os arquivos de configuração e gravações do Agent DVR para migração: não usa código, servidores nem licenças do Agent DVR/iSpyConnect.
