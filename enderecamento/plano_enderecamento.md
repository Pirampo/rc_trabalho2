# Etapa I — Plano de Endereçamento IPv4 (VLSM)

**Bloco fornecido:** `10.20.0.0/22`

| Item | Valor |
|---|---|
| Endereço de rede | 10.20.0.0 |
| Máscara | 255.255.252.0 (/22) |
| Bits de host | 32 − 22 = 10 → 2¹⁰ = **1024 endereços** |
| Faixa total | 10.20.0.0 – 10.20.3.255 |

---

## 1. Requisitos por sub-rede

Para cada LAN, o número de endereços necessários é: **hosts + 1 (interface do roteador / gateway)**.
Além disso, toda sub-rede perde 2 endereços (rede e broadcast). Portanto o bloco precisa satisfazer:

> 2ⁿ − 2 ≥ hosts + 1   →   escolhe-se o menor *n* (bits de host) que satisfaça

| Sub-rede | Unidade / Roteador | Hosts | + Gateway | Necessários | Menor 2ⁿ−2 que comporta | n | Prefixo |
|---|---|---|---|---|---|---|---|
| Administração | Sede / R1 | 100 | 1 | 101 | 2⁷ − 2 = 126 | 7 | /25 |
| Laboratórios | Sede / R1 | 60 | 1 | 61 | 2⁶ − 2 = 62 | 6 | /26 |
| Desenvolvimento | Unidade 1 / R2 | 50 | 1 | 51 | 2⁶ − 2 = 62 | 6 | /26 |
| Operações | Unidade 2 / R3 | 40 | 1 | 41 | 2⁶ − 2 = 62 | 6 | /26 |
| Suporte técnico | Unidade 1 / R2 | 25 | 1 | 26 | 2⁵ − 2 = 30 | 5 | /27 |
| Servidores | Sede / R1 | 20 | 1 | 21 | 2⁵ − 2 = 30 | 5 | /27 |
| Enlace R1–R2 | — | 0 | 2 | 2 | 2² − 2 = 2 | 2 | /30 |
| Enlace R2–R3 | — | 0 | 2 | 2 | 2² − 2 = 2 | 2 | /30 |
| Enlace R1–R3 | — | 0 | 2 | 2 | 2² − 2 = 2 | 2 | /30 |

Verificação de que um prefixo menor **não** serviria (prova de que o escolhido é o mínimo):
- Administração: /26 daria 62 < 101 ✗ → /25 ✓
- Laboratórios: /27 daria 30 < 61 ✗ → /26 ✓
- Desenvolvimento: /27 daria 30 < 51 ✗ → /26 ✓
- Operações: /27 daria 30 < 41 ✗ → /26 ✓
- Suporte: /28 daria 14 < 26 ✗ → /27 ✓
- Servidores: /28 daria 14 < 21 ✗ → /27 ✓

---

## 2. Alocação VLSM

Regra do VLSM: **alocar da maior para a menor sub-rede**, sempre no próximo endereço livre. Como cada bloco
maior é múltiplo dos blocos menores, todo endereço inicial fica automaticamente alinhado à fronteira do
seu prefixo (o endereço de rede é múltiplo do tamanho do bloco).

| Ordem | Sub-rede | Tamanho do bloco | Início | Fim | Alinhamento (último octeto ÷ tamanho) |
|---|---|---|---|---|---|
| 1 | Administração | 128 | 10.20.0.0 | 10.20.0.127 | 0 ÷ 128 = 0 ✓ |
| 2 | Laboratórios | 64 | 10.20.0.128 | 10.20.0.191 | 128 ÷ 64 = 2 ✓ |
| 3 | Desenvolvimento | 64 | 10.20.0.192 | 10.20.0.255 | 192 ÷ 64 = 3 ✓ |
| 4 | Operações | 64 | 10.20.1.0 | 10.20.1.63 | 0 ÷ 64 = 0 ✓ |
| 5 | Suporte técnico | 32 | 10.20.1.64 | 10.20.1.95 | 64 ÷ 32 = 2 ✓ |
| 6 | Servidores | 32 | 10.20.1.96 | 10.20.1.127 | 96 ÷ 32 = 3 ✓ |
| 7 | Enlace R1–R2 | 4 | 10.20.1.128 | 10.20.1.131 | 128 ÷ 4 = 32 ✓ |
| 8 | Enlace R2–R3 | 4 | 10.20.1.132 | 10.20.1.135 | 132 ÷ 4 = 33 ✓ |
| 9 | Enlace R1–R3 | 4 | 10.20.1.136 | 10.20.1.139 | 136 ÷ 4 = 34 ✓ |

