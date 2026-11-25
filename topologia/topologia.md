# Etapa II — Topologia

## Diagrama

```mermaid
graph TB
    subgraph SEDE["Sede"]
        R1(("R1<br/>RID 1.1.1.1"))
        SWADM["SW-ADM"] --- PCADM1["PC-ADM1<br/>10.20.0.10"]
        SWADM --- PCADM2["PC-ADM2<br/>10.20.0.11"]
        SWLAB["SW-LAB"] --- PCLAB1["PC-LAB1<br/>10.20.0.130"]
        SWSRV["SW-SRV"] --- SRV1["SRV1<br/>10.20.1.106"]
        R1 -- "G0/0 10.20.0.1/25" --- SWADM
        R1 -- "G0/1 10.20.0.129/26" --- SWLAB
        R1 -- "G0/2 10.20.1.97/27" --- SWSRV
    end
    subgraph U1["Unidade 1"]
        R2(("R2<br/>RID 2.2.2.2"))
        SWDEV["SW-DEV"] --- PCDEV1["PC-DEV1<br/>10.20.0.202"]
        SWSUP["SW-SUP"] --- PCSUP1["PC-SUP1<br/>10.20.1.74"]
        R2 -- "G0/0 10.20.0.193/26" --- SWDEV
        R2 -- "G0/1 10.20.1.65/27" --- SWSUP
    end
    subgraph U2["Unidade 2"]
        R3(("R3<br/>RID 3.3.3.3"))
        SWOPS["SW-OPS"] --- PCOPS1["PC-OPS1<br/>10.20.1.10"]
        R3 -- "G0/0 10.20.1.1/26" --- SWOPS
    end
    R1 -- "S0/0/0 .129 ⟷ S0/0/0 .130<br/>10.20.1.128/30" --- R2
    R2 -- "S0/0/1 .133 ⟷ S0/0/1 .134<br/>10.20.1.132/30" --- R3
    R1 -- "S0/0/1 .137 ⟷ S0/0/0 .138<br/>10.20.1.136/30" --- R3
```

## Tabela de interfaces

| Roteador | Interface | Conecta a | IP / prefixo | Papel |
|---|---|---|---|---|
| R1 | G0/0 | SW-ADM | 10.20.0.1/25 | Gateway Administração |
| R1 | G0/1 | SW-LAB | 10.20.0.129/26 | Gateway Laboratórios |
| R1 | G0/2 | SW-SRV | 10.20.1.97/27 | Gateway Servidores |
| R1 | S0/0/0 (DCE) | R2 S0/0/0 | 10.20.1.129/30 | Enlace R1–R2 |
| R1 | S0/0/1 (DCE) | R3 S0/0/0 | 10.20.1.137/30 | Enlace R1–R3 |
| R2 | G0/0 | SW-DEV | 10.20.0.193/26 | Gateway Desenvolvimento |
| R2 | G0/1 | SW-SUP | 10.20.1.65/27 | Gateway Suporte |
| R2 | S0/0/0 (DTE) | R1 S0/0/0 | 10.20.1.130/30 | Enlace R1–R2 |
| R2 | S0/0/1 (DCE) | R3 S0/0/1 | 10.20.1.133/30 | Enlace R2–R3 |
| R3 | G0/0 | SW-OPS | 10.20.1.1/26 | Gateway Operações |
| R3 | S0/0/0 (DTE) | R1 S0/0/1 | 10.20.1.138/30 | Enlace R1–R3 |
| R3 | S0/0/1 (DTE) | R2 S0/0/1 | 10.20.1.134/30 | Enlace R2–R3 |

## Passo a passo no Packet Tracer

1. **Roteadores:** arraste 3× **2911** (Network Devices → Routers). Para cada um:
   aba *Physical* → **desligue o botão de energia** → arraste o módulo **HWIC-2T** para o primeiro slot
   → religue. Renomeie para R1, R2, R3.
2. **Switches:** 6× **2960** (SW-ADM, SW-LAB, SW-SRV, SW-DEV, SW-SUP, SW-OPS). Não precisam de configuração.
3. **Hosts:** 6× PC + 1× Server conforme `configs/hosts.md`.
4. **Cabos LAN:** *Copper Straight-Through* de cada PC → switch (Fa0/x) e switch (G0/1) → roteador (G0/x).
5. **Cabos WAN:** use **Serial DCE** (cabo com relógio) e **clique primeiro no lado DCE**:
   - R1 S0/0/0 → R2 S0/0/0
   - R1 S0/0/1 → R3 S0/0/0
   - R2 S0/0/1 → R3 S0/0/1
6. **Configuração:** em cada roteador, aba *CLI*, responda `no` ao diálogo inicial, digite `enable` e cole
   o conteúdo de `configs/R1.txt`, `R2.txt`, `R3.txt`.
7. Configure os IPs dos PCs (`configs/hosts.md`).
8. Salve o arquivo como `topologia/rc_trabalho2.pkt`.

## Justificativas

- **Organização:** um roteador por unidade e uma interface física (e um switch) por departamento, com
  isolamento de broadcast entre departamentos; nomes e descrições de interface padronizados.
- **Escalabilidade:** novos departamentos exigem apenas um switch, uma interface (ou subinterface com
  VLAN), um bloco do espaço reservado e um comando `network` no OSPF; os outros roteadores aprendem a rota
  sozinhos. Há 628 endereços livres no /22 para isso.
- **Tolerância a falhas:** a topologia em triângulo garante que entre qualquer par de roteadores
  existem **dois caminhos disjuntos** (o direto e o via terceiro roteador). A falha de um único enlace não
  isola nenhuma unidade, e o OSPF recalcula a rota automaticamente.
- **Limitação:** cada roteador e cada switch ainda são pontos únicos de falha para suas LANs
  (redundância de gateway, como HSRP, ficaria fora do escopo).
