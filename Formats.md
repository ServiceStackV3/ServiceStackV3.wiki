ServiceStack supports 6 response formats out of the box:

- JSON
- XML
- JSV _(hybrid CSV-style escaping + JSON format that is optimized for both size and speed)_
- HTML 5 _(provides a readable and semantic HTML layout letting you visualize all the data returned by your web service)_
- CSV
- Markdown Razor _(Razor combined with markdown)_

## Rest endpoint

You can define which format should be used by adding `?format={format}` to the end of the URL.

- `?format=json`
- `?format=xml`
- `?format=jsv`
- `?format=csv`
- `?format=html`

> Example: http://www.servicestack.net/ServiceStack.Hello/servicestack/hello/World!?format=json

Alternatively ServiceStack also recognizes which format should be used with the `Accept` [http header](http://en.wikipedia.org/wiki/List_of_HTTP_header_fields):

- `Accept: application/json`
- `Accept: application/xml`

As you can see, this approach only works with `json` and `xml`.

## Default endpoint

`/servicestack/[xml|json|html|jsv|csv]/[syncreply|asynconeway]/[servicename]`

Examples:

- /servicestack/xml/[syncreply|asynconeway]/[servicename] will be XML
- /servicestack/json/[syncreply|asynconeway]/[servicename] will be JSON

## SOAP endpoint

The SOAP endpoint only supports XML of course.

> Tip: If you have forgotten the details about the specific endpoints, you can re-read [this article](https://github.com/ServiceStack/ServiceStack/wiki/Endpoints)