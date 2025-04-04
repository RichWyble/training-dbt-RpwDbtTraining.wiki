# Mart Models

This page documents all the mart models in the Jaffle Shop dbt project. Mart models are organized by business domain and contain business logic.

## Finance Mart Models

### fct_orders

**Description**: The fct_orders model is a fact table that contains information about orders placed by customers. It is derived from the stg_jaffle_shop__orders and stg_stripe__payments staging tables. The model includes the following columns: ORDER_ID, CUSTOMER_ID, ORDER_DATE, and AMOUNT. The ORDER_ID is a unique identifier for each order. The CUSTOMER_ID is a unique identifier for each customer. The ORDER_DATE is the date when the order was placed. The AMOUNT is the total amount paid for the order, which is calculated as the sum of the amounts of successful payments associated with the order.

#### Columns

| Column | Description | Data Type | Tests |
|--------|-------------|-----------|-------|
| order_id | Unique identifier for each order. This is a numeric field. | number | not_null, unique |
| customer_id | Unique identifier for each customer. This is a numeric field. | number | |
| order_date | The date when the order was placed. This is a date field. | date | |
| amount | The total amount of successful payments for each order. If there are no successful payments, the amount is 0. | number | |

### fct_customer_orders

This model aggregates order data at the customer level, providing a summary of each customer's order history.

## Marketing Mart Models

### dim_customers

**Description**: Meet 'dim_customers', the social butterfly of our database. It's the life of the party, bringing together the 'stg_jaffle_shop__customers' and the 'fct_orders' tables for a grand soirée. It's got all the juicy gossip - who's who (customer_id), their secret aliases (first_name, last_name), their first appearance (first_order_date), their latest escapade (most_recent_order_date), their popularity score (number_of_orders), and their net worth (lifetime_value). And if someone's a wallflower with no orders? No worries, 'dim_customers' is kind enough to give them a score of zero. Now, isn't that a model worth knowing?

**SQL Definition**:
```sql
with
    customers as (select * from {{ ref("stg_jaffle_shop__customers") }}),
    orders as (select * from {{ ref("fct_orders") }}),
    customer_orders as (
        select
            customer_id,
            min(order_date) as first_order_date,
            max(order_date) as most_recent_order_date,
            count(order_id) as number_of_orders,
            sum(amount) as lifetime_value
        from orders
        group by 1
    ),
    final as (
        select
            customers.customer_id,
            customers.first_name,
            customers.last_name,
            customer_orders.first_order_date,
            customer_orders.most_recent_order_date,
            coalesce(customer_orders.number_of_orders, 0) as number_of_orders,
            customer_orders.lifetime_value
        from customers
        left join customer_orders using (customer_id)
    )
select *
from final
```

#### Columns

| Column | Description | Data Type |
|--------|-------------|-----------|
| customer_id | This is a unique identifier for each customer. It is used to distinguish individual customers and is crucial for joining customer data with their respective orders. This information is essential for understanding customer behavior, tracking individual customer's order history, and calculating their lifetime value. | number |
| first_name | The first name of the customer. It's the name that makes the customer feel special when we say, 'Hey, [First Name], your order is ready!' | varchar |
| last_name | The 'LAST_NAME' column represents the last name of the customer. This information is sourced directly from the customers table. It is useful for personalizing communication with the customer and for identifying specific customers in customer service scenarios. | varchar |
| first_order_date | The date when the customer first fell in love with our products and decided to make it official. It's like the first date in a romantic relationship, but with less awkwardness and more shopping. | date |
| most_recent_order_date | This is the date when the customer last decided to splurge on our products. It's like the last time they said 'treat yo self' and we were there to help! | date |
| number_of_orders | This column is the life of the party, counting the number of times a customer has hit the 'Order' button. It's like a personal diary of a customer's shopping spree! | number |
| lifetime_value | This column is the 'show me the money' column. It's the total amount a customer has spent on orders, calculated by summing up the 'amount' field from the 'orders' table for each customer. It's like the customer's score in the game of shopping! | number |

## Legacy Models

### customer_orders

This is a legacy model that is being maintained for backward compatibility. It likely provides a view of customer orders similar to the newer mart models but may use an older schema or transformation logic.

[Back to Home](./Home)
