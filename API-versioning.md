API versioning
**Examples**
* http://example.com/api/v1/customer/addresses
* http://example.com/api/v2/customer/addresses
* http://example.com/api/v3/customer/addresses

* App\Http\Controllers\API\v1\customer\AddressController.php 
* App\Http\Controllers\API\v2\customer\AddressController.php 
* App\Http\Controllers\API\v3\customer\AddressController.php 

# How to Do it?

1. Create folders like `API\v1` everywhere(controller, model, repo, request, resource ...) in your app.
2. Add prefixes and relevant namespace in API map app\Providers\RouteServiceProvider.php and create new file in routes directory 'api_v1.php'

```php
public function map()
    {
        $this->mapApiV1Routes();

        $this->mapApiV2Routes();

        $this->mapApiV4Routes();

        $this->mapCronRoutes();

        $this->mapWebRoutes();


    }

    protected function mapApiV4Routes()
    {

        Route::prefix('api/v4')
            ->middleware('api')
            ->as(!empty(config('global_config.active_version_v4_prefix')) ? 'api.' . config('global_config.active_version_v4_prefix') . "." : 'api.')
            ->namespace(!empty(config('global_config.active_version_v4_prefix')) ? $this->namespace . "\\API" . "\\" . config('global_config.active_version_v4_prefix') : $this->namespace . "\\API")
            ->group(base_path('routes/api_v4.php'));

    }

```
 **OR**
 Add groups with prefixes and relevant namespace.

```php
Route::prefix('v1/customer/')->group(function () {

    Route::group(['namespace' => 'API\v1\customer'], function () {

            Route::post('address', 'UploadBuildingImageController');

    });

});
```

[Next >](https://github.com/dharmvijay/laravel-api-response/wiki/API-authentication-with-jwt(auth0).)