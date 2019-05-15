### JWT Token Authentication vs Forms Authentication

* both provides a format to represent user credentials
* both are generated at server side once user has been authenticated
* forms authentication encrypts user credential using server machine key (a server secret) and thus it is not possible to decipher user credential at client side. Jwt token authentication does not encrypt user credential but instead it adds a signature generated from user credential and a server secret and thus client side can view user credential but server can verify if the token has been modified at client side
* forms authentication stores credential as cookie, which makes it part of the client server communication and there is no need to write any application code to send it with each request. JWT token authentication returns user credential as a token string and send back to client once user is authenticated, it does not control how client stores that token, but the client needs to add it in the http header when sending a request to server
* JWT is a web standard, forms authentication ticket is a Microsoft feature

### Resources
* [https://jwt.io/introduction/](https://jwt.io/introduction/)
* [JWT vs cookies for token-based authentication](https://stackoverflow.com/questions/37582444/)
* [JWT authentication for ASP.NET Web API](https://stackoverflow.com/questions/40281050/)
* Jason Wetmore, [ASP.NET Core 2.2 - JWT Authentication Tutorial with Example API](https://jasonwatmore.com/post/2018/08/14/aspnet-core-21-jwt-authentication-tutorial-with-example-api)