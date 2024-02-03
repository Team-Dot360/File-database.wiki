# Functions for querying the database
1. [where](#where)
2. [avg](#avg)
3. [count](#count)
4. [max](#max)
5. [min](#min)
6. [sum](#sum)
7. [first](#first)
8. [chunk](#chunk)
9. [get](#get)
10. [filter](#filter)
11. [find](#find)
12. [findOrFail](#findorfail)
13. [GroupBy](#groupby)
14. [last](#last)
15. [map](#map)
16. [skip](#skip)
17. [take](#take)
18. [toArray](#toarray)
19. [toJson](#tojson)
20. [whereBetween](#wherebetween)
21. [whereIn](#wherein)
22. [whereNotBetween](#wherenotbetween)
23. [whereNotIn](#wherenotin)
24. [whereNull](#wherenull)
25. [whereNotNull](#wherenotnull)
26. [all](#all)


## where
```php
where($column, $operator = null, $value = null)
```
Example:
```php
User::where('name', 'Tushar Khan')->get();
```
## avg
```php
avg($column)
```
Example:
```php
User::avg('age');
```

## count
```php
count($column = '*')
```
Example:
```php
User::count();
```

## max
```php
max($column)
```
Example:
```php
User::max('age');
```

## min
```php
min($column)
```
Example:
```php
User::min('age');
```

## sum
```php
sum($column)
```
Example:
```php
User::sum('age');
```

## first
```php
first()
```
Example:
```php
User::first();
```

## chunk
```php
chunk($count, callable $callback)
```
Example:
```php
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        //
    }
});
```

## get
```php
get()
```
Example:
```php
User::where('id', 2)->get();
```

## filter
```php
filter(callable $callback)
```
Example:
```php
User::filter(function ($user) {
    return $user['age'] > 18;
});
```

## find
```php
find($id)
```
Example:
```php
User::find(1);
```

## findOrFail
```php
findOrFail($id)
```
Example:
```php
User::findOrFail(1);
```

## GroupBy
```php
groupBy($column)
```
Example:
```php
User::groupBy('age')->get();
```

## last
```php
last()
```
Example:
```php
User::last();
```

## map
```php
map(callable $callback)
```
Example:
```php
User::map(function ($user) {
    return $user['age'];
});
```

## skip
```php
skip($count)
```
Example:
```php
User::skip(10)->get();
```

## take
```php
take($count)
```
Example:
```php
User::take(10)->get();
```

## toArray
```php
toArray()
```
Example:
```php
User::toArray();
```

## toJson
```php
toJson()
```
Example:
```php
User::toJson();
```

## whereBetween
```php
whereBetween($column, array $values)
```
Example:
```php
User::whereBetween('age', [18, 30])->get();
```

## whereIn
```php
whereIn($column, $values)
```
Example:
```php
User::whereIn('age', [18, 30])->get();
```

## whereNotBetween
```php
whereNotBetween($column, array $values)
```
Example:
```php
User::whereNotBetween('age', [18, 30])->get();
```

## whereNotIn
```php
whereNotIn($column, $values)
```
Example:
```php
User::whereNotIn('age', [18, 30])->get();
```

## whereNull
```php
whereNull($column)
```
Example:
```php
User::whereNull('age')->get();
```

## whereNotNull
```php
whereNotNull($column)
```
Example:
```php
User::whereNotNull('age')->get();
```

## all
```php
all()
```
Example:
```php
User::all();
```

