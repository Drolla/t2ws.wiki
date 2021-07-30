# T<sup>2</sup>WS - Tiny Tcl Web Server

## Introduction

T<sup>2</sup>WS is a HTTP server that is easily deployable and embeddable in a Tcl
application. To add a T<sup>2</sup>WS web server to a Tcl application, load the T<sup>2</sup>WS
package and start the HTTP server for the desired port (e.g. 8085) :

```
 package require t2ws
 t2ws::Start 8085 -responder ::MyResponder
```

The [t2ws::Start] command accepts as '-responder' argument an application
specific responder command that provides for each HTTP request the adequate
response. The HTTP request data are provided to the responder command in form
of a dictionary, and the T<sup>2</sup>WS web server expects to get back from the
responder command the response also in form of a dictionary.  The following
lines implements a responder command example that allows either executing Tcl
commands or that lets the T<sup>2</sup>WS server returning file contents.

```
 proc MyResponder {Request} {
    regexp {^/(\w*)\s*(.*)$} [dict get $Request URI] {} Command Arguments
    switch -exact -- $Command {
       "eval" {
          if {[catch {set Data [uplevel #0 $Arguments]}]} {
             return [dict create Status "405" Body "405 - Incorrect Tcl command: $Arguments"] }
          return [dict create Body $Data Content-Type "text/plain"]
       }
       "file" {
          return [dict create File $Arguments]
       }
    }
    return [dict create Status "404" Body "404 - Unknown command: $Command"]
 }
```

With this responder command the web server will accept the commands _eval_
and _file_ and return an error for other requests :

```
 http://localhost:8085/eval glob *.tcl
 -> pkgIndex.tcl t2ws.tcl
 http://localhost:8085/file pkgIndex.tcl
 -> if {![package vsatisfies [package provide Tcl] 8.5]} {return} ...
 http://localhost:8085/exec cmd.exe
 -> 404 - Unknown command: exec
```

More information about starting and stopping T<sup>2</sup>WS servers and assigning
responder commands are provided in section [Main API commands]. Details about
the way the responder commands are working are provided in section
[The responder command].

## Main API commands

The following group of commands is usually sufficient to deploy a web server.

***
### Proc: t2ws::Start

Starts a T<sup>2</sup>WS server. This command starts a T<sup>2</sup>WS HTTP web server at
the specified port. It returns the specified port.

Optionally, a responder command can be specified that is either applied
for all HTTP request methods (GET, POST, ...) and all request URIs, or
for a specific request method and URI. Additional responder commands
for other request methods and/or URIs can be specified later with
[t2ws::DefineRoute].

By default, a non-secure network socket is opened to support conventional
HTTP connections. If the -tls option has been defined and if the TLS
package has been previously loaded, a secure network connections is
opened to support secured HTTPS connections. If the TLS package hasn't
been previously loaded an error is generated. See also [Secure connections].

#### Parameters

|Parameters|Description
|--:|---
|\<Port>|HTTP port
|[-responder \<Responder>]|Responder command, optional
|[-method \<Method>]|HTTP request method glob matching pattern. Ignored if option '-responder' isn't defined. Set to "*" if not defined
|[-uri \<URI>]|HTTP request URI glob matching pattern. Ignored if option '-responder' isn't defined. Set to "*" if not defined
|[-tls \<TlsSocketArguments>]|Argument list provided to the tls::socket command to open a secured connection. At a minimum the TLS arguments -certfile and -keyfile have to be defined. Additional TLS arguments can be added.

#### Returns

HTTP/HTTPS port (used as T<sup>2</sup>WS server identifier)

#### Examples

```
 # Non-secure connection
 set MyServ [t2ws::Start $Port -responder ::Responder_GetGeneral -method GET]
```

```
 # Secure connection: Define -certfile and -keyfile. A password handler
 # is declared with the additional argument '-password'
 package require tls
 set MyServS [t2ws::Start $PortS -responder ::Responder_GetGeneral -method GET \
    -tls {-certfile cert.pem -keyfile key.pem -password ::PwService}]
 proc PwService {args} {return "MyPassword123"}
```

