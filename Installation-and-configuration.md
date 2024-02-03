## Install
Run this command into your terminal
```bash
composer require tusharkhan/file-database
```

## Configuration
For this package all the Models, Database has different folders. If you want to change the path of the folder then you can change it in the config file.
To publish the config file follow the below.

- go to config/app.php
- add the below line in the providers array
```php
    'providers' => ServiceProvider::defaultProviders()->merge([
        /*
         * Package Service Providers...
         */
            \Tusharkhan\FileDatabase\FileDatabaseServiceProvider::class,
        /*
         * Application Service Providers...
         */
```

- run the below command


```bash
    php artisan vendor:publish --tag="fdb-config"
```


