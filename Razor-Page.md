### 3/18/2019 Tag Helper

Tag helper applies to html-style tags, but not limited to the normal html tag names. It can modify the tag element it applies to.

Often a tag helper class has one or several HtmlTargetElement decorators, which specify what tags this helper applies to.

Tag attribute values map to tag helper property automatically based on certain convention rule (kebab style to pascal style), or can be set explicitly using the HtmlAttributeName decorator. We can map to not only string properties, but also properties of any type. If we have a variable of certain type, we can pass it’s name as attribute name to the tag, then the mapped tag helper class property would be set to that variable.

If an attribute maps to a property, it is removed from the output.Attributes automatically and does not appear in the output html. If no mapped, it stays in the output.

### 3/7/2019 Page, PageModel, and Their Relationship

Razor Page has some similarities to the old WebForm, in the sense, that both use two associated files for each page: one of them is for the UI content and the other one contains .NET code (called code-behind file). Behind the screen all these files correspond to a .NET class, either explicitly defined or generated. A difference of these two technologies in this aspect is the relationship of the two associated classes are different. In WebForm, the class generated from UI is inherited from the class defined in the code-behind file. But in Razor Page, each of them have separate base classes: the class in the code-behind file is inherited from RazorPages.PageModel; and the class generated from UI is inherited from RazorPages.Page or set explicitly by _ViewImports.cshtml. These two classes are associated through composition: the Model property of the UI class is an instance of the code-behind class. Is this another win of composition over inheritance? It seems that composition provides more flexibility, especially C# supports single-inheritance only.

The PageModel class provides many properties familiar to MVC developers: ModelState, ViewData, Request and Response. Therefore the code-behind class has similarity to the controller class in MVC, we can consider it as a controller dedicated to handle this page.

The code-behind class often contains several methods with name having prefix of pattern {{<esc>On<HttpVerb></esc>}}, e.g. OnGet, OnGetWorkerList. They are called handler, and is similar in nature to the action methods in MVC. An action method often returns an instance of ViewResult, which is a class used to render a view. Similarly, a handler would normally return a PageResult, which is a class used to render a razor page. Both ViewResult and PageResult inherit from ActionResult. But often we do not need to state that explicitly, instead we can have a handler (the sync version) that returns nothing in such situation. Handlers can be sync or async, and async version has the Async as suffix to the name. A sync handler and an async handler cannot be differ only in the Async suffix in name. Why would we need async handlers? I guess sometimes it would take a while for the handler to finish a task (say sending email, saving to file system), and there is no need to wait for that task to be done. Then we can return back to client while still running the task using the async handler. 

A normal Post action method in MVC would take a parameter of type that represents a view model. But in razor page, we do not need to specify parameter explicitly in post handlers. Instead we add a {{BindProperty}} decorator to the view model instance. Normally view model is the place that we use data annotation to set validation rules. Where should we place such class? I guess 
* if it is shared by multiple pages, we can put in a Model folder
* if it is used by this page alone
  * we can define it inside the code-behind file, or 
  * we can create a sub-folder in the Pages folder for this particular page, in this way, we can define the page template, the code-behind, and the view model, all inside that sub-folder.
Notice that we cannot do the same way to get parameter populated as post actions do. If we do not use the BindProperty decorator, then we have to grab posted back data from Request.Form.

Razor Page feature is built on top of ASP.NET MVC, for example the PageResult inherits from ActionResult defined in MVC. 
* Page vs View
* PageModel vs Controller
* Handler vs Action
* PageResult vs ViewResult
* Partial Page vs Partial View

### 3/5/2019 Razor Page
Razor page is a new style of ASP.NET applications, introduced in ASP.NET Core. When we create a new ASP.NET Core Web Application project, there are three templates to choose from
* Empty
* Web Application
* Web Application (Modal-View-Controller)
If we choose the second one, then a Razor Page application project is created, for details see [here](https://docs.microsoft.com/en-us/aspnet/core/tutorials/razor-pages/razor-pages-start?view=aspnetcore-2.2&tabs=visual-studio). We can also create Razor Page application using the Empty template (see [here](https://dev.to/azure/creating-the-simplest-possible-aspnet-core-form-with-a-post-method-416g)).

According to ASP.NET Core 2.2 document [here](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/choose-aspnet-framework?view=aspnetcore-2.2), 

> Razor Pages is the recommended approach to create a Web UI as of ASP.NET Core 2.x.

### Resources
* [Learn Razor Pages](https://www.learnrazorpages.com/)
