# Welcome to the ServiceStack v3 wiki!
## Where can I ask questions?

- **[StackOverflow](http://stackoverflow.com/search?q=[servicestack-bsd])** - Use `[servicestack-bsd]` tag for questions on StackOverflow. [Ask a question](http://stackoverflow.com/questions/ask?tags=servicestack-bsd)
- **[ServiceStack G+ Community](https://plus.google.com/communities/112445368900682590445)** - Get in touch with the ServiceStack Community
- **[JabbR ServiceStack chat room](http://jabbr.net/#/rooms/servicestack)** 

####Note:
- Do not ask questions via twitter
- No direct or commercial support is available for ServiceStack V3

## Resources
- [Release Notes](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Release-Notes)
- [[Architecture Overview]]
- [Official ServiceStack website](http://www.servicestack.net/)
- [Trello board](https://trello.com/board/servicestack-features-bugs/4e9fbbc91065f8e9c805641c) (View current project status | To-do/Doing)
- **The [Definitive list of Example Projects, Use-Cases, Demos, Starter Templates](http://stackoverflow.com/a/15869816)**

***

- **[ServiceStack's packages available on NuGet](https://github.com/ServiceStackV3/ServiceStackV3/wiki/NuGet)**
- or, [the latest published ServiceStack dll's](https://github.com/ServiceStack/ServiceStack#download-published-nuget-binaries-without-nuget)

***
- **[[Contributors]]** Special thanks to all of ServiceStack's Contributors
- **[[Community-Resources]]** (Blog Posts, Gists, StackOverflow, Pod casts...)
- **[How to contribute](https://github.com/ServiceStackV3/ServiceStackV3/wiki/How-to-contribute)** (say thanks to ServiceStack!)

# Documentation
_This is the documentation about the core web service framework. The documentation for the Redis client, ORMLite etc can be found [here](http://www.servicestack.net/docs/)._

> [[Prerequisites]] - Before you start reading, you should know the basics about HTTP (HTTP methods/verbs, status codes etc) and REST/SOAP

  - [Why ServiceStack?](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Why-Servicestack)
  - [[What is a message based web service?]]
  - [[Advantages of message based web services]]
  - [Why remote services should use separate Data Transfer Objects](http://stackoverflow.com/a/15369736/85785)

1. Getting Started
    1. [[Create your first webservice]]
    2. [[Your first webservice explained]]
    3. [ServiceStack's new API Design](https://github.com/ServiceStackV3/ServiceStackV3/wiki/New-API)
    4. [Designing a REST-ful service with ServiceStack](http://stackoverflow.com/a/15235822/85785)
    5. [How to design a Message-Based API](http://stackoverflow.com/a/15941229/85785)
    6. [Example Projects Overview](http://stackoverflow.com/a/15869816/85785)    
2. Reference
    1. [[Order of Operations]]
    2. [[The IoC container]]
    3. [Metadata page](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Metadata-page)
    4. [Rest, SOAP & default endpoints](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Endpoints)
    5. [[SOAP support]]
    6. [[Routing]]
    7. [[Service return types]]
    8. [[Customize HTTP Responses]]
    9. [[Plugins]]
    10. [Validation](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Validation)
    11. [[Error Handling]]
    12. [[Security]]
3. Clients
    1. [Overview](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Clients-overview)
    2. [[C# client]]
    3. [Silverlight client](https://github.com/ServiceStackV3/ServiceStackV3/wiki/SilverlightServiceClient)
    4. [[JavaScript client]]
    5. [[Dart Client]]
    6. [MQ Clients](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Messaging-and-redis)
4. Formats
    1. [Overview](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Formats)
    2. [[JSON/JSV and XML]]
    3. [ServiceStack's new HTML5 Report Format](https://github.com/ServiceStackV3/ServiceStackV3/wiki/HTML5ReportFormat)
    4. [ServiceStack's new CSV Format](https://github.com/ServiceStackV3/ServiceStackV3/wiki/ServiceStack-CSV-Format)
    5. [[MessagePack Format]]
    6. [[ProtoBuf Format]]
5. View Engines
    4. [Razor & Markdown Razor](http://razor.servicestack.net/)
      - [[View and Template Selection]]
      - [Razor Views vs Content Pages](http://stackoverflow.com/questions/13206038/servicestack-razor-default-page/13206221#13206221)
      - [Self-Hosted Razor Views](http://www.ienablemuch.com/2012/12/self-hosting-servicestack-serving.html) 
      - [Theming Razor Views](http://www.mattjcowan.com/funcoding/2013/06/24/theming-servicestack-razor-views/)
    5. [[Markdown Razor]]
6. Hosts
    1. [[IIS]]
    2. [[Self-hosting]]
    3. [[Mono]]
        - [[Run ServiceStack as a daemon on Linux]]
        - [[Run ServiceStack in Fastcgi hosted on nginx]]
        - [[Linux-Hosting-Options]]
7. Security
    1. [Authentication/authorization](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Authentication-and-authorization)
       - [Open Id 2.0 Support](https://github.com/ServiceStackV3/ServiceStackV3/wiki/OpenId)
    2. [[Sessions]]
    3. [[Restricting Services]]
8. Advanced
    1. [Configuration options](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Configuration-options)
        - [[Run ServiceStack side-by-side with another web framework]]
    2. [[Access HTTP specific features in services]]
    3. [Logging](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Logging)
    4. [[Serialization/deserialization]]
    5. [Request/response filters](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Request-and-response-filters)
    6. [Filter attributes](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Filter-attributes)
    7. [[Concurrency Model]]
    8. [Built-in caching options](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Caching)
    9. [Built-in profiling](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Built-in-profiling)
    10. [[Messaging and Redis]]
    11. [[Form Hijacking Prevention]]
    12. [[Auto-Mapping]]
    13. [[HTTP Utils]]
    14. [[Virtual File System]]
    15. [[Config API]]
    16. [[Physical Project Structure]]
    17. [[Modularizing Services]]
    18. [[MVC Integration]]
9. Plugins
    3. [[Request logger]]
    4. [[Swagger API]]
10. Tests
    1. [[Testing]] 
    2. [HowTo write unit/integration tests](https://github.com/ServiceStackV3/ServiceStackV3/wiki/HowTo-write-unit-integration-tests)
11. Other Languages
    1. [[FSharp]]
    2. [[VB.NET]]
12. Use Cases
    1. [[Single Page Apps]] 
    2. [[Azure]]
    3. [[Logging]] 
    4. [[Bundling and Minification]]
    5. [[NHibernate]] 
13. Performance
    1. [[Real world performance]] 
14. How To
    1. [Sending stream to ServiceStack](http://www.codeproject.com/Articles/501608/SendingplusstreamplustoplusServiceStack)
    2. [Setting UserAgent in ServiceStack JsonServiceClient](http://www.serverside-developer.com/2012/09/setting-useragent-in-servicestack.html)
    3. [ServiceStack adding to allowed file extensions](http://jaspreetchahal.org/servicestack-adding-to-allowed-file-extensions/)
    4. [Default web service page how to](http://jaspreetchahal.org/servicestack-default-web-index-page/)
15. Future
    1. [[Roadmap]]