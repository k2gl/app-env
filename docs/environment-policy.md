# Selecting application behavior by environment

Inject the environment name from application configuration. In Symfony, use
`%kernel.environment%` so every consumer sees the same value.

Use an explicit set of development environments for diagnostics that should never
be exposed in production or in an unrecognized environment.

```php
use K2gl\Component\AppEnv\Services\AppEnv;

$appEnv = new AppEnv($configuredEnvironment);

if ($appEnv->in(['dev', 'test'])) {
    // Enable local diagnostic output.
}
```

Environment names are compared exactly, so `dev` and `DEV` are different values.
When using backed enums, use string-backed cases with the same values as your
application configuration. Prefer an allowlist for sensitive behavior: an unknown
environment will then leave that behavior disabled.

Test conditional services with `new AppEnv('test')` or `new AppEnv('prod')` so the
tests exercise both policies independently of the actual process environment.
