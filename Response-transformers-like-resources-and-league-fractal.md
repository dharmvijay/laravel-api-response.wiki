# Response transformers With resources 

**In the controller method**

`    public function getArea(AreaRequest $request)`

    `{`

            `**$response = AreaDetails::collection($areas);**`

            `if ($areas->count() > 0) {`

                `return $this->APIResponse->respondWithMessageAndPayload(`

                    `$response,`

                    `ResponseHTTP::HTTP_OK`

                `);`

            `}`

            `return $this->APIResponse->respondBadRequest(__('messages.no_records_found'));`

        `} catch (\Exception $ex) {`

            `return $this->APIResponse->handleAndResponseException($ex);`

        `}`

    `}`


**In Resource file**


<?php
namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\Resource;

class AreaDetails extends Resource
{

    /**
     * Transform the resource collection into an array.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return array
     */
    public function toArray($request)
    {
        return [
            $this->mergeWhen($this->CityAreaCode, [
                'id' => $this->CityAreaCode->first()['city_area_code_id'] ?? "",
                'name' => $this->CityAreaCode->first()['name'] ?? "",
                'code' => $this->CityAreaCode->first()['code'] ?? "",
            ]),
        ];
    }
}


# Response transformers With league fractal

**In Controller**
To return a response with JSON data you can do this in a Laravel app.

`$books = fractal($books, new BookTransformer())->toArray();`
`return response()->json($books);`

The respond() method on the Fractal class can make this process a bit more streamlined.

`return fractal($books, new BookTransformer())->respond();`

**In Transformer**
`<?php`

`namespace App\Transformer;`

`use App\Models\CustomerAddress;`

`use League\Fractal\TransformerAbstract;`

`class CustomerAddressesTransformer extends TransformerAbstract`
`{`

    `protected $defaultIncludes = [`
        `'images'`
    `];`

    `public function transform(CustomerAddress $customerAddress)`

    `{`

        `return [`

            `"id" => $customerAddress->id,`

            `"customer_id" => $customerAddress->customer_id,`

            `"custom_name" => $customerAddress->custom_name,`

             `...`

             `"customer" => [`
                `"id" => $customerAddress->customer->id,`
                `"first_name" => $customerAddress->customer->first_name,`
                `"last_name" => $customerAddress->customer->last_name,`
             `] ,`
           
        `];`

    `}`

    `/**`
     `* Add multiple images of the customer address in response.`
     `*`
     `* @param CustomerAddress $customerAddress`
     `*`
     `* @return \League\Fractal\Resource\Collection`
     `*/`
    `public function includeImages(CustomerAddress $customerAddress)`
    `{`

        `$images = $customerAddress->images;`

        `return $this->collection($images, new CustomerAddressImageTransformer);`

    `}`

`}`


For more
https://github.com/spatie/laravel-fractal#send-a-response-with-transformed-data