Hello,
  
I want to ignore some properties from my Object during run time. The properties are decorated with data member attribute (Without data member attribute excludepropertyreferencces is working fine). Can you please provide some insight? Thanks

Question: HOW TO EXCLUDE PROPERTIES AT RUN TIME, IF THEY ARE DECORATED WITH DATAMEMBER ATTRIBUTE?

```csharp
public class Model
{
    [DataMember(Name = "firstname")]	  
    public string FirstName { get; set; }

    [DataMember(Name = "lastname")]
    public string LastName { get; set; }

    [DataMember(Name = "collections")]
    public List<ModelChild> Children { get; set; }
}

var model = new Model
{
    FirstName = "my first name",
    LastName = "my last name",
    Children = new List<ModelChild>
    {
        new ModelChild { ChildFirstName = "ChildFirstName 1", ChildLastName = "ChildLastName 1" },
        new ModelChild { ChildFirstName = "ChildFirstName 2", ChildLastName = "ChildLastName 2" }
    }
};


using (MemoryStream stream = new MemoryStream())
using (var jsConfig = JsConfig.BeginScope()) 
{
    jsConfig.ExcludeTypeInfo = true;
    jsConfig.ExcludePropertyReferences = new [] { "Model.LastName", "ModelChild.ChildLastName" }.ToArray();
    JsonSerializer.SerializeToStream(model, model.GetType(), stream);
    LINQPad.Extensions.Dump(System.Text.Encoding.Default.GetString(stream.ToArray()));
} 
```