Even tough the data that we want is located at althing.is, we might need to sometimes lode it from other places. This could be because we have a copy on our local drive or if we are doing testing and want to provide alternative datasource.

I feel another _interface_ coming on. Interface that accepts a string, a URL and returns a `\DOMDocument`... that would be sweet

```php
namespace AlthingiAggregator\Lib\Provider;

interface ProviderInterface
{
    /**
     * @param string $url
     * @return \DOMDocument
     */
    public function get($url);
}
```

If I want to fetch the data from the actual althingi.is server, I kinda need HTTP client. ZF2 has a pretty good one `Zend\Http\Client`.

I'm not gonna create an instance of it inside `ProviderInterface` with the `new` operator 'cause I want to be able to inject a _mock_ version of it for testing. For an implementation that uses HTTP to fetch the data I'm gonna need a `ClientAwareInterface` that can inject a _client_ into the implementation.

The actual implementation looks like this.

```php

namespace AlthingiAggregator\Lib\Provider;

use AlthingiAggregator\Lib\ClientAwareInterface;
use Zend\Http\Client;
use Zend\Http\Request;

class ServerProvider implements ProviderInterface, ClientAwareInterface
{
    /** @var  Client */
    private $client;

    /** @var array */
    private $options = [
        'save' => false
    ];

    /**
     * ServerProvider constructor.
     *
     * Options array can have one key; 'save' => true
     * will save the XML document to disk.
     *
     * @param array $options
     */
    public function __construct(array $options = [])
    {
        $this->setOptions($options);
    }

    /**
     * @param string $url
     * @return \DOMDocument
     * @throws \Exception
     */
    public function get($url)
    {
        $request = new Request();
        $request->setMethod('get')->setUri($url);
        $response = $this->client->send($request);

        $status = $response->getStatusCode();
        if ($status === 200) {
            $content = $response->getBody();

            if ($this->options['save']) {
                $this->saveFile($url, $content);
            }

            $dom = @new \DOMDocument();
            if ($dom->loadXML($content)) {
                return $dom;
            }
            throw new \Exception(print_r(error_get_last(), true));
        }

        throw new \Exception($response->getReasonPhrase());
    }

    public function setClient(Client $client)
    {
        $this->client = $client;
        return $this;
    }

    /**
     * Set options.
     *
     * Options array can have one key; 'save' => true
     * will save the XML document to disk.
     *
     * @param $options
     */
    public function setOptions($options)
    {
        $this->options = array_merge($this->options, $options);
    }

    private function saveFile($url, $content)
    {
        $path = str_replace('http://', '', $url);

        $pathArray = explode('/', $path);

        $fileName = array_pop($pathArray);
        $filePath = './'. implode('/', $pathArray);

        @mkdir($filePath, 0777, true);

        file_put_contents($filePath . '/' . $fileName . '.xml', $content);
    }
}
```

The `public function setClient(Client $client)` is coming from `ClientAwareInterface`. As an added bonus, this class, if `$options['save'] = true` it will also store the raw data onto the hard-drive.

And this is how we use it
```php
$client = new Zend\Http\Client();
$provider = (new ServerProvider())->setClient();
$consumer = new FileSystemConsumer();
$extractor = new Assembly();
$locator = 'loggjafathing';
$xPath = '//löggjafarþing/þing';
$url = 'http://www.althingi.is/altext/xml/loggjafarthing/';

$dom = $provider->get($url);
$xPathObject = new \DOMXPath($dom);
$elements = $xPathObject->query($xPath);

foreach($elements as $element) {
    $consumer->save($element, $locator, $extractor);
}
```

and the same thing is just fewer lines of code:
```php
$consumer = new FileSystemConsumer();
$extractor = new Assembly();
$provider = (new ServerProvider())
	->setClient(new Zend\Http\Client());
	
$dom = $provider->get('http://www.althingi.is/altext/xml/loggjafarthing/');
$xPathObject = new \DOMXPath($dom);
$elements = $xPathObject->query('//löggjafarþing/þing';

foreach($elements as $element) {
    $consumer->save($element, 'loggjafathing', $extractor);
}
```