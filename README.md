# reviews-dbt-microbatch

Projeto de referência em **dbt + Databricks** para processamento de **micro-batches de reviews** em arquitetura Lakehouse.

[![dbt version](https://img.shields.io/badge/dbt-1.11.6-orange.svg)](https://docs.getdbt.com/)
[![Databricks](https://img.shields.io/badge/Databricks-Lakehouse-blue.svg)](https://databricks.com/)
[![Python](https://img.shields.io/badge/Python-3.9+-yellow.svg)](https://www.python.org/)

---

## Objetivo

Demonstrar como construir um pipeline incremental eficiente utilizando **microbatching no dbt**, com foco em:

- Redução de custo computacional
- Processamento paralelo controlado
- Separação clara de responsabilidades por camada

---

## Arquitetura (Medallion)

O pipeline segue o padrão **Medallion Architecture**, comum em ambientes Lakehouse:

-  **Staging**: limpeza e padronização
-  **Silver**: enriquecimento e regras de negócio
-  **Gold**: camada analítica pronta para consumo

### Fluxo de dados

```mermaid
graph LR
    STG[stg_review] --> CLA[base_review_classify]
    STG --> SENT[base_review_sentiment]
    CLA --> FCT[fact_review]
    SENT --> FCT
````

---

## 📦 Modelos

| Camada      | Modelo                  | Descrição                               |
| ----------- | ----------------------- | --------------------------------------- |
| **Staging** | `stg_review`            | Tratamento do dado bruto e padronização |
| **Silver**  | `base_review_classify`  | Classificação estruturada do review     |
| **Silver**  | `base_review_sentiment` | Segmentação de sentimento               |
| **Gold**    | `fact_review`           | Tabela fato consolidada para consumo    |

---

### Decisão arquitetural

Microbatch foi escolhido ao invés de full incremental por:

* Melhor controle de **custo por execução**
* Maior resiliência a falhas parciais
* Possibilidade de reprocessamento granular (janela temporal)

---

## Setup

### 1. Instalar dependências

**Usando uv (recomendado):**

```bash
uv sync
```

**Ou via pip:**

```bash
pip install dbt-core==1.11.6 dbt-databricks==1.11.6
```

---

### 2. Configurar `profiles.yml`

```yaml
review:
  target: dev
  outputs:
    dev:
      type: databricks
      host: <hostname>
      http_path: <http_path>
      token: <token>
      catalog: ecommerce
      schema: dev
      threads: 4
```

---

### 3. Executar pipeline

Validar conexão:

```bash
dbt debug
```

Executar até a camada gold:

```bash
dbt run -s +fact_review
```

### 4. Documentação

```bash
dbt docs generate
dbt docs serve
```