# Project Structure

The Jaffle Shop dbt project follows a standard dbt project structure with clear organization of models, tests, and documentation.

## Directory Structure

```
jaffle_shop/
├── models/
│   ├── legacy/
│   │   └── customer_orders.sql
│   ├── marts/
│   │   ├── finance/
│   │   │   ├── fct_customer_orders.sql
│   │   │   ├── fct_customer_orders.yml
│   │   │   ├── fct_orders.sql
│   │   │   └── fct_orders.yml
│   │   └── marketing/
│   │       ├── dim_customers.sql
│   │       └── dim_customers.yml
│   └── staging/
│       ├── jaffle_shop/
│       │   ├── jaffle_shop.md
│       │   ├── src_jaffle_shop.yml
│       │   ├── stg_jaffle_shop.yml
│       │   ├── stg_jaffle_shop__customers.sql
│       │   └── stg_jaffle_shop__orders.sql
│       └── stripe/
│           ├── src_stripe.yml
│           ├── stg_stripe__payments.sql
│           └── stg_stripe__payments.yml
├── tests/
│   └── assert_positive_total_for_payments.sql
├── dbt_project.yml
└── README.md
```

## Project Configuration

The project configuration is defined in the `dbt_project.yml` file:

```yaml
name: "jaffle_shop"
version: "1.0.0"
config-version: 2

profile: "training-dbt-RpwDbtTraining"

model-paths: ["models"]
analysis-paths: ["analyses"]
test-paths: ["tests"]
seed-paths: ["seeds"]
macro-paths: ["macros"]
snapshot-paths: ["snapshots"]

target-path: "target"
clean-targets:
  - "target"
  - "dbt_packages"

models:
  jaffle_shop:
    +persist_docs:
        relation: true
        columns: true
    staging:
      +materialized: view
    marts:
      +materialized: table
```

## Model Organization

The project follows a standard dbt modeling approach:

1. **Staging Models**: Located in `models/staging/`, these models perform minimal transformations on source data, such as renaming fields and converting data types.

2. **Mart Models**: Located in `models/marts/`, these models are organized by business domain:
   - `finance/`: Financial models like `fct_orders` and `fct_customer_orders`
   - `marketing/`: Marketing models like `dim_customers`

3. **Legacy Models**: Located in `models/legacy/`, these are older models that are being maintained for backward compatibility.

## Documentation Approach

Documentation in this project is maintained through:

1. YAML files (`.yml`) that contain model and column descriptions
2. Markdown files (`.md`) that provide additional context
3. SQL comments within model files

The project is configured to persist documentation to the database with `+persist_docs` configuration.

[Back to Home](./Home)
