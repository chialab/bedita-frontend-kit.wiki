A website deployment can be configured to serve draft contents and editor utilities behind authentication. It is the case of *staging* websites.

FrontedKit provides components, controllers, helpers and utilities to correctly setup and configure a staging site.

## Controllers

Protected pages must load the `StagingComponent` in their initialization method. You can also load the component in the general `AppController` in order to inherit the feature in all application controllers:

**src/Controller/AppController.php**
```php
/**
 * @inheritDoc
 */
public function initialize(): void
{
    parent::initialize();

    $this->loadComponent('Chialab/FrontendKit.Staging');
}
```

Protected actions will now redirect to the `/login` route to require authentication.  
You can now setup a custom auth flow or use the existing one:

**config/routes.php**
```php
function (RouteBuilder $routes) {
    $routes->connect(
        '/login',
        ['controller' => 'Auth', 'action' => 'login'],
        ['_name' => 'auth:login']
    );
    $routes->connect(
        '/logout',
        ['controller' => 'Auth', 'action' => 'logout'],
        ['_name' => 'auth:logout']
    );
}
```

**src/Controller/AuthController.php**
```php
<?php
declare(strict_types=1);

/**
 * BEdita, API-first content management framework
 * Copyright 2020 ChannelWeb Srl, Chialab Srl
 *
 * This file is part of BEdita: you can redistribute it and/or modify
 * it under the terms of the GNU Lesser General Public License as published
 * by the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * See LICENSE.LGPL or <http://gnu.org/licenses/lgpl-3.0.html> for more details.
 */
namespace Accademia\Controller;

use Chialab\FrontendKit\Traits\AuthTrait;

/**
 * Auth controller for staging protection.
 */
class AuthController extends AppController
{
    use AuthTrait;
}
```

## Templates

Make sure to create a login template for staging authentication:

**src/Template/Auth/login.twig**
```twig
<section class="login-form">
    {{ Form.create(null)|raw }}
        {{ Form.input('username')|raw }}
        {{ Form.input('password', { type: 'password' })|raw }}
        <button type="submit">{{ __('Login') }}</button>
    {{ Form.end()|raw }}
</section>
```

Then, you can combine the `Manager` and `Identity` helpers to show up editing tools:

```twig
{% if Manager.isEnabled() and Identity.isLoggedIn() %}
    {{ _view.element('staging-bar') }}
{% endif %}
```

## Configuration

Staging features can be enabled using the `StagingSite` configuration.

**config/app_local.example.php**
```php
return [
    /*
     * Enable or disable staging site.
     */
    'StagingSite' => filter_var(env('STAGING', true), FILTER_VALIDATE_BOOLEAN),
];
```