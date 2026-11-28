# Changelog

Formato: uma entrada por versão (data, mudanças, verificação). Versionamento
MAJOR.MINOR.PATCH com `VERSION` como fonte única: PATCH a cada commit de
trabalho, MINOR ao concluir e validar uma entrega, MAJOR em grande evolução ou
mudança incompatível.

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
