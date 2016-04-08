Now that we have the data that we want to save... we have to label it. Add some label to it so that once we have stored it, we can retrieve it easily.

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

What we now have to figure out is, under what kinda of `storageKey` we want to save it. By that I mean by that is that if I was to save the data to disk in the form of a JSON string, I need to name the file something. The name has to be pretty meaningful. Also it has to have some form that is universally accepted. The format of the `storageKey` has to be in such a way that if I create the same data-structure I will generate the same `storageKey`.  It also has to be relative to similar data.

The _Universal Resource Locator_ is a pretty good format to use. Apart from the part that deals with the protocol  being used (http://, file://.. and port) and the filters being applied to the resource (?filter=value), the format is just: _a string, followed by slash and a string (...and a slash and a string, and...) or nothing_

```
<locator> := <string> <part>
<part> := / <string> <part> | [stop]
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
 By doing this, you are kinda forcing the data-structure to have a `['id']` field. If you want the filed for assembly to be `assembly_id` then this doesn't work.

How about adding to the `ExtractionInterface` a function: `public function getId()`. Well, even though 99.99% of the data coming from althingi.is has some sort of identifiers associated with it, there are some that do not. Having to implement a function that does nothing breaks the _Liskov substitution principle_ that states that we shouldn't pile stuff onto a class that it doesn't need.

If you have the `interface` **Bird** you might think you would need a `public function fly()`, `public function swim()`, `public function sing()` and `public function quack()`.

Well, the extended class **Falcon** would need `fly()` but nothing else. A **Duck** would need `fly()`,`swim()` and `quack()` while a **Rubber Duck** would only need `swim()`.

Better to create the `interfaces`: `Flyable`, `Swimmable`, `Singable` and `Quackable`. The **Rubber duck's** singnature would be 
```php
class RubberDuck implements Bird, Swimmable
{
}
```

and the **Duck** would be 
```php
class Duck implements Bird, Swimmable, Flyable, Quackable
{
}
```

So what we need is an `interface` for _Identifiers_.

```php
interface IdentityInterface
{
    public function setIdentity($id);
    public function getIdentity();
}
```

All extractors that can also provide an ID should implement that as well. We can the use it when we create our `storageKey`. Our `Assembly` would then be
```php
class Assembly implements ExtractionInterface, IdentityInterface
{
    private $id;

    public function extract(DOMElement $object)
    { 
        ... 
        $this->setIdentity($object->getAttribute('id'));
    }

    public function setIdentity($id)
    {
        $this->id = $id;
    }

    public function getIdentity()
    {
        return $this->id;
    }
}
```
...and we use it something like this:

```php
$locator = 'loggjafarthing';
$extractor = new Assembly();

$assemblyData = $extractor->extract($domElement);
$assemblyStorageKey = ($extractor instanceof IdentityInterface) 
    ? sprintf('%s/%s', $locator, $extractor->getIdentity())
    : $locator ;
```

It goes without saying that in our real application, we would wrap this `instanceof` logic in somekind of function.

### Recap
We need to generate unique `storageKey` to have something to save our data under. Part of this `storageKey` comes from the XML data.

We want to be able to ask the `Extractor` for it only when he is willing to give it to us.

For that we use _Liskov substitution principle_

* [Liskov substitution principle](https://en.wikipedia.org/wiki/Liskov_substitution_principle)