### Banking v0.3

## Requirements
* adult customers get no discount for transactions that are $999.99 or less;
* teenagers get 3% discount only for transactions up to $99.99;
* membership accounts are offered only for adult customers above 21 age with transactions amount 10 and more;
* 1%, 5%, 10% discounts are offered only for membership accounts according to discount rates;
* discounts are provided if number of items in a single transaction is 3 or more;
* transactions from customers under age 12 are not accepted (user should get a notification).

## Discounts for member accounts
* 1% for $100 and more
* 5% from $500.0 to $999.99
* 10% for $1000.00 and more

***

## testability
`ruby run.rb`

Message format:
```
Customer service: [true|false] (Bool)
Offer membership: [true|false] (Bool)
Discount rate: [rate] (Float)
```