#### See also

[t2ws::DefineRoute], [t2ws::Stop]

***
### Proc: t2ws::Stop

Stops one or multiple T<sup>2</sup>WS servers. If no port is provided all running
T<sup>2</sup>WS servers are stopped, otherwise only the one specified by the
provided port.

#### Parameters

|Parameters|Description
|--:|---
|[Ports]|HTTP ports of the T<sup>2</sup>WS server that have to be stopped

#### Returns

\-

#### Examples

```
 t2ws::Stop $MyServ
```

#### See also

[t2ws::Start]

***
### Proc: t2ws::DefineRoute

Defines a responder command. The arguments 'Method' and 'URI' allow
applying the specified responder command for a specific HTTP request
method (GET, POST, ...) and for specific request URIs.

#### Parameters

|Parameters|Description
|--:|---
|\<Port>|HTTP port
|\<Responder>|Responder command
|[-method \<Method>]|HTTP request method glob matching pattern. Ignored if option -responder isn't defined. Set to "*" if not defined
|[-uri \<URI>]|HTTP request URI glob matching pattern. Ignored if option -responder isn't defined. Set to "*" if not defined

#### Returns

\-

#### Examples

```
 t2ws::DefineRoute $MyServ ::Responder_GetApi -method GET -uri /api/*
```

#### See also

[t2ws::Start]

## The responder command

The T<sup>2</sup>WS web server calls each HTTP request a responder command that has to
be provided by the user application. This responder command receives all HTTP
request data in form of a dictionary, and it has to provide back to the
server the HTTP response data again in form of another dictionary.
Alternatively, the responder command can also build the response via a set of
dedicated commands (see [Response manipulation]).

### Responder command setup

[t2ws::Start] and [t2ws::DefineRoute] allow specifying different responder
commands for different HTTP request methods and URIs. The T<sup>2</sup>WS web server
selects the target responder command by trying to match the HTTP request
method and URI with the method and URI patterns that have been defined
together with the responder commands. More complex method and URI patterns
are tried to be matched first and simpler patterns later. The responder
command definition order is therefore irrelevant.
The following line contain some responder command definition examples :

```
 set MyServ [t2ws::Start $Port ::Responder_General -method * -uri *]
 t2ws::DefineRoute $MyServ ::Responder_GetApi -method GET -uri /api/*
 t2ws::DefineRoute $MyServ ::Responder_GetApiPriv -method GET -uri /api/privat/*
 t2ws::DefineRoute $MyServ ::Responder_GetFile -method GET -uri /file/*
```

### Request data dictionary

The responder command receives all HTTP request data in form of a dictionary
that contains the following elements :

||Description
|--:|---
|Method|Request method in upper case (e.g. GET, POST, ...)
|URI|Request URI, including leading '/'
|URITail|Request URI starting after the first place holder location
|Header|Request header data, formed itself as dictionary using as keys the header field names in lower case
|Body|Request body, binary data

### Response data dictionary

The responder command has to return the response data to the server in form
of a dictionary. All elements of this dictionary are optional. The main
elements are :

||Description
|--:|---
|Status|Either a known HTTP status code (e.g. '404'), a known HTTP status message (e.g. 'Not Found') or a custom status string (e.g. '404 File Not Found'). The default status value is '200 OK'. See \<t2ws::DefineStatusCode> and \<t2ws::GetStatusCode> for the HTTP status code and message definitions.
|Body|HTTP response body, binary encoded. The default body data is an empty string.
|Header|Custom HTTP response headers fields, case sensitive (!). The header element is itself a dictionary that can specify multiple header fields.

The following auxiliary elements of the response dictionary are recognized
and processed by the T<sup>2</sup>WS server :

||Description
|--:|---
|Content-Type|For convenience reasons the content type can directly be specified with this element instead of the corresponding header field.
|File|If this element is defined the content of the file is read by the T<sup>2</sup>WS web server and sent as HTTP response body to the client.
|NoCache|If the value of this element is true (e.g. 1) the HTTP client is informed that the data is volatile (by sending the header field: Cache-Control: no-cache, no-store, must-revalidate).

