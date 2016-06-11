# T<sup>2</sup>WS Template - Template engine for T<sup>2</sup>WS

## Introduction

This plugin extends the T<sup>2</sup>WS server with a template engine that process
template files or raw response data to generate the desired output file
(usually a HTML page). The plugin is loaded by executing the following
command :

```
 package require t2ws_template
```

Once loaded the responder command can add the following response dictionary
element to trigger the T<sup>2</sup>WS server to post-process the response data by
running the template engine.

||Description
|--:|---
|IsTemplate|If the value of this element is true (e.g. 1) the T<sup>2</sup>WS web server will run the template engine to post-process the HTTP response body before sending it to the HTTP client.

Here is an example of a responder command that make usage of this response
element. It basically returns to the T<sup>2</sup>WS web server a file name and the
instruction to run the template engine. Since the T<sup>2</sup>WS server may not know
the specific file endings used by the template files it can be necessary to
specify explicitly the content type (as in the example), or to declare the
Mime type of the template file endings (see [t2ws::DefineMimeType]).

```
 proc Responder_GetFile {Request} {
    set File [dict get $Request URITail]
    return [dict create File $File IsTemplate 1 Content-Type .html]
 }
```

Another way to use the template engine is by calling it directly from the
response command using [t2ws::ProcessTemplate] or [t2ws::ProcessTemplateFile] :

```
 proc Responder_GetFile {Request} {
    set File [dict get $Request URITail]
    return [dict create Body [t2ws::ProcessTemplateFile $File] Content-Type .html]}
 }
```

#### Template file syntax

The template files or the unprocessed raw data have to contain pre-written
markup (e.g. HTML) together with Tcl code that is evaluated and replaced by
the template engine. This Tcl code can inserted in 2 manners into the
template files/raw data :

||Description
|--:|---
|Inline Tcl code|Backslash, command and variable substitution is performed on each line.
|Tcl control line|These lines are marked with the character '%' on the line start. They are usually used to add control constructs like conditions, loops, etc.

The following example uses inline Tcl code (command and variable( as well as
Tcl control lines :

```
 \<!DOCTYPE html>
 \<html>\<body>
   \<h1>Tcl Plattform:\</h1>
   \<table class="t_table">
     \<thead>
       \<tr>\<th>Name\</th>\<th>Data\</th>\</tr>
     \</thead>
     \<tbody>
 %foreach {Name Value} [array get tcl_platform] {
       \<tr>\<td>$Name\</td>\<td>$Value\</td>\</tr>
 %}
     \</tbody>
   \</table>
 \</body>\</html>
```

## Template commands

The following template commands are provided by this plugin.

***
### Proc: t2ws::ProcessTemplate

This command processes a template provided in form of text and returns
the generated data.

#### Parameters

|Parameters|Description
|--:|---
|[Template]|Template data (e.g. HTML)
|[EvalVar]|Temporary variable to use during the template processing

#### Returns

Evaluated template/generated data

#### Examples

```
 proc Responder_GetFile {Request} {
    set f [open $File]
    set TemplateData [read $f]
    close $f
    return [dict create Body [ProcessTemplate $TemplateData]]
 }
```

#### See also

[t2ws::ProcessTemplateFile]

***
### Proc: t2ws::ProcessTemplateFile

This command processes a template provided in form of a file and
returns the generated data.

#### Parameters

|Parameters|Description
|--:|---
|[TemplateFile]|Template file (e.g. HTML)

#### Returns

Evaluated template/generated data

#### Examples

```
 proc Responder_GetFile {Request} {
    set File [dict get $Request URITail]
    switch [file extension $File] {
       .htmt {
          return [dict create Body [t2ws::ProcessTemplateFile $File] Content-Type .html]}
       default {
          return [dict create File $File]}
    }
 }
```

#### See also

[t2ws::ProcessTemplate]

[t2ws::DefineMimeType]: t2ws#proc-t2wsdefinemimetype
[t2ws::ProcessTemplate]: #proc-t2wsprocesstemplate
[t2ws::ProcessTemplateFile]: #proc-t2wsprocesstemplatefile
