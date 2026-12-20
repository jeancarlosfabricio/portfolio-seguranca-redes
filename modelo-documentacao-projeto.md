# Modelo de documentação de projeto — laboratório de redes

Copie este modelo para cada projeto novo. Preencha durante a execução, não depois de memória.

---

# PXX — Nome do projeto

- **Status:** planejado | em andamento | concluído
- **Início:** AAAA-MM-DD
- **Conclusão:** AAAA-MM-DD
- **Ambiente:** PNETLab (versão) em VMware Workstation (versão), VM com X vCPU / X GB RAM
- **Competências demonstradas:** (ex.: segmentação, firewall, SNMPv3)

## 1. Objetivo

O que será construído, para qual problema real isso serve e como saberemos que deu certo (critério de conclusão mensurável).

## 2. Cenário

História curta do ambiente simulado: tipo de empresa, tamanho, dores. É isso que transforma lab em estudo de caso.

## 3. Topologia

Desenho da rede (imagem em `evidencias/`) e lista de nós com papel de cada um.

| Nó | Papel | Imagem/versão | vCPU | RAM |
|---|---|---|---|---|
| FW-01 | Firewall de borda | | | |

## 4. Endereçamento

| Rede/VLAN | Faixa | Gateway | DHCP | Finalidade |
|---|---|---|---|---|
| VLAN 10 | 192.168.10.0/24 | .1 | sim | Usuários |

## 5. Decisões e alternativas

| Decisão | Alternativas consideradas | Por que esta |
|---|---|---|
| | | |

## 6. Passo a passo

Execução reproduzível por outra pessoa: comandos e cliques na ordem, com o resultado esperado de cada etapa. Se uma etapa falhou e foi refeita, registrar a falha aqui ou no diário — nunca apagar o rastro.

## 7. Configurações

Arquivos exportados em `configs/`, sanitizados (sem senhas, chaves ou dados reais). Anotar aqui o que cada arquivo é e de qual nó veio.

## 8. Matriz de testes

| # | Teste | Esperado | Obtido | Evidência |
|---|---|---|---|---|
| 1 | Host da VLAN visitantes alcança a internet | sim | | print 05 |
| 2 | Host da VLAN visitantes alcança servidor interno | não | | print 06 |

## 9. Diário de bordo

### AAAA-MM-DD — sessão 1
- Objetivo do dia:
- O que foi feito:
- O que quebrou:
- Hipótese e correção:
- Próximo passo:

## 10. Problemas e lições aprendidas

Os três aprendizados mais importantes, escritos como quem ensina outra pessoa.

## 11. Limitações e riscos

O que o lab não prova, o que seria diferente em produção e o que ficou pendente de propósito.

## 12. Resumo para o portfólio

Texto curto e publicável: problema → solução → resultado, com números. Versão em inglês logo abaixo, quando for publicar.

## Checklist de publicação

- [ ] Matriz de testes toda preenchida
- [ ] Configurações sanitizadas conferidas
- [ ] Prints sem senha, IP real ou dado pessoal
- [ ] README do projeto atualizado
- [ ] Commit final no Git com mensagem clara
