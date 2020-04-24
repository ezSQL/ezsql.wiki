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
| 7  | allan brown | allan@example.com | 845679 | AU      | 1      |
```
For more information on connecting, look at the [example connections](https://github.com/ezSQL/ezsql/wiki/Installation#examples-of-connections-with-v4) in the installation section of the wiki

All the examples below were run with [prepare statement support](https://github.com/dpDesignz/ezsql/tree/where-group#example-for-using-prepare-statements-indirectly-with-above-shortcut-sql-methods) on

## SQL Methods / Functions

## Methods

_coming soon..._

## Functions

### where
---

__where__ -- A standard function that can be used inside the `create_select()`, `delete()`, `insert_select()`, `replace()`, `select_into()`, `selecting()`, `update()`, `union()`, and `unionAll()` methods

____Description____

_string_ **where** (_array(s)_ conditions) standard use

_string_ **where** (_array(s)_ (_string_ key, _string_|_constant_ operator, _string_ value, _string_|_constant_ combine, _string_|_constant_ combineShifted)) array use

_string_ **where** (_string(s)_ "_string_ key  _string_|_constant_ operator  _string_ value  _string_|_constant_ combine  _string_|_constant_ combineShifted") string use (double spaced) **TODO: Need confirmation on how this works as testing failed**

**where**() adds a [`WHERE`](https://www.w3schools.com/sql/sql_where.asp) clause into your statement. The value(s) entered in here are [comparison expressions](https://github.com/ezSQL/ezsql/wiki/Shortcut-Methods#conditions--comparison-expressions).

___Example 1___ This example shows basic usage

```php
// SQL Select with `where()` and `eq()`
$db->selecting(
  'profile',
  'name, country',
  where(
    eq('country', 'US')
  )
);

// Will result in
"SELECT name, country FROM profile WHERE country = 'US'"
```
___Example 1 Results___

```
| name      | country |
|-----------|---------|
| john john | US      |
| john doe  | US      |
```

___Example 2___ This example has multiple conditions

```php
// SQL Select with `where()`, `eq()`, and `like()`
$db->selecting(
  'profile',
  'name, country',
  where(
    eq('country', 'US', _AND),
    like('name', '%doe%')
  )
);

// Will result in
"SELECT name, country FROM profile WHERE country = 'US' AND name LIKE '%doe%'"
```
___Example 2 Results___

```
| name      | country |
|-----------|---------|
| john doe  | US      |
```

___Example 3___ This example uses the array method

```php
// SQL Select with `where()` using the array method
$db->selecting(
  'profile',
  'name, country',
  where(
    array('country', EQ, 'UK', _AND),
    array('name', _LIKE, '%smith%')
  )
);

// Will result in
"SELECT name, country FROM profile WHERE country = 'UK' AND name LIKE '%smith%'"
```
___Example 3 Results___

```
| name       | country |
|------------|---------|
| jane smith | UK      |
```

### grouping (pending)
---

__grouping__ -- A standard function that can be used inside the `where()` function

____Description____

_array_ **grouping** (_array(s)_ conditions)

**grouping**() adds a group around any of the [conditions / comparison expressions](https://github.com/ezSQL/ezsql/wiki/Shortcut-Methods#conditions--comparison-expressions) in your [`where`](https://github.com/ezSQL/ezsql/wiki/Shortcut-Methods/#where) function. The value(s) entered in here are [comparison expressions](https://github.com/ezSQL/ezsql/wiki/Shortcut-Methods#conditions--comparison-expressions).

___Example___

```php
$db->selecting(
  'profile',
  'name, country',
  where(
    like('name', '%brown%'),
    grouping(
      eq('country', 'UK', _OR),
      eq('country', 'NZ')
    )
  )
);

// Will result in
"SELECT name, country FROM profile WHERE name LIKE '%brown' AND ( country = 'UK' OR country = 'NZ' )"
```
___Example Results___

```
| name        | country |
|-------------|---------|
| scott brown | NZ      |
| david brown | UK      |
```

### groupBy
---

__groupBy__ -- A standard function that can be used inside the `selecting()` method

____Description____

_string_ **groupBy** (_string_ columns)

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
```
___Example Results___

```
| COUNT(ID) | country |
|-----------|---------|
| 2         | AU      |
| 1         | NZ      |
| 2         | UK      |
| 2         | US      |
```

### having
---

__having__ -- A standard function that can be used inside the `selecting()` method

