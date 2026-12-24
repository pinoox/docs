# Flow (middleware)

[← Back to index](../README.md)

Flow is Pinoox's middleware layer: it runs before the controller action. Use it for bootstrapping, authentication, authorization, and similar cross-cutting concerns.

---

## App-wide Flow — `before()` method

For boot and setup (session, global View data, etc.) use **`before(Request $request)`**:

```php
<?php

namespace App\com_acme_shop\Flow;

use Pinoox\Component\Flow\Flow;
use Pinoox\Component\Http\Request;
use Pinoox\Portal\View;

class BootFlow extends Flow
{
    protected function before(Request $request): void
    {
        View::set('siteName', config('app.name'));
    }
}
```

Path: `apps/com_acme_shop/Flow/BootFlow.php`

---

## Auth Flow — extend `AuthFlow`

For login guards, extend **`Pinoox\Flow\AuthFlow`** and implement **`exit()`**:

```php
<?php

namespace App\com_acme_shop\Flow;

use Pinoox\Component\Http\Request;
use Pinoox\Component\Router\Route;
use Pinoox\Flow\AuthFlow;
use Pinoox\Portal\Auth;

class ShopAuthFlow extends AuthFlow
{
    protected function before(Request $request): void
    {
        Auth::boot();
    }

    protected function exit(Request $request, Route $route)
    {
        return redirect(url('login'));
    }
}
```

When the user is a guest, `AuthFlow` calls `exit()`. For APIs you can return a JSON error:

```php
use Pinoox\Component\Http\Api\ApiResponse;

protected function exit(Request $request, Route $route)
{
    return ApiResponse::error('ACCESS_DENIED', 'Access denied.', status: 401);
}
```

---

## Built-in reusable Flows (`BootstrapFlow` & `ApiAuthFlow`)

Pinoox ships two ready-to-use flows so you do not have to copy the same boilerplate into every app:

| Class | Built-in alias | Purpose |
|-------|----------------|---------|
| `Pinoox\Flow\BootstrapFlow` | `bootstrap` | Resets/boots `Auth` and populates `View::set('bootstrap', PinooxScriptHelper::bootstrap(...))` with the app locale |
| `Pinoox\Flow\ApiAuthFlow` | `api.auth` | Boots `Auth` and returns standard `ApiResponse` JSON errors (`401 ACCESS_DENIED` / `403 FORBIDDEN`) |

Use `BootstrapFlow` directly in `app.php`:

```php
use Pinoox\Flow\BootstrapFlow;

return [
    'flow' => [
        BootstrapFlow::class,
    ],
];
```

To add extra props to `window.__PINOOX__`, extend `BootstrapFlow` and override `bootstrapProps()`:

```php
namespace App\com_acme_shop\Flow;

use Pinoox\Component\Http\Request;
use Pinoox\Flow\BootstrapFlow as CoreBootstrapFlow;

class BootFlow extends CoreBootstrapFlow
{
    protected function bootstrapProps(Request $request): array
    {
        return array_merge(parent::bootstrapProps($request), [
            'direction' => 'rtl',
        ]);
    }
}
```

For protected JSON API routes, attach the built-in `api.auth` alias directly without writing a custom `AuthFlow` subclass:

```php
['method' => 'GET', 'uri' => '/orders', 'action' => [OrderController::class, 'index'], 'flow' => ['api.auth']]
```

---

## Custom Flow with `handle()`

When needed, override **`handle(Request $request, Closure $next)`** directly:

```php
protected function handle(Request $request, \Closure $next)
{
    if (!$this->userCanAccess($request)) {
        return response()->json(['error' => 'Forbidden'], 403);
    }

    return $next($request);
}
```

---

## Register aliases in app.php

```php
<?php

use App\com_acme_shop\Flow\BootFlow;
use App\com_acme_shop\Flow\ShopAuthFlow;

return [
    'package' => 'com_acme_shop',
    // ...
    'flow' => [
        BootFlow::class,   // runs on every route in the app
    ],
    'alias' => [
        'auth' => ShopAuthFlow::class,
    ],
];
```

- **`flow`** — app-wide Flows (always executed)
- **`alias`** — short names for use on routes

---

## Nested aliases (manager pattern)

Flow aliases can be nested for grouping:

```php
// apps/com_pinoox_manager/app.php
'alias' => [
    'manager' => [
        'auth' => ManagerAuthFlow::class,
    ],
],
```

In the API manifest use the key **`manager.auth`**:

```php
// routes/api/private.php
[
    'method' => 'GET',
    'uri' => '/user/get',
    'action' => [UserController::class, 'get'],
    'name' => 'user.get',
    'flow' => ['manager.auth'],
],
```

> **Nested alias merging & auto theme aliases:** Nested alias groups (such as `manager.*` or `theme.*`) are recursively deep-merged when registered across `app.php`, `boot.php`, or Sub-Apps, so adding a new alias under an existing group never overwrites sibling entries. Additionally, any context declared under `theme-contexts` in `app.php` automatically registers its `theme.{context}` alias.

---

## Apply Flow to a route

```php
use function Pinoox\Router\get;

get('dashboard', '@dashboard')
    ->flows(['auth'])
    ->name('dashboard');
```

Multiple Flows:

```php
get('admin', [AdminController::class, 'index'])
    ->flows(['auth', 'admin'])
    ->name('admin');
```

---

## Flow on a route group

```php
use function Pinoox\Router\{get, group};

group(['prefix' => 'account', 'flows' => ['auth']], function () {
    get('profile', [UserController::class, 'profile'])->name('account.profile');
    get('settings', [UserController::class, 'settings'])->name('account.settings');
});
```

---

## Rate limiting (`throttle:…`)

Core alias **`throttle`** accepts a named limiter after a colon (see [Rate Limiter](../advanced/rate-limiter.md)):

```php
post('login', [AuthController::class, 'login'])
    ->flow('throttle:login');

group(['flows' => ['auth', 'throttle:api']], function () {
    // ...
});
```

Define the named limiter with `RateLimiter::define(...)` before requests hit the route.

---

## CORS (`cors:…`)

Core alias **`cors`** accepts a policy name after a colon (see [CORS](../advanced/cors.md)):

```php
group(['flows' => ['cors:api', 'auth']], function () {
    // ...
});
```

Register policies with `Cors::define(...)`. Preflight `OPTIONS` returns **204** without running the controller.

---

## Route Resolver (`resolve`)

Core alias **`resolve`** runs registered parameter bindings before the controller (see [Route Resolver](../advanced/route-resolver.md)):

```php
use Pinoox\Portal\Route;

Route::resolve('user', User::class);

get('users/{user}', [UserController::class, 'show'])
    ->flow(['resolve', 'auth']);
```

---

## Stopping the chain

If a Flow returns an HTTP response (redirect, error JSON, etc.), the controller action does not run.

---

## Guidelines

- Flows belong in the app's `Flow/` folder — not in pincore
- Always register aliases in `app.php`
- App-wide boot: `before()` in the `flow` manifest
- Login guard: `AuthFlow` + `exit()`

---

## Related docs

- [Router](./routers.md)
- [Controllers](./controllers.md)
- [Request](./requests.md)
- [Rate Limiter](../advanced/rate-limiter.md)
- [CORS](../advanced/cors.md)
- [Route Resolver](../advanced/route-resolver.md)
- [Project structure](../start/structure.md)

---

[← Back to index](../README.md)
