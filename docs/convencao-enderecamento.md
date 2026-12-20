# Convenção de endereçamento do laboratório

- Rede de gerência do PNETLab: `10.8.8.0/24`, separada das redes simuladas dos projetos.
- Redes internas simuladas: `10.10.<VLAN>.0/24`, em que o terceiro octeto repete o ID da VLAN para leitura rápida.
- Gateway de cada VLAN: primeiro endereço útil, `.1`, no firewall.
- Servidores e equipamentos fixos: `.10` a `.49`.
- DHCP de usuários e visitantes: `.100` a `.199`, quando aplicável.
- WAN simulada: faixa de documentação `198.51.100.0/24` (TEST-NET-2), sem usar IP público real.
- Nenhum endereço, nome ou credencial de cliente entra no repositório.
