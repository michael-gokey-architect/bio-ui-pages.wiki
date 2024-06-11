API HTTP and Swagger set up


* **'200':** description: OK
* **'400':** description: Bad request. The user ID must be an integer and larger than 0.
* **'401':** description: Authorization information is missing or invalid.
* **'403':** description: Forbidden.
* **'404':** description: A user with the specified ID was not found.
* **'5XX':** description: Unexpected error.
		  
	  
* _https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200 _
* _https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400_
* _https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401_
* _https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403		  _
* _https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404_
* _https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500_


HTTP methods, **GET**, **POST **for adding new, **PUT **for updating. In limited cases, _DELETE_.
In most cases, I want to see GET (as in **GET/ALL**) and **GET/byID** for almost every endpoint.
I would also like to see https://swagger.io/docs/specification/adding-examples/ examples in the Swagger to show what is needed. 

After we get them connected, we need to add the API Keys
https://swagger.io/docs/specification/authentication/

https://swagger.io/docs/specification/basic-structure/