**What is .NET Core?**  
According to MSDN, the ASP.NET Core is a brand new cross-platform, high-performance, light-weight, open-source Framework which is used for developing modern, Internet-connected, cloud-based Web Applications, IoT, and Web APIs which can be developed and run on Windows, Linux, or Mac operating systems.  

**History of ASP.NET**  
1. The ASP.NET Core is not a continuous part of ASP.NET 4.6. Instead, it is completely a new framework.
1. This Framework is an actual re-write of the current ASP.NET 4.6 Framework, but with much smaller and a lot more modular.
1. Some people think that many things remain the same, but that is not completely true. The ASP.NET Core is actually a big fundamental change to the ASP.NET Framework.  
**What is ASP.NET Core?**  
The ASP.NET Core is a brand new cross-platform, high-performance, light-weight, open-source Framework which is used for developing modern, Internet-connected, cloud-based Web Applications, IoT, and Web APIs which can be developed and run on Windows, Linux, or Mac operating systems.  
ASP.NET Core Framework is completely rewritten of existing ASP.NET 4.x, with architectural changes which make it more modular, scalable, open-source, high-performance, light-weight, and a cross-platform web framework.  

**ASP.NET Core benefits and features:**  
1. Cross-Platform:  
ASP.NET Core applications can develop and run on different platforms such as Windows, Mac, or Linux operating systems. We can host the earlier ASP.NET Framework 4.x applications only on IIS whereas we can host the ASP.NET Core applications on IIS, Nginx, Docker, Apache, or even self-host deployment.  

1. Full Control over HTML and HTTP Requests:  
1. Unified MVC and Web API Framework:  
The ASP.NET Core provides a unified programming model for developing both Web apps and Web APIs. That means a single controller class can be used to handle both. The Controller we create in ASP.NET Core (either Web APPs or Web APIs) application is going to inherit from the Controller base class and returns the IActionResult interface. The IActionResult interface provides several implementations. The built-in result types such as the JsonResult and the ViewResult and (like this there are so many result types available that we will discuss later) implement the IActionResult interface.  
In the ASP.NET Core Web API application, the controller action method is going to return JsonResult. At the same time if it is ASP.NET Core Web application, then the return type of the controller action method is going to be ViewResult.  

1. Extensible Framework:  
The ASP.NET Core MVC Framework is designed to be highly extensible.
*  View Components
*  Tag Helpers
*  Routing  

1. Dependency Injection:  
One of the most important used design patterns in the real-time application is Dependency Injection Design Pattern. And more importantly, the ASP.NET Core framework provides the inbuilt support for dependency injection design pattern.  

1. Testing made Maintainability:  
can easily test and maintain the applications developed using the ASP.NET Core MVC framework.  
allows you to separate different parts of your application into independent pieces and it also allows you to test them independently  
The Testing frameworks such as xUnit and MOQ can be easily integrated into ASP.NET Core MVC application for simulating any scenario.  

1. Handling Request and Response Pipeline:   
We can handle the request and response in the ASP.NET Core application by using the new Middleware Components.  
If you want then also you can create your own middleware components and use it in the request-response pipeline.  

**Project templates in ASP.NET Core Application**  
1. Empty Project Template:
1. Web Application (Model-View-Controller) Template: 
1. API Template: 
1. Web Application Template:
1. Razor Class Library (RCL): 
1. Angular, React.js, React.js and Redux:  

ASP.NET Core Project File  
The ASP.NET Core Project File does not contain any references for folder or file.As soon as you add a file or folder using the file explorer, it immediately displayed in the solution explorer.  

**How we can Edit the Project File in Previous Versions of ASP.NET:**  
In our previous versions of ASP.NET Framework, in order to edit the project file, we need to follow the following steps  

1. First, we need to unload the project
1. Then we need to edit the project file
1. Once we edit the file then we need to save the project file
1. Then reload the project.  

