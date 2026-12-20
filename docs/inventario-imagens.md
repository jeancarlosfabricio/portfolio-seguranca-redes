# Inventário de imagens do PNETLab

> Regra: somente fontes oficiais ou licenças válidas. Nenhuma imagem de fabricante sem licença. Registrar versão, origem, licença, hash e teste de boot antes de usar em projeto.

## Estado em 19/12/2026

Jean confirmou que não há nenhuma imagem importada no PNETLab. O snapshot final isolado do P00 foi feito, então a Fase 0 pode começar.

## Correção de dimensionamento

O desenho inicial cogitou OPNsense com 1 GB de RAM. A documentação oficial do OPNsense indica mínimo de 3 GB de RAM para funcionalidade padrão e 3 GB para o instalador. Como a VM inteira do PNETLab tem 4 GB, o firewall do Projeto 01 passa a ser **pfSense CE**, cujo mínimo oficial é 1 GB de RAM e 8 GB de disco. O Suricata será avaliado com consumo real; se pesar, roda em fase separada ou com regras reduzidas.

## Ordem de importação

1. **MikroTik CHR** — imagem de disco pronta, sem instalador; valida o caminho de importação QEMU com o menor risco.
2. **Alpine Linux** — imagem cloud QCOW2 ou ISO virt instalada em disco QCOW2; base leve dos hosts e servidores.
3. **pfSense CE** — instalador oficial Netgate em ISO, instalado dentro de um nó QEMU com disco próprio; exige internet durante a instalação.

## Registro

| Imagem | Versão | Fonte oficial | Licença | Hash conferido | Pasta no PNETLab | Boot testado |
|---|---|---|---|---|---|---|
| MikroTik CHR | a baixar | MikroTik Download, seção Cloud Hosted Router, formato RAW para QEMU/KVM | Free, 1 Mbit/s por interface | pendente | pendente | pendente |
| Alpine Linux | a baixar | Alpine Linux, cloud images QCOW2 x86_64 ou ISO virt | Licenças livres dos componentes | pendente | pendente | pendente |
| pfSense CE | a baixar | pfSense/Netgate, Netgate Installer AMD64 ISO | CE gratuita; conta gratuita na loja Netgate para baixar o instalador | pendente | pendente | pendente |
| VPCS | embutido no PNETLab | PNETLab | conforme PNETLab | não aplicável | não aplicável | pendente |

## Procedimento padrão por imagem

1. Baixar da fonte oficial e guardar o instalador fora do Git.
2. Conferir hash publicado, quando houver, e registrar o resultado.
3. Converter para QCOW2 somente quando o formato oficial não for o esperado pelo QEMU.
4. Criar a pasta da imagem em `/opt/unetlab/addons/qemu/<nome-da-imagem>/` com o disco no nome esperado pelo template, normalmente `virtioa.qcow2`.
5. Rodar a correção de permissões do PNETLab.
6. Criar um lab descartável de teste, ligar só esse nó e validar console, rede e desligamento limpo.
7. Registrar versão, licença, hash, pasta e resultado neste inventário e commitar.
