# Detailed Shortcut Methods
The detailed shortcut methods outlined below are used in the SQL methods within the library.

All examples below will be based off an example table as so

```
| id | name        | email             | phone  | country | active |
|----|-------------|-------------------|--------|---------|--------|
| 1  | john john   | john@example.com  | 123456 | US      | 1      |
| 2  | john doe    | johnd@example.com | 345678 | US      | 1      |
| 3  | scott brown | scott@example.com | 123654 | NZ      | 1      |
| 4  | jane smith  | jane@example.com  | 345654 | UK      | 0      |
| 5  | sarah davis | sarah@example.com | 123678 | AU      | 1      |
| 6  | david brown | dave@example.com  | 987456 | UK      | 0      |
```
For more information on connecting, look at the [example connections](https://github.com/ezSQL/ezsql/wiki/Installation#examples-of-connections-with-v4) in the installation section of the wiki

All the examples below were run with [prepare statement support](https://github.com/dpDesignz/ezsql/tree/where-group#example-for-using-prepare-statements-indirectly-with-above-shortcut-sql-methods) on

## SQL Methods



### groupBy
---

__groupBy__ -- A standard function that can be used inside the `selecting()` method

____Description____

_array_ **groupBy** (_string_ columns)

**groupBy**() adds a [`GROUP BY`](https://www.w3schools.com/sql/sql_groupby.asp) clause into your [`SELECT`](https://www.w3schools.com/sql/sql_select.asp) statement. The value(s) entered in here are a string value column name.

___Example___

```php
// SQL Select with `groupBy()`
$db->selecting(
  'profile',
  'COUNT(ID), country',
  groupBy('country')
);

// Will result in
"SELECT COUNT(ID), country FROM profile GROUP BY country"

// Results
| COUNT(ID) | country |
|-----------|---------|
| 1         | AU      |
| 1         | NZ      |
| 2         | UK      |
| 2         | US      |
```

### having
---

__having__ -- A standard function that can be used inside the `selecting()` method

____Description____

_array_ **having** (_array_ conditions)

**having**() adds a [`HAVING`](https://www.w3schools.com/sql/sql_having.asp) clause into your [`SELECT`](https://www.w3schools.com/sql/sql_select.asp) statement. The value(s) entered in here are the same comparisons entered into a `where()` function.

___Example___

```php
// SQL Select with `having()`
$db->selecting(
  'profile',
  'COUNT(ID), country',
  groupBy('country'),
  having(
    gt('COUNT(ID)', 1)
  )
);

// Will result in
"SELECT COUNT(ID), country FROM profile GROUP BY country HAVING COUNT(ID) > '1'"

// Results
| COUNT(ID) | country |
|-----------|---------|
| 1         | AU      |
| 1         | NZ      |
| 2         | UK      |
| 2         | US      |
```

## Combine Operators

Combine operators are used to join comparison expressions together. The default value for most of these will be `_AND`

* `_AND` will result in `AND`
* `_OR` will result in `OR`
* `_NOT` will result in `NOT`
* `_andNOT` will result in `AND NOT`

## Conditions / Comparison Expressions

The variadic `...$whereConditions`, and `...$conditions` parameters, represent the following global functions. They are comparison expressions returning an array with the given arguments, the last arguments of `_AND`, `_OR`, `_NOT`, `_andNOT` will combine expressions