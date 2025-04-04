# Data Lineage

This page provides a visual representation of the data lineage in the Jaffle Shop dbt project, showing how data flows from sources through various models.

## Overall Project Lineage

```
Sources                  Staging                   Marts
+----------------+      +---------------------+    +---------------------+
| jaffle_shop    |      |                     |    |                     |
| - customers    +----->+ stg_jaffle_shop__   |    | Marketing           |
| - orders       |      | customers           +--+ | - dim_customers     |
+----------------+      |                     |  | |                     |
                        +---------------------+  | +---------------------+
                        |                     |  |
                        | stg_jaffle_shop__   +--+
                        | orders              |  |
                        |                     |  | +---------------------+
                        +---------------------+  | |                     |
                                                 +-+ Finance             |
+----------------+      +---------------------+  | | - fct_orders        |
| stripe         |      |                     |  | | - fct_customer_     |
| - payments     +----->+ stg_stripe__        +--+-+ orders             |
|                |      | payments            |    |                     |
+----------------+      |                     |    +---------------------+
                        +---------------------+
```

## Detailed Model Lineage

### dim_customers

```
+---------------------+    +---------------------+    +---------------------+
| Source              |    | Staging             |    | Mart                |
| jaffle_shop.        +---->                     |    |                     |
| customers           |    | stg_jaffle_shop__   +---->                     |
+---------------------+    | customers           |    | dim_customers       |
                           +---------------------+    |                     |
                                                      |                     |
+---------------------+    +---------------------+    |                     |
| Source              |    | Staging             |    |                     |
| jaffle_shop.orders  +---->                     |    |                     |
| stripe.payments     |    | stg_jaffle_shop__   |    |                     |
+---------------------+    | orders              |    |                     |
                           | stg_stripe__        |    |                     |
                           | payments            +---->                     |
                           +---------------------+    +---------------------+
```

### fct_orders

```
+---------------------+    +---------------------+    +---------------------+
| Source              |    | Staging             |    | Mart                |
| jaffle_shop.orders  +---->                     |    |                     |
|                     |    | stg_jaffle_shop__   +---->                     |
+---------------------+    | orders              |    | fct_orders          |
                           +---------------------+    |                     |
                                                      |                     |
+---------------------+    +---------------------+    |                     |
| Source              |    | Staging             |    |                     |
| stripe.payments     +---->                     |    |                     |
|                     |    | stg_stripe__        +---->                     |
+---------------------+    | payments            |    +---------------------+
                           +---------------------+
```

### fct_customer_orders

```
+---------------------+    +---------------------+
| Mart                |    | Mart                |
| fct_orders          +---->                     |
|                     |    | fct_customer_orders |
+---------------------+    |                     |
                           +---------------------+
```

## Reference Documentation

For more detailed information on how to interpret and use these lineage diagrams, please refer to the [dbt documentation on data lineage](https://docs.getdbt.com/docs/build/data-lineage).

[Back to Home](./Home)
