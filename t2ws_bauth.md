# T<sup>2</sup>WS BAuth - Basic Authentication support for T<sup>2</sup>WS

## Introduction

This plugin provides basic HTTP authentication to the T<sup>2</sup>WS server. It is
loaded and enabled by executing the following commands :

```
 package require t2ws::bauth
 t2ws::EnablePlugin $Port t2ws::bauth
```

After loading this package the available login credentials have to be defined
by defining the dictionary variable 't2ws::bauth::LoginCredentials' :

```
 set t2ws::bauth::LoginCredentials [dict create \
    <UserName1> <UserPassword1> \
    <UserName2> <UserPassword2> \
    ... \
 ]
```

Once this setup is completed the T<sup>2</sup>WS web server requires a basic
authentication from the HTTP clients. For HTTP requests that use known login
credentials the plugin adds to the request dictionary the element 'User'
that contains the recognized user name and that can be read by the responder
commands.

## Security considerations

The basic HTTP authentication doesn't provide any encryption. Using HTTP
the login credentials can easily be decoded. A secure connection can only
be guaranteed if basic authentication is used in combination with a secure
SHTTP connection (using the SSL/TLS extension).

## Configuration

***
### Proc: t2ws::bauth::Configure

Set and get T<sup>2</sup>WS Basic Authentication plugin configuration options.
This command can be called in 3 different ways :

||Description
|--:|---
|t2ws::bauth::Configure|Returns the currently defined T<sup>2</sup>WS configuration
|t2ws::bauth::Configure \<Option>|Returns the value of the provided option
|t2ws::bauth::Configure \<Option/Value pairs>|Define options with new values

The following options are supported :

||Description
|--:|---
|-realm|HTTP attribute used for the HTTP basic authentication request. This is a simple string that defines the scope of the protection space. Default: 'T<sup>2</sup>WS Web Server'

#### Parameters

|Parameters|Description
|--:|---
|[Option1]|Configuration option 1
|[Value1]|Configuration value 1
|...|Additional option/value pairs can follow

#### Returns

Configuration options (if the command is called in way 1 or 2)

#### Examples

```
 t2ws::bauth::Configure
 -> -realm {T<sup>2</sup>WS Web Server}
 t2ws::bauth::Configure -realm "My home control"
```

## How it works?

This plugin checks each HTTP request for the existence of the authorization
header attribute. Example :

```
 Authorization: Basic <LoginCredentials>
```

If this attribute doesn't exist, or if the login credentials cannot be decoded
and matched with user/password information defined by the variable
't2ws::bauth::LoginCredentials', a 401-unauthorized HTTP response is returned
together with an authentication request ('WWW-Authenticate') :

```
 WWW-Authenticate: Basic realm="t2ws demo"
```

All usual browsers will then open a new window and request that a user name
and password are provided. Once the information is provided the browser will
use the 'Authorization' header attribute until the current session is closed.

