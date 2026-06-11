# Histórico de Busca Bibliográfica (RSL)

Este documento registra as strings de busca adaptadas, os parâmetros de busca e o fluxo quantitativo de seleção de estudos da Revisão Sistemática da Literatura (RSL) sobre CRDTs na Borda Extrema e Internet das Coisas (IoT).

---

## 1. Protocolo de Busca

* **Data da Busca:** 10 de junho de 2026.
* **Filtro Temporal:** Sem restrição inferior de ano; limite superior de 2026.
* **Tipo de Documento:** Artigos de periódicos e anais de conferências revisados por pares (*peer-reviewed*), teses e dissertações acadêmicas.
* **Critério de Idioma:** Inglês ou Português (conforme **IC4**).

---

## 2. Strings de Busca Adaptadas por Base

### 2.1 IEEE Xplore
**Metadados Buscados:** Título e Resumo.
```sql
((("Document Title":"mobile mesh" OR "Document Title":"Mobile Ad hoc Network" OR "Document Title":"Mobile Ad-hoc Network" OR "Document Title":"ad hoc" OR "Document Title":"delay tolerant network" OR "Document Title":"delay-tolerant network" OR "Document Title":"mesh network" OR "Document Title":"opportunistic network" OR "Document Title":"D2D" OR "Document Title":"DTN" OR "Document Title":"DTNs" OR "Document Title":"MANET" OR "Document Title":"P2P" OR "Document Title":"ad-hoc" OR "Document Title":"device-to-device" OR "Document Title":"local-first" OR "Document Title":"peer-to-peer") OR ("Abstract":"mobile mesh" OR "Abstract":"Mobile Ad hoc Network" OR "Abstract":"Mobile Ad-hoc Network" OR "Abstract":"ad hoc" OR "Abstract":"delay tolerant network" OR "Abstract":"delay-tolerant network" OR "Abstract":"mesh network" OR "Abstract":"opportunistic network" OR "Abstract":"D2D" OR "Abstract":"DTN" OR "Abstract":"DTNs" OR "Abstract":"MANET" OR "Abstract":"P2P" OR "Abstract":"ad-hoc" OR "Abstract":"device-to-device" OR "Abstract":"local-first" OR "Abstract":"peer-to-peer")) AND (("Document Title":"CRDT" OR "Document Title":"CRDTs" OR "Document Title":"Commutative Replicated Data Type" OR "Document Title":"Conflict-free Replicated Data Type" OR "Document Title":"Conflict-free Replicated Data Types") OR ("Abstract":"CRDT" OR "Abstract":"CRDTs" OR "Abstract":"Commutative Replicated Data Type" OR "Abstract":"Conflict-free Replicated Data Type" OR "Abstract":"Conflict-free Replicated Data Types")))
```

### 2.2 ACM Digital Library
**Metadados Buscados:** Título e Resumo.
```sql
(Title:("mobile mesh" OR "Mobile Ad hoc Network" OR "Mobile Ad-hoc Network" OR "ad hoc" OR "delay tolerant network" OR "delay-tolerant network" OR "mesh network" OR "opportunistic network" OR "D2D" OR "DTN" OR "DTNs" OR "MANET" OR "P2P" OR "ad-hoc" OR "device-to-device" OR "local-first" OR "peer-to-peer") OR Abstract:("mobile mesh" OR "Mobile Ad hoc Network" OR "Mobile Ad-hoc Network" OR "ad hoc" OR "delay tolerant network" OR "delay-tolerant network" OR "mesh network" OR "opportunistic network" OR "D2D" OR "DTN" OR "DTNs" OR "MANET" OR "P2P" OR "ad-hoc" OR "device-to-device" OR "local-first" OR "peer-to-peer")) AND (Title:("CRDT" OR "CRDTs" OR "Commutative Replicated Data Type" OR "Conflict-free Replicated Data Type" OR "Conflict-free Replicated Data Types") OR Abstract:("CRDT" OR "CRDTs" OR "Commutative Replicated Data Type" OR "Conflict-free Replicated Data Type" OR "Conflict-free Replicated Data Types"))
```

### 2.3 Scopus
**Metadados Buscados:** Título, Resumo e Palavras-Chave (TITLE-ABS-KEY).
```sql
TITLE-ABS-KEY ( ( "mobile mesh" OR "Mobile Ad hoc Network" OR "Mobile Ad-hoc Network" OR "ad hoc" OR "delay tolerant network" OR "delay-tolerant network" OR "mesh network" OR "opportunistic network" OR "D2D" OR "DTN" OR "DTNs" OR "MANET" OR "P2P" OR "ad-hoc" OR "device-to-device" OR "local-first" OR "peer-to-peer" ) AND ( "CRDT" OR "CRDTs" OR "Commutative Replicated Data Type" OR "Conflict-free Replicated Data Type" OR "Conflict-free Replicated Data Types" ) )
```

---

## 3. Fluxo Quantitativo de Seleção (PRISMA)

O fluxo de processamento e tomada de decisões metodológicas de triagem seguiu as seguintes etapas:

```mermaid
graph TD
    A["Busca Inicial nas Bases (n = 118)"] --> B["Após Remoção de Duplicatas (n = 114)"]
    B --> C["Triagem Inicial por Título/Resumo (n = 46 selecionados)"]
    C --> D["Triagem Fina por Leitura Completa"]
    D --> E["Exclusão Metodológica Justificada (n = 7)"]
    D --> F["Corpus Final Aprovado (n = 39)"]
```

### 3.1 Detalhamento por Base
* **Resultados Iniciais Brutos:** 118 registros
  * IEEE Xplore: 45
  * ACM Digital Library: 49
  * Scopus: 24
* **Desduplicação:** 4 registros duplicados removidos (restantes: 114)
* **Triagem Inicial (Título e Resumo):** 68 artigos descartados por desalinhamento básico ao escopo (restantes: 46)
* **Triagem Fina (Leitura na Íntegra):** 7 artigos rejeitados por critérios formais de exclusão (restantes: 39)
  * 5 artigos descartados por desvio de escopo básico de hardware/borda extrema.
  * 2 artigos descartados por desvios de infraestrutura física ([scopus_2.md](file:///e:/Desktop/projetos/metodol/bib/extracted_data/scopus_2.md) e [scopus_3.md](file:///e:/Desktop/projetos/metodol/bib/extracted_data/scopus_3.md)).
* **Amostra Final Mapeada (39 artigos):**
  * IEEE Xplore: 18 artigos
  * ACM Digital Library: 17 artigos
  * Scopus: 4 artigos
