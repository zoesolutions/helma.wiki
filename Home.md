# Documentation

The complete documentation can be found at http://helma.org.
This WIKI page only documents the changes made to Helma since version 1.7.3 (starting with commit [06b00be7ad05776833b9e0ffb5f5721ce741081d](https://github.com/zoesolutions/helma/commit/06b00be7ad05776833b9e0ffb5f5721ce741081d)).

## Server and Application Properties

<table>
<thead>
<tr>
<th>Property</th><th>Scope</th><th>Default Value</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>updateDelay</td><td>server</td><td>0</td><td>The time in milliseconds to wait, before trying to update prototypes. The default value of 0 milliseconds (i.e. not to wait at all) is ideal for development, higher values significantly improve performance at the cost of delayed updates, which might however not be an issue in e.g. production.</td>
</tr>
<tr>
<td><strike>httpOnlySessionCookie</strike></td><td>app</td><td>true</td><td>Replaced by cookies.httpOnly</td>
</tr>
<tr>
<td>cookies.httpOnly</td><td>app</td><td>true</td><td></td>
</tr>
<tr>
<td>cookies.secure</td><td>app</td><td>true</td><td></td>
</tr>
<tr>
<td>imageGenerator</td><td>server</td><td>javax.imageio.ImageIO</td><td></td>
</tr>
<tr>
<td>commonjs.dir</td><td>app</td><td>-</td><td></td>
</tr>
</tbody>
</table>

## Actions

Naming schema has been extended to distinguish AJAX from non-AJAX actions. The new options are:
* _action_ajax
* _action_ajax_get
* _action_ajax_post

## Requirements

Java 1.7 and above is needed in order to compile and run Helma.

## Scripting Engines

An additional scripting engine, Quercus PHP, has been added.
The default version for the Rhino scripting engine is now JS 1.8 (180).

## Connectors

The AJP13 connector has been removed.

## Native Global Functions

The following global Java functions have been removed:

* encode
* encodeXml
* encodeForm
* stripTags

The dfollowing global Java functions have been added:

* createObserver

Replacement functions are available as JS module.

## Event handlers

The following new event handler functions can be defined:

* onBeforeCommit
* onCommit
* onAfterCommit