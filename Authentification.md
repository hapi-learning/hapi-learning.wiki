# Authentification

The authentification is a token-based authentification. We chose to use [JWT](http://jwt.io/) (JSON Web Tokens). The expiration time of the token is 2 hours by default. This value can be overrided in the .env file by setting the `TOKEN_EXP` environment variable.

