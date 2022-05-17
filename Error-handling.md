### Handling the `RecordNotFound` exception

When the Objects loader cannot find an object, a `RecordNotFoundException` is raised by the Cake datasource. The default behavior for this exception is to render a 500 error. In order to address the exception to 404 page, and other common exceptions in the future, it is recommended apply the `ExceptionWrapperMiddleware` to the application middleware queue:

**src/Application.php**
```php
use Chialab\FrontendKit\Middleware\ExceptionWrapperMiddleware;

public function middleware($middlewareQueue)
{
    return $middlewareQueue
        // Catch any exceptions in the lower layers,
        // and make an error page/response
        ->add(new ErrorHandlerMiddleware(null, Configure::read('Error')))

        // Handle some common exceptions
        ->add(new ExceptionWrapperMiddleware());
}
```