Specific fields are used by the HTTP server to register errors. This error
information is especially used by plugins (see [Plugin/Extension API]), but
also responder commands can make use of them.

||Description
|--:|---
|ErrorStatus|If defined an error has been encountered and this field provides the error status. The 'normal' fields Status and Body are ignored by the T<sup>2</sup>WS server.
|ErrorHeader|Provides optionally HTTP header attributes for the case ErrorStatus is defined.
|ErrorBody|Provides optionally the HTTP body for the case ErrorStatus is defined.

#### Examples of responder commands

The following responder command simply returns the HTTP status 404. It can be
defined to respond to invalid requests.

```
 proc Responder_General {Request} {
    return [dict create Status "404"]
 }
```

The next responder command extracts from the request URI a Tcl command. This
one will be executed and the result returned in the respond body.

```
 proc Responder_GetApi {Request} {
    set TclScript [dict get $Request URITail]
    if {[catch {set Result [uplevel #0 $TclScript]}]} {
       return [dict create Status "405" Body "405 - Incorrect Tcl command: $TclScript"] }
    return [dict create Body $Result]
 }
```

The next responder command extracts from the request URI a File name, that
will be returned to the T<sup>2</sup>WS web server. The file server will return to the
client the file content.

```
 proc Responder_GetFile {Request} {
    set File [dict get $Request URITail]
    return [dict create File $File]
 }
```

Rather than creating multiple responder commands for different targets it is
also possible to create a single one that handles all the different requests.

```
 proc Responder_General {Request} {
    regexp {^/(\w*)(?:[/ ](.*))?$} [dict get $Request URI] {} Target ReqLine
    switch -exact -- $Target {
       "" -
       "help" {
          set Data "<h1>THC HTTP Debug Server</h1>\n\
                    help: this help information<br>\n\
                    eval <TclCommand>: Evaluate a Tcl command and returns the result<br>\n\
                    file/show <File>: Get file content<br>\n\
                    download <File>: Get file content (force download in a browser)"
          return [dict create Body $Data Content-Type .html]
       }
       "eval" {
          if {[catch {set Data [uplevel #0 $ReqLine]}]} {
             return [dict create Status "405" Body "405 - Incorrect Tcl command: $ReqLine"] }
          return [dict create Body $Data]
       }
       "file" - "show" {
          return [dict create File $ReqLine Content-Type "text/plain"]
       }
       "download" {
          return [dict create File $ReqLine Content-Type "" Header [dict create Content-Disposition "attachment; filename=\"[file tail $ReqLine]\""]]
       }
       "default" {
          return [dict create Status "404" Body "404 - Unknown command: $ReqLine. Call 'help' for support."]
       }
    }
 }
```

### Responder commands with additional arguments

[t2ws::Start] and [t2ws::DefineRoute] can define additional "static"
parameters for the responder command by packing the command and the parameters
together as a list:

```
 set MyServ [t2ws::Start $Port [list ::Responder "General"] -method * -uri *]
 t2ws::DefineRoute $MyServ [list ::Responder "API"] -method GET -uri /api/*
 t2ws::DefineRoute $MyServ [list ::Responder "File"] -method GET -uri /file/*
```

The responder command will be called with these static parameters as first
arguments, followed by the HTTP request data as last argument:

```
 proc MyResponder {StaticPar Request} {
 	set ScriptOrFile [dict get $Request URITail]
 	switch -exact $StaticPar {
 		"General"} {
 			...
 		}
 		"API" {
 			...
 		}
 		"File" {
 			...
 		}
 	}
 }
```

Or in a more general way, an arbitrary number of static parameters can be
packed together with the responder command:

```
 t2ws::DefineRoute $MyServ [list ::Responder {*}$StaticP] -method GET -uri /file/*

 proc MyResponder {args} {
 	set Request [lindex $args end]
 	set StaticParams [lrange $args 0 end-1]
 	...
 }
```

