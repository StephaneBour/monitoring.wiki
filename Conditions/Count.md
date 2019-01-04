# Conditions
## Count

### Operators

* #### gt
Greater than

In your check configuration :
```php
    ...
    'conditions' => [
        'count' => [
            'gt' => 10,
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|0|✕|
|10|✕|
|11|✓|


* #### gte
Greater than or equal

In your check configuration :
```php
    ...
    'conditions' => [
        'count' => [
            'gte' => 10,
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|0|✕|
|10|✓|
|11|✓|


* #### lt
Lower than

In your check configuration :
```php
    ...
    'conditions' => [
        'count' => [
            'lt' => 10,
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|0|✓|
|10|✕|
|11|✕|


* #### lte
Lower than or equal

In your check configuration :
```php
    ...
    'conditions' => [
        'count' => [
            'lt' => 10,
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|0|✓|
|10|✓|
|11|✕|


* #### equal
Equal

In your check configuration :
```php
    ...
    'conditions' => [
        'count' => [
            'equal' => 10,
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|0|✕|
|10|✓|
|11|✕|



* #### range
Between min and max

In your check configuration :
```php
    ...
    'conditions' => [
        'count' => [
            'range' => [
                'min' => 10,
                'max' => 15, 
            ],
        ],
    ],
    ...
```



|return value|check status|
|---|---|
|0|✕|
|10|✓|
|11|✓|
|15|✓|
|16|✕|

