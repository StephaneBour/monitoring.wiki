# Connections
## SSL

### Functions

* #### stillValid
check if the certificate expiration is not exceeded

```php
    ...
       'input' => [
            'url' => 'https://test-ssl.stephane.tech',
            'type' => 'bool',
            'mode' => 'stillValid',
       ],
       'throttle_period' => 3600,
       'enabled' => true,
       'uuid' => 'ssl_check_test',
       'actions' => [
            ...
       ]
    ...
```