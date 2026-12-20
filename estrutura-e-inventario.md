# Portfólio profissional — Segurança de Redes

**Status:** rascunho para aprovação do foco (vagas × clientes)
**Data:** 19/12/2026

## Posicionamento sugerido

> Profissional de infraestrutura e redes em transição para segurança da informação, com experiência prática em ambientes reais de pequenas e médias empresas: monitoramento com Zabbix e Grafana, firewall, segmentação de rede, controle de acesso e hardening. Meu trabalho é transformar rede "que só funciona" em rede observável, segmentada e com alerta antes da falha virar prejuízo.

Por que essa frase funciona:
- Não promete título que ainda não tem (sem inflar "especialista sênior").
- Vende o diferencial real: experiência de campo em produção, não só laboratório.
- Serve tanto para vaga de segurança de redes/operações quanto para cliente PME.

## O que você já tem (inventário honesto)

### Pronto para publicar
1. **Estudo de caso do condomínio (anonimizado)** — monitoramento de CFTV e rede com Zabbix/Grafana, SNMPv3 authPriv, template próprio por engenharia reversa do gravador, painel somente leitura via VPN, falhas reais detectadas no primeiro dia. Já escrito e revisado.
   - Arquivo: `projects/monitoramento-cftv-condominio/estudo-de-caso-portfolio.md`
   - Falta só: prints sanitizados ou recriados com dados fictícios.

### Aproveitável com anonimização
2. **Regularização de licenciamento e ativos** — inventário de computadores, identificação de ativação não regular de Windows/Office e plano de regularização com comunicação diplomática ao cliente. Mostra governança e gestão de risco, não só técnica.
3. **Continuidade de conectividade** — roteador com failover entre dois links (Vivo/Claro) e testes de verificação por interface. Mostra resiliência de rede.
4. **Proteção de endpoints** — administração de Bitdefender GravityZone e avaliação de cobertura (inclusive limites da licença para dispositivos móveis).

### Em andamento — publicar só quando concluir
5. **Segmentação Wi-Fi corporativa** — SSID único com duas senhas (PPSK), cada uma caindo em uma VLAN diferente, em roteador/switch/APs Grandstream. Quando fechar, vira o segundo estudo de caso, e é o mais "segurança de redes" de todos.
6. **Alertas no Telegram** — notificação ao abrir e ao resolver problema de câmera/gravador (etapa do projeto do condomínio, prevista para segunda-feira).

### Laboratório a documentar (quando houver fôlego, um de cada vez)
7. **SIEM com Wazuh** — você já tinha a intenção de documentar no GitHub. É a peça que conversa com SOC.
8. **Hardening de pfSense** — regras, VPN, segmentação e registro de decisões em ambiente de laboratório.
9. **IAM** — seu foco declarado de longo prazo; entra como trilha de estudo, não como experiência, até ter projeto real.

## Estrutura proposta do portfólio

1. **Cabeçalho** — nome, título ("Infraestrutura e Segurança de Redes"), cidade (Salto/SP), links (GitHub, LinkedIn, e-mail profissional).
2. **Sobre** — 4 a 6 linhas com o posicionamento acima, anos de experiência em TI/suporte e a transição para segurança.
3. **Competências** — agrupadas, sem lista infinita:
   - Redes: TCP/IP, VLAN, Wi-Fi corporativo, VPN, failover, VoIP/SIP
   - Segurança: firewall (pfSense), SNMPv3, menor privilégio, hardening, segmentação, endpoint (GravityZone)
   - Monitoramento: Zabbix (templates próprios, descoberta, triggers), Grafana, SNMP, ICMP
   - Infraestrutura: Proxmox VE, Linux (Debian), Windows, backup
4. **Estudos de caso** — problema → solução → resultado, sempre anonimizados, com números reais.
5. **Laboratórios e estudos** — Wazuh, pfSense, trilha Security+/CCNA e graduação em TI (UNIVESP) como "em preparação", sem prometer o que ainda não aconteceu.
6. **Contato** — um canal só, claro.

## Formato recomendado (mínimo viável primeiro)

1. **GitHub** — repositório do portfólio com o estudo de caso do condomínio e, depois, artefatos sanitizados (template Zabbix, dashboard Grafana). É onde recrutador técnico confere se é verdade.
2. **PDF de uma página** — resumo para anexar em candidatura ou mandar para cliente.
3. **LinkedIn** — seção "Em destaque" apontando para o GitHub.
4. Site próprio só depois, se fizer sentido — não é pré-requisito.

## Regras de sanitização (não negociáveis)

- Nenhum nome de cliente, IP, nome de local/câmera, credencial ou dado que identifique o ambiente.
- Prints preferencialmente recriados com dados fictícios.
- Número real pode, identidade não.
- Projeto em andamento entra como "em implantação", nunca como entregue.
- Certificação e diploma só entram quando existirem; até lá, "em preparação".

## Próximos passos (um degrau de cada vez)

1. Você aprova o foco: **vagas**, **clientes da Quadrant** ou **os dois em versões separadas**.
2. Eu monto a versão mínima: GitHub README + estudo de caso do condomínio + PDF de uma página.
3. Quando a segmentação Wi-Fi/VLAN fechar, ela vira o segundo estudo de caso.
4. Wazuh entra depois, como laboratório documentado.

## Pendências que só você resolve

- [ ] Confirmar se já tem GitHub e LinkedIn ativos (e os links).
- [ ] Confirmar os anos de experiência que quer declarar.
- [ ] Aprovar ou ajustar a frase de posicionamento.
