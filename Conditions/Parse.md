# Conditions
## Parse

### Functions

* #### exists
look if a string is present

In your check configuration :
```php
    ...
    'conditions' => [
        'parse' => [
            'exists' => 'string',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|My String|✕|
|My password|✕|
|My string|✓|


* #### exists_insensitive
see if a string is present regardless of case

In your check configuration :
```php
    ...
    'conditions' => [
        'parse' => [
            'exists_insensitive' => 'String',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|My String|✓|
|My password|✕|
|My string|✓|


* #### not_exists
see if a string is not present

In your check configuration :
```php
    ...
    'conditions' => [
        'parse' => [
            'not_exists' => 'string',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|My String|✓|
|My password|✓|
|My string|✕|


* #### not_exists_incensitive
see if a string is not present regardless of case

In your check configuration :
```php
    ...
    'conditions' => [
        'parse' => [
            'not_exists_incensitive' => 'String',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|My String|✕|
|My password|✓|
|My string|✕|