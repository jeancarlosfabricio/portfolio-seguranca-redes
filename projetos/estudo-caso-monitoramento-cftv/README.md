# Monitoramento de CFTV e rede com Zabbix e Grafana

**Estudo de caso — ambiente de produção anonimizado**

Implantação de monitoramento centralizado para o sistema de câmeras e a rede de um condomínio residencial de grande porte: 3 gravadores (NVR), 70 câmeras IP e switches gerenciáveis, com alertas automáticos e um painel visual pensado para um gestor não técnico.

> Cliente, endereços, nomes de locais e credenciais foram omitidos. Os números e comportamentos descritos são reais.

## O problema

O condomínio tinha dezenas de câmeras distribuídas em três gravadores, mas nenhuma visão centralizada do estado do sistema:

- Câmera caída só era percebida quando alguém precisava da imagem — geralmente depois de um incidente.
- Não havia registro histórico de disponibilidade, nem estimativa de quantos dias de imagem cada gravador realmente guardava.
- O gestor não tinha como saber, num relance, se o sistema estava saudável.
- Parte dos equipamentos não tinha documentação de monitoramento: o gravador não responde às MIBs SNMP padrão da indústria.

## A solução

Infraestrutura virtualizada no local, com separação de responsabilidades:

- **Servidor físico com Proxmox VE** hospedando duas máquinas virtuais Linux.
- **Zabbix** como motor de coleta e alertas (SNMPv3 e ICMP).
- **Grafana** como camada de visualização, somente leitura, acessível apenas na rede interna ou via VPN — sem painel público e sem acesso anônimo.

### Engenharia reversa do gravador

O maior desafio técnico: o NVR não responde ao grupo `system`, à tabela de interfaces nem ao armazenamento padrão do SNMP. Uma varredura completa da árvore revelou um ramo proprietário do fabricante com os dados em texto estruturado: lista de câmeras com estado, discos e baias, codec e taxa de bits por canal, CPU, memória e tempo ligado.

A partir disso, foi construído um **template Zabbix próprio e independente**, com:

- Itens mestres SNMP e itens dependentes com pré-processamento (regex, JavaScript e JSONPath) para decodificar as respostas do fabricante — inclusive lista de câmeras em hexadecimal com acentuação.
- **Descoberta automática de câmeras**: cada canal vira um item monitorado sem cadastro manual; câmera nova aparece sozinha.
- Cálculo de **retenção estimada de imagens** a partir da capacidade dos discos e da taxa de bits total configurada.
- Triggers com dependências anti-cascata: se o gravador cai, um único alerta raiz é gerado, não dezenas.
- Regras aprendidas com o equipamento real: baia de disco vazia não é falha (não alerta e aparece em cinza), gravação circular não gera alerta de espaço livre, e memória em torno de 92% é o comportamento normal desse modelo — limiares foram calibrados para a realidade, não para o padrão genérico.

### Segurança do monitoramento

- Coleta via **SNMPv3 com autenticação e criptografia (authPriv)** e usuário **somente leitura** criado especificamente para o monitoramento nos switches.
- Durante a implantação foi identificado um acesso SNMP anterior com permissão de escrita e comunidade v1/v2c em texto claro. Em vez de remover sem saber de quem era, o achado foi registrado como pendência de segurança para validação com o responsável — monitoramento não deve quebrar um gerenciamento existente sem confirmação.
- Painel do gestor somente leitura, conta exclusiva para tela de portaria em modo kiosk e acesso externo apenas por VPN.

### Painel para o gestor

Dashboard consolidado no Grafana (plugin Business Charts/ECharts) com um card por gravador:

- Anéis concêntricos de CPU e memória, com o total de câmeras online no centro (ex.: 29/32).
- **Destaque visual de falha**: com câmera offline, o número central, o subtítulo e um arco externo ficam vermelhos — perceptível de longe, numa TV de portaria.
- Popup de alerta que reaparece a cada 30 minutos enquanto houver falha, botão pulsante que leva aos alertas e aviso sonoro.
- Clique no gravador abre o dashboard detalhado dele; abaixo, grade de câmeras, retenção, tempo ligado, histórico de 24 h e alertas em aberto.
- Cor usada só para estado; linguagem sem jargão técnico.

## Resultado

- **Falhas reais detectadas no primeiro dia de uso consolidado**: um gravador com 3 câmeras offline e outro com 4 câmeras caídas ao mesmo tempo (3 voltaram sozinhas, padrão típico de queda momentânea de switch ou energia no trecho). A equipe foi deslocada ao local com base no alerta, em vez de descobrir o problema dias depois.
- Retenção de imagens conhecida por gravador (ex.: 7,5 e 9,7 dias estimados), permitindo planejar disco e qualidade de gravação com número, não com achismo.
- Switches entrando no mesmo padrão de coleta, com descoberta de portas, tráfego, erros e estado de link — base para alertar só nas portas importantes e suprimir alertas duplicados quando um switch cair.
- Próxima etapa já definida: notificações no Telegram ao abrir e ao resolver cada problema de câmera/gravador.

## Desafios e lições aprendidas

- **Documentação inexistente exige medição**: o campo de tempo ligado do gravador era rotulado em milissegundos, mas o valor estava em centésimos de segundo. A correção veio de conferir o número contra a tela do próprio equipamento.
- **Nome técnico é contrato**: renomear um host no Zabbix congelou os dashboards que consultavam por aquele nome, embora a coleta continuasse. Regra adotada: nome técnico nunca muda; nome bonito só no campo de exibição.
- **Alerta precisa nascer certo**: o nome de um problema agregado guardava a quantidade de câmeras offline do momento da abertura e ficava desatualizado. A correção foi mover o número para os dados operacionais, que atualizam ao vivo.
- **Cache também é infraestrutura**: host novo demorava a aparecer no Grafana por causa do cache do plugin de integração; o TTL foi reduzido de 1 hora para 5 minutos.
- **Rede de produção tem surpresas**: uma VM estava sem servidor DNS configurado (DHCP não entregava), o que só apareceu ao instalar um plugin. Diagnóstico por camadas resolveu sem trocar a arquitetura.
- **Limiar genérico gera ruído**: memória a 92% e disco sempre cheio são normais nesse tipo de equipamento. Alerta bom é o que só toca quando algo realmente saiu do padrão.

## Tecnologias

Zabbix · Grafana · SNMPv3 · Proxmox VE · Linux (Debian) · JavaScript (pré-processamento e painéis) · JSON/YAML (templates e dashboards versionáveis) · ECharts

## Competências demonstradas

Monitoramento de infraestrutura · redes e SNMP · virtualização · troubleshooting sistemático · segurança aplicada (menor privilégio, acesso somente leitura, VPN) · automação de descoberta · visualização de dados para público não técnico · documentação de projeto

---

### Checklist antes de publicar

- [ ] Revisar se nenhum print mostra nome do cliente, IP, nome de câmera/local ou credencial
- [ ] Preferir prints recriados com dados fictícios para a parte visual
- [ ] Publicar template e dashboard sanitizados em repositório, se for expor artefatos
- [ ] Atualizar o resultado quando as notificações no Telegram estiverem ativas