## Response manipulation

The T<sup>2</sup>WS server initializes for each HTTP request a response dictionary prior
to the call of the responder command. The responder commands can use a set of
commands to manipulate this response dictionary; [t2ws::AddResponse] adds new
fields or replaces already defined ones, [t2ws::UnsetResponse] removes fields,
and [t2ws::SetResponse] re-defines the full response dictionary. Response that
is directly returned by the responder command are added to the current
response dictionary in the same  way [t2ws::AddResponse] adds response fields
to the dictionary.

The examples illustrate three different ways to build the same response :

```
 # Direct response return
 proc t2ws::Responder1 {Request} {
    return [dict create Status 404 Body $::NotFoundHtmlGz8p Content-Type .html \
                        Header [dict create Content-Encoding gzip Server "T<sup>2</sup>WS"]]
 }
```

```
 # Combination of explicit response definition and direct response return
 proc t2ws::Responder1 {Request} {
    t2ws::AddResponse [dict create Content-Type .html Header [dict create Server "T<sup>2</sup>WS"]]
    return [dict create Status 404 Body $::NotFoundHtmlGz8p Header [dict create Content-Encoding gzip]]
 }
```

```
 # Combination of multiple explicit response definitions
 proc t2ws::Responder1 {Request} {
    t2ws::AddResponse [dict create Status 404]
    t2ws::AddResponse [dict create Body $::NotFoundHtmlGz8p]
    t2ws::AddResponse [dict create Content-Type .html]
    t2ws::AddResponse [dict create Header [dict create Content-Encoding gzip]]
    t2ws::AddResponse [dict create Header [dict create Server "T<sup>2</sup>WS"]]
    return
 }
```

The the available response commands are described below :

***
### Proc: t2ws::SetResponse

Initializes and defines the response dictionary. The existing response
is discarded.

#### Parameters

|Parameters|Description
|--:|---
|[Response]|New response data dictionary. If not provided the response directory is just initialized.

#### Returns

\-

#### Examples

```
 t2ws::SetResponse [dict create Status "405" Body "405 - Incorrect Tcl command: $TclScript"]
```

#### See also

[t2ws::AddResponse], [t2ws::UnsetResponse]

***
### Proc: t2ws::AddResponse

Adds response fields to the response dictionary. Already defined
dictionary fields are replaced by the new fields.

#### Parameters

|Parameters|Description
|--:|---
|\<Response>|Dictionary with additional response data

#### Returns

\-

#### Examples

```
 t2ws::AddResponse [dict create Header [dict create Set-Cookie "$Cookie; expires=[t2ws::FormatTime $Expires];"]]
```

#### See also

[t2ws::SetResponse], [t2ws::UnsetResponse]

***
### Proc: t2ws::UnsetResponse

Remove response information from the response dictionary.

#### Parameters

|Parameters|Description
|--:|---
|\<KeyList>|List of keys to remove from the existing response

#### Returns

\-

#### Examples

```
 t2ws::UnsetResponse {Status {Header Set-Cookie}}
```

#### See also

[t2ws::SetResponse], [t2ws::AddResponse]

## Configuration and customization

The following group of commands allows configuring and customizing T<sup>2</sup>WS to
application specific needs.

***
### Proc: t2ws::Configure

Set and get T<sup>2</sup>WS configuration options. This command can be called in
3 different ways :

||Description
|--:|---
|t2ws::Configure|Returns the currently defined T<sup>2</sup>WS configuration
|t2ws::Configure \<Option>|Returns the value of the provided option
|t2ws::Configure \<Option/Value pairs>|Define options with new values

The following options are supported :

