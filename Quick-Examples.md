# Quick Examples

Note: In all these examples no other code is required other than including:

either ***for version 3.x***

    require 'ez_sql_loader.php';

or ***for version 4.x***

    // composer is required for version 4
    require 'vendor/autoload.php';

___Example 1 - get_results()___

```php
// Select multiple records from the database and print them out..
$users = $db->get_results("SELECT name, email FROM users");
foreach ( $users as $user )
{
 // Access data using object syntax
 echo $user->name;
 echo $user->email;
}
```

___Example 2 - get_row()___

```php
// Get one row from the database and print it out..
$user = $db->get_row("SELECT name,email FROM users WHERE id = 2");

echo $user->name;
echo $user->email;
```

___Example 3 - get_var()___

```php
// Get one variable from the database and print it out..
$var = $db->get_var("SELECT count(\*) FROM users");

echo $var;
```

___Example 4 - Insert query()___

```php
// Insert into the database
$db->query("INSERT INTO users (id, name, email) VALUES (NULL,'justin','jv@foo.com')");
```

___Example 5 - Update query()___

```php
// Update the database
$db->query("UPDATE users SET name = 'Justin' WHERE id = 2)");
```

___Example 6 - debug()___

```php
// Display last query and all associated results
$db->debugOn();
$db->debug();
```

___Example 7 - varDump()___

```php
// Display the structure and contents of any result(s) .. or any variable
$results = $db->get_results("SELECT name, email FROM users");

$db->varDump($results);
```

___Example 8 - get_col()___

```php
// Get 'one column' (based on column index) and print it out..
$names = $db->get_col("SELECT name,email FROM users", 0)

foreach ( $names as $name ) 
{
 echo $name;
}
```

___Example 9 - get_col() in foreach___

```php
// Same as above ‘but quicker’
foreach ( $db->get_col("SELECT name,email FROM users", 0) as $name )
{
 echo $name;
}
```

___Example 10 - Print full schema___

```php
// Map out the full schema of any given database and print it out..
$db->select("my_database");

foreach ( $db->get_col("SHOW TABLES",0) as $table-name )
{
 $db->debug();
 $db->get_results("DESC $table-name");
}

$db->debug();
```