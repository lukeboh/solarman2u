# Changelog

Formato: uma entrada por versão (data, mudanças, verificação). Versionamento
MAJOR.MINOR.PATCH com `VERSION` como fonte única: PATCH a cada commit de
trabalho, MINOR ao concluir e validar uma entrega, MAJOR em grande evolução ou
mudança incompatível.

## [0.1.1] - 2026-12-04

- `docs/equipamentos.md`: inventário detalhado dos 4 loggers e 4
  microinversores (SN, rede Wi-Fi, IP, MAC, par logger ↔ microinversor), de
  onde veio cada dado, configuração do AP, hipóteses (logger 3898565150 de
  outra série, microinversor 24072803F5 provavelmente substituído), acesso
  local (página web, Solarman V5 na porta 8899) e recomendações de segurança.
- `docs/prompt-sessao-local.md`: prompt para a sessão local que testa os
  loggers com `pysolarmanv5`, com o caminho `C:\Users\luciano\git\lukeboh`.
- `config/devices.json`: status observado no app, modo/canal do AP e IP do
  logger no próprio AP.
- README: seção de inventário resumida, com links para os novos documentos.
- Verificação: só documentação; `config/devices.json` validado como JSON.

## [0.1.0] - 2026-11-28

Adoção do versionamento. O ponto de partida consolida o que já existia:

- Monitor de início/fim de produção diária com estado em `data/state.json`
  e alerta por e-mail (SMTP), com notificadores isolados em
  `solarman_alerts/notifiers/`.
- Login na Solarman por navegador (Playwright) e tentativa HTTP com o
  payload real de password grant; renovação por `refresh_token`.
- Caminho 100% remoto: Codespaces para o login inicial e GitHub Actions
  agendado para o monitoramento; sem e-mails repetidos de falha enquanto a
  configuração está incompleta.
- Inventário dos equipamentos em `config/devices.json` (4 loggers,
  4 microinversores, IPs e MACs na LAN).

Verificação: somente documental (arquivos `VERSION`/`CHANGELOG.md` criados).
A coleta real contra a conta Solarman ainda não foi validada de ponta a ponta;
por isso não há tag `v0.1.0`.
