# Models Overview

This page provides an overview of all the models in the Jaffle Shop dbt project. The models are organized into different layers following dbt best practices.

## Model Layers

The project follows a layered approach to data modeling:

1. **Staging Models**: These models perform minimal transformations on source data, such as renaming fields and converting data types. They are materialized as views.

2. **Mart Models**: These models are organized by business domain and contain business logic. They are materialized as tables.

3. **Legacy Models**: These are older models that are being maintained for backward compatibility.

## Model Materialization

The project uses different materialization strategies for different model layers:

- **Staging Models**: Materialized as views (`+materialized: view`)
- **Mart Models**: Materialized as tables (`+materialized: table`)

## Documentation Persistence

The project is configured to persist documentation to the database:

```yaml
models:
  jaffle_shop:
    +persist_docs:
        relation: true
        columns: true
```

This ensures that model and column descriptions are available in the database metadata.

## Model Categories

For detailed documentation on specific model categories, please refer to the following pages:

- [Staging Models](./Staging-Models)
- [Mart Models](./Mart-Models)

## Model Dependencies

For a visual representation of model dependencies, please refer to the [Lineage](./Lineage) page.

[Back to Home](./Home)
