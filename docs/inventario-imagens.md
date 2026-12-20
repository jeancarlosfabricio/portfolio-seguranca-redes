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
| MikroTik CHR | 7.25.3 | MikroTik Download, seção Cloud Hosted Router, RAW `chr-7.25.3.img.zip` | Free, 1 Mbit/s por interface | SHA256 `ef2a64816834a4b178a7e21e2976377b3dd5c79dff4cba9d2e3deb3b0518b1d5` conferido com OK em 19/12/2026 | `/opt/unetlab/addons/qemu/mikrotik-7.25.3/virtioa.qcow2` | sim, confirmado por Jean em 19/12/2026 via HTML Console |
| Alpine Linux | 3.25.1 | Alpine Linux, ISO oficial `alpine-virt-3.25.1-x86_64.iso` | Licenças livres dos componentes | SHA256 oficial conferido com OK em 19/12/2026 | `/opt/unetlab/addons/qemu/linux-alpine-3.25.1/` com disco `virtioa.qcow2` de 2 GB (ISO removida após a instalação) | base instalada em modo sys, boot sem ISO validado, commit para a imagem original concluído e clone novo testado nascendo instalado |
| pfSense CE | instalador v1.2 baixado; CE ainda não instalado | pfSense/Netgate, Netgate Installer AMD64 ISO IPMI/Virtual Machines | CE gratuita; conta gratuita na loja Netgate para baixar o instalador | SHA256 `184514fe7df0d339362c1e33fa051c464577a450528759b343ade894c7c57955` do `.iso.gz` registrado em 19/12/2026 | `/opt/unetlab/addons/qemu/pfsense-installer-1.2/` com `cdrom.iso` e disco `virtioa.qcow2` vazio de 8 GB | pendente: instalar o CE, validar boot sem ISO e fazer commit |
| VPCS | embutido no PNETLab | PNETLab | conforme PNETLab | não aplicável | não aplicável | pendente |

## Procedimento padrão por imagem

1. Baixar da fonte oficial e guardar o instalador fora do Git.
2. Conferir hash publicado, quando houver, e registrar o resultado.
3. Converter para QCOW2 somente quando o formato oficial não for o esperado pelo QEMU.
4. Criar a pasta da imagem em `/opt/unetlab/addons/qemu/<nome-da-imagem>/` com o disco no nome esperado pelo template, normalmente `virtioa.qcow2`.
5. Rodar a correção de permissões do PNETLab.
6. Criar um lab descartável de teste, ligar só esse nó e validar console, rede e desligamento limpo.
7. Registrar versão, licença, hash, pasta e resultado neste inventário e commitar.

## Registro de importação

- **MikroTik CHR 7.25.3, 19/12/2026:** download oficial de 43,33 MB, hash SHA256 conferido com OK, imagem RAW de 128 MB convertida para QCOW2 de 45 MB em disco, permissões corrigidas. Boot confirmado por Jean em 19/12/2026 via HTML Console, sem pacote cliente no Windows.
- **Alpine Linux 3.25.1, 19/12/2026:** ISO virt oficial de 68 MB baixada, SHA256 conferido com OK, copiada como `cdrom.iso` e disco QCOW2 vazio de 2 GB criado. Falta ligar o nó, instalar a base e remover a ISO da imagem final.
- **Alpine base, 19/12/2026:** instalação em modo `sys` no disco de 2 GB, hostname `alpine-base`, raiz em `/dev/vda3`, boot sem ISO validado, chaves SSH de host removidas antes do commit e **Commit to original Image** concluído com sucesso. Lição: a ISO `virt` não traz o pacote `syslinux`; sem mirror/rede temporária, o instalador aborta antes de gravar no disco.
- **Netgate Installer v1.2, 19/12/2026:** ISO AMD64 para IPMI/Virtual Machines baixada da loja oficial da Netgate após criação de conta gratuita, arquivo `netgate-installer-v1.2-RELEASE-amd64.iso.gz` de 327 MB, SHA256 `184514fe7df0d339362c1e33fa051c464577a450528759b343ade894c7c57955`, integridade gzip testada, ISO de 1.011 MB importada como `cdrom.iso` em `/opt/unetlab/addons/qemu/pfsense-installer-1.2/` com disco QCOW2 vazio de 8 GB. Falta instalar o pfSense CE, validar boot sem ISO e fazer commit.
- **pfSense CE 2.9.2-RELEASE amd64, 20/12/2026:** instalado pelo Netgate Installer v1.2 em disco de 8 GB, WAN `vtnet0` temporária na rede de gerência do laboratório e LAN `vtnet1` em `192.168.1.1/24`. Senha padrão do admin trocada e validada por SSH a partir de um nó Alpine na LAN. SSH temporário desabilitado, ISO removida, boot pelo disco validado com 1.536 MB, commit para a imagem original concluído e clone testado com sucesso.
- **Fase 0 fechada em 20/12/2026:** MikroTik CHR 7.25.3, Alpine Linux 3.25.1 e pfSense CE 2.9.2 importados de fontes oficiais, com boot validado e imagens reutilizáveis. Próxima etapa: Fase 1 do Projeto 1, base L2/L3 com trunk 802.1Q e VLANs.
