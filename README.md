# Transform PHP to TypeScript

[![Latest Version on Packagist](https://img.shields.io/packagist/v/spatie/laravel-typescript-transformer.svg?style=flat-square)](https://packagist.org/packages/spatie/laravel-typescript-transformer)
[![GitHub Tests Action Status](https://github.com/spatie/laravel-typescript-transformer/actions/workflows/run-tests.yml/badge.svg)](https://github.com/spatie/laravel-typescript-transformer/actions?query=workflow%3Arun-tests+branch%3Amaster)
[![Styling](https://github.com/spatie/laravel-typescript-transformer/workflows/Check%20&%20fix%20styling/badge.svg)](https://github.com/spatie/laravel-typescript-transformer/actions?query=workflow%3A%22Check+%26+fix+styling%22)
[![Total Downloads](https://img.shields.io/packagist/dt/spatie/laravel-typescript-transformer.svg?style=flat-square)](https://packagist.org/packages/spatie/laravel-typescript-transformer)

This package converts your Laravel app to TypeScript: classes, enums, controllers and routes. It is the Laravel integration of [spatie/typescript-transformer](https://github.com/spatie/typescript-transformer). You can find the full documentation [on our website](https://spatie.be/docs/typescript-transformer/v3/laravel/installation-and-setup).

This class...

```php
#[TypeScript]
class Post
{
    public string $title;

    public PostStatus $status;

    public Author $author;

    /** @var Collection<int, Author> */
    public Collection $coAuthors;

    public CarbonImmutable $publishedAt;
}
```

... will be converted to this TypeScript type:

```ts
export type Post = {
    title: string;
    status: PostStatus;
    author: Author;
    coAuthors: Author[];
    publishedAt: string;
};
```

Laravel collections become arrays and Carbon dates become strings. Enums are converted too:

```php
enum PostStatus: string
{
    case Draft = 'draft';
    case Published = 'published';
}
```

```ts
export type PostStatus = 'draft' | 'published';
```

Laravel's paginators get a full type with `data`, `links` and `meta`, so you never have to write pagination types yourself:

```php
#[TypeScript]
class PostsPage
{
    /** @var LengthAwarePaginator<int, Post> */
    public LengthAwarePaginator $posts;
}
```

```ts
export type PostsPage = {
    posts: LengthAwarePaginator<number, Post>;
};
```

Using [laravel-data](https://github.com/spatie/laravel-data)? Your Data objects are converted without an attribute, and lazy, optional, hidden and mapped properties are handled for you.

## Typed controller actions

Your controllers become TypeScript objects. Each action knows its URL, HTTP method and route parameters.

```php
Route::get('posts', [PostsController::class, 'index'])->name('posts.index');
Route::get('posts/{post}', [PostsController::class, 'show'])->name('posts.show');
Route::post('posts', [PostsController::class, 'store'])->name('posts.store');
Route::match(['put', 'patch'], 'posts/{post}', [PostsController::class, 'update'])->name('posts.update');
```

In TypeScript, you call an action to get its URL and method:

```ts
import { PostsController } from './controllers';

PostsController.show({ post: 1 });
// { url: '/posts/1', method: 'get' }

PostsController.index({ query: { page: 2 } });
// { url: '/posts?page=2', method: 'get' }

PostsController.update.patch({ post: 1 });
// { url: '/posts/1', method: 'patch' }
```

When an action accepts or returns a laravel-data object, you also get its `Request` and `Response` types:

```php
public function store(StorePostData $data): PostData { /* ... */ }
```

```ts
async function createPost(data: PostsController.store.Request) { // StorePostData
    const { url, method } = PostsController.store();

    const response = await fetch(url, { method, body: JSON.stringify(data) });

    return await response.json() as PostsController.store.Response; // PostData
}
```

## Laravel's `route()` helper in TypeScript

The package also generates a `route()` function for your named routes. It works like the one in PHP, and TypeScript autocompletes the route names and their parameters:

```ts
import { route } from './helpers/route';

route('posts.show', { post: 1 });
// https://your-app.test/posts/1

route('posts.shwo', { post: 1 });
// TypeScript error, there is no route named posts.shwo
```

## Configuration

Run `php artisan typescript:install` and the package creates a `TypeScriptTransformerServiceProvider` in your app. You choose the features you want there:

```php
class TypeScriptTransformerServiceProvider extends BaseTypeScriptTransformerServiceProvider
{
    protected function configure(TypeScriptTransformerConfigFactory $config): void
    {
        $config
            ->transformer(AttributedClassTransformer::class)
            ->transformer(EnumTransformer::class)
            ->extension(new LaravelTypeScriptTransformerExtension())
            ->transformDirectories(app_path())
            ->provider(new LaravelControllerTransformedProvider(
                actionNameResolver: new StrippedActionNameResolver(['App\Http\Controllers' => null]),
            ))
            ->provider(new LaravelRouteTransformedProvider())
            ->writer(new ModuleWriter());
    }
}
```

Then generate your TypeScript, or let the package watch your PHP files and routes and regenerate on every change:

```bash
php artisan typescript:transform
php artisan typescript:transform --watch
```

And that's just the beginning! You can filter which routes are exported, format the output with Prettier, write global declaration files and add your own transformers. You can find the full documentation [here](https://spatie.be/docs/typescript-transformer/v3/laravel/installation-and-setup).

## Installation

You can install the package via composer:

```bash
composer require spatie/laravel-typescript-transformer
php artisan typescript:install
```

## Testing

``` bash
composer test
```

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](https://github.com/spatie/.github/blob/main/CONTRIBUTING.md) for details.

## Security

If you've found a bug regarding security please mail [security@spatie.be](mailto:security@spatie.be) instead of using the issue tracker.

## Credits

- [Ruben Van Assche](https://github.com/rubenvanassche)
- [All Contributors](../../contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
