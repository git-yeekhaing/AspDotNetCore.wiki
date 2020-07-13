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
