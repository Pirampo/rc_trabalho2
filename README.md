# rc_trabalho2 — Projeto 2 de Redes de Computadores (CIC0124 / UnB)

Rede corporativa com sede e duas unidades: endereçamento IPv4 com VLSM a partir de `10.20.0.0/22`,
três roteadores em topologia triangular e roteamento dinâmico OSPFv2 (área 0) com recuperação de falhas.
Simulado no Cisco Packet Tracer. **Entrega: 09/12/2026.**

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `enderecamento/` | Etapa I: cálculos VLSM, tabela de endereçamento, expansão |
| `topologia/` | Etapa II: diagrama, tabela de interfaces, passo a passo, arquivo `.pkt` |
| `configs/` | Configurações prontas de R1, R2, R3 e IPs dos hosts |
| `testes/` | Etapas III e IV: roteiro T1–T8 e saídas capturadas (`saidas/`) |
| `relatorio/` | Etapa V: relatório técnico e respostas às perguntas do vídeo |

## Resumo do endereçamento

| Sub-rede | Roteador | CIDR | Gateway |
|---|---|---|---|
| Administração | R1 | 10.20.0.0/25 | 10.20.0.1 |
| Laboratórios | R1 | 10.20.0.128/26 | 10.20.0.129 |
| Servidores | R1 | 10.20.1.96/27 | 10.20.1.97 |
| Desenvolvimento | R2 | 10.20.0.192/26 | 10.20.0.193 |
| Suporte técnico | R2 | 10.20.1.64/27 | 10.20.1.65 |
| Operações | R3 | 10.20.1.0/26 | 10.20.1.1 |
| Enlace R1–R2 | — | 10.20.1.128/30 | — |
| Enlace R2–R3 | — | 10.20.1.132/30 | — |
| Enlace R1–R3 | — | 10.20.1.136/30 | — |

## Checklist

- [x] Plano de endereçamento e cálculos
- [x] Configurações dos roteadores e hosts
- [ ] Montar a topologia no Packet Tracer e salvar `topologia/rc_trabalho2.pkt`
- [ ] Rodar T1–T8 e salvar as saídas em `testes/saidas/`
- [ ] Completar o relatório com prints e análises
- [ ] Gravar o vídeo (≤ 5 min) e colocar o link no relatório
- [ ] Exportar o relatório em PDF e entregar
