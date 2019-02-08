# WordPress

The following directives are specific to WordPress core functionality.

## @query

`@query` initializes a standard `WP_Query` as `$query` and accepts the usual `WP_Query` [parameters](https://codex.wordpress.org/Class_Reference/WP_Query#Parameters) as an array.

```php
@query([
  'post_type' => 'post'
])
```

## @posts

`@posts` begins the post loop and by default, assumes that `WP_Query` is set to `$query` (which is the case when using `@query`). It is wrapped in a `have_posts()` conditional and thus will return `null` if no posts are found.

`@endposts` is available to end your loop and `have_posts()` conditional as well as resetting your loop with [`wp_reset_postdata()`](https://codex.wordpress.org/Function_Reference/wp_reset_postdata).

```php
@query([
  'post_type' => 'post'
])

@posts
  <h2 class="entry-title">@title</h2>
  <div class="entry-content">
    @content
  </div>
@endposts
```

If an instance of `WP_Query` is passed to `@posts`, it will use that instead:

```php
@php
  $query = new WP_Query([
    'post_type' => 'post'
  ]);
@endphp

@posts($query)
  <h2 class="entry-title">@title</h2>
  <div class="entry-content">
    @content
  </div>
@endposts
```

Additionally, you can pass a single post ID, post object, or an array containing a mixture of the two:

```php
@posts(12)
  <h2 class="entry-title">@title</h2>
  <div class="entry-content">
    @content
  </div>
@endposts
  
@posts(get_post(4))
  <h2 class="entry-title">@title</h2>
  <div class="entry-content">
    @content
  </div>
@endposts
  
@posts([6, get_post(9), 3])
  <h2 class="entry-title">@title</h2>
  <div class="entry-content">
    @content
  </div>
@endposts
```

By default, when passing an array of ID's / objects, the posts will be sorted by the order of the array.

If `@query` is not used and an argument is not passed to `@posts`, it will use the main loop from the `$wp_query` global.

## @title

`@title` echo's the current posts title using [`get_the_title()`](https://developer.wordpress.org/reference/functions/get_the_title/). It can also accept a specific post as a parameter.

```php
@title
```

To echo the title of a specific post, you can pass the post ID as a second parameter:

```php
@title(1)
```

## @content

`@content` echo's the current posts content using [`the_content()`](https://developer.wordpress.org/reference/functions/the_content/).

```php
@content
```

## @excerpt

`@excerpt` echo's the current posts excerpt using [`the_excerpt()`](https://developer.wordpress.org/reference/functions/the_excerpt/).

```php 
@excerpt
```

## @shortcode

`@shortcode` echo's the specified shortcode using [`do_shortcode()`](https://developer.wordpress.org/reference/functions/do_shortcode/).

```php
@shortcode('[my-shortcode]')
```

## @user

`@user` is a simple `is_user_logged_in()` conditional to display specific content only when a user is logged in. It can be closed using `@enduser`.

```php
@user
  You are logged in!
@enduser
```

## @guest

`@guest` is a simple `! is_user_logged_in()` conditional to display specific content only when a user is not logged in. It can be closed using `@endguest`.

```php
@guest
  You must be <a href="/wp-login.php">logged in</a> to view this content.
@endguest
```