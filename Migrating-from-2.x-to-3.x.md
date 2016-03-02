# Migrating from 2.x to 3.x

  This module is now promise-based but allows for *ES6 generators*, *async/await* (using _[babel](https://babeljs.io)_), *node-style* callbacks and *promises* in your model.

## Middlewares

  The naming of the exposed middlewares has changed to match the OAuth2 _RFC_ more closely. Please refer to the table below:

| oauth2-server 2.x | oauth2-server 3.x                              |
|-------------------|------------------------------------------------|
| authorise         | authenticate                                   |
| authCodeGrant     | authorize                                      |
| grant             | token                                          |
| errorHandler      | **removed** (now handled by external wrappers) |
| lockdown          | **removed** (specific to _Express_ middleware) |

## Server options

  * `grants`: **removed** (now returned by the _getClient_ method).
  * `debug`: **removed** (not the responsibility of this module).
  * `clientIdRegex`: **removed** (the _getClient_ method can return _undefined_ or throw an error).
  * `passthroughErrors`: **removed** (not the responsibility of this module).
  * `continueAfterResponse`: **removed** (not the responsibility of this module).

## Model specification

  * `generateAccessToken()` is **optional** and should return a _String.

  * `generateAuthorizationCode()` is **optional** and should return a _String.

  * `generateRefreshToken()` is **optional** and should return a _String.

  * `getAccessToken(token)` should return an object with:
    * `accessToken` (_String_)
    * `accessTokenExpiresAt` (_Date_)
    * `client` (_Object_)
    * `scope` (optional _String_)
    * `user` (_Object_)

  * `getAuthCode()` was renamed to `getAuthorizationCode(code)` and should return:
    * `client` (_Object_)
    * `expiresAt` (_Date_)
    * `redirectUri` (optional _String_)
    * `user` (_Object_)

  * `getClient(clientId)` should return an object with:
    * `accessTokenLifetime` (optional _Integer_)
    * `redirectUris` (_Array_)
    * `refreshTokenLifetime` (optional _Integer_)
    * `grants` (_Array_)

  * `getRefreshToken(token)` should return an object with:
    * `refreshToken` (_String_)
    * `client` (_Object_)
    * `refreshTokenExpiresAt` (optional _Date_)
    * `scope` (optional _String_)
    * `user` (_Object_)

  * `getUser(username, password)` should return an object:
    * No longer requires that `id` be returned.

  * `getUserFromClient(client)` should return an object:
    * No longer requires that `id` be returned.

  * `grantTypeAllowed()` was **removed**. You can instead:
    * Return _falsy_ in your `getClient()`
    * Throw an error in your `getClient()`

  * `revokeAuthorizationCode(code)` is **required** and should return:
    * `expiresAt` (_Date_)

  * `revokeToken(token)` is **required** and should return:
    * `refreshTokenExpiresAt` (_Date_)

  * `saveAccessToken()` was renamed to `saveToken(token, client, user)` and should return:
    * `accessToken` (_String_)
    * `accessTokenExpiresAt` (_Date_)
    * `client` (_Object_)
    * `refreshToken` (optional _String_)
    * `refreshTokenExpiresAt` (optional _Date_)
    * `user` (_Object_)

  * `saveAuthCode()` was renamed to `saveAuthorizationCode(code, client, user)` and should return:
    * `authorizationCode` (_String_)

  * `validateScope(token, scope)` should return a _Boolean_.

The full model specification is [also available][wiki-model-specification].

<!--- wiki links -->
[wiki-model-specification]: https://github.com/thomseddon/node-oauth2-server/wiki/Model-specification