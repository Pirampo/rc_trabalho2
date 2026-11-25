# Configuração dos hosts (PCs e servidor)

No Packet Tracer não é preciso colocar 100 PCs: **1 ou 2 PCs por LAN** bastam para os testes.
Em cada PC: clique → **Desktop → IP Configuration → Static**.

| Equipamento | LAN | IP | Máscara | Gateway | Switch |
|---|---|---|---|---|---|
| PC-ADM1 | Administração | 10.20.0.10 | 255.255.255.128 | 10.20.0.1 | SW-ADM |
| PC-ADM2 | Administração | 10.20.0.11 | 255.255.255.128 | 10.20.0.1 | SW-ADM |
| PC-LAB1 | Laboratórios | 10.20.0.130 | 255.255.255.192 | 10.20.0.129 | SW-LAB |
| SRV1 (Server) | Servidores | 10.20.1.106 | 255.255.255.224 | 10.20.1.97 | SW-SRV |
| PC-DEV1 | Desenvolvimento | 10.20.0.202 | 255.255.255.192 | 10.20.0.193 | SW-DEV |
| PC-SUP1 | Suporte técnico | 10.20.1.74 | 255.255.255.224 | 10.20.1.65 | SW-SUP |
| PC-OPS1 | Operações | 10.20.1.10 | 255.255.255.192 | 10.20.1.1 | SW-OPS |

> PC-LAB1 usa 10.20.0.130 porque Laboratórios não tem folga para a faixa de infraestrutura (ver plano).
> PC-ADM1 e PC-ADM2 ficam na mesma LAN para o teste T2 (comunicação na mesma sub-rede).