____Description____

_string_ **having** (_array_ conditions)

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
```
___Example Results___

```
| COUNT(ID) | country |
|-----------|---------|
| 2         | UK      |
| 2         | US      |
```

### orderBy
---

__orderBy__ -- A standard function that can be used inside the `selecting()` method

____Description____

_string_ **orderBy** (_string_ column(s), _string_ ASC|DESC)

**orderBy**() adds an [`ORDER BY`](https://www.w3schools.com/sql/sql_orderby.asp) clause into your [`SELECT`](https://www.w3schools.com/sql/sql_select.asp) statement. The value(s) entered in here are the column name to order by and which direction to order by.

___Example 1___

```php
// SQL Select with `orderBy()`
$db->selecting(
  'profile',
  'name, country',
  orderBy('country', 'ASC')
);

// Will result in
"SELECT name, country FROM profile ORDER BY country ASC"
```
___Example 1 Results___

```
| name        | country |
|-------------|---------|
| sarah davis | AU      |
| allan brown | AU      |
| scott brown | NZ      |
| jane smith  | UK      |
| david brown | UK      |
| john john   | US      |
| john doe    | US      |
```

___Example 2___ You can also order by multiple columns with a slight code change inside the first `orderBy` arg

```php
// SQL Select with `orderBy()`
$db->selecting(
  'profile',
  'name, country',
  orderBy('country ASC, name', 'ASC')
);

// Will result in
"SELECT name, country FROM profile ORDER BY country ASC, name ASC"
```
___Example 2 Results___

```
| name        | country |
|-------------|---------|
| allan brown | AU      |
| sarah davis | AU      |
| scott brown | NZ      |
| david brown | UK      |
| jane smith  | UK      |
| john doe    | US      |
| john john   | US      |
```

### limit
---

__limit__ -- A standard function that can be used inside the `selecting()` method

____Description____

_string_ **limit** (_string_ numberOfRecords [, _string_ offset])

**limit**() adds a [`LIMIT`](https://www.w3schools.com/php/php_mysql_select_limit.asp) clause into your [`SELECT`](https://www.w3schools.com/sql/sql_select.asp) statement. The value(s) entered in here the number of records to display and the offset to start at. The offset is optional

___Example 1___ This example does not have an offset defined

```php
// SQL Select with `limit()`
$db->selecting(
  'profile',
  'name',
  limit(1)
);

// Will result in
"SELECT name FROM profile LIMIT 1"
```
___Example 1 Results___

```
| name      |
|-----------|
| john john |
```

___Example 2___ This example has an offset defined

```php
// SQL Select with `limit()`
$db->selecting(
  'profile',
  'name',
  limit(1, 2)
);

// Will result in
"SELECT name FROM profile LIMIT 1 OFFSET 2"
```
___Example 1 Results___

```
| name        |
|-------------|
| scott brown |
```

## Operator expressions

Operator expressions are defined [`constants`](https://www.w3schools.com/php/php_constants.asp) and are generally used in [conditions / comparison expressions](https://github.com/ezSQL/ezsql/wiki/Shortcut-Methods#conditions--comparison-expressions) in the array method to key and value together.

* `EQ` will result in `=`
* `NEQ` will result in `<>`
* `LT` will result in `<`
* `LTE` will result in `<=`
* `GT` will result in `>`
* `GTE` will result in `>=`


* `_IN` will result in `IN`
* `_notIN` will result in `NOT IN`
* `_LIKE` will result in `LIKE`
* `_notLIKE` will result in `NOT LIKE`
* `_BETWEEN` will result in `BETWEEN`
* `_notBETWEEN` will result in `NOT BETWEEN`


* `_isNULL` will result in `IS NULL`
* `_notNULL` will result in `IS NOT NULL`

## Combine Operators

Combine operators are defined [`constants`](https://www.w3schools.com/php/php_constants.asp) and are used to join comparison expressions together. The default value for most comparison expressions will be `_AND`.

* `_AND` will result in `AND`
* `_OR` will result in `OR`
* `_NOT` will result in `NOT`
* `_andNOT` will result in `AND NOT`

## Conditions / Comparison Expressions

The variadic `...$whereConditions`, and `...$conditions` parameters, represent the following global functions. They are comparison expressions returning an array with the given arguments, the last arguments of `_AND`, `_OR`, `_NOT`, `_andNOT` will combine expressions.  The default value for most comparison expressions will be `_AND`.