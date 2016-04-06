## Extraction

Lets say you have an object and you want to extract informations from it... convert it into another data-structure.

We for example have a `User` object and we just want to extract the `name` from it. It would be pretty simple... we just create a function

```php
function getName(User $user)
{
    return [
        'name' => $user->name,
    ];
}
```

Now in another part of the system we need the `name` and the `address`... no worries, we just write another function

```php
function getNameAndAddress(User $user)
{
    return [
        'name' => $user->name,
        'address' => $user->address
    ];
}
```

ahhh... but now we need another where we need the the full name... here we go, one more function

```php
function getFullName(User $user)
{
    return [
        'fullName' => $user->name . ' ' . $user->lastName
    ];   
}
```

Rrrright... we now have three functions that kinda all do the same thing.

Later on in the code we might have a statement like this...

```php
function getUserInfo(User $user, $what)
{
    switch ($what) {
        case 'name':
            return getName($user)
            break:
        case 'name-address':
            return getNameAndAddress($user)
            break:
        case 'full-name':
            return getFullName($user)
            break:
    }
}
```

Pretty clever, and we can reuse this everywhere in our code.

Now we need User info with `age`. No problem, we just add a new `case` to our `switch` statement. Wait... that is not really _Open/Closed_ friendly

>In object-oriented programming, the open/closed principle states "software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification"

That is kinda what we are doing, we are modifying.

We have to have each `case` statement in the `switch` as it's own entity and then we have to be able to inject that into our `getUserInfo` function.

*Entity* is obviously a class, so we need one class like that for every `case` statement. Since we are injecting that class at runtime into the `getUserInfo`, all of these classes have to share the same interface so the `getUserInfo` doesn't care which class it is, just as long as it has a right methods... Rrrright, so entity is not a *class* but an *interface*.

(Smart readers might recognize this as Polymorphism)

```php
interface UserExtractorInterface
{
    /**
     * @return array
     */
    public function extract(User $user);
}
```

And then we implement this interface

```php
class UserNameExtractor implement UserExtractorInterface
{
    /**
     * @return array
     */
    public function extract(User $user)
    {
        return [
            'name' => $user->name,
        ];
    }
}
```

and ...

```php
class UserNameAndAddressExtractor implement UserExtractorInterface
{
    /**
     * @return array
     */
    public function extract(User $user)
    {
        return [
            'name' => $user->name,
            'address' => $user->address
        ];
    }
}
```
...and so on...

And for our function, it becomes:

```php
function getUserInfo(User $user, UserExtractorInterface $extractor)
{
    return $extractor->extract($user);
}
```

#### Recap
The problem with `switch` statements is that often we would like to add to them later. This breaks the _Open/closed principle_ so it is often better to define a common interface and inject it, instead of having a `switch`. This allows for adding new logic later. Having a common interface to the injected functionality is usually called Polymorphism. This pattern is sometimes called _Strategy pattern_ 