### Cálculo das máscaras decimais

| Prefixo | Binário do 4º octeto | Máscara decimal | Wildcard (OSPF) |
|---|---|---|---|
| /25 | 1000 0000 | 255.255.255.128 | 0.0.0.127 |
| /26 | 1100 0000 | 255.255.255.192 | 0.0.0.63 |
| /27 | 1110 0000 | 255.255.255.224 | 0.0.0.31 |
| /30 | 1111 1100 | 255.255.255.252 | 0.0.0.3 |

### Exemplo de cálculo completo (Laboratórios — 10.20.0.128/26)

```
IP de rede        10.20.0.128   = 00001010.00010100.00000000.10 000000
Máscara /26       255.255.255.192 = 11111111.11111111.11111111.11 000000
Rede   (bits de host = 0)  → 10.20.0.10|000000 = 10.20.0.128
Broadcast (bits de host = 1) → 10.20.0.10|111111 = 10.20.0.191
Primeiro utilizável = rede + 1      = 10.20.0.129  (gateway R1)
Último utilizável   = broadcast − 1 = 10.20.0.190
Utilizáveis = 2^6 − 2 = 62
```

---

## 3. Tabela de endereçamento (entregável obrigatório)

| Sub-rede | CIDR | Máscara | Rede | Primeiro IP | Último IP | Broadcast | Gateway | Utilizáveis |
|---|---|---|---|---|---|---|---|---|
| Administração | 10.20.0.0/25 | 255.255.255.128 | 10.20.0.0 | 10.20.0.1 | 10.20.0.126 | 10.20.0.127 | 10.20.0.1 (R1) | 126 |
| Laboratórios | 10.20.0.128/26 | 255.255.255.192 | 10.20.0.128 | 10.20.0.129 | 10.20.0.190 | 10.20.0.191 | 10.20.0.129 (R1) | 62 |
| Desenvolvimento | 10.20.0.192/26 | 255.255.255.192 | 10.20.0.192 | 10.20.0.193 | 10.20.0.254 | 10.20.0.255 | 10.20.0.193 (R2) | 62 |
| Operações | 10.20.1.0/26 | 255.255.255.192 | 10.20.1.0 | 10.20.1.1 | 10.20.1.62 | 10.20.1.63 | 10.20.1.1 (R3) | 62 |
| Suporte técnico | 10.20.1.64/27 | 255.255.255.224 | 10.20.1.64 | 10.20.1.65 | 10.20.1.94 | 10.20.1.95 | 10.20.1.65 (R2) | 30 |
| Servidores | 10.20.1.96/27 | 255.255.255.224 | 10.20.1.96 | 10.20.1.97 | 10.20.1.126 | 10.20.1.127 | 10.20.1.97 (R1) | 30 |
| Enlace R1–R2 | 10.20.1.128/30 | 255.255.255.252 | 10.20.1.128 | 10.20.1.129 (R1) | 10.20.1.130 (R2) | 10.20.1.131 | — | 2 |
| Enlace R2–R3 | 10.20.1.132/30 | 255.255.255.252 | 10.20.1.132 | 10.20.1.133 (R2) | 10.20.1.134 (R3) | 10.20.1.135 | — | 2 |
| Enlace R1–R3 | 10.20.1.136/30 | 255.255.255.252 | 10.20.1.136 | 10.20.1.137 (R1) | 10.20.1.138 (R3) | 10.20.1.139 | — | 2 |

### Convenções de reserva (gateways e infraestrutura)

- **Gateway:** sempre o **primeiro IP utilizável** de cada LAN (interface do roteador).
- **Faixa de infraestrutura:** do 2º ao 9º utilizável de cada LAN reservados para equipamentos de rede
  (gerência de switch, impressoras, APs). Ex.: Administração 10.20.0.2 – 10.20.0.9.
- **Hosts de usuário:** a partir do 10º utilizável (ex.: 10.20.0.10 em diante).
- Exceção: em **Laboratórios** (62 utilizáveis, 60 hosts + 1 gateway) sobra apenas 1 endereço, então
  essa reserva não se aplica — ver seção de limitações.

### Folga por sub-rede

| Sub-rede | Utilizáveis | Necessários | Folga |
|---|---|---|---|
| Administração | 126 | 101 | 25 |
| Laboratórios | 62 | 61 | 1 |
| Desenvolvimento | 62 | 51 | 11 |
| Operações | 62 | 41 | 21 |
| Suporte técnico | 30 | 26 | 4 |
| Servidores | 30 | 21 | 9 |

