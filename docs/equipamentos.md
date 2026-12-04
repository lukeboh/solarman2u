# Equipamentos: loggers e microinversores

Levantamento feito por Luciano em 28/11/2026 (app Solarman e página web de
cada logger). Fonte legível por máquina: [`config/devices.json`](../config/devices.json).

## Visão geral

- **4 microinversores**, cada um com **1 logger Wi-Fi Solarman** (relação 1:1).
- Os 4 loggers estavam **On-line** e com status **Normal** no app
  (última comunicação em 28/11/2026, 17:58–17:59 UTC-03:00).
- Rede local: `192.168.1.0/24`.

## Inventário

| Logger SN | Rede Wi-Fi do logger (AP) | IP na LAN (28/11/2026) | MAC do módulo | Microinversor SN |
|---|---|---|---|---|
| 4085300176 | AP_4085300176 | 192.168.1.166 | 30:EA:E7:FA:3A:AE | 2111240135 |
| 4068627988 | AP_4068627988 | 192.168.1.196 | 30:EA:E7:FA:5F:04 | 2111240166 |
| 4083882639 | AP_4083882639 | 192.168.1.198 | 30:EA:E7:FA:30:6A | 2111240783 |
| 3898565150 | AP_3898565150 | 192.168.1.126 | D0:27:87:43:22:72 | 24072803F5 |

Como cada dado foi obtido:

- **Rede Wi-Fi (AP)**: lista de redes do iPhone. Cada logger publica a rede
  `AP_<SN do logger>`, protegida por senha. O sinal estava fraco (1–2 barras)
  no ponto em que o celular estava.
- **Par logger ↔ microinversor**: tela do logger no app Solarman
  ("Conectar ao dispositivo → Micro-inversor"). A ordem das listas de
  Loggers e Micro-inversores no app **não** corresponde ao par.
- **IP e MAC**: página web de cada logger, em
  `http://<ip>/index_cn.html` → Advanced → Access point.

Configuração do AP de cada logger (igual nos quatro): Network mode `11bgn`,
canal `Auto-select`, SSID `AP_<SN>`. O menu da página tem Status, Wizard,
Quick Set, Advanced (Remote server, Access point, Security setting), Upgrade,
Restart e Reset.

## Observações e hipóteses

- **O logger 3898565150 é diferente dos outros.** O MAC é de outro fabricante
  ou série (`D0:27:87…`; os outros três são `30:EA:E7…`), e o SN é de série
  mais antiga (`38…` contra `40…`).
- **Ele está ligado ao microinversor mais recente.** Os SNs `2111…` são
  compatíveis com um lote de nov/2021, e `24072803F5` (formato diferente,
  com letras) com jul/2024.
- **Hipótese, não confirmada:** o microinversor `24072803F5` substituiu um
  original (garantia ou defeito) e reaproveitou o logger antigo. Por isso
  ele pode ter outro modelo, firmware ou mapa de registradores Modbus.
- **Modelo e fabricante ainda não confirmados.** O formato (logger
  Solarman ligado ao microinversor, rede `AP_<SN>`) é o padrão dos
  microinversores Deye e de marcas com o mesmo hardware (Bosswerk, Sunsynk
  e outras). Confirmar pela etiqueta ou por "Mais informações do
  dispositivo" no app.
- **Os IPs vêm do DHCP** e podem mudar. Recomendado criar reserva DHCP por
  MAC no roteador. Se um IP não responder, procurar o MAC com `arp -a`.

## Acesso local aos loggers

### Página web

- Pela rede da casa: `http://<ip>/` (ex.: `http://192.168.1.166/index_cn.html`).
- Pela rede do próprio logger: conectar ao Wi-Fi `AP_<SN>` e abrir
  `http://10.10.100.254`.
- Credenciais padrão comuns nesses loggers (não verificadas aqui): Wi-Fi do
  AP `12345678`, página `admin`/`admin`.
- A página mostra o SN do inversor ligado, a potência atual, a energia do
  dia e a total, a rede Wi-Fi em uso e o IP, o firmware e o servidor da
  nuvem configurado.

### Leitura em tempo real (Solarman V5)

- Os loggers respondem na **porta TCP 8899** pelo protocolo Solarman V5
  (Modbus RTU encapsulado). A autenticação é só o **SN do logger**.
- Biblioteca Python: `pysolarmanv5`
  (`PySolarmanV5(ip, logger_sn, port=8899, mb_slave_id=1)`).
- Dados esperados (mapa dos Deye micro, a confirmar contra o
  `deye_micro.yaml` da integração `davidrapan/ha-solarman`):
  - SN do inversor (holding registers 3–7, ASCII), para validar o mapa;
  - status de operação, energia do dia e total (geral e por entrada PV);
  - potência AC de saída, tensão e frequência da rede, temperatura;
  - tensão e corrente de cada entrada PV (MPPT);
  - em alguns modelos, liga/desliga e limite de potência (escrita).
    **Este projeto só lê; nunca escreve registradores.**
- Vantagem em relação à nuvem: sem login, captcha ou `refresh_token`, com
  dados mais detalhados e frequentes.
- Limites:
  - só funciona de dentro da LAN. O GitHub Actions não alcança; seria
    preciso uma máquina em casa (PC, Raspberry Pi) ou acesso via Tailscale;
  - os microinversores são alimentados pelos painéis e podem ficar offline
    à noite.

Próximo passo: rodar a sessão local descrita em
[`prompt-sessao-local.md`](prompt-sessao-local.md).

## Segurança

Esses loggers costumam vir com credenciais padrão fracas, e o AP fica sempre
ligado: alguém ao alcance do sinal pode alterar a configuração. Recomendado
trocar a senha do AP e a de `admin` em cada logger ("Security setting" na
página web). Não registrar as senhas neste repositório.