||Description
|--:|---
|-protocol|Forced response protocol. Has to be 'HTTP/1.0' or 'HTTP/1.1'
|-default_Content-Type|Default content type if it is not explicitly specified by the responder command or if it cannot be derived from the file extension
|-zip_threshold|Zip compression threshold. If the size of the body is larger than this defined threshold a zip compression is performed if zip capabilities are available. If set to 0 no compression is performed. If set to 1 compression is always performed. Default is 100.
|-log_level|Log level, 0: no log, 1 (default): T<sup>2</sup>WS server start/stop logged, 2: transaction starts are logged, 3: full HTTP transfer is logged.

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
 t2ws::Configure
 -> -protocol {} -default_Content-Type text/plain -log_level 1
 t2ws::Configure -default_Content-Type
 -> text/plain
 t2ws::Configure -default_Content-Type text/html
```

***
### Proc: t2ws::DefineMimeType

Define a Mime type. This command defines a Mime type for a given file
type. For convenience reasons a full qualified file name can be provided;
the file type/extension is in this case extracted. If the Mime type is
already defined for a file type it will be replaced by the new one.

T<sup>2</sup>WS predefines the Mime types for the following file extensions :
.txt .htm .html .css .gif .jpg .png .xbm .js .json .xml

#### Parameters

|Parameters|Description
|--:|---
|\<File>|File extension or full qualified file name
|\<MimeType>|Mime type

#### Returns

\-

#### Examples

```
 t2ws::DefineMimeType .html text/html
 t2ws::DefineMimeType c:/readme.txt text/plain
```

#### See also

[t2ws::GetMimeType]

***
### Proc: t2ws::GetMimeType

Returns Mime type. This command returns the Mime type defined for a
given file. If no Mime type matches with a file the default Mime type
is returned (see [t2ws::Configure]). If no file is provided it returns
the full Mime type definition dictionary.

#### Parameters

|Parameters|Description
|--:|---
|[File]|File extension or full qualified file name

#### Returns

Mime type, or Mime type definition dictionary

#### Examples

```
 t2ws::GetMimeType index.htm
 -> text/html
 t2ws::GetMimeType
 -> {} text/plain .txt text/plain .htm text/html .html text/html ...
```

#### See also

[t2ws::DefineMimeType]

***
### Proc: t2ws::DefineStatusCode

Defines a HTTP status code. This command defines a HTTP status code
together with its assigned message text.

The following HTTP status codes are pre-defined :

* 100 101 103
* 200 201 202 203 204 205 206
* 300 301 302 303 304 306 307 308
* 400 401 402 403 404 405 406 407 408 409 410 411 412 413 414 415 416 417
* 500 501 502 503 504 505 511

#### Parameters

|Parameters|Description
|--:|---
|\<Code>|HTTP status code
|\<Message>|HTTP status message

#### Returns

\-

#### Examples

```
 t2ws::DefineStatusCode 200 "OK"
 t2ws::DefineStatusCode 404 "Not Found"
```

#### See also

[t2ws::GetStatusCode]

***
### Proc: t2ws::GetStatusCode

Provides HTTP status code and message. This command provides for a
given HTTP code or message the concatenated code and message. If the
provided HTTP code or message is not defined an error is raised. If no
argument is provided it returns a dictionary of all defined HTTP codes.

#### Parameters

|Parameters|Description
|--:|---
|[CodeOrMessage]|HTTP code or message

#### Returns

Status code, or status code dictionary

#### Examples

```
 t2ws::GetStatusCode 404
 -> 404 Not Found
 t2ws::GetStatusCode "Not Found"
 -> 404 Not Found
 t2ws::GetStatusCode
 -> 100 {100 Continue} 101 {101 Switching Protocols} 103 {103 Checkpoint} ...
```

#### See also

[t2ws::DefineStatusCode]

***
### Proc: t2ws::WriteLog

This command is called each time a text has to be logged. The level of
details that is logged can be configured via [t2ws::Configure]. The
default implementation of this command just writes the text to stdout :

```
 proc t2ws::WriteLog {Message Tag} {
    puts $Message
 }
