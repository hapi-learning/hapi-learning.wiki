# Authentification

The authentification is a token-based authentification. We chose to use [JWT](http://jwt.io/) (JSON Web Tokens). The expiration time of the token is 2 hours by default. This value can be overrided in the .env file by setting the `TOKEN_EXP` environment variable.

## Login

```
POST /login
```

* Payload: 
    + username: your username
    + email: your email (if username is not given)
    + password: your password

## Logout

```
POST /logout
```

* Headers:
    + Authorization: your private token given at login

