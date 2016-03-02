# Server options

  The `options` object must contain, at the very least, a `model` that implements the [model specification][wiki-model-specification].

```js
var options = { model: model };
var oauth = require('oauth2-server')(options);
```

| Property                    | Description                              | Type    | Default           |
|-----------------------------|------------------------------------------|---------|-------------------|
| *model*                     | Model object                             | Object  | _required_        |
| *accessTokenLifetime*       | Life of access tokens in seconds         | Integer | 3600 (1 hour)     |
| *addAcceptedScopesHeader*   | Add the `X-Accepted-OAuth-Scopes` header | Boolean | false             |
| *addAuthorizedScopesHeader* | Add the `X-OAuth-Scopes` header          | Boolean | false             |
| *authorizationCodeLifetime* | Life of auth codes in seconds            | Integer | 300 (5 minutes)   |
| *extendedGrantTypes*        | Additional supported grant types         | Object  | undefined         |
| *refreshTokenLifetime*      | Life of refresh tokens in seconds        | Integer | 1209600 (2 weeks) |

<!--- wiki links -->
[wiki-model-specification]: https://github.com/thomseddon/node-oauth2-server/wiki/Model-specification