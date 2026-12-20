# P00 — Checklist de fechamento da fundação do PNETLab

**Estado em 19/12/2026, noite:** PNETLab 4.2.10 no ar no VMware com VT-x/EPT validado, modo offline, senhas padrão web e root trocadas, rede NAT interna 10.8.8.0/24 com IP estático 10.8.8.10, adaptador bridged isolado de forma persistente e repositório privado no GitHub com push inicial feito. Decisão registrada: não atualizar o Ubuntu nem o PNETLab agora; atualização fica para janela de manutenção própria. Falta apenas confirmar o snapshot final já isolado e a exclusão do snapshot intermediário para declarar o P00 fechado e abrir o P01.

> Não envie nenhuma senha nova no chat nem coloque senha neste documento, no diário ou na descrição do snapshot. Guarde as senhas no seu gerenciador.

## Ordem de execução

### 1. Entrar no modo offline e trocar a senha web

- [x] Clicar em **Offline Mode**.
- [x] Entrar com a conta local inicial indicada na documentação oficial.
- [x] Trocar imediatamente a senha do usuário administrativo web no perfil da conta.
- [x] Sair e entrar de novo com a senha nova para confirmar que ela funciona.

### 2. Trocar a senha root do console

- [x] Abrir o console da VM no VMware e entrar como `root` com a senha inicial da instalação.
- [x] Executar:

```bash
passwd
```

- [x] Definir uma senha root nova, diferente da senha web.
- [x] Sair do console e entrar novamente para validar a troca.

Se o console não aceitar a senha inicial esperada, pare e mande um print da tela de login, sem tentar uma sequência de senhas.

### 3. Confirmar virtualização aninhada e inventário da VM

No console da VM, executar e guardar a saída como evidência do P00:

```bash
ls -l /dev/kvm
grep -m1 '^flags' /proc/cpuinfo | grep -o -w -E 'vmx|svm'
nproc
free -h
df -h /
ip -br a
```

Resultado esperado:

- `/dev/kvm` existe;
- aparece `vmx` (Intel) ou `svm` (AMD);
- CPU, memória, disco e IP da VM ficam registrados no diário.

Resultado coletado em 19/12/2026: `/dev/kvm` existe, flag `vmx` presente, **16 vCPU**, **3,8 GiB de RAM** total (swap de 4 GiB) e disco de **97G** com 84G livres. Virtualização aninhada validada. O computador hospedeiro tem apenas **8 GB de RAM** (informado por Jean em 19/12/2026), então a VM fica com 4 GB: aumentar estrangularia o Windows. Os projetos serão dimensionados para esse limite, com nós leves e um lab pesado por vez; upgrade de RAM do hospedeiro é a melhoria futura que mais destrava o laboratório.

### 4. Configurar a rede interna do laboratório com saída para a internet

Decisão de 19/12/2026: rede interna **10.8.8.0/24**, com acesso de saída à internet para atualizar o Linux do PNETLab posteriormente, e IP estático na interface da VM. O desenho é **NAT do VMware (VMnet8) com a sub-rede personalizada**: a VM alcança a internet e o Windows alcança a VM, mas nenhum aparelho da rede de casa nem da internet inicia conexão para dentro. Nada de bridged e nada de port forwarding.

Plano de endereçamento:

| Endereço | Uso |
|---|---|
| 10.8.8.0/24 | rede do laboratório |
| 10.8.8.1 | adaptador VMnet8 no Windows (host) |
| 10.8.8.2 | gateway NAT do VMware |
| **10.8.8.10** | **PNETLab (IP estático)** |
| 10.8.8.20–10.8.8.99 | reserva para serviços futuros do lab |
| 10.8.8.128–10.8.8.254 | faixa DHCP do VMware, se mantida ligada |

Antes de mudar:

- [ ] Conferir se nenhuma rede que você usa (casa, trabalho, VPN) já usa 10.8.8.0/24. Se usar, haverá conflito de rota e a faixa precisa ser trocada antes de continuar.
- [ ] Registrar como a VM está hoje: vCPU, RAM, disco, tipo do adaptador de rede e IP atual.
- [ ] Confirmar que **Virtualize Intel VT-x/EPT or AMD-V/RVI** continua marcado.
- [ ] Saber que mudar a sub-rede do VMnet8 afeta qualquer outra VM em NAT neste VMware.

No VMware, com a VM desligada:

- [x] **Edit → Virtual Network Editor → Change Settings** (pede administrador).
- [x] Selecionar **VMnet8 (NAT)** e definir **Subnet IP: 10.8.8.0** e **Subnet mask: 255.255.255.0**.
- [x] Em **NAT Settings**, confirmar o gateway **10.8.8.2** e garantir que **não existe nenhum port forwarding** cadastrado.
- [x] Em **DHCP Settings**, deixar a faixa em 10.8.8.128–10.8.8.254 ou desligar o DHCP do VMnet8; o PNETLab não depende dele, pois terá IP estático.
- [x] Nas configurações da VM, deixar o adaptador de rede em **NAT** (ou Custom → VMnet8, equivalente).

No Linux do PNETLab, pelo console da VM:

> Descoberta de 19/12/2026: quem gerencia a rede é o próprio PNETLab via `/etc/network/interfaces` (estilo Debian/ifupdown). A interface física `eth0` é membro da bridge `pnet0`, que carrega o IP. O netplan (`ens33`) e o systemd-networkd (*unmanaged*) não mandam nessa rede; não editar o netplan para fixar o IP. Em DHCP a `pnet0` recebeu 10.8.8.128/24 com rota padrão via 10.8.8.2, provando o NAT.