---

## 4. Prova de ausência de sobreposição

Convertendo cada sub-rede para um intervalo contínuo de inteiros (offset dentro do /22, onde
offset = 256 × (3º octeto) + 4º octeto):

| Sub-rede | Offset inicial | Offset final |
|---|---|---|
| Administração | 0 | 127 |
| Laboratórios | 128 | 191 |
| Desenvolvimento | 192 | 255 |
| Operações | 256 | 319 |
| Suporte técnico | 320 | 351 |
| Servidores | 352 | 383 |
| Enlace R1–R2 | 384 | 387 |
| Enlace R2–R3 | 388 | 391 |
| Enlace R1–R3 | 392 | 395 |
| **Livre** | **396** | **1023** |

Cada sub-rede começa exatamente em (fim da anterior + 1) e os intervalos estão em ordem crescente,
logo **não há interseção** entre eles, e todos estão dentro de [0, 1023], ou seja, dentro de 10.20.0.0/22.

---

## 5. Aproveitamento do bloco

| Métrica | Valor |
|---|---|
| Endereços alocados (LANs) | 128 + 64·3 + 32·2 = **384** |
| Endereços alocados (enlaces) | 4 · 3 = **12** |
| Total alocado | **396 de 1024 (38,7 %)** |
| Livres para expansão | **628 (61,3 %)** |
| Endereços realmente necessários (hosts + gateways + enlaces) | 295 + 6 + 6 = 307 |
| Eficiência dentro do que foi alocado | 307 / 396 = **77,5 %** |

**Comparação com máscara única (sem VLSM):** a maior LAN (Administração) exige /25. Com máscara fixa /25,
cada uma das 6 LANs ocuparia 128 endereços = 768, e os 3 enlaces também precisariam de /25 cada
(mais 384) → 1152 > 1024. **O bloco /22 não comportaria o projeto sem VLSM.** Mesmo usando /25 só
para LANs e aceitando /30 para enlaces (o que já seria VLSM), haveria 768 − 301 = 467 endereços
desperdiçados nas LANs.

---

## 6. Reserva para expansão futura

Espaço livre: **10.20.1.140 – 10.20.3.255** (628 endereços), organizado assim:

| Faixa | Tamanho | Uso reservado | Justificativa |
|---|---|---|---|
| 10.20.1.140 – 10.20.1.191 | 52 | Novos enlaces /30 (até 13) e loopbacks | Contíguo aos enlaces atuais; permite adicionar roteadores ou enlaces redundantes |
| 10.20.1.192/26 | 64 | Nova LAN pequena/média | Ex.: novo departamento de até 61 hosts |
| 10.20.2.0/24 | 256 | Crescimento dos departamentos atuais | Comporta Administração dobrada (200 hosts → /24) |
| 10.20.3.0/24 | 256 | Nova unidade remota ou crescimento | Permite um bloco sumarizável para uma nova unidade |

> Observação: 10.20.1.140 não é fronteira de /26, por isso a primeira faixa livre é usada apenas para
> blocos pequenos (/30, /32 de loopback, /29, /28 alinhados).

### Pergunta 7 — e se dois departamentos duplicassem seus hosts?

Exemplo: **Administração (100 → 200)** e **Laboratórios (60 → 120)**.

| Departamento | Novos necessários | Novo prefixo | Nova faixa proposta |
|---|---|---|---|
| Administração | 201 | /24 (254) | 10.20.2.0/24 |
| Laboratórios | 121 | /25 (126) | 10.20.3.0/25 |

Mudanças necessárias:
1. Renumerar as interfaces de R1 (gateways passam a 10.20.2.1 e 10.20.3.1) e o DHCP/IPs dos hosts.
2. Atualizar os comandos `network` do OSPF em R1 (o OSPF propaga as novas rotas automaticamente para R2 e R3).
3. Os blocos antigos (10.20.0.0/25 e 10.20.0.128/26) ficam livres e podem ser reaproveitados.
4. Nenhuma mudança é necessária em R2 e R3 — esse é um benefício do roteamento dinâmico.

---

## 7. Limitações

- **Laboratórios** está praticamente no limite (1 endereço livre). Qualquer crescimento exige renumeração
  para /25.
- A alocação foi feita por tamanho (exigência do VLSM), e não por unidade. Por isso as redes de cada
  roteador não são contíguas e **não podem ser sumarizadas** em um único prefixo por unidade. Com 6 redes
  isso é irrelevante, mas numa rede maior seria preferível reservar um bloco por unidade.
