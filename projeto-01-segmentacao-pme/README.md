# Projeto 01 — Segmentação de rede de PME com firewall, VLANs e DMZ

> Estado: desenho aprovado para iniciar a Fase 0 de imagens. Nenhuma configuração foi aplicada ainda.  
> Ambiente: laboratório isolado no PNETLab, simulando uma PME fictícia.

## 1. Problema observado

Uma PME fictícia mantém estações, servidor de arquivos, impressoras, câmeras, Wi-Fi de visitantes e um servidor web na mesma rede plana. Qualquer equipamento comprometido enxerga os demais. Um ransomware em uma estação pode alcançar o servidor; um visitante pode sondar câmeras e impressoras; uma falha no servidor web exposto pode virar caminho para a rede interna.

Se nada for feito, o impacto de um único comprometimento tende a ser a empresa inteira: indisponibilidade, perda ou vazamento de arquivos, interrupção do CFTV e recuperação lenta por falta de contenção.

## 2. Arquitetura escolhida

O firewall é o ponto de decisão entre segmentos. O switch transporta as VLANs por trunk 802.1Q e entrega portas de acesso separadas. A regra padrão entre VLANs é negar; cada liberação precisa de origem, destino, serviço e justificativa.

```mermaid
flowchart TB
    EXT["Cliente externo simulado<br/>198.51.100.50"] --> WAN["WAN simulada<br/>198.51.100.0/24"]
    WAN --> FW["Firewall pfSense CE<br/>WAN 198.51.100.2"]
    FW -->|"trunk 802.1Q"| SW["Switch MikroTik CHR<br/>bridge com VLAN filtering"]
    SW --> U["VLAN 10 Usuários<br/>10.10.10.0/24"]
    SW --> S["VLAN 20 Servidores<br/>10.10.20.0/24"]
    SW --> D["VLAN 30 DMZ<br/>10.10.30.0/24"]
    SW --> C["VLAN 40 CFTV/IoT<br/>10.10.40.0/24"]
    SW --> V["VLAN 50 Visitantes<br/>10.10.50.0/24"]
    SW --> G["VLAN 99 Gerência<br/>10.10.99.0/24"]
```

### Endereçamento

| VLAN | Segmento | Rede | Gateway | Nós previstos |
|---:|---|---|---|---|
| 10 | Usuários | 10.10.10.0/24 | 10.10.10.1 | estação Alpine, impressora simulada |
| 20 | Servidores | 10.10.20.0/24 | 10.10.20.1 | servidor de arquivos/aplicação Alpine |
| 30 | DMZ | 10.10.30.0/24 | 10.10.30.1 | servidor web Alpine em 10.10.30.10 |
| 40 | CFTV/IoT | 10.10.40.0/24 | 10.10.40.1 | câmera/NVR simulados |
| 50 | Visitantes | 10.10.50.0/24 | 10.10.50.1 | cliente visitante |
| 99 | Gerência | 10.10.99.0/24 | 10.10.99.1 | estação administrativa e interfaces de gestão |

WAN simulada: `198.51.100.0/24`, faixa TEST-NET-2 reservada para documentação. Firewall em `198.51.100.2`; cliente externo simulado em `198.51.100.50`. A saída real para baixar pacotes, quando necessária, será uma interface separada ligada à nuvem NAT do PNETLab e desligada durante os testes de isolamento, para não misturar internet real com a WAN fictícia.

### Fluxos permitidos

- Usuários acessam o servidor interno somente nos serviços definidos do projeto.
- Usuários e visitantes saem para a WAN simulada; visitantes não acessam nenhuma VLAN interna.
- Cliente externo acessa somente HTTP/HTTPS publicado na DMZ por NAT/port forward.
- DMZ não inicia conexão para usuários, servidores, CFTV ou gerência.
- CFTV não inicia conexão para usuários, servidores, DMZ ou visitantes; visualização, se simulada, parte de origem autorizada.
- Gerência acessa interfaces administrativas do firewall e do switch; nenhuma outra VLAN acessa a gerência.
- DNS e DHCP são entregues pelo firewall por VLAN, com registros e concessões separados.

### Fluxos bloqueados por padrão

- Visitantes para qualquer rede interna.
- DMZ para rede interna.
- CFTV/IoT para estações e servidores.
- Usuários para interfaces de gerência.
- Qualquer tráfego inter-VLAN não listado explicitamente.

## 3. Tecnologias e justificativa

| Tecnologia | Função | Justificativa | Alternativa e trade-off |
|---|---|---|---|
| pfSense CE | Firewall, NAT, DHCP, DNS e pacote Suricata | Jean já conhece, é reconhecido no mercado e o mínimo oficial é 1 GB de RAM, compatível com o laboratório | OPNsense foi descartado nesta fase porque a documentação oficial indica mínimo de 3 GB de RAM e instalador precisando de 3 GB, incompatível com a VM de 4 GB somada aos demais nós |
| MikroTik CHR | Switch gerenciável simulado | Leve, imagem oficial, bridge com VLAN filtering e configuração exportável; licença gratuita limita throughput, irrelevante no laboratório | Cisco IOL/vIOS seria mais próximo de alguns ambientes corporativos, mas exige licença válida que Jean não tem; Open vSwitch é livre, porém menos parecido com switch de PME |
| Alpine Linux | Servidores, estações e atacante controlado | Muito leve, rápido de clonar e suficiente para HTTP, SSH, nmap e serviços simples | Debian é mais familiar e completo, mas consome mais disco e RAM; Kali e Windows são pesados demais para a VM de 4 GB |
| VPCS | Hosts simples de teste | Consumo quase nulo para validar IP, gateway e alcance | Não substitui um sistema real para testes de serviço e ataque |
| Suricata | IDS no firewall | Detecta varredura e tráfego anômalo sem um nó adicional pesado | Um IDS separado daria mais isolamento, mas consumiria RAM que o laboratório não tem |

