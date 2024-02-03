# Creating Migration

You need to create a migration file to create a table in the database. To create a migration file run the below command.
```bash
    php artisan fdb:migration name={migration_file_name} --create={table_name}
```

If you want to update a table then you can use the below command.
```bash
        php artisan fdb:migration name={migration_file_name} --update={table_name}
```

If you want to drop a table then you can use the below command.
```bash
        php artisan fdb:migration name={migration_file_name} --drop={table_name}
```

After creating the migration file you need to run the below command to migrate the table.
```bash
    php artisan fdb:migrate
```


If you want to drop all the table and migrate again then you can use the below command.
```bash
    php artisan fdb:migrate --fresh
```


> [!TIP]
> {migration_file_name} : migration file name and {table_name} : your table name


# Table Column Types
There are some column types that you can use in your migration file. The column types are given below.

|     Column Type      |                Description                 |
|:--------------------:|:------------------------------------------:|
|          id          |This column type is used to create an auto-increment id column. |
|         char         | This column type is used to store a single character. Like 'A', 'g', '1', '%' |
|        string        | This column type is used to store a string lessthen or equal to 255  characters. |
|       varchar        | This column type is used to store text lessthen or equal to 255  characters. |
|         text         | This column type is used to store long text |
|        binary        | This column type is used to store binary data |
|         int          |This column type is used to store integer . |
|       tinyint        | This column type is used to create an integer column. |
|       smallint       | This column type is used to integer  <= 5 length |
|      mediumint       | This column type is used to integer  <= 8 length |
|        bigint        | This column type is used to integer  <= 20 length |
|        float         | This column type is used to create a float column. |
|        double        | This column type is used to create a double column. |
|       boolean        | This column type is used to store boolean data like: true, false, 1, 0 |
|         date         | This column type is used to create a date column. |
|       datetime       | This column type is used to create a datetime column. |
|         time         | This column type is used to create a time column. |
|      timestamp       | This column type is used to create a timestamp column. |
|        array         | This column type is used to store array type data. |
|         set          | This column type is used to create a set column. |



# Using Column Types
You can use the column types in your migration file. The below example shows how to use the column types in your migration file.

```php
    <?php
        
        use Tusharkhan\FileDatabase\Core\MainClasses\Builder;
        use Tusharkhan\FileDatabase\Core\MainClasses\Migration;
        use Tusharkhan\FileDatabase\Core\MainClasses\Schema;
        
        class User extends Migration
        {
            /**
             * Run the migrations.
             *
             * @return void
             * @throws \Exception
             */
            public function up()
            {
                Schema::process('table_name', function (Builder $table) {
                    // for autoincrement unique key
                    $table->primary();
        
                    // your columns here ...
                    $table->string('name');
                    $table->varchar('email');
                    $table->text('password');
                    $table->int('age');
                    $table->float('height');
                    $table->double('weight');
                    $table->boolean('is_active');
                    $table->date('dob');
                    $table->datetime('joined_at');
                    $table->time('join_time');
        
                    $table->timeStamp('created_at');
                    $table->timeStamp('updated_at');
                })->run();
            }
        }
```