But with ASP.NET Core we can edit the project file without unloading the project.  
![main methods](https://dotnettutorials.net/wp-content/uploads/2019/01/c-users-pranaya-pictures-compressed-create-web-ho-768x90.png)  

Within the Main() method, on this IWebHostBuilder object, the Build() method is called which actually builds a web host. Then it hosts our asp.net core web application within that Web Host.

Finally, on the web host, we called the Run() method, which actually runs the web application and it starts listening to the incoming HTTP requests.  

**CreateWebHostBuilder()** method calls the static **CreateDefaultBuilder()** method  of the **WebHost** class. The **CreateDefaultBuilder()** method creates a web host with the default configurations.  

Behind the scene, to create a web host, the **CreateDefaultBuilder()** method does several things. In the next article, we will discuss the CreateDefaultBuilder() method in detail.  

For now, just understand that the CreateDefaultBuilder() method sets up a web host with default configurations.  

**ASP.NET Core InProcess Hosting in Detail**  
When we execute an ASP.NET core application then the .NET runtime looks for the Main() method. The Main() method is the entry point for the .net core application to execute.  

In case of InProcess hosting (i.e. when the CreateDefaultBuilder() sees the value as InProcess for the AspNetCoreHostingModel element in the project file), behind the scene the CreateDefaultBuilder() method internally calls the UseIIS() method. Then host the application inside the IIS worker process (i.e. w3wp.exe for IIS and iisexpress.exe for IISExpress).  

From the performance point of view, the InProcess hosting model delivers significantly higher request throughput than the OutOfProcess hosting model.  

**The OutOfProcess hosting**  
There are 2 web servers  
1. An internal web server  and
1. One external web server.
The internal web server is called as **Kestrel** and the external web server can be **IIS, Nginx or Apache**.  

With the InProcess hosting model, there is only one web server i.e. the IIS. So, in the case of the InProcess hosting model, we do not have the performance penalty for navigating the requests between the internal and external web servers. This is the reason why the InProcess hosting model delivers significantly higher request throughput than the OutOfProcess hosting model.  
![InProcess Hosting](https://dotnettutorials.net/wp-content/uploads/2019/01/InProcess-Hosting-in-ASP.NET-Core-768x320.png)  

**How to Configure the OutofProcess Hosting in ASP.NET Core Application?**  

**Way1:**  
you just need to add the <AspNetCoreHostingModel> element to the applications project file with a value of OutOfProcess  

**Way2:**  
The default hosting in ASP.NET Core is OutOfProcess Hosting. That means if you remove the <AspNetCoreHostingModel> element from the application’s project file, then by default OutOfProcess hosting will be used.  

**What is Out of Process Hosting in ASP.NET Core?**  
1. An internal webserver which is the Kestrel web Server
1. And an external web server which can be IIS, Apache, and Nginx.  

**Way1:**  
![Directly process the incoming HTTP requests](https://dotnettutorials.net/wp-content/uploads/2019/01/c-users-pranaya-pictures-compressed-kestrel-serve-768x320.png)  

**Way2:**  
The Kestrel Web Server can also be used with the combination of a reverse proxy server such as IIS, Apache or Nginx. Now the question that comes to your mind is  
If Kestrel can be used by itself as a web server which can directly handle and process the incoming HTTP Request, then why do we need a reverse proxy server?  
This is because the reverse proxy server provides an additional layer of configuration and security which is not available with the Kestrel Server. It also maintains the load balancing. So it is a good choice to use Kestrel Server along with a reverse proxy server.  
![](https://dotnettutorials.net/wp-content/uploads/2019/01/c-users-pranaya-pictures-compressed-external-prox-768x239.png)   
**When we run the application directly from Visual Studio, then by default Visual Studio uses IIS Express.**  

Can we run an asp.net core application without using the built-in kestrel web server?  
YES. When we use the InProcess Hosting model, then the application is hosted inside the IIS worker process i.e. w3wp.exe in the case of IIS and iisexpress.exe in the case of IIS Express. That means the Kestrel Web Server is not used with the InProcess hosting model.  

**ASP.NET Core launchSettings.json file**  
The settings that are present within this file are going to be used when we run the .NET core application either from Visual Studio or by using .NET Core CLI.  
The most important point that you need to keep in mind is this launchSettings.json file is only used within the local development machine. That means this file is not required when we publishing the asp.net core application to the production server.  
**Generally, in the ASP.NET Core application, the configuration settings are going to be stored in the appsettings.json file.**  
run the application from Visual Studio CTRL + F5 or just F5 = by default the profile with “commandName”: “IISExpress” is going to be used.  
if you run the ASP.NET Core application using .NET Core CLI (i.e. dotnet run command), then the profile with the “commandName”: “Project” is going to be used.  
The value of the commandName property of the launchSettings.json file can be any one of the following.  
1. IISExpress
1. IIS
1. Project  
![internal and external web server](https://dotnettutorials.net/wp-content/uploads/2019/01/c-users-pranaya-pictures-compressed-internal-and.png)  

**What is the Default Orders of reading the configuration sources?**
The default orders in which the various configuration sources are read for the same key are as follows  
1. appsettings.json, 
1. appsettings.{Environment}.json here we use appsettings.development.json
1. User secrets
1. Environment variables
1. Command-line arguments  

**ASP.NET Core Middleware Components**  
The ASP.NET Core Middleware Components are the software components (C# Classes) that are assembled into the application pipeline to handle the HTTP Requests and Responses. Each middleware component in ASP.NET Core Application performs the following tasks.  
1. Chooses whether to pass the HTTP Request to the next component in the pipeline.
1. Can perform work before and after the next component in the pipeline.

**Reference**  
[middleware in dotnetcore](https://dotnettutorials.net/lesson/asp-net-core-middleware-components/)  

 
