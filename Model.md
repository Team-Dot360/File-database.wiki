# Key points

To work with table data you need to create Model class. Model class is a class that inherits from `\Tusharkhan\FileDatabase\Core\MainClasses\MainModel` class and has `table_name` attribute. `table_name` is a name of table in database. Also you can specify `primary_key` attribute. `primary_key` is a name of primary key in table. If you don't specify `primary_key` attribute, then `id` will be used as primary key.

To create Model class use the following command:

```bash
    php artisan fdb:model name={model_name}
```

If you want to create a migration for this model, then use the following command. It will create a migration file following the name of model file

```bash
    php artisan fdb:model name={model_name} --m
```

You can modify some attributes of model class. For example,

- You can specify `timestamps` attribute. `timestamps` attribute is a boolean attribute. If you specify `timestamps` attribute as `true`,
  then `created_at` and `updated_at` columns will be created in table. If you don't specify `timestamps` attribute, then `created_at` and `updated_at` columns will not be created in table.

```php
    protected $timestamps = true;
```

- You can specify ta table name. If you don't specify table name, then table name will be the same as model name.

```php
    protected $table = 'table_name';
```

- Change the auto increment value of primary key. If you don't specify `primary_key` attribute, then `id` will be used as primary key.

```php
    protected $primaryKey = 'id';
```

- You can also specify which columns will be filled in table. If you don't specify `fillable` attribute, then all columns will be filled in table.

```php
    protected $fillable = ['column1', 'column2'];
```

## Usage

Suppose you want to create a table for user. Then you need to create a model class for user. To create a model class for user with migration use the following command:

```bash
    php artisan fdb:model name=User --m
```

A model and a migration file will be created . Then run [migration command](https://github.com/Soft-Valley/File-database/wiki/Database)
Suppose we have two column in user table. One is `name` and another is `email`. Then we need to create a model class for user. To create a model class for user use the following command:

All query starts with static method 
```php 
Model::newQuery() 
```

- For store data in table use the following code:

```php
    $user = new User();
    $user->name = 'Tushar Khan';
    $user->email = 'tushar.khan0122@gmail.com';
    $user->save();
```

or you can use the following code:

```php
    $user = User::create([
        'name' => 'Tushar Khan',
        'email' => 'tushar.khan0122@gmail.com'
    ]);
```

- For update data in table use the following code:

```php
    $user = User::update(1, [
        'name' => 'Tushar Khan',
        'email' => 'mail@example.com'
    ]);
```

first parameter is the id of the row and second parameter is the data that you want to update.

- For delete data from table use the following code:

```php
    $isDelete = User::delete(1);
```

first parameter is the id of the row that you want to delete.

- For get all data from table use the following code:

```php
    $users = User::all();
```

# Relation

Relation is a very important part of a database. You can create relation between two table. There are three types of relation in this package. They are:

1. hasOne
2. hasMany
3. belongsTo

Suppose we have two table. One is `users` table and another is `posts` table. We want to create a relation between these two table. We want to create a relation that a user can have many posts and a post can have only one user. Then we need to create a model class for user and post. To create a model class for user and post use the following command:

```bash
    php artisan fdb:model name=User --m
    php artisan fdb:model name=Post --m
```

Then run [migration command](https://github.com/Soft-Valley/File-database/wiki/Database)

## hasOne
```php
hasOne($relatedModel, $foreignKey = null, $localKey = null)
```


If you want to create a relation that a user can have only one post, then you need to create a relation between user and post. To create a relation between user and post use the following code into ```User``` model class:

```php
    public function post()
    {
        return $this->hasOne(Post::class, 'user_id', 'id');
    }
```

First parameter is the model class of post. Second parameter is the users table primary key as foreign key of posts table. Third parameter is the primary key of user table. 

Then you can use the following code to get post of a user:

```php
    $user = User::with('post')->where('id', 1)->first();
    $post = $user['post'];
```

## hasMany

```php
hasMany($relatedModel, $foreignKey = null, $localKey = null)
```

If you want to create a relation that a user can have many posts, then you need to create a relation between user and post. To create a relation between user and post use the following code into ```User``` model class:

```php
    public function posts()
    {
        return $this->hasMany(Post::class, 'user_id', 'id');
    }
```

First parameter is the model class of post. Second parameter is the users table primary key as foreign key of posts table. Third parameter is the primary key of user table.

Then you can use the following code to get posts of a user:

```php
    $user = User::with('posts')->where('id', 1)->first();
    $posts = $user['posts'];
```

## belongsTo

```php
belongsTo($relatedModel, $foreignKey = null, $localKey = null)
```

If you want to create a relation that a post can have only one user, then you need to create a relation between user and post. To create a relation between user and post use the following code into ```Post``` model class:

```php
    public function user()
    {
        return $this->belongsTo(User::class, 'user_id', 'id');
    }
```

First parameter is the model class of user. Second parameter is the users table primary key as foreign key of posts table. Third parameter is the primary key of user table.

Then you can use the following code to get user of a post:

```php
    $post = Post::with('user')->where('id', 1)->first();
    $user = $post['user'];
```

> [!TIP]
>  To find more about table Queries you can visit [Query Methods](https://github.com/Soft-Valley/File-database/wiki/Queries)