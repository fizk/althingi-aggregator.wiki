Now that we have the data that we want to save... we have to persist it.

The `ExtractionInterface` returns a _associated array_ which is excellent.  It is just a collection of key/value pairs. Pretty easy to save that. It can be a JSON object:

```json
{
    "Key": "value"
}
```

It can be a row in a DB table

| key   |
|-------|
| value |

It can be what ever.

What we now have to figure out under what kinda of `storageKey` we want to save it. By that I mean by that is that if I was to save the data to disk in the form of a JSON string, I need to name the file something. The name has to be pretty meaningful. Also it has to have some form that is universally accepted. The format of the `storageKey` has to be in such a way that if I create the same data-structure I will generate the same `storageKey`.  It also has to be relative to similar data.

The _Universal Resource Locator_ is a pretty good format to use. Apart from the part that deals with the protocol  being used (http://, file://.. and port) and the filters being applied to the resource (?filter=value), the format is just: _a string, followed by slash and a string (...and a slash and a string, and...) or nothing_

```
<rsc> := <string> | / <string> | [nothing]
<string> ::= [a-z0-9]
```

OK, for each _assembly_ I will use the string `loggjafarthing` to store the data. But wait... as the time of writing this, they are 145. They can't be all called `loggjafarthing`. Clearly the `loggjafarthing` has to be part of it (Like stated before: _It also has to be relative to similar data._). It also has to have some part of it unique for every key/value pair.

Well. The assemblies have a unique identifier, the number itself. The first one being `1` and the current one being `145`.

Where is this number coming from. It is coming from the `\DOMElement` right? So it will end up in the `ExtractionInterface`, right? OK, so we will just ask the `ExtractionInterface` what is your unique ID.

This could be as simple as:
```php
$assemblyData = (new Assembly)->extract($domElement);
echo $assemblyData['id'];
```
