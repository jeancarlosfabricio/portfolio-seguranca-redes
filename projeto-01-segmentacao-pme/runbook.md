# Runbook — Projeto 01

> Estado: rascunho. Preencher durante a implementação e validar cada procedimento antes de declarar o projeto concluído.

## Subir o laboratório

1. Confirmar que o adaptador bridged do PNETLab continua isolado.
2. Ligar firewall e switch.
3. Ligar somente os nós da fase em teste.
4. Validar gateways, DHCP e DNS antes dos testes de regra.

## Backup

- Exportar configuração do firewall após cada fase aprovada.
- Exportar configuração do switch após cada fase aprovada.
- Sanitizar segredos antes de salvar em `configs/`.
- Registrar data, fase e commit correspondente.

## Falhas prováveis

| Sintoma | Primeira verificação |
|---|---|
| Host sem IP | porta de acesso, VLAN da porta, DHCP da VLAN |
| Host com IP mas sem gateway | trunk, VLAN no firewall, interface lógica |
| Acesso permitido indevidamente | ordem das regras, aliases, regra ampla anterior |
| DMZ não responde | NAT, regra WAN, gateway do servidor web |
| IDS sem alerta | interface monitorada, regras ativas, modo IDS |

## Encerrar a sessão

1. Salvar configurações e evidências.
2. Atualizar diário e matriz de testes.
3. Desligar nós do lab.
4. Commit da etapa concluída.
