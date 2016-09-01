Create a file like this, name it `crierping`:
```xml
<?xml version="1.0"?>
<methodCall>
  <methodName>weblogUpdates.ping</methodName>
  <params>
    <param>
      <value>99pi</value>
    </param>
    <param>
      <value>http://99percentinvisible.prx.org/feed/podcast/?redirect=no</value>
    </param>
  </params>
</methodCall>
```

Then call curl using this as the post payload:
```sh
curl -X POST -v -s -H "Content-Type: text/xml" -d @crierping http://crier.prx.tech/ping
```

The url can be the feed url, or the url of the site, so `http://99percentinvisible.org` would work as well.