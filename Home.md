## Quick start
Azure Functions are great! However, it is pretty difficult to get JWT authentication working on it. I've created this project to make it easier to migrate to serverless aplications (until Microsoft finds a better solution). Feel free to contribute!

# Make the arrangements
`using EasyJWT;`

# Validating a JWT token
Similar behavior as [Authorize] in AspNet Core API, throws a UnauthorizedAccessException in case the token is invalid.
`public async Task<IActionResult> ValidateJWTAndGetClaims(
            [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = null)] 
            HttpRequest req,
            ILogger log)
        {
            try
            {
                var claims = req.ValidateJWT(Environment.GetEnvironmentVariable("TOKEN_SECRET"));

                var userId = claims.GetValue<int>("userId");

                return new OkObjectResult(userId);
            }
            catch (UnauthorizedAccessException ex)
            {
                return new UnauthorizedObjectResult(ex);
            }
        }`

# Getting claims 
It works if the header contains a token, but if it doesn't, no exception is thrown.
![](https://github.com/RenatoTavaresLima/EasyJWT/blob/master/GetClaims.PNG)

# Create JWT token
Easily create a JWT token
![](https://github.com/RenatoTavaresLima/EasyJWT/blob/master/Create.PNG)