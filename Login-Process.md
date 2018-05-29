The server is using JSON Web Tokens as authentication procedure - [See here](https://jwt.io/).

## Procedure
- Send email (username) and password to the server (POST Request as JSON of the format: {"email": "example@example.de", "password": "abc123"})
- Receive as response the access token (JWT) in an object of the format: {"accessToken": "xxx.yyy.zzz", "tokenType": "Bearer"}
- Save the access token string and send it with each following request. That way the server knows whether you are autenticated