Since version 4 (v4.0.0) the Web (http) REST API is fully implemented and allows complete interaction with the SDRangel application. Only a few plugins (same as for the server instance) are not supported. 

The documentation is available online when either the `sdrangel` or `sdrangelsrv` programs are fired up. You can control the network interface being listened to and the port with the appropriate options (see `-h` for help). With the default values it will be available at http://127.0.0.1:8091 The API also uses this address with the http://127.0.0.1:8091/sdrangel root URI.

The documentation home page has links to two flavors of documentation:
* A plain HTML (HTML2) based documentation that has some client coding snippets examples for various languages
* A [Swagger UI](https://swagger.io/tools/swagger-ui/) instance that can directly interact with the API so that you can try it online with the live application

This API is based on version 2 of the [Open API](https://swagger.io/solutions/getting-started-with-oas/) specification.

The Swagger source code of the API and a few examples of clients written in Python are available in this section of the repository: https://github.com/f4exb/sdrangel/tree/master/swagger/sdrangel
