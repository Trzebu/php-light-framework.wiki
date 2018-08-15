PHP Database Class in this framework.

# Links

* [How to use?](#how-to-use)
* [Code details](#code-details)

# How to use?
* [Using when class is extended to your class.](#using-when-class-is-extended-to-your-class)
* [Using as instance.](#using-as-instance)

## Using when class is extended to your class.
### Setting sql table
```php
<?php
namespace App;
use App\DataBase;

class User extends DataBase {
   protected $_table = "users";
}
```
As you can see in protected variable **$_table** you must set name of table which you want to use in your class.
The rest is the same as when using as instance.

## Using as instance.
### Setting sql table
```php
<?php
namespace App;
use Libs\DataBase\DataBase;

$db = DB::instance()->table('your_table');

```
As you can see you must set your table in method **table()**.
### Where
```php
<?php
namespace App;
use Libs\DataBase\DataBase;

$db = DB::instance()->table('your_table')->where("id", "=", 1);

```


# Code details