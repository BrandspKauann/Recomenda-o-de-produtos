# 🛒 Sistema de Recomendação de Produtos (Regras de Associação)

## 💡 Visão Geral do Projeto

Este projeto utiliza o algoritmo **Apriori** e as **Regras de Associação** para descobrir padrões ocultos no comportamento de compra dos clientes. O objetivo é criar recomendações de produtos eficazes e otimizar o layout de lojas físicas ou virtuais, aumentando o **Valor Médio do Pedido (AOV)**.

A técnica é fundamental para estratégias de **Cross-Selling** e **Upselling** no setor de Varejo e E-commerce.

---

## ⚙️ Metodologia e Métricas

| Fase | Técnica | Descrição |
| :--- | :--- | :--- |
| **Passo 1** | Pré-processamento | Conversão de transações em formato **One-Hot Encoding** (DataFrame binário). |
| **Passo 2** | Algoritmo **Apriori** | Identifica conjuntos de itens que são comprados frequentemente juntos (**Itens Frequentes**). |
| **Passo 3** | **Regras de Associação** | Geração das regras de recomendação a partir dos Itens Frequentes. |

### 📊 Métricas Chave

* **Suporte (Support):** A frequência com que o conjunto de itens aparece em todas as transações.
* **Confiança (Confidence):** A probabilidade de um cliente comprar o Item B, dado que ele já comprou o Item A. ($P(B|A)$).
* **Lift (Elevador):** Mede a força da associação. Um valor de **Lift > 1.0** indica que a compra dos itens em conjunto é mais provável do que se fossem comprados separadamente. 

---

## ✅ Resultados e Estratégias de Marketing

O modelo identificou diversas regras de alto valor (Confidence > 0.7).

### 🥇 Melhor Regra de Recomendação

| Regra | Confiança | Lift |
| :--- | :--- | :--- |
| **(Leite, Pão Integral)** $\rightarrow$ **(Manteiga)** | **75%** | **1.50** |

**Estratégia de Marketing:**

1.  **Cross-Selling:** No carrinho de compras online, se o cliente adicionou Leite e Pão Integral, oferecer **Manteiga** com um desconto de "kit café da manhã".
2.  **Otimização de Layout:** Garantir que o Pão Integral e a Manteiga estejam sempre localizados próximos um do outro na loja física para facilitar a compra por impulso.

### 🥈 Outras Regras Chave

* **Regra (Manteiga) $\rightarrow$ (Pão Integral):** Usada para **Design de Loja**, indicando que esses itens têm alta correlação na compra.
* **Regra (Queijo) $\rightarrow$ (Café):** Perfeita para criar **"Bundles"** ou ofertas de "combos" em pontos de venda.

