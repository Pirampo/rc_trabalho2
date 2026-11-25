# Etapas III e IV — Roteiro de testes

Salve **cada saída em texto** (copie do CLI ou do Command Prompt do PC) em `testes/saidas/Tn.txt` e tire um
print para o relatório. O relatório precisa **explicar** cada resultado, não só mostrar.

## Custos OSPF esperados

Custo = largura de banda de referência (100 Mbps) ÷ largura de banda da interface.

| Interface | Bandwidth | Custo |
|---|---|---|
| Serial (padrão) | 1544 kbps | 100000 / 1544 ≈ **64** |
| GigabitEthernet | 1 Gbps | 100 / 1000 → arredondado para **1** |

Portanto o caminho direto entre duas unidades custa 64 + 1 = **65** e o caminho alternativo, passando pelo
terceiro roteador, custa 64 + 64 + 1 = **129**. O OSPF escolhe sempre o de menor custo.

---

## T1 — Configuração IP dos hosts
- **PC:** `ipconfig` em cada PC.
- **Roteadores:** `show ip interface brief` em R1, R2 e R3.
- **Esperado:** todas as interfaces usadas com status `up/up` e os IPs da tabela de endereçamento.

## T2 — Mesma sub-rede
- PC-ADM1: `ping 10.20.0.11`
- **Esperado:** sucesso. O tráfego não passa pelo roteador (ARP direto, entregue pelo switch).

## Verificação do OSPF (Etapa III, itens 3 e 4)
Em cada roteador:
```
show ip ospf neighbor
show ip protocols
show ip ospf interface brief
```
- **Esperado:** cada roteador com **2 vizinhos** em estado `FULL` (em enlaces seriais ponto a ponto não há
  DR/BDR, aparece `FULL/ -`).

## T3 — Entre sub-redes
- PC-ADM1: `ping 10.20.0.130` (Laboratórios, mesmo roteador)
- PC-ADM1: `tracert 10.20.0.130`
- **Esperado:** 1 salto (10.20.0.1), depois o destino.

## T4 — Rotas OSPF aprendidas
- R1: `show ip route` e `show ip route ospf`
- **Esperado em R1:** rotas `O` para 10.20.0.192/26, 10.20.1.64/27 (via R2, 10.20.1.130),
  10.20.1.0/26 (via R3, 10.20.1.138) e 10.20.1.132/30 (rota de custo igual por R2 e R3, 2 entradas).
  As redes diretamente conectadas aparecem com `C`, e os IPs das interfaces com `L`.
- Repita em R2 e R3.

## T5 — Caminho entre unidades
- PC-ADM1: `tracert 10.20.1.10` (Sede → Operações)
- PC-DEV1: `tracert 10.20.1.10` (Unidade 1 → Unidade 2)
- **Esperado (ADM1→OPS1):** 10.20.0.1 → 10.20.1.138 → 10.20.1.10 (enlace direto R1–R3).

## T6 — Falha de enlace
Derrube o enlace **R1–R3**:
```
R1(config)# interface Serial0/0/1
R1(config-if)# shutdown
```
(alternativa visual: apagar o cabo no Packet Tracer). Observe as mensagens no console:
`%OSPF-5-ADJCHG ... from FULL to DOWN`.

## T7 — Reconvergência
- R1: `show ip ospf neighbor` (agora só R2 aparece)
- R1: `show ip route ospf` → 10.20.1.0/26 agora via **10.20.1.130 (R2)**, com custo 129
- PC-ADM1: `tracert 10.20.1.10`
- **Esperado:** 10.20.0.1 → 10.20.1.130 → 10.20.1.134 → 10.20.1.10 (**um salto a mais**, via R2).
- Dica: rode um `ping -t 10.20.1.10` no PC-ADM1 **antes** do shutdown e veja quantos pacotes se perdem
  durante a convergência.

## T8 — Recuperação do enlace
```
R1(config)# interface Serial0/0/1
R1(config-if)# no shutdown
```
- Espere a adjacência voltar a `FULL` (`%OSPF-5-ADJCHG ... from LOADING to FULL`).
- Repita `show ip route ospf` e `tracert 10.20.1.10`.
- **Esperado:** a rota volta a ser via 10.20.1.138 (custo 65), e o caminho volta a ter 2 saltos.

## Extra (opcional, enriquece a análise do custo)
Force o tráfego a evitar o enlace direto alterando o custo:
```
R1(config)# interface Serial0/0/1
R1(config-if)# ip ospf cost 200
```
Como 200 + 1 > 64 + 64 + 1 = 129, o `tracert` de PC-ADM1 → PC-OPS1 passa a ir via R2 **mesmo com o
enlace ativo**. Depois desfaça com `no ip ospf cost`.

> O custo OSPF vale só para o tráfego que **sai** pela interface. O retorno (R3 → R1) continua pelo enlace
> direto, porque o custo em R3 não mudou: isso é **roteamento assimétrico**, um bom ponto para o relatório.
