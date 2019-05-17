**What I have used here.** 
* https://github.com/DarkaOnLine/L5-Swagger

**Example: with Jwt auth**
Add in any initial controller after class line only once in a project

```php
<?php

class LoginController extends Controller

{

    protected $APIResponse;

/**
 * @OA\Info(title="Laravel", version="0.1")
 */

/**
 * @OA\SecurityScheme(
 *     securityScheme="bearerAuth",
 *         type="http",
 *         scheme="bearer",
 *         bearerFormat="JWT"
 *     ),
 */


    /**
     * @OA\Post(
     *     path="/api/v1/customer/login",
     *     tags={"Customer Auth"},
     *     summary="Customer login",
     *     operationId="login",
     *     @OA\Parameter(
     *         name="country_code",
     *         in="query",
     *         required=false,
     *         @OA\Schema(
     *             type="string"
     *         )
     *     ),
     *     @OA\Parameter(
     *         name="contact_no",
     *         in="query",
     *         required=false,
     *         @OA\Schema(
     *             type="integer"
     *         )
     *     ),
     *      @OA\Parameter(
     *         name="password",
     *         in="query",
     *         required=false,
     *         @OA\Schema(
     *             type="string"
     *         )
     *     ),
     *     @OA\Response(
     *         response=200,
     *         description="Success",
     *         @OA\MediaType(
     *             mediaType="application/json",
     *         )
     *     ),
     *     @OA\Response(
     *         response=400,
     *         description="ValidationError"
     *     ),
     *     @OA\Response(
     *         response=401,
     *         description="Unauthorized"
     *     ),
     * )
     */

    public function login(CustomerLoginRequest $request)

    {

```
**Example: with custom API key auth**


```
/**
     * @OA\SecurityScheme(
     *   securityScheme="ApiKeyAuth",
     *   type="apiKey",
     *   in="header",
     *   name="Authorization",   
     * )
     */

    /**
     * @OA\Post(
     *    security={{"ApiKeyAuth":{}}},
     */
```

[Next >](https://github.com/dharmvijay/laravel-api-response/wiki/Response-transformers-like-resources-and-league-fractal)