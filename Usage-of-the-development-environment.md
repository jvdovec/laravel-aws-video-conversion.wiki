## Laravel Sail

1. Start local environment in detached mode
```sh
./vendor/bin/sail up -d
```

Your app will be reachable at http://localhost/

2. Stop local environment
```sh
./vendor/bin/sail stop
```

3. (Optional) Create bash alias for sail
   -> https://laravel.com/docs/9.x/sail#configuring-a-bash-alias

## Running tests

You can use Laravel wrapper (with Sail) like this:

```sh
./vendor/bin/sail test
```

or directly:

```sh
./vendor/bin/phpunit
```

## PHP Coding Standards Fixer

You can run this coding standards fixer by calling bash script alias:

```sh
./phpcsfixer
```

## Larastan (PHPStan analysis)

You can run this coding standards fixer by calling bash script alias:

```sh
./larastan
```

## Ray (debugging tool from Spatie)

If you [set up the development environment correctly](https://github.com/jvdovec/laravel-aws-video-conversion/wiki/Development-environment-initialisation#ray-debugging-tool-from-spatie), you cas use Ray in the project. For usage refer to Ray documentation - https://spatie.be/docs/ray/v1/introduction