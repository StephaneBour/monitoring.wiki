# Connections
## FTPS

```php
...
    [
        'enabled' => true,
        'uuid' => 'test_ftp',
        'input' => [
            'connection' => 'ftp',
            'host' => 'ftp.localhost',
            'type' => 'login',
            'mode' => 'ftp',
            'login' => 'root',
            'password' => 'toor',
            'port' => 21, // optionnal
            'directory' => '/secret', // optionnal
        ],
        'throttle_period' => '5s',
        'actions' => [
            'email' => [
                'to' => 'alerts@stephane.tech',
                'subject' => 'Attention, problème avec le FTP',
            ],
        ],
    ]
...

```

You can use mode :
- ftp
- ftps (ssl enabled)
- sftp

### Functions

* #### login
    check if the connection to FTP is possible by trying to access the current folder.
    ```php
    ... in input
      'type' => 'login',
    ...
    ```
* #### canWrite
    Check if you can create a file and delete it.
    ```php
    ... in input
      'type' => 'canWrite',
    ...
    ```
* #### fileExist
    Check if file exists.
    
    ```php
    ... in input
        'type' => 'fileExist',
        'filename' => 'all_datas_\Y\m\d.csv',
        'interval' => [
            'mode' => 'add', // default : sub
            'time' => 'P2D', // show DateInterval format
        ],
    ...
    ```
    
    ##### Params
    `filename` : you can use `\Y` or `\(any character)` for replace by date function (`\Y` = `date('Y'))`
    
    `interval.mode` : add time or sub time
    
    `interval.time` : time in [DateInterval](http://php.net/manual/en/class.dateinterval.php) format 

* #### fileNotEmpty

    Check if file is not empty.
    
    ```php
    ... in input
        'type' => 'fileNotEmpty',
        'filename' => 'all_datas_\Y\m\d.csv',
        'interval' => [
            'mode' => 'add', // default : sub
            'time' => 'P2D', // show DateInterval format
        ],
    ...
    ```
    
    ##### Params
    `filename` : you can use `\Y` or `\(any character)` for replace by date function (`\Y` = `date('Y'))`
    
    `interval.mode` : add time or sub time
    
    `interval.time` : time in [DateInterval](http://php.net/manual/en/class.dateinterval.php) format 


* #### fileEmpty

    Check if file is empty.
    
    ```php
    ... in input
        'type' => 'fileEmpty',
        'filename' => 'all_datas_\Y\m\d.csv',
        'interval' => [
            'mode' => 'add', // default : sub
            'time' => 'P2D', // show DateInterval format
        ],
    ...
    ```
    
    ##### Params
    `filename` : you can use `\Y` or `\(any character)` for replace by date function (`\Y` = `date('Y'))`
    
    `interval.mode` : add time or sub time
    
    `interval.time` : time in [DateInterval](http://php.net/manual/en/class.dateinterval.php) format 