```

The implementation of this command can be changed to adapt it to the
need of a specific application.

#### Parameters

|Parameters|Description
|--:|---
|\<Message>|Message/text to log
|\<Tag>|Message tag, used tags: 'info', 'input', 'output'

#### Returns

\-

#### See also

[t2ws::Configure]

## Miscellaneous commands

The following set of commands can be used by the responder commands and
plugins.

***
### Proc: t2ws::FormatTime

Formats a date/time value in the HTTP standard format (RFC 822).

#### Parameters

|Parameters|Description
|--:|---
|\<TimeValue>|Time represented as an integer number of seconds (since Jan 01, 1970). This is the standard time representation used by Tcl.

#### Returns

HTTP time/date formated string

#### Examples

```
 set Date [t2ws::FormatTime [clock seconds]]
 t2ws::AddResponse [dict create Header [dict create Server "T<sup>2</sup>WS" Date $Date]]
```

## Using plugins

The T<sup>2</sup>WS HTTP server functionality can be extended via plugins that are usually
provided in form of packages. An application has to load a plugin first (via
'package require') and has to enable it then (via [t2ws::EnablePlugin]). Plugins
have to be enabled individually for each port opened by T<sup>2</sup>WS servers.

```
 package require t2ws
 t2ws::Start $Port -responder ::My_Responder
 package require t2ws::bauth
 t2ws::EnablePlugin $Port t2ws::bauth
