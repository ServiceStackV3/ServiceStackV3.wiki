## Throwing C# Exceptions

In most cases you won't need to be concerned with ServiceStack's error handling since it provides native support for the normal use-case of throwing C# Exceptions, e.g.:

```csharp 
public object Post(User request) 
{
    if (string.IsNullOrEmpty(request.Name))
        throw new ArgumentNullException("Name");
}
```

By Default C# Exceptions:

  - Inheriting from `ArgumentException` are returned as a HTTP StatusCode of **400 BadRequest**
  - `NotImplementedException` is returned as a **405 MethodNotAllowed** 
  - `UnauthorizedAccessException` is returned as **403 Forbidden**
  - Other normal C# Exceptions are returned as **500 InternalServerError**

All Exceptions get injected into the ResponseStatus property of your Response DTO that is serialized into your ServiceClient's preferred Content-Type making error handling transparent regardless of your preferred format - i.e., the same C# Error handling code can be used for all ServiceClients.

```csharp 
try 
{
    var client = new JsonServiceClient(BaseUri);
    var response = client.Send<UserResponse>(new User());
} 
catch (WebServiceException webEx) 
{
    /*
      webEx.StatusCode  = 400
      webEx.ErrorCode   = ArgumentNullException
      webEx.Message     = Value cannot be null. Parameter name: Name
      webEx.StackTrace  = (your Server Exception StackTrace - if DebugMode is enabled)
      webEx.ResponseDto = (your populated Response DTO)
      webEx.ResponseStatus   = (your populated Response Status DTO)
      webEx.GetFieldErrors() = (individual errors for each field if any)
    */
}
```

### Enabling StackTraces

By default displaying StackTraces in Response DTOs are only enabled in Debug builds, although this behavior is overridable with:

    SetConfig(new EndpointHostConfig { DebugMode = true });

### Error Response Types

The Error Response that gets returned when an Exception is thrown varies on whether a conventionally-named `{RequestDto}Response` DTO exists or not. 

#### If it exists:
The `{RequestDto}Response` is returned, regardless of the service method's response type. If the `{RequestDto}Response` DTO has a **ResponseStatus** property, it is populated otherwise no **ResponseStatus** will be returned.  (If you have decorated the `{ResponseDto}Response` class and properties with `[DataContract]/[DataMember]` attributes, then **ResponseStatus** also needs to be decorated, to get populated).

#### Otherwise, if it doesn't:
A generic `ErrorResponse` gets returned with a populated **ResponseStatus** property.

The [Service Clients](https://github.com/ServiceStack/ServiceStack/wiki/Clients-overview) transparently handles the different Error Response types, and for schema-less formats like JSON/JSV/etc there's no actual visible difference between returning a **ResponseStatus** in a custom or generic `ErrorResponse` - as they both output the same response on the wire.

## Customized Error Messages

If you want even finer grained control of your HTTP errors you can either **throw** or **return** an **HttpError** letting you customize the **Http Headers** and **Status Code** and HTTP Response **body** to get exactly what you want on the wire:

```csharp 
public object Get(User request) {
       throw HttpError.NotFound("User {0} does not exist".Fmt(requst.Name));
}
```

the above is a short-hand for `new HttpError(HttpStatusCode.NotFound, string.Format("User {0} does not exist", request.Name))` which returns a **404** NotFound StatusCode on the wire.

### Fine-grained control over serialization of custom C# Exceptions

In the end all Web Service Exceptions are simply serialized into a [ResponseStatus](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/ServiceInterface.ServiceModel/ResponseStatus.cs) DTO which by default, is serialized by convention. 

In addition to the above options, you can override the serialization of ad-hoc exceptions by implementing the `IResponseStatusConvertible.ToResponseStatus()` method and have it return your own populated ResponseStatus instance instead.

### Customize handling of C# Exceptions

Use `Config.MapExceptionToStatusCode` to change what error codes are returned for different exceptions, e.g.:

    SetConfig(new EndpointHostConfig { 
        MapExceptionToStatusCode = {
            { typeof(CustomInvalidRoleException), 403 },
            { typeof(CustomerNotFoundException), 404 },
        }
    });

Use `Config.CustomHttpHandlers` for specifying custom HttpHandlers to use with specific error status codes, e.g.:

    SetConfig(new EndpointHostConfig {
        CustomHttpHandlers = {
            { HttpStatusCode.NotFound, new RazorHandler("/notfound") },
            { HttpStatusCode.Unauthorized, new RazorHandler("/login") },
        }
    });

Use `Config.GlobalHtmlErrorHttpHandler` for specifying a **fallback HttpHandler** for all error status codes, e.g.:

    SetConfig(new EndpointHostConfig {
        GlobalHtmlErrorHttpHandler = new RazorHandler("/oops"),
    });

## Customized Error handling

ServiceStack and its [[new API]] provides a flexible way to intercept exceptions. If you need a single entry point for all service exceptions, you can add a handler to `AppHostBase.ServiceExceptionHandler` in `Configure`. To handle exceptions occurring outside of services you can set the global `AppHostBase.ExceptionHandler` handler, e.g.:

```csharp
public override void Configure(Container container)
{
    //Handle Exceptions occurring in Services:
    this.ServiceExceptionHandler = (httpReq, request, exception) => {
        //log your exceptions here
        ...
        //call default exception handler or prepare your own custom response
        return DtoUtils.HandleException(this, request, exception);
    };

    //Handle Unhandled Exceptions occurring outside of Services
    //E.g. in Request binding or filters:
    this.ExceptionHandler = (req, res, operationName, ex) => {
         res.Write("Error: {0}: {1}".Fmt(ex.GetType().Name, ex.Message));
         res.EndServiceStackRequest(skipHeaders: true);
    };
}
```

### Fine grain error handling using the New API's ServiceRunner

If you want to provide different error handlers for different actions and services you can just tell ServiceStack to run your services in your own custom [IServiceRunner](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/ServiceHost/IServiceRunner.cs) and implement the **HandleExcepion** event hook in your AppHost:

```csharp
public override IServiceRunner<TRequest> CreateServiceRunner<TRequest>(
    ActionContext actionContext)
{           
    return new MyServiceRunner<TRequest>(this, actionContext); 
}
```

Where **MyServiceRunner** is just a custom class implementing the custom hooks you're interested in, e.g.:

```csharp
public class MyServiceRunner<T> : ServiceRunner<T> 
{
    public MyServiceRunner(IAppHost appHost, ActionContext actionContext) 
        : base(appHost, actionContext) {}

    public override object HandleException(IRequestContext requestContext, 
        T request, Exception ex) {
      // Called whenever an exception is thrown in your Services Action
    }
}
```

## Using Old API - inherit a custom base class

If you have old services you still can handle all exceptions in one single place. Create a base class for  your services and override ```HandleException``` method like shown below. 

```csharp
public class MyServiceBase<TRequest> : RestService<TRequest>
{
   public override object HandleException(TRequest request, Exception exception)
   {
       //log your exceptions here
       ...
       //call default exception handler or prepare your own custom response with 
       return base.HandleException(request, exception);
       // or prepare new customer response with new HttpError(...)
   }
}
```


# Community Resources

  - [ServiceStack Exceptions and Errors](http://www.philliphaydon.com/2012/03/service-stack-exceptions-and-errors/) by [@philliphaydon](https://twitter.com/philliphaydon)