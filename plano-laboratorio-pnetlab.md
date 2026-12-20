# Laboratório PNETLab — plano de projetos documentados

**Data:** 19/12/2026
**Objetivo:** criar projetos novos de segurança de redes numa VM na própria máquina, documentando absolutamente tudo para virar portfólio.

## Decisão registrada

Em 19/12/2026, Jean trocou o EVE-NG pelo **PNETLab** como plataforma do laboratório. A página oficial de download oferece o arquivo **.ova da versão 4.2.10** para importar no VMware ou VirtualBox, e o PNETLab tem **modo offline** com funções completas, sem precisar de internet nem de cadastro — é o modo recomendado aqui.

Regras de segurança do próprio lab, desde o primeiro dia:

- VM do PNETLab **isolada**: rede somente host (host-only) ou NAT controlado, nunca exposta à internet, sem port forwarding no roteador de casa.
- **Senhas padrão trocadas no primeiro acesso** (a documentação oficial publica as contas padrão de instalação e do modo offline; elas não podem sobreviver ao P00).
- Modo **offline** como padrão; modo online só se um dia houver motivo concreto, e aí a decisão entra no diário de bordo.

## Dimensionamento prático

O PNETLab roda nós dentro da VM, ou seja, é virtualização aninhada: a CPU precisa ter VT-x/EPT (Intel) ou AMD-V (AMD) ligado na BIOS/UEFI, e o hypervisor precisa repassar isso para a VM.

| Cenário | Máquina física | VM do PNETLab | O que roda bem |
|---|---|---|---|
| Mínimo | 8 threads, 16 GB RAM | 4–8 vCPU, 8–10 GB RAM, 120 GB SSD | Labs pequenos: firewall + 1 switch + poucos hosts |
| Recomendado | 16 threads, 32 GB RAM | 8–16 vCPU, 16–24 GB RAM, 200–300 GB SSD | Topologias completas de PME, Zabbix, Wazuh junto |
| Folga | 32 GB+ RAM | 24 GB+ para a VM | Vários nós pesados ao mesmo tempo |

Regras práticas:
- A documentação oficial pede no mínimo 4 processadores, 6 GB de RAM e 40 GB para a VM (labs pequenos) e recomenda 8 processadores, 24 GB e 200 GB. A tabela acima é o dimensionamento prático para os nossos projetos, que incluem firewall, Zabbix e Wazuh.
- SSD é obrigatório na prática; HD mecânico deixa o lab insuportável.
- Não entregue toda a RAM da máquina para a VM: o Windows precisa respirar.
- No Windows, Hyper-V/WSL2 e o VMware disputam a virtualização aninhada. Se a opção "Virtualize Intel VT-x/EPT or AMD-V/RVI" ficar cinza no VMware, é esse conflito — decide-se um caminho e documenta-se a decisão.

## Rota de instalação sugerida

1. **VMware Workstation** (gratuito para uso pessoal) como hypervisor no Windows. A documentação oficial também aceita VirtualBox, mas o VMware é a rota mais testada para virtualização aninhada; um hypervisor só, para não disputar a CPU.
2. Baixar o **.ova oficial do PNETLab 4.2.10** da página de download do projeto e importar no VMware, com o disco em SSD.
3. Ajustar a VM ao dimensionamento acima e marcar **Virtualize Intel VT-x/EPT or AMD-V/RVI** nas configurações do processador. Sem isso, os nós QEMU não sobem e o console avisa que não encontrou VT-x/AMD-V.
4. Rede da VM em host-only para gerência, com IP fixo; NAT só temporariamente, se precisar baixar algo.
5. Primeiro acesso pelo navegador, **modo offline**, troca imediata das senhas padrão e snapshot da VM limpa ("instalação limpa") antes de qualquer lab.
6. Backup: exportar labs e configurações para fora da VM em cada projeto concluído.

## Imagens: começar pelo que é livre e legal

O PNETLab não fornece mais imagens (IOS) junto dos labs da Store; cada nó usa uma imagem que você fornece. Labs prontos da Store servem como referência de estudo, mas os projetos do portfólio serão construídos do zero e documentados por nós. Para o portfólio ser publicável sem dor de cabeça:

**Livre/aberto para começar**
- pfSense ou OPNsense (firewall — sua praia)
- VyOS (roteador)
- Debian/Ubuntu (servidores e hosts)
- VPCS (hosts leves para teste)
- OpenWrt, MikroTik CHR (respeitando os termos de licença de cada um)

