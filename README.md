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
| **Detecção e alertas** | Vários jeitos de gerar um alerta e iniciar uma gravação:<br>• **Movimento**: analisa o substream em 160×90 a 4 quadros/s, com zonas desenhadas sobre a imagem; usa a GPU para decodificar quando há (NVIDIA/VAAPI/VideoToolbox).<br>• **Som**: nível em dB do microfone ou do áudio da câmera.<br>• **Eventos da própria câmera (ONVIF)**: movimento, pessoa, veículo, linha cruzada, invasão de área e sabotagem, analisados na câmera, sem custo para o servidor.<br>• **Gatilho externo**: uma URL secreta por câmera/microfone (GET ou POST) para Home Assistant, sensor de porta, campainha ou script.<br>• **Manual**: botão *Disparar alerta* na tela ao vivo.<br>• **Sem sinal**: câmera ou microfone caiu.<br>Ações: aviso na tela com foto, som e notificação do navegador; e-mail com a foto (SMTP próprio ou o do Agent DVR); webhook; e marcação na linha do tempo. **Armado/Desarmado** no topo e horários de alerta por câmera. |
| **Modos de gravação** | **Contínua**; **Só eventos**, com pré e pós-gravação (grava em pedaços de 10 s e guarda só o que um evento cobre, unido num arquivo); **Agenda**, contínua nos horários escolhidos e só eventos fora deles; ou **Não gravar**. |
| **Linha do tempo** | Zoom de 24 h, 6 h, 1 h ou 15 min, e miniatura do instante ao passar o mouse. Clique para assistir e arraste para selecionar um trecho. Cada arquivo da lista tem miniatura. As miniaturas são geradas sob demanda a partir de quadros-chave (leve mesmo em CPU fraca), ficam em cache limitado e reaproveitam as que o Agent DVR já tinha gerado. |
| **Exportar trecho** | Junta os segmentos do intervalo num único MP4 sem recodificar, em qualidade original. Roda em fila (uma exportação por vez), mostra o progresso e fica disponível por 24 h. Respeita a permissão "Exportar" e entra na auditoria. |
| **Baixar o dia** | Um ZIP com todos os arquivos do dia, montado durante o download: não ocupa espaço extra no disco. |
| **Retenção** | Por pasta: idade máxima, tamanho máximo e espaço livre mínimo no disco. Gravações protegidas (lock) nunca são apagadas. |
| **Atualizações automáticas** | O Atalaia procura uma versão nova nas releases deste repositório (20 s depois de iniciar e a cada 6 h) e avisa os administradores no topo da tela e em *Sistema*, com as novidades. Com um clique, ou sozinho de madrugada se você ativar, ele baixa o instalador oficial, confere o SHA-256 publicado e instala. Configuração e gravações são mantidas.<br>• **Windows, .deb, .rpm e AppImage**: instala sozinho. No Linux, o serviço roda sem privilégios e só pede a versão; um ajudante do sistema (`atalaia-update.path`) baixa o pacote oficial dessa versão e instala.<br>• **macOS e FreeBSD**: avisa e oferece o link de download.<br>A verificação pode ser desligada em *Sistema → Atualizações*. A consulta ao GitHub é anônima. |
| **Hardware** | Roda em Linux, Windows e macOS, em x86-64, ARM64 e ARMv7 (Raspberry Pi). Detecta GPU NVIDIA, Intel QSV/VAAPI e Raspberry Pi, e dá recomendações. Não exige AVX. |

## Próximas versões

- IA de objetos (pessoa, carro, animal) na GPU, Telegram, MQTT e push no celular.
- PTZ (ONVIF), áudio bidirecional, leitura de placas, reconhecimento facial, timelapse, upload para nuvem e WebRTC para acesso remoto.

## Instalação (pacote offline, já vem tudo)

Baixe o instalador do seu sistema em **[Releases](../../releases/latest)**. Ao lado de cada arquivo há um `.sha256` para conferir o download.

Os pacotes trazem **tudo** o que o Atalaia usa: Python próprio, bibliotecas, FFmpeg estático (com NVENC/NVDEC) e go2rtc. A instalação não baixa nada e não existem plugins para instalar depois. O programa vem **zerado**: sem câmeras, sem usuários e sem imagens. No primeiro acesso um assistente cria o administrador e leva à importação do Agent DVR.

