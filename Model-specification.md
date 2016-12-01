This module requires a model object through which some aspects of storage, retrieval and custom validation are abstracted.

Each method implemented by the model object supports *ES6 generators*, *async/await* (using _[babel](https://babeljs.io)_), *node-style* callbacks and *promises*.

```js
var model = {
  // We support generators.
  getAccessToken: function *() {
    yield somethingAsync();

    return 'works!'
  },

  // Or, async/await (using _babel_).
  getAuthorizationCode: async function() {
    await somethingAsync();

    return 'works';
  },

  // Or, calling a node-style callback.
  getClient: function(done) {
    if (/* something went wrong*/) {
      return done(new Error());
    }

    done(null, 'works!');
  },

  // Or, returning a promise.
  getUser: function() {
    return new Promise('works!');
  },
};

var options = { model: model };
var OAuth2Server = new require('node-oauth2-server');
var oauth = new OAuth2Server(options);
```

## Authorization Code grant

  An authorization grant is a credential representing the resource owner's authorization (to access its protected resources) used by the client to obtain an access token.

| Method                      | Description                                                                                | Example                                              |
|-----------------------------|--------------------------------------------------------------------------------------------|------------------------------------------------------|
| *getAccessToken*            | Must return an _object_ with the requested access token                                    | `{ accessToken: '123dsd21eydgeweg2e', user: {[…]} }` |
| *getClient*                 | Must return an _object_ with the requested **clientId** and **clientSecret**               | `{ grants: ['authorization_code'] }`                 |
| *generateAccessToken*       | Must return a _string_ that will be used as the **accessToken**                            | `'123dsd21eydgeweg2e'`                               |
| *generateAuthorizationCode* | Must return a _string_ that will be used as the **authorizationCode**                      | `'n2cyt78bvyf2c8hd72'`                               |
| *generateRefreshToken*      | Must return a _string_ that will be used as the **refreshToken**                           | `'niut738by4uhfn2omc'`                               |
| *revokeAuthorizationCode*   | Must revoke the authorization code and return the revoked _object_                         | `{ expiresAt: '2015-11-16T23:58:59.888Z' }`          |
| *saveAuthorizationCode*     | Must return an _object_ with the request authorization code.                               | `{ authorizationCode: 'n2cyt78bvyf2c8hd72' }`        |
| *validateScope*             | Must validate the scope and return _truthy_ with the request **accessToken** and **scope** | `true`                                               |

## Client Credentials grant

  The client can request an access token using only its client credentials (or other supported means of authentication) when the client is requesting access to the protected resources under its control.

  _NOTE_: The client credentials grant type MUST only be used by confidential clients.

| Method              | Description                                                                                | Example                                              |
|---------------------|--------------------------------------------------------------------------------------------|------------------------------------------------------|
| *getAccessToken*    | Must return an _object_ with the requested access token                                    | `{ accessToken: '123dsd21eydgeweg2e', user: {[…]} }` |
| *getClient*         | Must return an _object_ with the requested **clientId** and **clientSecret**               | `{ grants: ['authorization_code'] }`                 |
| *getUserFromClient* | Must return a user _object_ with the requested **clientId** and **clientSecret**           | `{ id: '12345', […] }`                               |
| *saveToken*         | Must return an _object_ with the request **user**, **client** and **scope**                | `{ accessToken: '123dsd21eydgeweg2e' }`              |
| *validateScope*     | Must validate the scope and return _truthy_ with the request **accessToken** and **scope** | `true`                                               |

## Password grant

  This grant type is suitable for clients capable of obtaining the resource owner's credentials (username and password, typically using an interactive form).

| Method              | Description                                                                                | Example                                              |
|---------------------|--------------------------------------------------------------------------------------------|------------------------------------------------------|
| *getAccessToken*    | Must return an _object_ with the requested access token                                    | `{ accessToken: '123dsd21eydgeweg2e', user: {[…]} }` |
| *getClient*         | Must return an _object_ with the requested **clientId** and **clientSecret**               | `{ grants: ['authorization_code'] }`                 |
| *getUser*           | Must return a user _object_ with the requested **username** and **password**               | `{ id: '12345', […] }`                               |
| *saveToken*         | Must return an _object_ with the request **user**, **client** and **scope**                | `{ accessToken: '123dsd21eydgeweg2e' }`              |
| *validateScope*     | Must validate the scope and return _truthy_ with the request **accessToken** and **scope** | `true`                                               |

## Refresh token grant

  If the authorization server issued a refresh token to the client, the client can request a refresh of their authorization token.

| Method            | Description                                                                                | Example                                               |
|-------------------|--------------------------------------------------------------------------------------------|-------------------------------------------------------|
| *getAccessToken*  | Must return an _object_ with the requested access token                                    | `{ accessToken: '123dsd21eydgeweg2e', user: {[…]} }`  |
| *getClient*       | Must return an _object_ with the requested **clientId** and **clientSecret**               | `{ grants: ['authorization_code'] }`                  |
| *getRefreshToken* | Must return an _object_ with the requested refresh token                                   | `{ refreshToken: 'niut738by4uhfn2omc', user: {[…]} }` |
| *revokeToken*     | Must revoke the accessToken and return the revoked _object_                                | `{ expiresAt: '2015-11-16T23:58:59.888Z' }`           |
| *saveToken*       | Must return an _object_ with the request **user**, **client** and **scope**                | `{ accessToken: '123dsd21eydgeweg2e' }`               |
| *validateScope*   | Must validate the scope and return _truthy_ with the request **accessToken** and **scope** | `true`                                                |

## Custom extension

  The authorization server may also implement custom grant types to authenticate the request.

| Method            | Description                                                       | Example                                 |
|-------------------|-------------------------------------------------------------------|-----------------------------------------|
| *handleGrantType* | Must return an _object_ with the requested *request* and *client* | `{ accessToken: '123dsd21eydgeweg2e' }` |