```

The commands [t2ws::EnablePlugin] and [t2ws::DisablePlugin] together with
their options '-method' and '-uri' allow enabling and disabling plugins for
specific URI sub-paths and for specific HTTP request methods. If a HTTP
request URI matches multiple plugin enable and disable definitions, the more
specific (=longer) definition will be applied. The order of the definitions
is not relevant. In the  following example a plugin is disabled if the URI
sub-path is '/log/*' but not /log/privat/*. In all other cases the plugin is
enabled.

```
 t2ws::EnablePlugin $Port t2ws::bauth
 t2ws::DisablePlugin $Port t2ws::bauth -method GET -uri /log/*
 t2ws::EnablePlugin $Port t2ws::bauth -method GET -uri /log/privat/*
```

***
### Proc: t2ws::EnablePlugin

Enables a plugin. Enables a plugin for a specific port, and if
specified for a specific request method, and URI.

#### Parameters

|Parameters|Description
|--:|---
|\<Port>|HTTP port
|\<Plugin>|Plugin name
|[-method \<Method>]|HTTP request method glob matching pattern. Default: "*"
|[-uri \<URI>]|HTTP request URI glob matching pattern. Default: "*"

#### Returns

\-

#### Examples

```
 t2ws::EnablePlugin $Port t2ws::bauth
 t2ws::EnablePlugin $Port t2ws::bauth -method GET -uri /privat/*
```

#### See also

[t2ws::DisablePlugin]

***
### Proc: t2ws::DisablePlugin

Disables a plugin. Disables a plugin for a specific port, and if
specified for a specific request method, and URI.

#### Parameters

|Parameters|Description
|--:|---
|\<Port>|HTTP port
|\<Plugin>|Plugin name
|[-method \<Method>]|HTTP request method glob matching pattern. Default: "*"
|[-uri \<URI>]|HTTP request URI glob matching pattern. Default: "*"

#### Returns

\-

#### Examples

```
 t2ws::DisablePlugin $Port t2ws::bauth -method GET -uri /public/*
```

#### See also

[t2ws::EnablePlugin]

## Plugin API - Writing plugins

A plugin provides procedures to process the HTTP request and response
dictionaries before and/or after they are handled by the responder command.
These procedures, called pre- and post-processing commands or simply plugin
commands, are registered by the plugins with [t2ws::DefinePlugin]. A plugin
can register a single command or multiple commands. It is usually provided
in form of a package, but this is not a strict condition; the plugin
commands and their registration can also be performed in a Tcl source file
that is part of an application.

The plugin commands access the HTTP request and response dictionaries by
referring them from the calling procedure via 'upvar'. Optionally a plugin
command can also modify or complete the current response via the commands
[t2ws::AddResponse] and [t2ws::UnsetResponse].

It may be necessary to adapt the plugin command behavior in case the HTTP
server encountered an error. Such errors are indicated by a defined
ErrorStatus field of the response dictionary. Possible reasons for errors
are files that are not existing, connection problems, or an error raised by
an responder command.

The following example registers a post-processing plugin command that adds
the header fields 'Server' and 'Date' to the existing response (using
[t2ws::AddResponse]). If no error happened also the 'ETag' attribute is added
in form of a MD5 checksum of the Body (by directly writing the referred
response dictionary variable).

```
 package require md5

 proc Plugin_DateServerMd5 {} {
    # Refer the response dictionary variable
    upvar Response Response

    # Add always the date attribute to the header
    set Date [t2ws::FormatTime [clock seconds]]
    t2ws::AddResponse [dict create Header [dict create Server "T<sup>2</sup>WS" Date $Date]]

    # If there was previously an error (by the responder command) do not more
    if {[dict exists $Response ErrorStatus]} return

    # Add the ETag attribute to the header (kind of checksum of the body)
    set ETag [md5::md5 -hex [dict get $Response Body]]
    dict set Response Header ETag "\"$ETag\""
 }

 t2ws::DefinePlugin date_server Post Plugin_DateServerMd5
```

***
### Proc: t2ws::DefinePlugin

Registers a plugin command either as a pre- or post-processing command.
Multiple plugin commands can be registered.

#### Parameters

|Parameters|Description
|--:|---
|\<Plugin>|Plugin name
|\<PreOrPost>|Needs to be either 'Pre' or 'Post'. Defines if the plugin command is a pre-processing or a post-processing command.
|\<Command>|Plugin command

#### Returns

\-

#### Examples

```
 t2ws::DefinePlugin my_plugin Pre ::MyT2wsPlugin
```

## Secure connections

If the TLS package is loaded secure network sockets can be opened by providing
to the [t2ws::Start] command the -tls option that defines a certification
file and a key file.

Key and certification files can be generated with OpenSSL. The following
lines contain a simple example of a key and certification file generation.
The second line that generates the certificate will ask to enter additional
parameters via the command line interface :

```
 # Private RSA key pair generation:
 openssl genrsa -out key.pem 1024

 # Certificate generation
 openssl req -new -x509 -key key.pem -out cert.pem -days 365
```

An extensive documentation about key and certification generation can be
found online on the OpenSSL website [https://www.openssl.org/] and on many
other websites.

Secured websites are not accessible via the traditional HTTP protocol, but
via the HTTPS protocol, which has to be indicated in the URL provided to
the web browsers (e.g. https://localhost:8085).

Note that most web browser will indicate a security problem if the used
certificate is either not signed at all, or signed by its own and not by
an official certificate authority. The browsers will ask in these situations
to acknowledge a security exception.

[Main API commands]: #main-api-commands
[Plugin/Extension API]: #plugin/extension-api
[Response manipulation]: #response-manipulation
[Secure connections]: #secure-connections
[The responder command]: #the-responder-command
[https://www.openssl.org/]: https://www.openssl.org/
[t2ws::AddResponse]: #proc-t2wsaddresponse
[t2ws::Configure]: #proc-t2wsconfigure
[t2ws::DefineMimeType]: #proc-t2wsdefinemimetype
[t2ws::DefinePlugin]: #proc-t2wsdefineplugin
[t2ws::DefineRoute]: #proc-t2wsdefineroute
[t2ws::DefineStatusCode]: #proc-t2wsdefinestatuscode
[t2ws::DisablePlugin]: #proc-t2wsdisableplugin
[t2ws::EnablePlugin]: #proc-t2wsenableplugin
[t2ws::GetMimeType]: #proc-t2wsgetmimetype
[t2ws::GetStatusCode]: #proc-t2wsgetstatuscode
[t2ws::SetResponse]: #proc-t2wssetresponse
[t2ws::Start]: #proc-t2wsstart
[t2ws::Stop]: #proc-t2wsstop
[t2ws::UnsetResponse]: #proc-t2wsunsetresponse
