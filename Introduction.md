# Introduction 

Saturn is a package which provides a simple, fluent class to register and manage post types in WordPress. Saturn also has an expressive query interface which wraps existing WordPress methods to provide a delightful query experience. 

## Quickstart

To get started, require the latest version of Saturn into your theme or plugin:

```shell
composer require joem/Saturn
```

Once you've included autoload, create a post type (Saturn instance):

```php
$args = array(
    'slug'       => 'interview',
    'singular'   => 'Interview',
    'plural'     => 'Interviews',
    'namespace'  => 'twentytwenty',
);

// Register the post type.
$saturn = new Saturn( $args );
```

Once registered, you can use the query engine to fetch posts:
```php
$posts = $saturn->query()
    ->limit( 10 )
    ->runQuery();
```

## Up next

Next, look at the in-depth instantiation arguments.

### Author
Saturn is built by [Joe Moses](https://twitter.com/joemoses33).