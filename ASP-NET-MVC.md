### ASP-NET-MVC
|||
|---|---|
| ■ [Basic](#Basic)||
| ■ [HTML Helpers Html.ActinLink](#HTML-Helpers)||
| ■ [Model](#Model)| Model Type and ErrorMessage and etc...|
| ■ [Razor View](#Razor-View)||
| ■ [Routes](#Routes)||
| ■ [View](#View)| @Html.EditorForModel, @Html.BeginForm...|
| ■ [View Model](#View-Model)||



### Basic

ASP.NET MVC is a web framework based on Mode-View-Controller (MVC) architecture. Developers can build dynamic web applications using ASP.NET MVC framework that enables a clean separation of concerns, fast development, and TDD friendly.

* Download and Install the following from Extensions and Updates
  - Web Essentials
  - Productivity Power Tools

* Create a Model called Project.cs to represent the state or behavior of our application
```c#
   namespace MyProject.Models
   {
      public class Project
      {
         // type prop + tab tab to help you key in the properties
         public int Id{ get; set;}
         public string Name{ get; set;}
      }
   }
``` 
* Create a Controller called ListProjectController.cs
```c#
   using System.Web.Mvc;
   using MyProject.Models;
   namespace MyProject.Controllers
   {
       public class ListProjectController : Controller
       {
           // GET: ListProject
            
           public ActionResult ListProject()
           {
               var project = new Project() { Name = "Project A" };
               return View(project);
               // you can use return new ViewResult(); instead of return View(project);
               // that mean you can change the ActionResult() to ViewResult()
           }
       }
   }
```
`NOTE:you can switch between Views and Controller by pressing [ctrl]+[Tab]`
* Create a Views called ListProject.cshtml under Project Folder Views -> Project -> right click to Add View
  - View name : ListProject
  - Use a layout page: select ProjectName -> Views -> Shared -> _Layout.cshtml
    (it is a master page to let you have the same look and feel)
  - click Add and you will have the output as below `ListProject.cshtml`
```cshtml
   @model MyProject.Models.Project
   @{
       ViewBag.Title = "ListProject";
       Layout = "~/Views/Shared/_Layout.cshtml";
   }

   <h2>@Model.Name </h2>
```
* Let add the bootstrap css style to the project called `bootstrap-lumen.css`
  - Go to https://bootswatch.com/
  - Click `Themes` -> `Lumen` -> `Lumen` -> `bootstrap.css` to download the css file 
  - rename the file to `bootstrap-lumen.css` and move it to our project under `Content` folder
  - Open the BundleConfig.cs under `App_Start` folder and change the line to `"~/Content/bootstrap-lumen.css",`
```c#
namespace MyProject
{
    public class BundleConfig
    {
        // For more information on bundling, visit https://go.microsoft.com/fwlink/?LinkId=301862
        public static void RegisterBundles(BundleCollection bundles)
        {
            bundles.Add(new ScriptBundle("~/bundles/jquery").Include(
                        "~/Scripts/jquery-{version}.js"));

            bundles.Add(new ScriptBundle("~/bundles/jqueryval").Include(
                        "~/Scripts/jquery.validate*"));

            // Use the development version of Modernizr to develop with and learn from. Then, when you're
            // ready for production, use the build tool at https://modernizr.com to pick only the tests you need.
            bundles.Add(new ScriptBundle("~/bundles/modernizr").Include(
                        "~/Scripts/modernizr-*"));

            bundles.Add(new ScriptBundle("~/bundles/bootstrap").Include(
                      "~/Scripts/bootstrap.js"));

            bundles.Add(new StyleBundle("~/Content/css").Include(
                      "~/Content/bootstrap-lumen.css",
                      "~/Content/site.css"));
        }
    }
}
``` 
* The List of Action Results:

| Type | Helper Method | 
|-----|-----|
| ViewResult | View() |
| PartialViewResult | PartialView()  
| ContentResult | Content() | 
| RedirectResult | Redirect() |
| RedirectToRouteResult | RedirectToAction()|
| JsonResult | Json() |
| FileResult | File() |
| HttpNotFoundResult | HttpNotFound() |
| EmptyResult ||

* Example of using RedirectToAction()
```c#
    public ActionResult ListProject()
    {
        var project = new Project() { Name = "Project A" };
       
        return RedirectToAction("Index","Home", new {page=1, sortBy="name"}); 
       // Index = actionName, Home = controller -> redirect to page HOME
    }
```
[Home](#ASP-NET-MVC)
### HTML-Helpers
- used to modify HTML, it is more lightweight than web form controls.
- It is just a method that returns a string.
- You can create your own helpers or use the built in HTML helpers

|HTML Helpers | Razor Syntax | Output |
|------|----|-------|
|ActionLink()|@Html.ActionLink("Home Page", "Index", "HomeController")| `<a href="/Home/Index">Home Page</a>`|

- The first parameters is the link text, and the second parameters is the name of the controller action.
- You can pass value o a controller action
```cshtml
   @Html.ActionLink("Home page","About", new {Id=8})
```
- The above will give your the following output
```cshtml
   <a href="/Home/About/8">Home Page</a>
```
[Home](#ASP-NET-MVC)
### Model
```c#
public class ProjectModel
    {
        //type prop and tab tab
        //represent state and behaviour of our application
        [Display(Name = "Project ID")]
        [Range(100000, 999999, ErrorMessage = "You need to enter a valid Project id")]
        public int ProjectId { get; set; }

        [Display(Name = "Project Name")]
        [Required(ErrorMessage = "You need to give your Project Name")]
        public string ProjectName { get; set; }

        [Display(Name = "Person In Charge")]
        [Required(ErrorMessage = "You need to give your Person In Charge")]
        public string Pic { get; set; }

        [Display(Name = "Password")]
        [Required(ErrorMessage = "You must have a password.")] 
        [DataType(DataType.Password)]
        [StringLength(100, MinimumLength = 10, ErrorMessage = "You need to provide a long enough password." )]
        public string Password { get; set; }

        [Display(Name = "Confrim Password")]
        [Compare("Password", ErrorMessage = "The Password and Confirm Password do not match.")]
        public string ConfirmPassword { get; set; } 

        [DataType(DataType.EmailAddress)] 
        [Display(Name = "Email Address")]
        [Required(ErrorMessage = "You need to give your Email address")]
        public string EmailAddress { get; set; }

        [Display(Name = "Confrim Email")]
        [Compare("EmailAddress", ErrorMessage = "The Email and Confirm Email must match.")]
        public string ConfirmEmail { get; set; }

    }
```

[Home](#ASP-NET-MVC)
### Razor-View
- with the razor view you can write c# code inside the html file
- to display the list of task in the html with Razor view
```cshtml
   @model tms.ViewModels.MyProjectViewModel
   @{
       ViewBag.Title = "ListProject";
       Layout = "~/Views/Shared/_Layout.cshtml";
   }
   <h2>@Model.Project.Name </h2>
   @if(Model.Tasks.Count == 0)
   {
       <p> No Task available </p>
   }else{
     <ul>
        @foreach (var task in Model.Tasks)
　      {
           <li>@task.Name</li>
        }
     </ul>　
   }
```

[Home](#ASP-NET-MVC)
### Routes
```c#
   public class RouteConfig
    {
        public static void RegisterRoutes(RouteCollection routes)
        {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            //Attribute Route  this one is recommented
            routes.MapMvcAttributeRoutes();

            //Custom Route
            routes.MapRoute(
               "RouteName",
               "project/released/{year}/{month}",
               new { controller = "Project", action = "ByReleaseDate" },
               new { year = @"\d{4},  month = @"\d{2}"}
            );
            //
            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
            );
        }
    }
```

[Home](#ASP-NET-MVC)
### View
- Select the Controller Method Name and right click to Add View
- The `@Html.Label(model => model.FirstName` will take the name from the `Display name` as set in the Model . It is your label text
- The `@Html.EditorFor(model => model.Password` will detect the `[DataType(DataType.Password)]` as provided in the Model as well.
- The `@Html.ValidationMessageFor` is the `[Required(ErrorMessage = "You must have a password.")] `
```c#
@model ProjectManagement.Models.ProjectModel

@{
    ViewBag.Title = "New";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<h2>New</h2>


@using (Html.BeginForm()) 
{
    @Html.AntiForgeryToken()

    @Html.EditorForModel() <!-- you can use EditorForModel for the quick view making -->

    @*<div class="form-horizontal">
        <h4>ProjectModel</h4>
        <hr />
        @Html.ValidationSummary(true, "", new { @class = "text-danger" })
        <div class="form-group">
            @Html.LabelFor(model => model.ProjectId, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.ProjectId, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.ProjectId, "", new { @class = "text-danger" })
            </div>
        </div>

        <div class="form-group">
            @Html.LabelFor(model => model.ProjectName, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.ProjectName, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.ProjectName, "", new { @class = "text-danger" })
            </div>
        </div>

        <div class="form-group">
            @Html.LabelFor(model => model.Pic, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.Pic, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.Pic, "", new { @class = "text-danger" })
            </div>
        </div>

        <div class="form-group">
            @Html.LabelFor(model => model.DueDate, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.DueDate, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.DueDate, "", new { @class = "text-danger" })
            </div>
        </div>

        <div class="form-group">
            @Html.LabelFor(model => model.ProjectDetail, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.ProjectDetail, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.ProjectDetail, "", new { @class = "text-danger" })
            </div>
        </div>

        <div class="form-group">
            <div class="col-md-offset-2 col-md-10">
                <input type="submit" value="Create" class="btn btn-default" />
            </div>
        </div>
    </div>*@
}

<div>
    @Html.ActionLink("Back to List", "Index")
</div>

@section Scripts {
    @Scripts.Render("~/bundles/jqueryval")
}

```

[Home](#ASP-NET-MVC)
### View-Model

- Create a viewModel (Project.cs) in Models folder. We use Models folder for only domain class
```c#
  public class Project
  {
     public int Id { get; set; }
     public string Name { get; set; }
  }
```
- We put ViewModel in the separate folder. Let create a new folder and call it ViewModels
  and add a new class called MyProjectViewModel as a convention we use the ViewModel at the end of the class name
```c#
   using myProject.Models;
   public class MyProjectViewModel
   {
       public Project Project { get; set;}
       public List<Task> Tasks { get; set; }
   }
```
- Next go to the Controller and add a list of Tasks for the project
```c#
        public ActionResult ListProject()
        {
            var project = new Project() { Name = "Project A" };
            
            var tasks = new List<Task>
            {
                new Task { Name = "Task 1"},
                new Task { Name = "Task 2"}
            };

            var viewModel = new MyProjectViewModel
            {
                Project = project,
                Tasks = tasks
            };

            return View(viewModel);
        }
```
- Finally change the `@model tms.Models.Project` to `@model tms.ViewModels.MyProjectViewModel`
  and `@Model.Name` to `@Model.Project.Name`
```cshtml
   @model tms.ViewModels.MyProjectViewModel
   @{
       ViewBag.Title = "ListProject";
       Layout = "~/Views/Shared/_Layout.cshtml";
   }
   <h2>@Model.Project.Name </h2>
```

[Home](#ASP-NET-MVC)



















