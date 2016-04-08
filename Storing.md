We now have our data and the key we want to store it under.

Next up is actually persisting the data. As stated before, we can store this data in any number of formats. We might want to save it do disk in variety of formats. We might want to hook some CMS system into this like Drupal, Wordpress... We might want to store it in a RDBS or a KeyValue store like MongoDB. All of these will accept data and a `storageKey` in some way.

It is pretty obvious that we need to hide the actual implementation from the logic that we currently have by defining a common interface and inject the actual code at runtime. 

We could either pass the `array` (the data) and the _Resource Locator_, but if we do that, we don't have access to the `IdentityInterface::getIdentity()` method. Best to pass in the `ExtractionInterface`, the _Resource Locator_ and the `\DOMElement`

I think out interface is pretty simple.

```php
interface ConsumerInterface
{
    /**
     * Save $extract to storage/consumer.
     *
     * @param DOMElement $element
     * @param string $storageKey
     * @param ExtractionInterface $extract
     * @return mixed
     */
    public function save(DOMElement $element, $storageKey, ExtractionInterface $extract);
}
```

...and if we implement this to store the data as JSON file on disk we might have something like this.

```php
class FileSystemConsumer implements ConsumerInterface
{
    public function save(DOMElement $element, $storageKey, ExtractionInterface $extract)
    {
    	$extension = '.json';
    	$data = $extract->extract($element);

    	if ($extract instanceof IdentityInterface) {
    		file_put_content(
    			sprintf('./%s/%s%s', $storageKey, $extract->getIdentity(), $extension),
    			json_encode($data)
    		);
    	} else {
    		file_put_content(
    			sprintf('./%s/%s', $storageKey, $extension),
    			json_encode($data)
    		);
    	}
    }
}
```
We have to make sure that these directories do exist and that you have write access to them, but I'm omitting that for the sake of clarity.

This will go off, fetch all assemblies and save them to disk as JSON files
```php
$consumer = new FileSystemConsumer();
$extractor = new Assembly();
$locator = 'loggjafathing';
$xPath = '//löggjafarþing/þing';
$url = 'http://www.althingi.is/altext/xml/loggjafarthing/';

$dom = \DOMDocument():
$dom->loadXML(file_get_content($url));
$xPathObject = new \DOMXPath($dom);
$elements = $xPathObject->query($xPath);

foreach($elements as $element) {
	$consumer->save($element, $locator, $extractor);
}
```

This repo contains a Storage implementation that uses an external API server to save. What is does is this:

1. If `ExtractionInterface` implements `IdentityInterface` then it does an HTTP **PUSH**
    1. If it gets a 400 error back it tries to do the same request with a HTTP **PATCH**
1. If it does not implement `IdentityInterface` it will issue a HTTP **POST**
    1. If it gets a 400 error back it tries to do the same request with a HTTP **PATCH**