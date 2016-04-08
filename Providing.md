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