- [x] Identificar interface, bridge e arquivo de rede atual (`ip -br a`, `bridge link show`, `networkctl status`, `cat /etc/network/interfaces`).
- [x] Fazer backup antes de alterar:

```bash
cp -a /etc/network/interfaces /etc/network/interfaces.bak-2026-12-19
```

- [x] Editar `/etc/network/interfaces` trocando **somente** o bloco do `pnet0` (linhas 10–13) por:

```text
auto pnet0
iface pnet0 inet static
    address 10.8.8.10
    netmask 255.255.255.0
    gateway 10.8.8.2
    dns-nameservers 10.8.8.2 1.1.1.1
    bridge_ports eth0
    bridge_stp off
```

Não mexer nos blocos `pnet1`–`pnet9` (redes de nuvem dos labs).

- [x] Conferir o bloco editado e reiniciar a VM para aplicar de forma limpa:

```bash
sed -n '8,18p' /etc/network/interfaces
reboot
```

- [x] Depois do boot, testar em camadas e guardar a saída como evidência:

```bash
ip -br a
ip route
ping -c 3 10.8.8.2
ping -c 3 1.1.1.1
getent hosts archive.ubuntu.com
cat /etc/resolv.conf
```

Resultado esperado: IP 10.8.8.10/24 na bridge `pnet0`, rota padrão via 10.8.8.2, gateway respondendo, internet respondendo e DNS resolvendo. O acesso web passa a ser **http://10.8.8.10**.

> Validação em 19/12/2026: `pnet0` subiu com **10.8.8.10/24**, rota padrão via 10.8.8.2, ping no gateway e em 1.1.1.1 com 0% de perda e DNS resolvendo `archive.ubuntu.com`. Pendências antes do snapshot: acesso web em http://10.8.8.10 confirmado por Jean em 19/12/2026; verificar o segundo adaptador da VM (`eth1`/`pnet1`), que apareceu com IPv6 global — sinal de adaptador ligado à rede real da casa; para manter o isolamento do laboratório, desconectar esse adaptador ou colocá-lo numa rede interna isolada, salvo decisão consciente em contrário.

> A internet aqui é só de saída, para atualização do sistema e downloads do laboratório. Atualizar o Linux do PNETLab é tarefa separada, depois do snapshot: appliance antiga não se atualiza no impulso, e upgrade de versão do Ubuntu sem backup pode quebrar o PNETLab.

### 5. Snapshot da instalação limpa

Somente depois das duas senhas trocadas, das verificações acima e da rede 10.8.8.0/24 validada com IP estático:

- [x] Desligar a VM de forma limpa pelo sistema convidado. (19/12/2026, noite)
- [x] Criar o snapshot no VMware com nome parecido com `P00-instalacao-limpa-2026-12-19`. (feito em 19/12/2026, noite)
- [ ] Na descrição, registrar apenas: PNETLab 4.2.10, modo offline, senhas padrão trocadas, VT-x/EPT validado, rede NAT interna 10.8.8.0/24 e IP estático 10.8.8.10. **Sem senhas.**
- [x] Ligar a VM de novo e confirmar que o acesso web continua funcionando em http://10.8.8.10. (confirmado com os adaptadores como estavam; ver pendência abaixo)

Atenção: snapshot não é backup. Se um dia você reverter para ele, as senhas voltam ao estado daquele momento. Backup/exportação dos labs entra como rotina separada a cada projeto concluído.

> **Isolamento resolvido (19/12/2026, noite):** adaptadores identificados pelo MAC — Network Adapter = NAT, final `38:2A`, gestão `eth0`/`pnet0` em 10.8.8.10; Network Adapter 2 = Bridged, final `38:34`, `eth1`/`pnet1`. Jean desmarcou **Connected** e **Connect at power on** do adaptador 2, confirmou SSH e web em 10.8.8.10 só pelo NAT e, após reboot, `eth1`/`pnet1` subiram **DOWN**, sem IPv6 global. Senhas padrão web e root confirmadas como trocadas.
>
> **Pendência única do P00 — snapshot final:** no VMware, reverter um snapshot também restaura a configuração da VM (adaptadores incluídos). O snapshot intermediário nasceu antes do isolamento, então um revert para ele religaria o bridged. Falta Jean confirmar que tirou o snapshot final já isolado (nome sugerido: `P00-instalacao-limpa-isolada-2026-12-19`, descrição sem senhas) e apagou o intermediário. Só com essa confirmação o P00 é declarado fechado e o P01 é aberto.

## Evidências para fechar o P00

Já recebidas em 19/12/2026, sem senhas: configurações da VM e dos adaptadores no VMware, saída dos comandos do item 3 (`/dev/kvm`, `vmx`, 16 vCPU, 3,8 GiB RAM, disco 97G), testes de rede do item 4 (IP estático, gateway, internet e DNS) e `ip -br a` pós-reboot com `pnet1` DOWN.

Falta só a confirmação do snapshot final isolado e da exclusão do intermediário. Com ela, o P00 fecha e o P01 — rede de PME segmentada, dimensionado para os 4 GB da VM — é aberto como `01-rede-pme-segmentada/` no repositório.
## Fechamento

- [x] Snapshot final isolado confirmado por Jean em 19/12/2026.
- [ ] Confirmar exclusão do snapshot intermediário ou registrar decisão de mantê-lo sem uso para revert.
