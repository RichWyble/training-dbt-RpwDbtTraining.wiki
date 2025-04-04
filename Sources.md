# Data Sources

This page documents all the data sources used in the Jaffle Shop dbt project.

## Jaffle Shop Source

**Database**: raw
**Schema**: jaffle_shop
**Description**: A clone of a Postgres application database.

### Tables

#### customers

**Description**: Raw customers data.

| Column | Description | Tests |
|--------|-------------|-------|
| id | Primary key for customers. | unique, not_null |

#### orders

**Description**: Primary key for orders

| Column | Description | Tests |
|--------|-------------|-------|
| id | Primary key for orders | unique, not_null |

**Freshness Configuration**:
- Loaded at field: `_etl_loaded_at`
- Warning threshold: 12 hours
- Error threshold: 24 hours

## Stripe Source

Based on the project structure, there appears to be a Stripe source as well (`src_stripe.yml`). Let's examine the details:

**Database**: Inferred from project structure
**Schema**: stripe

### Tables

#### payments

This table contains payment information related to orders. It is referenced in the staging model `stg_stripe__payments.sql`.

## Source Freshness

Source freshness is configured for the Jaffle Shop orders table to ensure data is up-to-date:

```yaml
loaded_at_field: _etl_loaded_at
freshness:
  warn_after: {count: 12, period: hour}
  error_after: {count: 24, period: hour}
```

This configuration ensures that:
- A warning is raised if data is more than 12 hours old
- An error is raised if data is more than 24 hours old

[Back to Home](./Home)
