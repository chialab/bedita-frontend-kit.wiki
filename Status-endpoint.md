Continuous Integration and Deployment pipelines or monitoring systems sometimes require a status endpoint to detect the health of the deployment.  
In order to enable the `/.well-known/status` endpoint, you can use the `StatusMiddelware`.

**src/Application.php**
```php
/**
 * Setup the middleware queue your application will use.
 *
 * @param \Cake\Http\MiddlewareQueue $middlewareQueue The middleware queue to setup.
 * @return \Cake\Http\MiddlewareQueue The updated middleware queue.
 */
public function middleware($middlewareQueue)
{
    $middlewareQueue
        // Catch any exceptions in the lower layers,
        // and make an error page/response
        ->add(new ErrorHandlerMiddleware(null, Configure::read('Error')))

        // Handle plugin/theme assets like CakePHP normally does.
        ->add(new AssetMiddleware([
            'cacheTime' => Configure::read('Asset.cacheTime'),
        ]))

        ->add(new StatusMiddleware(['BEdita/Core']))

        // Add routing middleware.
        // If you have a large number of routes connected, turning on routes
        // caching in production could improve performance. For that when
        // creating the middleware instance specify the cache config name by
        // using it's second constructor argument:
        // `new RoutingMiddleware($this, '_cake_routes_')`
        ->add(new RoutingMiddleware($this));

    return $middlewareQueue;
}

```

## Configuration

Disable some `Security` constraints in order to grant access to the status endpoint:

**config/app.php**
```php
return [
    'Security' => [
        'salt' => env('SECURITY_SALT'),
        'blockAnonymousApps' => false,
        'blockAnonymousUsers' => false,
    ],
];
```