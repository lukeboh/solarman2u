# Prompt da sessão local (leitura direta dos loggers)

Para rodar no PC Windows ligado à mesma rede das placas (`192.168.1.x`), num
Claude Code aberto em `C:\Users\luciano\git\lukeboh`. Antes, prepare a máquina
conforme o guia do home-env: `docs/workflows/preparacao-windows.md` (política
de execução, git e Claude Code).

Rode de dia. Os microinversores são alimentados pelos painéis e podem ficar
offline à noite.

```text
Contexto: tenho 4 microinversores, cada um com um logger Wi-Fi Solarman. Todos estão na minha rede local (192.168.1.0/24). O repositório privado lukeboh/solarman2u (branch main) monitora a geração pela nuvem da Solarman, que exige captcha no login. Quero passar a ler os dados direto dos loggers pela rede local, pelo protocolo Solarman V5 (Modbus encapsulado, porta TCP 8899), usando a biblioteca Python pysolarmanv5.

Inventário (está em config/devices.json e docs/equipamentos.md do repositório):
| Logger SN  | IP            | Microinversor SN |
| 4085300176 | 192.168.1.166 | 2111240135 |
| 4068627988 | 192.168.1.196 | 2111240166 |
| 4083882639 | 192.168.1.198 | 2111240783 |
| 3898565150 | 192.168.1.126 | 24072803F5 |
O logger 3898565150 é de outra série (MAC D0:27:87…, os outros são 30:EA:E7…). Provavelmente o microinversor dele foi trocado, então pode ter outro modelo ou outro mapa de registradores.

Tarefas, em ordem:
1. Se C:\Users\luciano\git\lukeboh\solarman2u não existir, clone o repositório. Depois atualize a branch main e leia o README, o docs/equipamentos.md, o config/devices.json, o VERSION e o CHANGELOG.md.
2. Conectividade: para cada IP, teste ping e as portas TCP 8899 e 80 (Test-NetConnection). Mostre uma tabela com o resultado. Se um IP não responder, procure o MAC correspondente na tabela ARP (arp -a); o DHCP pode ter trocado o IP. Atenção: os microinversores são alimentados pelos painéis e podem ficar offline à noite. Se todos estiverem inacessíveis fora do horário de sol, diga isso e pare.
3. Ambiente Python: use uv (padrão do home-env; se faltar, rode "he install python"). Crie o .venv do projeto e adicione pysolarmanv5 ao requirements.txt.
4. Crie scripts/probe_local.py. Ele deve ler o config/devices.json e, para cada logger, conectar com PySolarmanV5(ip, logger_sn, port=8899, mb_slave_id=1, timeout=10). As leituras são SOMENTE LEITURA (function code 3/4, holding/input registers). É PROIBIDO escrever qualquer registrador ou alterar a configuração dos inversores ou dos loggers.
   a. Primeiro valide o mapa: leia o número de série do inversor (nos Deye micro, holding registers 3 a 7, em ASCII) e compare com o inverter_sn esperado.
   b. Depois leia os registradores principais do mapa Deye micro: status de operação, energia do dia e energia total, potência AC de saída, tensão e frequência da rede, temperatura, e tensão/corrente de cada entrada PV. Confira endereços e escalas no arquivo deye_micro.yaml da integração ha-solarman (davidrapan/ha-solarman) antes de assumir qualquer valor.
   c. Mostre os valores brutos e convertidos. Grave a saída em data/probe-<data>.json (já ignorado pelo git).
   d. Se um logger falhar ou o número de série não bater, registre o motivo e siga para o próximo.
5. Compare os números lidos (energia do dia, potência) com o que o app Solarman mostra. Marque cada registrador como confirmado ou duvidoso.
6. Documente os resultados em docs/equipamentos.md (seção "Leitura local") e, se fizer sentido, acrescente ao config/devices.json o modelo, o firmware e o mapa de registradores confirmados.
7. Versionamento e commits, conforme o home-env:
   - Suba o PATCH no VERSION e registre no CHANGELOG.md a data, as mudanças e a verificação que realmente foi feita.
   - Mensagens de commit em Conventional Commits + Gitmoji, em pt-BR.
   - Faça push na main só se o script rodou com sucesso contra os loggers reais. Caso contrário, faça o commit, não faça push e me avise.

Não ponha senhas nem tokens em arquivos versionados. No fim, me dê um resumo: o que respondeu, o que foi lido de cada microinversor e quais são os próximos passos para trocar o monitor de nuvem pelo coletor local.
```
