# Data Tests

This page documents all the data tests in the Jaffle Shop dbt project. Tests are used to validate the quality and integrity of the data.

## Generic Tests

The project uses several generic tests that are applied to various models:

### Uniqueness Tests

These tests ensure that specific columns contain unique values:

- `stg_jaffle_shop__customers.customer_id`
- `stg_jaffle_shop__orders.order_id`
- `fct_orders.order_id`

### Not Null Tests

These tests ensure that specific columns do not contain null values:

- `stg_jaffle_shop__customers.customer_id`
- `stg_jaffle_shop__orders.order_id`
- `fct_orders.order_id`

### Accepted Values Tests

These tests ensure that specific columns only contain values from a predefined list:

- `stg_jaffle_shop__orders.status`: Must be one of 'completed', 'placed', 'return_pending', 'returned', 'shipped'

### Relationship Tests

These tests ensure referential integrity between tables:

- `stg_jaffle_shop__orders.customer_id`: Must exist in `stg_jaffle_shop__customers.customer_id`

## Custom Tests

The project includes custom SQL tests in the `tests/` directory:

### assert_positive_total_for_payments

This test likely ensures that payment amounts are positive values, which is an important business rule for financial data.

## Source Freshness Tests

The project includes freshness tests for source data:

- `jaffle_shop.orders`: Warns if data is more than 12 hours old, errors if more than 24 hours old

## Running Tests

Tests can be run using the following dbt command:

```bash
dbt test
```

To run tests for a specific model:

```bash
dbt test --models model_name
```

## Test Coverage

The project has good test coverage, with tests for:

- Primary keys (uniqueness and not null tests)
- Foreign keys (relationship tests)
- Enumerated values (accepted values tests)
- Business rules (custom tests)
- Data freshness (source freshness tests)

## Reference Documentation

For more detailed information on dbt tests, please refer to the [dbt documentation on testing](https://docs.getdbt.com/docs/build/tests).

[Back to Home](./Home)
