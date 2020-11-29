# Creating an instance 

Each Saturn instance owns a single post type. This post type is created from the arguments passed to the constructor. Saturn has an opinionated argument structure and list. 

## Post type labels
To keep instantiation simple, and labels consistent, the constructor accepts an array of `slug`, `singular`, `plural` and `namespace` parameters.

The most simple instance can be created as follows:

```php
$args = array(
    'slug'      => 'interview',
    'singular'  => 'Interview',
    'plural'    => 'Interviews',
    'namespace' => 'twentytwenty',   // Text domain for localisation
);

$saturn = new Saturn( $args );
```

## All arguments

To keep things concise, Saturn combines the 'label' arguments with functional arguments. A full list of non-required arguments, with defaults, is as follows:

```php
array(
    'taxonomies'             => [],
    'supports'               => [],
    'namespace'              => '',
    'singular'               => '',
    'plural'                 => '',
    'hierarchical'           => false,
    'public'                 => true,
    'show_ui'                => true,
    'show_in_menu'           => true,
    'show_in_nav_menus'      => true,
    'show_in_admin_bar'      => true,
    'menu_position'          => 5,
    'can_export'             => true,
    'has_archive'            => true,
    'exclude_from_search'    => false,
    'publicly_queryable'     => true,
    'capability_type'        => 'post',
    'show_in_rest'           => true,
);
```

## Retrieve the instance 
Once created, the `instance` method will return the registered WP_Post_Type class:
```php
$saturn->instance();
```

## Up next
Get to know the [query interface](https://github.com/Joe45M/saturn/wiki/Query-interface).