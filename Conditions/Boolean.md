# Conditions
## Boolean

### Operators

* #### isTrue

In your check configuration :
```php
    ...
    'conditions' => [
        'boolean' => 'isTrue',
    ],
    ...
```



|return value|check status|
|---|---|
|true|✓|
|1|✓|
|0|✕|
|coucou|✕|
|1982|✕|
|false|✕|


* #### isFalse

In your check configuration :
```php
    ...
    'conditions' => [
        'boolean' => 'isFalse',
    ],
    ...
```



|return value|check status|
|---|---|
|true|✕|
|1|✕|
|0|✓|
|coucou|✓|
|1982|✓|
|false|✓|