# POTATO_Csharp

* [C# Basic](#basic)
* [C# Framework](#framework_tutorial_list)
* [C# Projects](#project_list)
---

# BASIC:
[menu](#potato_csharp)

| Title    | Remark  |
| --------------| -----|
| [Array](https://github.com/potatoscript/csharp/wiki/Array)|  |
| Break line|`\n`,`\r`,`Environment.NewLine`  |
| [Build Library File .DLL](https://github.com/potatoscript/csharp/wiki/Build-DLL)|  |
| [Chart](https://github.com/potatoscript/csharp/wiki/Chart)| Create Chart Object  |
| [Close Other Application](https://github.com/potatoscript/csharp/wiki/Close-Application)|   |
| [Color](https://github.com/potatoscript/csharp/wiki/Color)|  |
| [ComboBox](https://github.com/potatoscript/csharp/wiki/ComboBox)|   |
| [Connect to PostgreSQL](https://github.com/potatoscript/csharp/wiki/Connect-to-PostgreSQL)|  |
| [Date](https://github.com/potatoscript/csharp/wiki/Date)|  |
| [Enumeration](https://github.com/potatoscript/csharp/wiki/Enumeration)|  |
| [Exception Handling](https://github.com/potatoscript/csharp/wiki/Exception-Handling)|  |
| [Export to Excel with closedXML](https://github.com/potatoscript/csharp/wiki/Export-To-Excel-closedXML)|  |
| [Export GridView DataSet to Excel](https://github.com/potatoscript/csharp/wiki/Export-GridView-DataSet-To-Excel)|  |
| [Files Handling](https://github.com/potatoscript/csharp/wiki/File-Handling)|  |
| [Form](https://github.com/potatoscript/csharp/wiki/Form)|  |
| [GridView](https://github.com/potatoscript/csharp/wiki/GridView)|  |
| [Image](https://github.com/potatoscript/csharp/wiki/Image)|   |
| [ListView](https://github.com/potatoscript/csharp/wiki/ListView)|   |
| [Loading Form](https://github.com/potatoscript/csharp/wiki/Loading-Form)|   |
| [Number](https://github.com/potatoscript/csharp/wiki/Number)|   |
| Open Browser|`System.Diagnostics.Process.Start("http://github.com/potatoscript");`|
| Passing Object | `Index _ = (Index)Application.OpenForms[parent];`|
| [Passing Value](https://github.com/potatoscript/csharp/wiki/Passing-Value) | Passing Value to parent's parent form|
| [Popup Window](https://github.com/potatoscript/csharp/wiki/Popup-Window)|   |
| [User Info](https://github.com/potatoscript/csharp/wiki/User-Info)| Ip address and Machine Name of User  |
| [Send Email](https://github.com/potatoscript/csharp/wiki/Send-Email)|`MailMessage mail = new MailMessage();`   |
| [String](https://github.com/potatoscript/csharp/wiki/String)|   |
| [Structs](https://github.com/potatoscript/csharp/wiki/Structs)|   |
| [TabPage](https://github.com/potatoscript/csharp/wiki/TabPage)|   |
| [TextBox](https://github.com/potatoscript/csharp/wiki/TextBox)|   |


---

# Framework_Tutorial_List
[menu](#potato_csharp)

| Title | Remark|
| ------------------- | --------------------------- |
| [WPF (Windows Presentation Foundation)](https://github.com/potatoscript/csharp.wpf) | This tutorial covers the essentials of building desktop applications using WPF, focusing on UI components, data binding, commands, and MVVM (Model-View-ViewModel) architecture. Ideal for developers transitioning from WinForms to WPF. |
| [ASP.NET MVC](https://github.com/potatoscript/asp.net.mvc) | Learn to build dynamic web applications using ASP.NET MVC, focusing on model binding, controllers, views, and routing. This tutorial is designed for those who are looking to implement the MVC architecture in a .NET web application. |
| [ASP.NET Core MVC](https://github.com/potatoscript/asp.net.core.mvc) | ASP.NET Core MVC tutorial for building modern web applications with cross-platform support. This guide covers dependency injection, middleware, and RESTful API development using MVC in ASP.NET Core. |
| [ASP.NET 5](https://github.com/potatoscript/asp.net.5) | A detailed guide to developing applications with ASP.NET 5, which is the foundation for modern web APIs and microservices. This tutorial focuses on building scalable and high-performance web applications. |
| [ASP.NET Web Forms](https://github.com/potatoscript/asp.net.webform) | A comprehensive guide for developers working with ASP.NET Web Forms. Focuses on page-based development and event-driven programming for building dynamic web applications. Ideal for legacy applications. |
| [ASP.NET API](https://github.com/potatoscript/asp.net.api) | This tutorial provides an introduction to creating RESTful APIs using ASP.NET. It covers best practices in routing, controllers, and API versioning to build robust and maintainable web services. |

---

# Project_List
[menu](#potato_csharp)

| Title | Remark|
| ------------------- | --------------------------- |
| [ConvertImageToBase64](https://github.com/potatoscript/ConvertImageToBase64.git) | Simple C# WPF application that converts a PNG image to a Base64 string. |


---

### Restarting Application:
```c#
ProcessStartInfo Info = new ProcessStartInfo();
Info.Arguments = "/C ping 10.57.10.210 -n 2 && \"" + Application.ExecutablePath + "\"";
InfoWindowStyle = ProcessWindowStyle.Hidden;
Info.CreateNoWindow = true;
Info.FileName = "pims.exe";
Process.Start(Info);
Application.Exit();
```

### [Unable to locate the .NET SDK: The Reasons](https://hamidmosalla.com/2021/03/13/unable-to-locate-the-net-sdk-the-reasons/):
- Dotnet CLI is Not on Your Path (System’s Environment Variable)
![image](https://user-images.githubusercontent.com/55839355/204079944-e8bcb2e5-5b35-4a95-a0e3-9c18b47e776d.png)

We see here that x64 version of the dotnet is above the x86 version of it. <br>
That means the x64 version is going to be selected to run my commands. <br>
So now if I only install the x86 version of the sdks, <br>
I’m going to have a problem. Because the x64 version of dotnet is unable to use the x86 sdks. <br>
What I need to do is to either install the x64 version of the sdk <br> 
or move the x86 version above x64 version so it can be selected first.






