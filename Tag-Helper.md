Tag helper applies to html-style tags, but not limited to the normal html tag names. It can modify the tag element it applies to.

Often a tag helper class has one or several HtmlTargetElement decorators, which specify what tags this helper applies to.
```csharp
    [HtmlTargetElement("a", Attributes = "asp-action")]
    public class AnchorTagHelper : TagHelper
    {
```
Tag attribute values map to tag helper property automatically based on certain convention rule (kebab style to Pascal style, e.g. `asp-append-version <=> AspAppendVersion`), or can be set explicitly using the HtmlAttributeName decorator. 
```csharp
    [HtmlAttributeName("asp-append-version")]
    public bool AppendVersion { get; set; }
```
We can map to not only string properties, but also properties of any type. If we have a variable of certain type, we can pass it’s name as attribute name to the tag, then the mapped tag helper class property would be set to that variable.

If an attribute maps to a property, it is removed from the output.Attributes automatically and does not appear in the output html. If no mapped, it stays in the output.