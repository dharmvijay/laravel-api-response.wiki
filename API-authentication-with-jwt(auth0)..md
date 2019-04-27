
* https://github.com/tymondesigns/jwt-auth
Create a middleware like this To check the user is valid or not

```php

<?php

namespace App\Http\Middleware;

use Closure;
use JWTAuth;
use Illuminate\Support\Facades\Auth;

class CustromerAuthenticateApi
{

    /**
     * Handle an incoming request.
     *
     * @param  \Illuminate\Http\Request $request
     * @param  \Closure $next
     *
     * @return mixed
     */

    public function handle($request, Closure $next)
    {

//If request does not comes from logged in seller
//then he shall be redirected to Seller Login page

        Auth::shouldUse('customer');

        $response = null;

        $apiResponse = new \App\Http\Response\APIResponse();

        try {

            $user = JWTAuth::parseToken()->authenticate();

            if (!empty($user) && $user->status === config('constants.ADMIN_CONST.STATUS_DELETE')) {

                auth()->invalidate(true);

                $response = $apiResponse->respondUnauthorizedWithMessageAndPayload(['auth_token' => 'unauthorized'],
                    "Black listed token added. Please login again");

            } else {
                if (!empty($user)) {

                    $response = $next($request);

                } else {

                    $response = $apiResponse->respondUnauthorizedWithMessageAndPayload(['auth_token' => 'unauthorized'],
                        "Invalid token token added. Please login again");

                }
            }

        } catch (\Tymon\JWTAuth\Exceptions\TokenBlacklistedException $e) {

            $response = $apiResponse->respondUnauthorizedWithMessageAndPayload(['auth_token' => 'unauthorized'],
                "Black listed token added. Please login again");

        } catch (\Tymon\JWTAuth\Exceptions\TokenExpiredException $e) {

            $response = $apiResponse->respondUnauthorizedWithMessageAndPayload(['auth_token' => 'unauthorized'],
                "Unauthorized token added. Please login again");

        } catch (\Tymon\JWTAuth\Exceptions\TokenInvalidException $e) {

            $response = $apiResponse->respondUnauthorizedWithMessageAndPayload(['auth_token' => 'unauthorized'],
                "Invalid token token added. Please login again");

        } catch (\Tymon\JWTAuth\Exceptions\JWTException $e) {

            $response = $apiResponse->respondUnauthorizedWithMessageAndPayload(['auth_token' => 'unauthorized'],
                "Unauthorized token added. Please login again");

        }

        return $response;

    }


}
```

[Next >](https://github.com/dharmvijay/laravel-api-response/wiki/API-response-structure)
