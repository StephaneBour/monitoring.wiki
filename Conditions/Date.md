# Conditions
## Date

### Configuration

* #### strict

Use `'strict' => true` to take the hours in the comparison

### Operators

* #### gt
Greater than

In your check configuration :
```php
    ...
    'conditions' => [
        'date' => [
            'gt' => '2019-10-10',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|2019-10-10|✕|
|2019-10-11|✓|
|2019-10-09|✕|


* #### gte
Greater than or equal

In your check configuration :
```php
    ...
    'conditions' => [
        'date' => [
            'gte' => '2019-10-10',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|2019-10-10|✓|
|2019-10-11|✓|
|2019-10-09|✕|


* #### lt
Lower than

In your check configuration :
```php
    ...
    'conditions' => [
        'date' => [
            'lt' => '2019-10-10',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|2019-10-10|✕|
|2019-10-11|✕|
|2019-10-09|✓|


* #### lte
Lower than or equal

In your check configuration :
```php
    ...
    'conditions' => [
        'date' => [
            'lt' => '2019-10-10',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|2019-10-10|✓|
|2019-10-11|✕|
|2019-10-09|✓|


* #### equal
Equal

In your check configuration :
```php
    ...
    'conditions' => [
        'date' => [
            'equal' => '2019-10-10',
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|2019-10-10|✓|
|2019-10-11|✕|
|2019-10-09|✕|



* #### range
Between min and max

In your check configuration :
```php
    ...
    'conditions' => [
        'date' => [
            'range' => [
                'min' => '2019-10-10',
                'max' => '2019-10-11', 
            ],
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|2019-10-09|✕|
|2019-10-10|✓|
|2019-10-11|✓|
|2019-10-15|✕|