* [Polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science))
* [Open/closed principle](https://en.wikipedia.org/wiki/Open/closed_principle)
* [Strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern)

### The Althingi Data Extractor

Ok, here is the thing. The Althingi data is XML, right, and once we have fetched them from their API and run them through the `\DOMDocument` class, we are left with `\DOMElement` objects that we have to extract info from.

What we have to do here is define a `ExtractionInterface` that accepts `\DOMElement` and then implement it for all the different `\DOMElement` we think we need.

This is also pretty good for UnitTesting. We can test only the classes implemented from `ExtractionInterface`. We can throw all kinds of data at it and see how it reacts. 

* What if it is not a valid `\DOMElement`? 
* What if some tags is missing? 
* What id the `nodeValue` is not in the format that we want? 

All of this can be tested in isolation.

```php
class Assembly implements \AlthingiAggregator\Extractor\ExtractionInterface
{
    public function extract(DOMElement $object)
    {
        return [
            'id' => $object->getAttribute('númer'),
            'from' => $object->getElementsByTagName('þingsetning')->item(0)->nodeValue,
            'to' => $object->getElementsByTagName('þinglok')->item(0)->nodeValue,
        ];
    }
}
```
...and then we use it like this:
```php
$dom = \DOMDocument():
$dom->loadXML(file_get_content('http://www.althingi.is/altext/xml/loggjafarthing/'));

$data = (new Assembly())->extract($dom);
print_r($data);
```

We could event wrap this logic into a function

```php
function extractFromUrl($url, ExtractionInterface $extract)
{
    $dom = \DOMDocument():
    $dom->loadXML(file_get_content($url));

    return $extract->extract($dom);
}
```

..and then use it like this:

```php
$assemblyData = extractFromUrl(
    'http://www.althingi.is/altext/xml/loggjafarthing',
    new Assembly()
);

$congressmanData = extractFromUrl(
    'http://www.althingi.is/altext/xml/thingmenn/',
    new Congressman()
);
```

Well this is not the whole story. Let's look at what _http://www.althingi.is/altext/xml/loggjafarthing/_ returns:

```xml
<löggjafarþing>
    <þing númer="1">
        <tímabil>1875</tímabil>
        <þingsetning>01.07.1875</þingsetning>
        <þinglok>26.08.1875</þinglok>
        <yfirlit>
            <þingmálalisti>
                http://www.althingi.is/altext/xml/thingmalalisti/?lthing=1
            </þingmálalisti>
            <þingskjalalisti>
                http://www.althingi.is/altext/xml/thingskjol/?lthing=1
            </þingskjalalisti>
            <atkvæðagreiðslur>
                http://www.althingi.is/altext/xml/atkvaedagreidslur/?lthing=1
            </atkvæðagreiðslur>
            <þingmannalisti>
                http://www.althingi.is/altext/xml/thingmenn/?lthing=1
            </þingmannalisti>
            <ræðulisti>
                http://www.althingi.is/altext/xml/raedulisti/?lthing=1
            </ræðulisti>
            <nefndir>
                http://www.althingi.is/altext/xml/nefndir/?lthing=1
            </nefndir>
            <erindi>http://www.althingi.is/altext/xml/erindi/?lthing=1</erindi>
            <sendendurerinda>
                http://www.althingi.is/altext/xml/erindi/sendandi/?lthing=1
            </sendendurerinda>
        </yfirlit>
    </þing>
    <þing númer="2">
        <tímabil>1877</tímabil>
        <þingsetning>02.07.1877</þingsetning>
        <þinglok>30.08.1877</þinglok>
        <yfirlit>
            <þingmálalisti>
                http://www.althingi.is/altext/xml/thingmalalisti/?lthing=2
            </þingmálalisti>
            <þingskjalalisti>
                http://www.althingi.is/altext/xml/thingskjol/?lthing=2
            </þingskjalalisti>
            <atkvæðagreiðslur>
                http://www.althingi.is/altext/xml/atkvaedagreidslur/?lthing=2
            </atkvæðagreiðslur>
            <þingmannalisti>
                http://www.althingi.is/altext/xml/thingmenn/?lthing=2
            </þingmannalisti>
            <ræðulisti>
                http://www.althingi.is/altext/xml/raedulisti/?lthing=2
            </ræðulisti>
            <nefndir>
                http://www.althingi.is/altext/xml/nefndir/?lthing=2
            </nefndir>
            <erindi>http://www.althingi.is/altext/xml/erindi/?lthing=2</erindi>
            <sendendurerinda>
                http://www.althingi.is/altext/xml/erindi/sendandi/?lthing=2
            </sendendurerinda>
        </yfirlit>
    </þing>
</löggjafarþing>
```

The data that we were expecting is inside of one of these  <þing /> tags but the URL returns a collection of them.

For this we can use xPaths. XPaths are an old way of querying XML objects. The string/path `//löggjafarþing/þing` will give us a `\DOMNodeList` object of all <þing/> elements. It extends `Iterable` so we can use our old friend `foreach` or any of the `array_*` functions on it

```php
$collection = [];
$dom = \DOMDocument():
$dom->loadXML(file_get_content($url));

$xPathObject = new \DOMXPath($dom);
$elements = $xPathObject->query('//löggjafarþing/þing`');

$collection = array_map(function ($element) {
    return (new Assembly())->extract($element);
}, $elements);

print_r($collection);
```

So let's refactor our `extractFromUrl` to expect a xPath string as well.

```php
function extractFromUrl($url, $xPath, ExtractionInterface $extract)
{
    $collection = [];
    $dom = \DOMDocument():
    $dom->loadXML(file_get_content($url));

    $xPathObject = new \DOMXPath($dom);
    $elements = $xPathObject->query($xPath);

    return array_map(function ($element) {
        return (new Assembly())->extract($element);
    }, $elements);
}
```

..and then we use it like this:
```php
$assembliesData = extractFromUrl(
    'http://www.althingi.is/altext/xml/loggjafarthing',
    '//löggjafarþing/þing',
    new Assembly()
);

$congressmenData = extractFromUrl(
    'http://www.althingi.is/altext/xml/thingmenn/',
    '//þingmannalisti/þingmaður',
    new Congressman()
);
```

#### Recap
Extract data from `\DOMElement` in its own class so it can be tested in isolation.

Have that extraction object implement a common interface so it can be injected into a function which is agnostic to the fact what it is extracting. Namely the `ExtractionInterface`.

Keep the logic that fetches the data in it's own function, which gets passed the extraction object. Making for a polymorphic approach to extracting data from the XML API. Namely the `extractFromUrl` function.

Use xPath to easily create `\DOMNodeList` object from incoming XML string.

Pass the `extractFromUrl` function a URL, a xPath and and extraction object. Keeping responsibility separate.

* [The DOMDocument class](http://php.net/manual/en/class.domdocument.php)
* [The DOMXPath class](http://php.net/manual/en/class.domxpath.php)
* [XPaths](https://en.wikipedia.org/wiki/XPath)
* [ExtractionInterface](https://github.com/zendframework/zend-hydrator/blob/master/src/ExtractionInterface.php)
* [PHP array functions](http://php.net/manual/en/ref.array.php)