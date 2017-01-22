First: To get the rowId, use the following code:

```php
$id    = Input::get('id');
$rows  = Cart::content();
$rowId = $rows->where('id', $id)->first()->rowId;
```

Then:


```php

Cart::setTax($rowId, 10);
```

¡_Voilà_!