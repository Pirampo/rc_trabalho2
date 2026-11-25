# Projeto 2 — Rede Corporativa com VLSM e OSPF
**CIC0124 — Redes de Computadores — UnB — Profa. Priscila Solís**
**Autor(es):** _preencher_  **Data:** 09/12/2026
**Vídeo de apresentação:** _link_

---

## 1. Introdução e arquitetura proposta
_Resumo do problema (sede + 2 unidades, 6 departamentos), objetivos e visão geral da solução: 3 roteadores
Cisco 2911 em triângulo, enlaces seriais ponto a ponto, uma LAN por departamento, OSPFv2 na área 0._

## 2. Projeto de endereçamento (Etapa I)
_Ver `enderecamento/plano_enderecamento.md`: requisitos, cálculos, tabela, prova de não sobreposição,
aproveitamento e expansão._

## 3. Topologia (Etapa II)
_Diagrama (exportar print do Packet Tracer com os rótulos) + tabela de interfaces + justificativas.
Ver `topologia/topologia.md`._

## 4. Configuração do roteamento (Etapa III)
_Trechos de `configs/R*.txt` explicados: `router-id`, `network` + wildcard, área 0, `passive-interface`.
Saídas de `show ip ospf neighbor` comentadas._

### 4.1 Como o OSPF seleciona caminhos e o papel do custo
_Cada roteador inunda LSAs com seus enlaces e custos → todos montam o mesmo LSDB (mapa da topologia) →
cada um roda Dijkstra tendo a si mesmo como raiz → a árvore de caminhos mínimos dá o próximo salto de
cada destino. Custo = 10⁸ / bandwidth (bps); serial = 64, Gigabit = 1. Caminho direto = 65,
alternativo = 129._

## 5. Testes e análise (Etapa IV)
_Para cada teste T1–T8: comando, saída (print), **análise técnica** do que a saída mostra e por quê.
Ver `testes/roteiro_testes.md`._

## 6. Discussão
- **Aproveitamento do bloco:** 396/1024 alocados (38,7 %), eficiência de 77,5 % no alocado.
- **Capacidade de expansão:** 628 endereços livres, organizados em faixas reservadas.
- **Limitações:** Laboratórios sem folga; redes não sumarizáveis por unidade; roteadores e switches como
  pontos únicos de falha para as LANs; enlaces seriais lentos (64 kbps de clock no simulador).
- **Relação com os capítulos 4 (camada de rede: plano de dados, endereçamento IPv4, CIDR, encaminhamento)
  e 5 (plano de controle: algoritmos link-state, Dijkstra, OSPF).**

## 7. Respostas às perguntas (base para o vídeo)

**1. Por que VLSM é mais eficiente do que uma máscara única?**
Com máscara única, todas as sub-redes precisam do tamanho da maior (/25 = 128 endereços). As 6 LANs
ocupariam 768 endereços e os enlaces mais 384, ou seja, 1152 > 1024: o bloco /22 nem comportaria o projeto.
Com VLSM cada sub-rede recebe o menor bloco que a atende (/25, /26, /27 e /30), totalizando 396 endereços e
deixando 628 livres.

**2. Diferença entre encaminhamento e roteamento?**
Encaminhamento (*forwarding*) é a ação **local** e rápida (plano de dados) de mover um pacote da interface
de entrada para a de saída consultando a tabela. Roteamento (*routing*) é o processo **de rede** (plano de
controle) que determina os caminhos fim a fim e **preenche** essa tabela. Aqui, o OSPF faz o roteamento e
o roteador encaminha cada pacote.

**3. Como o roteador escolhe a interface de saída quando vários prefixos casam com o destino?**
Pela regra do **maior prefixo correspondente** (*longest prefix match*): vence a entrada com a máscara mais
longa. Se houver empate de prefixo vindo de fontes diferentes, decide a distância administrativa
(conectada 0, estática 1, OSPF 110). Dentro do OSPF, decide a menor métrica, e custos iguais geram ECMP.

**4. Como o algoritmo de Dijkstra é usado pelo OSPF?**
Cada roteador recebe, por inundação de LSAs, o mapa completo da área (LSDB). Ele roda Dijkstra com ele
mesmo como raiz, com os custos dos enlaces como pesos, e obtém a árvore de caminhos mínimos para todos os
destinos. O primeiro salto de cada caminho vira a entrada na tabela de roteamento.

**5. O que ocorre com as tabelas quando um enlace falha?**
Os roteadores das pontas detectam a queda (interface down ou fim do *dead interval*, 40 s), desfazem a
adjacência, geram novos LSAs e inundam a área. Todos recalculam Dijkstra e as rotas que usavam o enlace são
substituídas pelo caminho alternativo de maior custo (ex.: R1→Operações passa de 65 via R3 para 129 via R2).
Quando o enlace volta, a adjacência é refeita e as rotas originais retornam.

**6. Como o custo de um enlace influencia a seleção de rotas?**
O custo de um caminho é a soma dos custos das interfaces de saída ao longo dele, e o OSPF escolhe a menor
soma. Aumentar o custo de um enlace (`ip ospf cost`) pode desviar o tráfego mesmo com ele ativo, como
demonstrado no teste extra.

**7. Mudanças se dois departamentos duplicassem os hosts?**
Ver seção 6 do plano de endereçamento: Administração → /24 (10.20.2.0/24), Laboratórios → /25
(10.20.3.0/25), renumeração das interfaces de R1 e dos hosts, atualização dos `network` do OSPF de R1.
R2 e R3 aprendem as novas rotas automaticamente.

## Referências
- KUROSE, J.; ROSS, K. *Redes de Computadores e a Internet*, caps. 4 e 5.
- RFC 2328 — OSPF Version 2. RFC 4632 — CIDR. RFC 1918 — endereçamento privado.
