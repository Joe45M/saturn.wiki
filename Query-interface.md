# Query interface

Saturn comes bundled with a fluent & expressive query interface, which wraps the native WordPress `get_posts()` function. 

## Simple query

The query interface will query against the post type defined in the instance, the most basic example of a query is as follows:

```php
$posts = $saturn->query()->runQuery();
```

The above will return an instance(s) of WP_Post, as per [get_posts](https://developer.wordpress.org/reference/functions/get_posts/#return).

***

## Meta queries

**Parameters** 
- **metaQuery** (array) - An array which can contain a single key-value pair, where the key is the meta slug, and the 
value is the meta value. You can query multiple meta values by instead passing an array of arrays which contain the 
key-value pair.

- **queryConfig** (array) - A list of key-value config items, which would otherwise be provided inside of `meta_query`.
An example of config item would be `relation`. Not required.

**Usage** 

Single meta query:
```php
$saturn->query()
    ->meta( ['name' => 'joe'] )
    ->runQuery();
```


Multiple meta queries:
```php
$saturn->query()
    ->meta([
        ['name' => 'joe'],
        ['age' => 43]])
    ->runQuery();
```

***

## Limit
Limit the number of returned posts.

**Parameters** 
- **quantity** (int) - The quantity of objects to return for a specified query.

**Usage** 

```php
$saturn->query()->limit( 15 )->runQuery();
```

***

## Taxonomy queries

Taxonomy queries are stackable. If you require more than one, simply call the method again.

**Parameters** 
- **taxQuery** (array) - An array containing a single taxonomy query, to the spec of `WP_Query`'s `tax_query` parameter.

**Usage** 
```php
$saturn->query()
    ->tax([
        'taxonomy' => 'people',
        'field'    => 'slug',
        'terms'    => 'bob',
    ])
    ->runQuery();
```