**Somente com licença própria**
- Cisco IOL/vIOS/C8000v e demais imagens de fabricante: só com licença válida (ex.: Cisco Modeling Labs). Nada de imagem pirata — portfólio de segurança não pode nascer assim, e isso também se documenta.

## Sequência de projetos (um de cada vez)

Cada projeto nasce do anterior e gera um estudo de caso publicável.

- **P00 — Fundação do laboratório**: instalação, isolamento de rede, senhas, snapshot, backup, inventário de imagens e licenças. O primeiro documento do portfólio é o próprio lab bem montado.
- **P01 — Rede de PME segmentada**: firewall (pfSense/OPNsense) + switch com VLANs de usuários, servidores, CFTV e visitantes; DHCP/DNS por VLAN; regras entre VLANs negando por padrão e liberando só o necessário. É o projeto que mais conversa com seu trabalho real.
- **P02 — Gestão segura dos equipamentos**: SSH com chave, SNMPv3 authPriv, autenticação centralizada (RADIUS), syslog, NTP e backup automático de configurações.
- **P03 — VPN**: site-to-site entre duas "filiais" e acesso remoto (WireGuard e/ou IPsec), com testes de queda e reconexão.
- **P04 — Monitoramento do lab**: Zabbix + Grafana vigiando os nós do PNETLab via SNMPv3, com alertas. Conecta direto com sua experiência do condomínio.
- **P05 — Detecção**: Suricata (IDS) + Wazuh (SIEM) recebendo logs do firewall e dos servidores; simular eventos e documentar a detecção.
- **P06 — Continuidade**: dois links WAN simulados, failover automático e medição do tempo de convergência.
- **P07 — Controle de acesso à rede (802.1X)**: projeto avançado, quando os anteriores estiverem firmes.

## Sistema de documentação ("absolutamente tudo")

Um repositório Git (depois GitHub) com esta estrutura:

```text
portfolio-redes/
  README.md                  <- vitrine: quem sou, projetos, links
  00-laboratorio/            <- P00: instalação e fundação do PNETLab
  01-rede-pme-segmentada/
  02-gestao-segura/
  03-vpn/
  04-monitoramento/
  05-deteccao-siem/
  06-continuidade/
  07-nac-8021x/
  modelos/                   <- templates reutilizáveis
```

Dentro de cada projeto:

```text
README.md            <- resumo publicável (problema, solução, resultado)
01-objetivo.md       <- o que será construído e por quê
02-topologia.md      <- desenho + tabela de endereçamento IP
03-decisoes.md       <- escolhas, alternativas descartadas e motivos
04-passo-a-passo.md  <- execução reproduzível, comando a comando
05-testes.md         <- matriz de testes: esperado x obtido, com evidência
06-diario.md         <- diário de bordo por sessão (erros inclusive)
configs/             <- configurações exportadas e sanitizadas
evidencias/          <- prints nomeados por etapa (01-..., 02-...)
```

Regras de ouro:
- **Diário de bordo em toda sessão**: data, objetivo do dia, o que foi feito, o que quebrou, hipótese, correção. Erro documentado vale tanto quanto acerto — é o que separa portfólio real de tutorial copiado.
- **Commit no Git a cada etapa concluída**, com mensagem dizendo o que mudou.
- **Nenhuma senha, chave ou dado real** nos arquivos publicados; configurações sempre sanitizadas.
- **Teste antes de declarar pronto**: cada projeto só fecha com a matriz de testes preenchida.
- Resumo de cada projeto em português; versão em inglês quando for publicar para vagas (treina o idioma e amplia alcance).

O modelo completo de documento de projeto está em `modelo-documentacao-projeto.md`, nesta mesma pasta.

## Coleta das especificações da sua máquina

Para dimensionar a VM sem chute, rode no PowerShell do Windows e me mande a saída:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
Get-CimInstance Win32_ComputerSystem | Select-Object @{n='RAM_GB';e={[math]::Round($_.TotalPhysicalMemory/1GB)}}
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" | Select-Object DeviceID, @{n='Livre_GB';e={[math]::Round($_.FreeSpace/1GB)}}
```

E me diga também: versão do Windows e se já tem VMware, VirtualBox ou Hyper-V/WSL2 em uso.
