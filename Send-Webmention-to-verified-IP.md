As [mentioned in the README](https://github.com/Zegnat/php-webmention-endpoint-discovery/blob/master/README.md#secure-endpoints) there is a case for only using endpoint hosted on non-local IP addresses. For this you can use `EndpointDiscovery::secureDiscover` to check the DNS records behind a domain name. By itself that check cannot guarantee that the Webmention sender contacts the IP found in the records.

Below is an example function that instructs a curl based HTTP client to connect to the first of the verified IP addresses for the host name. This eliminates second DNS lookups in the sender, so the previous check cannot be overridden with a new DNS response.

This requires requires curl >= 7.49.0 and PHP >= 7.0.7 for the [`CURLOPT_CONNECT_TO`](https://curl.haxx.se/libcurl/c/CURLOPT_CONNECT_TO.html) setting. An alternative with lower requirements (curl >= 7.21.3 and PHP >= 5.5.0) would be [`CURLOPT_RESOLVE`](https://curl.haxx.se/libcurl/c/CURLOPT_RESOLVE.html), but that would require setting it per port.

## Code

```php
function sendWebmention(string $source, string $target): \Psr\Http\Message\ResponseInterface
{
    // Simple curl HTTP client:
    $curlFactory = new \Nyholm\Psr7\Factory\HttplugFactory();
    $httpClient = new \Http\Client\Curl\Client($curlFactory, $curlFactory);
    // Discover a secure endpoint:
    $requestFactory = new \Nyholm\Psr7\Factory\Psr17Factory();
    $discoverer = new \Zegnat\Webmention\EndpointDiscovery($httpClient, $requestFactory);
    $discovered = $discoverer->secureDiscover($target);
    if (null === $discoverer) {
        throw new \Exception('No endpoint found.');
    }
    // Create POST request for the Webmention:
    $streamFactory = new \Nyholm\Psr7\Factory\Psr17Factory();
    $mention = $streamFactory->createStream(http_build_query([
        'source' => $source,
        'target' => $target,
    ]));
    $request = $requestFactory->createRequest('POST', $discovered['url'])
        ->withHeader('Content-Type', 'application/x-www-form-urlencoded')
        ->withBody($mention);
    // More strict curl HTTP client, bound to a discovered IP:
    $httpClient = new \Http\Client\Curl\Client(
        $curlFactory,
        $curlFactory,
        [
            CURLOPT_FOLLOWLOCATION => false,
            CURLOPT_CONNECT_TO => [sprintf('%s::%s:', $discovered['host'], $discovered['ips'][0])],
        ]
    );
    // Send Webmention:
    return $httpClient->sendRequest($request);
}
```

## References

* [How to test a HTTPS URL with a given IP address](https://serverfault.com/questions/443949/how-to-test-a-https-url-with-a-given-ip-address) (on Server Fault)