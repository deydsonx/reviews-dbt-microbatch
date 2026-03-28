# reviews-dbt-microbatch
Projeto de exemplo em **dbt** para processamento de **micro-batches de reviews**.

## Visão geral

Pipeline organizado em camadas:

* **staging**: limpeza e padronização dos dados
* **silver**: regras de negócio (classificação e sentimento)
* **gold**: modelo final para consumo analítico

## Modelos

* `models/silver/staging/stg_review.sql` → tratamento do dado bruto
* `models/silver/base_review_classify.sql` → classificação do review
* `models/silver/base_review_sentiment.sql` → análise de sentimento
* `models/gold/fact_review.sql` → tabela final consolidada

## Setup

### 1. Instalar dependências

```bash
pip install dbt-core==1.11.6 dbt-databricks==1.11.6
```

ou, se tiver **uv** instalado:

```bash
uv sync
```

---

### 2. Configurar `profiles.yml`

```yaml
review:
  target: dev
  outputs:
    dev:
      type: databricks
      host: <host>
      http_path: <http_path>
      token: <token>
      catalog: ecommerce
      schema: dev
```

### 3. Executar

```bash
dbt debug
dbt run -s +fact_review --threads 4
```