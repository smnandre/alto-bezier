# Contributing

Install dependencies with Composer using PHP 8.3 or later. The current PHPUnit
12 development dependency needs PHP 8.3 or later. Before submitting a change:

```sh
php vendor/bin/php-cs-fixer fix --dry-run --diff --sequential
composer sa
composer test
```

`composer cs` applies formatting; use the explicit dry-run command above for
verification. Add numerical tests with appropriate tolerances for approximate
operations, including degenerate curves and boundary parameters. Keep curve
instances immutable.

Update the [guides](docs/index.md), executable examples, and changelog for public
behavior changes. The first-curve SVG is an original diagram of the exact
control points in Getting started; preserve the correspondence when editing it.
