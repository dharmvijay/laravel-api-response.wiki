# How to create restfull routes?
| **URL** | **HTTP Verb** |  **Action**|
|------------|-------------|------------|
| /photos/         | GET       | index  
| /photos/new         | GET       | new   
| /photos          | POST      | create   
| /photos/:id      | GET       | show       
| /photos/:id/edit | GET       | edit       
| /photos/:id      | PATCH/PUT | update    
| /photos/:id      | DELETE    | destroy  
| /article/:id/photos/:id/edit | GET       | edit       

# What request methods should be used and how..

The routes/api.php file:
1. **Get:** To fetch the list of records or single records.
`Route::get('articles', 'ArticleController@index');`
`Route::get('articles/{id}', 'ArticleController@show');`
2. **Post:** To insert or add some records in db.
`Route::post('articles', 'ArticleController@store');`
3. **Put:** To update records in db.
`Route::put('articles/{id}', 'ArticleController@update');`
4. **Patch:** To update single value of a record in db.
`Route::patch('articles/{id}/name/{name}', 'ArticleController@updateArticleName');`
5. **Delete:** To delete records in db.
`Route::delete('articles/{id}', 'ArticleController@delete');`

[Next >](https://github.com/dharmvijay/laravel-api-response/wiki/API-versioning)