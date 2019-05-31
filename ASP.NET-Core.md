### .NET Core CLI

Visual Studio is not the only way to create ASP.NET Core applications, we can also create and run them in command line using the .NET Core Command-Line Interface (CLI), see [Tutorial: Get started with ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/getting-started/?view=aspnetcore-2.2&tabs=windows).
* open cmd and navigate to the parent folder that you want to hold the new application folder
* assuming we want the new application folder name to be myapp, run `dotnet new webapp -o myapp`
* do either of the following:
  * by default this application runs in https only at https://localhost:5001, which requires to configure using `dotnet dev-certs https --trust`
  * if we want this application to run in http at http://localhost:5000, then comment out the line `app.UseHttpsRedirection();` in Startup.cs
* to start the web server, run `dotnet run`
* then we can access the web site through an url listed previously

### Host in IIS

Starting with version 2.2, ASP.NET Core Application that uses .NET Core framework can run in-process in IIS, i.e. running in an IIS Worker Process. In-process runs faster and is recommended. For details see
* Rick Strahl, [ASP.NET Core In Process Hosting on IIS with ASP.NET Core 2.2](https://weblog.west-wind.com/posts/2019/Mar/16/ASPNET-Core-Hosting-on-IIS-with-ASPNET-Core-22).

In order to support ASP.NET Core in IIS, we need to install Microsoft .NET Core 2.2.5 Windows Server Hosting, which can be downloaded from
* [.NET Core 2.2 Runtime & Hosting Bundle for Windows (v2.2.5)](https://dotnet.microsoft.com/download/thank-you/dotnet-runtime-2.2.5-windows-hosting-bundle-installer)
following the instruction [https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-2.2](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-2.2). This installation adds ASP.NET Core Module to IIS (i.e. add a wildcard mapping to the AspNetCoreModuleV2 module). Remember to restart IIS after the installation.

When we set up an application pool for an ASP.NET Core application, make sure to choose "No Managed Code" in the Managed CLR version field. The Managed pipeline mode field can be set to either Classic or Integrated, and I guess that choice makes no difference.

After we have the application pool, we can add an Application using that application pool and pointing to a local folder, then within VS2017, we can publish the application to this folder. Notice that
* a web.config file is generated in the application root folder
* application dlls are now in the root application folder, i.e. there are no more bin folder
* the static file folder (a.k.a. web folder) wwwroot in project is copied to the wwwroot subfolder in the application folder

A setting in the project file determines if the application needs to run in-process or out-of-process.
```xml
<PropertyGroup>
  <TargetFramework>netcoreapp2.2</TargetFramework>
  <AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>
</PropertyGroup>
```

The default value is out-of-process. But when we create ASP.NET Core 2.2 application, the project file contains the in-process value, so if we need in-process, we have no need to change it. This value is copied to web.config during deployment.
```xml
<system.webServer>
  <handlers>
    <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
  </handlers>
  <aspNetCore processPath="dotnet" arguments=".\InProcessTest.dll" stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout" hostingModel="InProcess" />
</system.webServer>
```
For meaning of these attributes and more, see [https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/aspnet-core-module?view=aspnetcore-2.2](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/aspnet-core-module?view=aspnetcore-2.2).

### 03/24/2019 Web Application Project Structure

A comparison of web application structure in VS2010 and VS2019:

VS2010 ASP.NET MVC Web Application | VS2019 ASP.NET Web Application
---------------------------------- | ------------------------------
![VS2010 MVC4 Project](https://raw.githubusercontent.com/txgz999/aspnetcore/master/ASPNETCORE/VS2010MVC4Basic.png) | ![VS2019 Razor Page Project](https://raw.githubusercontent.com/txgz999/aspnetcore/master/ASPNETCORE/VS2019RazorPage.png)
Contents | wwwroot/css
Scripts | wwwroot/js
Views/Web.config | Pages/_ViewImports.cshtml
Global.asax.cs | Startup.cs
Web.config | appsettings.json

wwwroot is called the www root folder, which is the place to hold static resources such as javascript files, css files and images. This approach makes it easy to serve static files differently than dynamic files. In the old structure, javascript files, and css/image files are stored in separate folders, which would prompt to split a content of a third party library into different folders. Now a library that contains javascript files and css/image files are prompted to store together under a sub folder of wwwroot/lib, I think it is a good change. This folder is also the proper place to store client-side SPA files.


### 03/24/2019 Main Method

The output type of an ASP.NET Core project created using the ASP.NET Core Web Application template is Console Application instead of Class Library (but the output is still a .dll not .exe normally, see the discussion at https://stackoverflow.com/questions/44038847/ and https://stackoverflow.com/questions/44074121/), interesting? That means the entry point of the application is the static Main method. The ASP.NET Web Application template adds this method in the Program.cs, but the file name and class name can be anything.

A typical Programs.cs file contains
```csharp
public static void Main(string[] args)
{
    CreateWebHostBuilder(args).Build().Run();
}

public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
           .UseStartup<Startup>();
```
which can also be written as
```csharp
public static void Main(string[] args)
{
    IWebHostBuilder hostBuilder = WebHost.CreateDefaultBuilder<Startup>(args);
    IWebHost host = hostBuilder.Build();
    host.Run();
}
```
where a builder is used to create a host instance, which runs the web application. The ConfigureServices method of the StartUp class is called by the Build method of the builder; whereas the Configure method of the StartUp class is called by the Run method of the host.

### 03/21/2019 Startup Class

The StarpUp.cs file is the replacement to the Global.asax file used in ASP.NET.

StartUp class contains two methods:
* ConfigureServices(IServiceCollection services): 
this is the place to register services used in the application
* Configure(IApplicationBuilder app, IHostingEnvironment env):
this is the place to register middleware to be used in HTTP request handling pipeline

As indicated by the name of the class, these two methods are called once only at the application startup time.

One important feature in ASP.NET Core is Dependency Injection (DI), which separates the creating objects and using objects from each other for certain classes (called services). A service provider is responsible to create service instances, and the user of the service does not create service instances, it simply specifies which service it needs, and the service provider would create the service instance for the user. Before a service can be created by the service provider, it needs to be registered with the service provider first. ConfigureServices is the right place to register services. When a class needs to use a service, we can add that service as a parameter to its constructor. Then when an instance of that class is created, a service instance is provided through the constructor. The lifetime of a service instance can be one of the following:

* singleton: one instance for the whole application
* scoped: one instance for each http request
* transient: one new instance created each time being used

The `services` object contains methods like `AddSingleton`, `AddScoped`, `AddTransient` to register services, e.g.
```csharp
services.AddTransient<MyService>();
```
But often we would see methods with other name like `AddMvc`, these are methods that register a group of services together. `AddMvc` registers over 150 service classes with the service provider. Even before the ConfigureServices in StartUp class is called, there are already many services registered with service provider. They are registered by the `CreateDefaultBuilder` method called in Program.cs. There are no special requirement for a class to become service, except it should have only one public constructor. That requirement makes sense since otherwise the service provider has no way to know which constructor should be used to create the service instance. That constructor can have parameters of type that belongs to other service classes or interfaces. 

As convention, middleware comes with an extension method for IApplicationBuilder to register it. For example `UseStaticFiles` is an extension method provided by [StaticFileExtensions](https://github.com/aspnet/AspNetCore/blob/master/src/Middleware/StaticFiles/src/StaticFileExtensions.cs) to register the middleware [StaticFileMiddleware](https://github.com/aspnet/AspNetCore/blob/master/src/Middleware/StaticFiles/src/StaticFileMiddleware.cs). Therefore often we see the following line in the Configure method:
```csharp
app.UseStaticFiles();
```
but essentially it is same as
```csharp
app.UseMiddleware<StaticFileMiddleware>();
```

### 03/20/2019 _ViewImports.cshtml

The_ViewImports.cshtml file in the Pages folder plays similar role as the web.config file in the Views folder in ASP.NET MVC. It may contain
* @addTagHelper: make certain tag helpers available in all razor pages. The first parameter is the tag helper name or \*, which means all, the second parameter is the name of the assembly that contains the tag helper (not namespace)
* @inherits: to specify a base class for all classes created from razor page files
* @namespace: to specify the namespace for all classes created from razor page files
* @inject: to use DI to inject object that can be used by all classes created from razor page files
* @using: to include certain namespaces in the using clause for all classes created from razor page files

### 03/19/2019 TagHelper, TagHelperComponent, and TagHelperComponentTagHelper

Tag helper is invoked by Razor view engine when it parses the Razor view content and find a match to a tag defined as the target of that tag helper.

Tag helper component is not invoked by view engine. It needs a special type of tag helper to invoke it. This special type of tag helper is called tag helper component tag helper. It is a tag helper, so it targets certain tag and is invoked by view engine. It is special in the sense its task, when invoked, is to invoke tag helper components.

ASP.NET Core provides many build-in tag helpers, but it does not provide any tag helper components. It does provide two tag helper component tag helpers, one target head tag, and the other target body tag.

Just like tag helpers, a tag helper component also often targets one particular tag. But unless it targets head or body, which already have corresponding tag helper component tag helpers, it needs a custom tag helper component tag helper targeting that tag to invoke it.

I kind of understand the meaning of tag helper, tag helper component, and tag helper component tag helper, and their relationships. But I still do not see the reason to introduce tag helper component, and if there are situations that tag helper component is more suitable than tag helper.

In order to use a tag helper component, we need to register it with service container, or via razor file or razor page model or controller, first:
```csharp
services.AddTransient<ITagHelperComponent, MyTagHelperComponent>();
`````

### 03/18/2019

* ASP.NET Core 3: Razor Component
* ASP.NET Core 2: Razor Page
* ASP.NET Core 1: New version of MVC: tag helper, model binding, dependency injection

### 06/29/2016 ASP.NET Core 1.0
ASP.NET Core 1.0 and .NET Core 1.0 were released just a few days ago (6/27) with Visual Studio 2015 Update 3. I downloaded Visual Studio 2015 Community Edition which already contains Update 3, then install .NET Core and ASP.NET Core 1.0 is part of it. Then created my first ASP.NET Core 1.0 web application.

Now the home page is quite fancy, and I found they use a Bootstrap component called Carousel. Also used is the grid layout system from Bootstrap. Pleased with many Bootstrap components. Really like them, and Bootstrap is really a good UX framework that can make a nice interface for a web application in a quick time. 

### Resources
* Microsoft, [Introduction to ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-3.0)
* [ASP.NET Core 2019 Blog Series](https://wakeupandcode.com/aspnetcore/#aspnetcore2019)
* [ASP.NET Core 1.0 Documentation (PDF)](https://readthedocs.com/projects/aspnet-aspnet/downloads/pdf/latest/)
* Rick Strahl, [Creating an ASP.NET Core Markdown TagHelper and Parser](https://weblog.west-wind.com/posts/2018/mar/23/creating-an-aspnet-core-markdown-taghelper-and-parser)
* [ASP.NET Core Tutorial for Beginners](http://www.webdevelopmenthelp.net/2017/02/asp-net-core-tutorial-beginners.html)