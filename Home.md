## Quick start
Azure Functions are great! However, it is pretty difficult to get JWT authentication working on it. I've created this project to make it easier to migrate to serverless aplications (until Microsoft finds a better solution). Feel free to contribute!

# Make the arrangements
`using EasyJWT;`

# Validating a JWT token
Similar behavior as [Authorize] in AspNet Core API, throws a UnauthorizedAccessException in case the token is invalid.

`var claims = req.ValidateJWT(Environment.GetEnvironmentVariable("TOKEN_SECRET"));`
# Getting claim value
`var userId = claims.GetValue<int>("userId");`
# Example
![](https://github.com/RenatoTavaresLima/EasyJWT/blob/master/Validate.PNG)

# Getting claims 
It works if the header contains a token, but if it doesn't, no exception is thrown.

`var claims = req.GetClaims(Environment.GetEnvironmentVariable("TOKEN_SECRET"));`

# Example
![](https://github.com/RenatoTavaresLima/EasyJWT/blob/master/GetClaims.PNG)

# Create JWT token
Easily create a JWT token

`var generatedToken = JWT.CreateJWTToken(
                    Environment.GetEnvironmentVariable("TOKEN_SECRET"),
                    expirationDate,
                    optionalClaims
                );`

# Example
![](https://github.com/RenatoTavaresLima/EasyJWT/blob/master/Create.PNG)