### Orçamento de memória do laboratório

| Nó | RAM planejada |
|---|---:|
| pfSense CE | 1.024 MB |
| MikroTik CHR | 256 MB |
| Servidor interno Alpine | 256 MB |
| Servidor web DMZ Alpine | 256 MB |
| Estação de usuário Alpine | 256 MB |
| Cliente visitante/atacante Alpine | 256 MB |
| Câmera/NVR simulado ou VPCS | 128 MB |
| **Total dos nós** | **2.432 MB** |

Somando a base do PNETLab, o desenho cabe nos 4 GB da VM com margem pequena. Nós de fases diferentes podem ser desligados quando não estiverem em teste.

## 4. Implementação por fases

### Fase 0 — Imagens e inventário

Baixar somente de fontes oficiais, registrar versão, origem, licença e hash quando disponível. Importar MikroTik CHR, Alpine e pfSense CE, nessa ordem, validando um nó de cada vez antes de montar a topologia. O inventário fica em `docs/inventario-imagens.md`.

### Fase 1 — Base L2/L3

Criar o lab, ligar firewall e switch por trunk, criar VLANs e portas de acesso, configurar gateways, DHCP e DNS por segmento. Validar broadcast isolado e endereçamento antes de qualquer regra permissiva.

### Fase 2 — Regras inter-VLAN

Aplicar negar por padrão, liberar somente os fluxos da arquitetura e registrar logs dos bloqueios relevantes. Exportar configurações sanitizadas.

### Fase 3 — DMZ publicada

Subir o servidor web, criar NAT/port forward somente para HTTP/HTTPS, impedir retorno iniciado pela DMZ e validar acesso externo simulado.

### Fase 4 — Proteções de camada 2

Aplicar o que o MikroTik CHR suportar de forma comprovável: isolamento de portas quando aplicável, controle de broadcast/multicast, proteção contra loop e registro de MACs esperados. DHCP snooping, DAI, port security e BPDU guard só entram na documentação como implementados se forem realmente suportados e testados; caso contrário, entram como limitação e comparação com switch corporativo.

### Fase 5 — IDS e ataque controlado

Ativar Suricata em modo IDS, gerar varredura e tentativas de acesso entre VLANs a partir do cliente visitante/atacante Alpine e correlacionar bloqueios e alertas.

### Fase 6 — Validação, runbook e fechamento

Executar a matriz completa de testes positivos e negativos, guardar evidências, exportar configurações sanitizadas, preencher runbook e lições aprendidas e revisar o README como peça de portfólio.

Ritmo assumido: até 6 horas por fim de semana, em sessões com objetivo único e commit ao fim de cada etapa lógica.

## 5. Validação planejada

| # | Teste | Tipo | Esperado |
|---:|---|---|---|
| 1 | Usuário obtém DHCP e resolve DNS | positivo | IP da VLAN 10 e resolução funcionando |
| 2 | Usuário acessa serviço autorizado do servidor | positivo | conexão permitida e registrada |
| 3 | Usuário tenta acessar gerência | negativo | bloqueio no firewall |
| 4 | Visitante tenta acessar servidor e CFTV | negativo | bloqueio em todas as VLANs internas |
| 5 | Cliente externo acessa web da DMZ | positivo | HTTP/HTTPS responde via NAT |
| 6 | DMZ tenta iniciar conexão ao servidor interno | negativo | bloqueio e log |
| 7 | CFTV tenta alcançar estação de usuário | negativo | bloqueio e log |
| 8 | Varredura a partir de visitantes | negativo | isolamento mantido e alerta do Suricata |
| 9 | Troca de porta/VLAN de um host | negativo | host não herda acesso de outro segmento |
| 10 | Backup e restauração de configuração | positivo | firewall e switch voltam ao estado documentado |

## 6. Ataque e defesa

Simulação somente dentro do laboratório: descoberta de rede e varredura de serviços a partir da VLAN de visitantes, tentativa de movimentação lateral para servidores e CFTV e sondagem da DMZ. Mapeamento inicial ao MITRE ATT&CK: Network Service Discovery (T1046) e Lateral Movement como objetivo, com a técnica específica registrada conforme o teste executado.

## 7. Operação

Runbook, backup, pontos de falha e melhorias futuras serão preenchidos durante a implementação em `runbook.md`.

## 8. Lições aprendidas

A preencher com erros reais de implementação, hipóteses, diagnóstico e correção.

## Habilidades demonstradas

- Desenho de segmentação de rede para PME com VLANs e DMZ.
- Firewall com política de negar por padrão e liberação por necessidade.
- Endereçamento, DHCP, DNS, NAT e publicação controlada de serviço.
- Validação positiva e negativa de isolamento entre segmentos.
- Documentação de decisões, trade-offs, limitações e evidências.
