You can use FrontendKit to setup a generic website routing using the `GenericActions` trait.

## Generic routing

**config/routes.php**
```php
function (RouteBuilder $routes) {
    // other route rules ...

    $routes->connect('/**', ['controller' => 'Pages', 'action' => 'fallback'], ['_name' => 'pages:fallback']);
}
```

**src/Controller/PagesController.php**
```php
<?php
declare(strict_types=1);

namespace App\Controller;

use Chialab\FrontendKit\Traits\GenericActionsTrait;

/**
 * Generic website controller.
 *
 * This controller will render views from templates/Pages/
 */
class PagesController extends AppController
{
    use GenericActionsTrait;
}
```

### The `Object` route

You can use the `ObjectRoute` to bind URLs to BEdita objects or filters. It can be used to create a specific route for the object or to redirect the navigation to the proper path, using its position in the publication tree and its canonical path.

The `Object` route ~can~ MUST be used to create generate links in view if a generic route has been defined:

**config/routes.php**
```php
use Chialab\FrontendKit\Routing\Route\ObjectRoute;
```
```php
$routes->connect(
    '/objects/{uname}',
    ['controller' => 'Pages', 'action' => 'object'],
    ['_name' => 'pages:objects', 'pass' => ['uname'], 'routeClass' => ObjectRoute::class]
);
```
**src/Template/Pages/home.twig**
```twig
<a href="{{ Url.build({ _name: 'pages:objects', _entity: object }) }}">
    {{ object.title|raw }}
</a>
```

### Handling the `RecordNotFound` exception

When the Objects loader cannot find an object, a `RecordNotFoundException` is raised by the Cake datasource. The default behavior for this exception is to render a 500 error. In order to address the exception to 404 page, it is recommended to wrap generic actions with `try`/`catch` statement:

**src/Controller/PagesController.php**
```php
use GenericActionsTrait {
    fallback as private _fallback;
}

public function fallback(string $path): Response
{
    try {
        return $this->_fallback($path);
    } catch (RecordNotFoundException $e) {
        throw new NotFoundException(__('Page not found'), null, $e);
    }
}
```