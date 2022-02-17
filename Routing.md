You can use FrontendKit to setup a generic website routing using the `GenericActions` trait.

## Generic routing

**config/routes.php**
```php
function (RouteBuilder $routes) {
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