| Sistema | Arquivo | Como instalar |
|---|---|---|
| **Debian, Ubuntu, Mint** (recomendado no servidor) | `atalaia_0.4.0_amd64.deb` | `sudo apt install ./atalaia_0.4.0_amd64.deb` |
| **Fedora, RHEL, Rocky, openSUSE** | `atalaia-0.4.0-1.x86_64.rpm` | `sudo dnf install ./atalaia-0.4.0-1.x86_64.rpm` |
| **Qualquer Linux, sem instalar** | `Atalaia-0.4.0-x86_64.AppImage` | `chmod +x` e abrir. Roda como programa comum, com dados em `~/.local/share/atalaia` |
| **FreeBSD 14** (amd64) | `atalaia-0.4.0-freebsd14-amd64.pkg` | `pkg add atalaia-0.4.0-freebsd14-amd64.pkg` |
| **macOS 11 ou mais novo** | `Atalaia-0.4.0-macos-apple-silicon.dmg` / `-intel.dmg` | Abrir o .dmg e arrastar para Aplicativos. Na 1ª vez: botão direito → Abrir (o app não tem assinatura Apple) |
| **Windows 10/11** (64 bits) | `atalaia-0.4.0-windows-x64-setup.exe` | Assistente de instalação; pergunta a porta e configura o serviço e o firewall |

- **.deb / .rpm:** programa em `/opt/atalaia`, dados em `/var/lib/atalaia`, serviço `atalaia` (systemd) iniciando com o computador. A porta fica em `/etc/default/atalaia`. Para atualizar, instale o pacote novo: configuração e gravações são mantidas. Para remover: `sudo apt remove atalaia` (`purge` apaga também a configuração; gravações nunca são apagadas).
- **FreeBSD:** o pacote leva um runtime próprio (Python e FFmpeg dos pacotes oficiais do FreeBSD), então instala sem internet. Serviço `atalaia` (rc.d), dados em `/var/db/atalaia`, porta em `sysrc atalaia_port=8090`. Não há NVENC no FreeBSD.
- **macOS:** ao abrir o app ele registra um serviço do usuário (inicia com o login) e abre a interface. Dados em `~/Library/Application Support/Atalaia`. No .dmg há o `Desinstalar Atalaia.command`.
- **Windows:** programa em `C:\Program Files\Atalaia`, dados em `C:\ProgramData\Atalaia`, inicia com o Windows mesmo sem ninguém logado. Remova em *Configurações → Aplicativos*.

### Migrando do Agent DVR

1. Copie para o servidor a pasta de mídia do Agent DVR e a pasta `C:\Program Files\Agent\Media\XML` (ou o .zip de backup do Agent DVR).
2. No primeiro acesso, depois de criar o administrador, o assistente pede a pasta XML (passo 1) e a pasta de mídia, que entra como **Acervo** (passo 2).
3. As gravações antigas aparecem na linha do tempo de cada câmera. O acervo é somente leitura: nada é apagado nele.
4. Os dois sistemas podem rodar em paralelo durante a transição. Atenção: algumas câmeras baratas aceitam só 1 ou 2 conexões.

### Hardware modesto

- A gravação em *stream copy* grava muitas câmeras mesmo num processador antigo, sem AVX e com 4 GB de RAM.
- GPUs NVIDIA antigas (ex.: Maxwell, GTX 750 Ti) decodificam e codificam apenas **H.264**, não H.265. Configure o **substream** das câmeras em H.264 para a análise de movimento e IA rodar na GPU.
- No Linux, placas Maxwell usam o driver NVIDIA da série **580**, a última com suporte a elas.
- Sem AVX a gravação funciona normalmente; a IA vai precisar da GPU.
- Com pouca RAM, prefira Linux sem interface gráfica (Debian ou Ubuntu Server).

## Esqueci a senha

Para redefinir a senha de um administrador, no servidor: `atalaia --data PASTA --reset-admin USUARIO` (no Linux: `sudo -u atalaia atalaia --data /var/lib/atalaia --reset-admin admin`).

O Atalaia é um software independente. Ele só **lê** os arquivos de configuração e gravações do Agent DVR para migração: não usa código, servidores nem licenças do Agent DVR/iSpyConnect.
