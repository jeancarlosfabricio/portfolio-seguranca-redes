# Catálogo de projetos do portfólio

**Definido por Jean em 19/12/2026.** Portfólio de segurança de redes com projetos de laboratório que simulam problemas reais de pequenas e médias empresas, documentando raciocínio de engenharia: problema, arquitetura, tecnologias e justificativas, implementação reproduzível, validação positiva e negativa, ataque e defesa mapeados ao MITRE ATT&CK, operação, runbook e lições aprendidas.

## Contexto conhecido

- Laboratório PNETLab 4.2.10 em VMware Workstation, modo offline, rede interna 10.8.8.0/24 com saída para a internet e adaptador bridged isolado.
- Computador hospedeiro com 8 GB de RAM; VM do PNETLab com 4 GB de RAM, 16 vCPU e disco de 100 GB.
- Repositório privado `jeancarlosfabricio/portfolio-seguranca-redes`, com push inicial já feito.
- Imagens disponíveis no PNETLab: **nenhuma** em 19/12/2026. Stack inicial escolhida por leveza e licenciamento: pfSense CE, MikroTik CHR, Alpine Linux e VPCS.
- Snapshot final isolado do P00: **a confirmar**.

## Projetos

### Projeto 1 — Segmentação de rede de PME com firewall, VLANs e DMZ

Rede plana onde estações, servidores, impressoras, câmeras e Wi-Fi de visitantes se enxergam. Firewall de borda, trunk 802.1Q, VLANs de usuários, servidores, DMZ, CFTV/IoT, visitantes e gerência, servidor web publicado na DMZ, regras de negar por padrão e proteções de camada 2 quando a imagem do switch suportar.

### Projeto 2 — VPN site-to-site e acesso remoto seguro com MFA

Filial e home office sem RDP exposto nem VPN só com senha fraca. IPSec IKEv2 entre matriz e filial, VPN de acesso remoto, FreeRADIUS com TOTP, acesso por perfil e logs de autenticação.

### Projeto 3 — Controle de acesso à rede com 802.1X e Active Directory

Identidade vinculada ao acesso à rede: AD como fonte de identidade, RADIUS/NPS como autenticador, VLAN dinâmica por grupo, VLAN de quarentena em falha, PEAP-MSCHAPv2 e EAP-TLS se os recursos permitirem. Também serve como peça para IAM.

### Projeto 4 — Mini SOC com SIEM, IDS e detecção de ataques

Coleta centralizada de logs, Suricata, Wazuh com agentes, simulações controladas dentro do laboratório, alertas mapeados ao MITRE ATT&CK, triagem e relatório de incidente. Dimensionar com cuidado por causa da RAM.

### Projeto 5 — Hardening e gestão segura de equipamentos de rede

Rede de gerência dedicada, bastion, AAA centralizado, SSH com chaves, SNMPv3, NTP, syslog, backup versionado de configurações e checklist de conformidade antes/depois.

## Decisões de contexto

- Ritmo: até 6 horas por fim de semana.
- Documentação: somente em português por enquanto.
- Windows Server e Kali ficam fora da stack inicial por consumo de memória; identidade e ataque serão simulados com Linux, FreeRADIUS/OpenLDAP e Alpine com ferramentas de rede, registrando as diferenças para AD/Kali.
- Ordem proposta: Projeto 1, Projeto 5, Projeto 2, Projeto 3 e Projeto 4.

## Regras de trabalho

1. Um projeto por vez, em fases, confirmando escopo, imagens e recursos antes de começar.
2. Realismo: se uma imagem ou recurso não existir, registrar e propor alternativa equivalente.
3. Explicar o porquê de cada decisão, não só os comandos.
4. Simulações de ataque somente dentro do laboratório isolado.
5. Nenhum segredo real no repositório; configurações sanitizadas e placeholders.
6. Honestidade: ambiente de laboratório identificado como laboratório.
7. Erros e correções documentados em lições aprendidas.
8. Commits em Conventional Commits, um por etapa lógica; branches por projeto e issues como checklist quando fizer sentido.
9. Cada README de projeto termina com “Habilidades demonstradas”.
