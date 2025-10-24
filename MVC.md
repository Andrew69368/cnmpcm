# 一、`Web`应用工作方式

## 1、名词解释

  什么是客户端？

  什么是服务器？（`IIS`）

`Asp.net Core`中的`Web`服务器实现:

```
https://learn.microsoft.com/zh-CN/aspnet/core/fundamentals/servers/?view=aspnetcore-7.0&tabs=windows#kestrel-vs-httpsys

https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/servers/?view=aspnetcore-7.0&source=recommendations&tabs=windows
```

`B/S`  Browser   Server      IIS

`c/s`

网站前台，网站后台

前端(html,css,js)，后端(c#)

动态网站，静态网站。

画图解释浏览器与服务器工作基本流程

浏览器向服务器发送数据，叫做请求

服务器向浏览器返回处理的结果，叫做响应

`MVC`不是三层



# 二、`MVC`环境搭建

## 1、什么是`MVC`

Model     ViewModel   

View   视图 页面  css html,js

Controller ：控制器   定义方法  接收用户请求，对请求的数据做判断处理.

user   login

## 2、项目创建

```
Microsoft.NetCore.App: .net Core的基础框架，包含了对代码编译运行的处理
Microsoft.AspNetCore.App:基于上面的基础框架，包含了认证，授权服务，http的请求处理，文件访问，日志记录，依赖注入
```



### 2.1  控制器访问

在`Visual Studio`中创建项目的时候，我们选择的是`Asp.net core 空`这个项目，我们自己来搭建整个`MVC`环境。在创建项目的时候可以先不选择任何的选项。

后面可以选择`Asp.net Core Web应用(模型-控制器-视图)`，如果选择了该项目，`MVC`的环境已经创建好了。

创建好一个空的项目后，先来看一下`Properties`目录下的`launchSettings.json`文件，该文件中配置的是在开发环境中启动项目的方式，为应用的启动做一些准备工作。

我们可以看出该配置文件默认添加了两个节点，其中`iisSettings`用于设置`IIS`相关的选项，而“`profiles`”节点定义了一系列用于表示应用启动场景的（包括了应用程序启动的方式，`URL`等）。初始的`launchSettings.json`文件会默认创建两个`Profile`，一个被命名为`IIS Express`，另一个则使用`http`来命名。这两个节点分别对应`Visual Stuido`的开始调试按钮的下拉选项，您可以选择对应的选项来启动应用程序。

**`iisSettings是IIS的配置`**

```
 `windowsAuthentication`:  `IIS是否启用 Windows 身份验证`
 anonymousAuthentication：IIS是否启用匿名身份验证
applicationUrl：指定 IIS 服务器的地址
sslPort：指定IIS 服务器的https端口 
```

**`profiles`中的`IIS Express`配置和`http`配置**

```
launchBrowser： 一个布尔类型的开关，表示应用程序的时候是否自动启动浏览器
applicationUrl：如果launchBrowser被设置为true，浏览器采用的初始化路径通过该属性进行设置。
environmentVariables：该属性用来设置环境变量。ASP.NET Core应用中正是利用这样一个环境变量来表示当前的部署环境。多环境的配置可以通过ASPNETCORE_ENVIRONMENT切换。
commandName：启动当前应用程序的命令类型，有效的选项包括IIS、IISExpress和Project，前三个选项分别表示采用IIS、IISExpress和指定的可执行文件（.exe）来启动应用程序（内置的 Kestrel 服务器来运行，Kestrel是ASP.NET Core的跨平台Web服务器）
dotnetRunMessages:它是一个布尔值，是否在运行时给予反馈信息
```

下面创建`Controllers`目录，控制器都放在该下面，同时控制器的名字以`Controller`结尾。这是微软提出的约定大于配置。

这里我们创建了`HomeController`控制器，该控制器就是一个类，继承了`Controller`

```c#
 public class HomeController : Controller
    {
        public string Index()
        {
            /* return View();*/
            return "ni hao";
        }
    }
```

这里我们对`Index`方法做了简单的修改，让其返回一个字符串

问题：怎样访问呢？

`HomeController`是一个类，而`Index`是其内部的方法。要想访问`Index`这个方法，需要创建`HomeController`类的对象。

这里需要配置一个服务，让`MVC`框架帮助我们创建控制器对象。

同时，还需要根据用户在浏览器中输入的地址，映射到特定的控制器和方法中。这就是路由。

修改`Program.cs`

```c#
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers(); // 这里需要配置一个服务，让`MVC`框架帮助我们创建控制器对象。
var app = builder.Build();

/*app.MapGet("/", () => "Hello World!");*/
app.UseRouting(); // 使用路由（路由中间件，后面讲解中间件）
// 配置路由规则
app.MapControllerRoute(
    name: "default", // 名称
    pattern: "{controller=Home}/{action=Index}/{id?}"); // 默认访问Home控制器下的`Index`方法，id参数可以不用添加。
app.Run();


```

定义的路由规则：`controller(控制器名)/action(方法名)`

`http://localhost:5099/` 访问的就是`Home`控制器下的`Index`方法。也可以在地址栏中输入完整的地址。

`http://localhost:5099/home/index`

在`Home`控制器再创建一个方法`About`

```c#
 public string About()
        {
            return "About";
        }
```

怎样访问呢？`http://localhost:5099/home/about`

因为这里的地址符合路由规则。

### 2.2  视图创建

视图就是用来展示具体的内容的页面。

视图的创建要求：视图文件必须放在名称是`Views`文件夹下的名称为控制器名称的文件夹中。

```c#
public class HomeController : Controller
    {
       public IActionResult Index()
        { 
            return View();
        }  
       /* public string Index()
        {
            *//* return View();*//*
            return "nihao";
        }
        public string About()
        {
            return "About";
        }*/
    }
```

这里我们修改了代码，让`Index`返回的是一个`View`方法的结果，表示就是返回的是一个视图。

`View`方法转到定义，看到定义方式如下所示：

```c#
public virtual ViewResult View();
```

该方法，返回类是`ViewResult`,而`ViewResult`继承了`ActionResult`,而`ActionResult`实现了`IActionResult`。

所以`Index`方法的类型就是`IActionResult`.

接下来创建`Index`方法对应的视图文件。

在项目中创建`Views`文件夹（名称一定要叫做`Views`）,在该文件夹下创建与控制器名称相同的文件夹也就是`Home`文件夹，在`Home`文件夹下面`Index.cshtml`视图文件，该视图文件的名称要与`Index`方法的名称保持一致(这也是一种约定大于配置)、

在`Index.cshtml`视图文件中创建基本的`html`结构，如下所示：

```html
<html>

    <head><title>首页</title></head>
    <body>
        这是首页
    </body>
</html>
```

下面运行一下程序，发现出错了。原因是，我们现在只是让`MVC`框架帮我们创建了控制器对象，而没有创建视图对象。

现在`Index`方法返回的就是一个视图，视图也是一个对象，也需要创建。

所以修改`Program.cs`文件中的代码，如下所示：

```c#
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddRazorPages(); // 配置视图服务，让MVC框架帮我们创建视图对象
var app = builder.Build();

/*app.MapGet("/", () => "Hello World!");*/
app.UseRouting();// -----------启用路由功能
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
app.Run();

```

在上面的配置中，完成了视图对象的创建，下面运行程序，发现没有问题了。

或者采用如下配置

```c#
var builder = WebApplication.CreateBuilder(args);
/*builder.Services.AddControllers();
builder.Services.AddRazorPages();*/
builder.Services.AddControllersWithViews();  // 配置了控制器与视图服务
```

在上面的代码中，我们直接调用了`AddControllersWithViews` 方法，同时完成了控制器对象与视图对象的创建。

下面，我们在`Home`控制器中再创建一个`About`方法,然后再创建对应的视图

```c#
 public IActionResult Index()
        { 
            return View();
        }  
        public IActionResult About()
        {
            return View();
        }
```

在`Views/Home`文件夹下面创建`About.cshtml`视图文件，该文件中的`html`代码，如下所示：

```html
<h1>
    About页面
</h1>
```

运行程序，在浏览器的地址栏中输入`http://localhost:5099/home/about`

在浏览器中会展示出`About`视图中的内容。

下面，我们再来创建一个新的控制器

在`Controllers`文件夹下面创建`UserInfoController.cs`这个控制器

针对该控制器中的`Index`方法创建视图。

在`Views`目录下面创建`UserInfo`文件夹，该该文件夹下面创建`Index.cshtml`视图文件，该文件中的`html`代码

```html
<h1>用户管理页面</h1>
```

下面运行程序

输入地址`http://localhost:5099/UserInfo`来进行访问，这里只输入了控制器的名字，没有输入所要访问的方法名字，但是在路由规则的配置中，我们指定的默认方法名是`Index`，所以这里会默认访问`UserInfo`控制器下的`Index`方法。

### 2.3  公共视图

我们在开发网页的时候，会遇到在任何一个页面中都需要的公共内容，这块内容可以放在`_ViewStart.cshtml`这个视图文件中

我们可以在`Views`目录下面创建一个`_ViewStart.cshtml`文件(注意：该文件的名称是固定的)。

当访问其它视图文件的时候，都会加载`_ViewStart.cshtml`文件。

在`_ViewStart.cshtml`文件中添加如下内容：

```html
<h1>ViewStart页面</h1>
```

当在浏览器的地址栏中，输入任何的地址访问控制器下的某个方法对应的视图的时候，都会加载`_ViewStart.cshtml`这个视图文件中的内容。所以`_ViewStart.cshtml`这个文件它的作用范围是对整个`Views`文件夹下的视图起作用的。

**同时，`_ViewStart.cshtml`文件会在所有其它视图文件被执行之前执行**

### 2.4 布局视图

我们在做网站的时候，有些页面中的布局是一样的，例如顶部的导航栏，底部的版权信息等。

这些内容布局都是一样的，所以可以放在`布局视图`中。

注意：这里体会一下与`_ViewStart.cshtml`文件应用场景的不同，`_ViewStart.cshtml`文件中的内容会被所有视图文件加载。

但是布局视图，只是需要到一些公共布局的视图文件才加载，如果你创建的一个文件不需要公共布局，例如不需要导航栏，不需要版权信息等，就可以不用加载布局视图。

我们在`Views`目录下面创建一个`Shared`文件夹，在该文件夹下右击，选择【添加--新建项】，选择`Razor布局`,文件名称叫做`_Layout.cshtml`，不要修改。

该文件中的默认代码，如下所示：

```html
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>

```

我们可以看到，在`html`文档中可以写`c#`代码，这就是`Razor`视图引擎，也就是借助于该引擎，可以实现在`html`文件中写`C#`代码

```html
<div>
        <h1>导航页面</h1>
        @RenderBody()
    </div>
```

这里我们添加了一个标题，相当于导航页面。

现在想在`Home`控制器下的`Index`方法中对应的`Index`视图中使用该布局视图。

`Views/Home/Index.cshtml`文件中添加如下代码：

```html
@{
    Layout = "~/Views/Shared/_Layout.cshtml";
}
<html>

    <head><title>首页</title></head>
    <body>
   
        这是首页
    </body>
</html>
```

通过`Layout`这个属性指定了所使用的布局页面的路径。

问题：假如我们网站中所有页面都需要使用上面定义的布局页面，如果采用上面的使用方式，需要再每个视图文件中进行添加比较麻烦。

我们可以在`_ViewStart.cshtml`中使用`Layout`，因为`_ViewStart.cshtml`文件在我们访问任何视图的时候，都会加载。

`_ViewStart.cshtml`文件中的代码修改如下：

```html
@{
    Layout = "~/Views/Shared/_Layout.cshtml";
}
<h1>ViewStart页面</h1>

```

可以看到任何一个视图页面都添加了布局页面。

问题：如果`UserInfo`控制器中的`Index`方法对应的`Index.cshtml`视图文件不需要布局视图了，应该怎样处理呢?

修改`Views/UserInfo/Index.cshtml`文件中的代码：

```html
@{
    Layout = null;
}

<h1>用户管理页面</h1>
```

将`Layout`赋值为`null`.

`http://localhost:5099/userInfo`

展示的内容中没有布局视图中的内容了。

### 2.5 视图导入

我们在`Razor`视图中可以写`c#`代码，在使用一些类创建对象的时候，我们需要导入类所在的命名空间。

如果有一些类是经常使用的，这样在每个视图文件中都导入命名空间，这种写法就比较复杂了。

所以，我们可以将公共的命名空间写到`_ViewImports.cshtml`文件中，这个文件就是视图导入文件。

该文件也是要放在`Views`目录下面的，并且文件名是不能修改的。

选中`Views`目录，右击，在弹出的快捷菜单中选择`添加--新建项`，在弹出的窗口中搜索`导入`，就可以搜索到`Razor视图导入`这一项。

这时候，就会在`Views`目录下面创建`_ViewImports.cshtml`这个文件。

下面进行测试

新创建一个类库项目`Common`,在该类库项目中创建一个类`Until`类。在该类下面创建一个`Test`方法。

```c#
 public class Until
    {
        public string Test()
        {
            return "Test";
        }
    }
```

在创建的`MVC`项目中引入上面创建的`Common`类库。

在`Views/UserInfo/Index.cshtml`文件中可以调用`Test`方法，如下所示：

```c#
@{
    Layout = null;
}
@using Common
@{
    Until u = new Until();
   
}
<h1>用户管理页面:@u.Test()</h1>
```

这里导入了`Common`这个命名空间，然后创建了`Until`对象，下面调用该对象中的`Test`方法，打印该方法的返回值。

`@{ }`表示的是一个代码段。

`@`：表示的是直接输出对应的内容。

`Razor`语法:`https://learn.microsoft.com/zh-cn/aspnet/web-pages/overview/getting-started/introducing-razor-syntax-c`

`后面还会介绍Razor`语法。

运行程序发现没有问题。如果在其他视图中调用`Test`方法，也需要导入命名空间，比较麻烦。

这里，我们把导入命名空间的代码写到`_ViewImports.cshtml`文件中。

```c#
@using Common
```

`Views/UserInfo/Index.cshtml`文件中,不需要导入命名空间了，程序并没有出错。

在其他视图中也不需要导入`Common`命名空间，直接创建`Until`对象，调用`Test`方法。

```c#
@{
    Until u = new Until();
}
<h1>
    About页面 @u.Test()
</h1>
```

### 2.6 模型创建

在`MVC`中`Model`模型表示的就是视图要展示的数据，所以我们一般也叫做`ViewModel`.

在`MVC`中创建`Models`文件夹，在该文件夹下面创建一个`UserInfo.cs`类

```c#
 public class UserInfo
    {
        public int Id { get; set; }
        public string? Name { get; set; }
        public string? Email { get; set; }
    }
```

在控制器对应的方法中，就可以使用使用上面定义的`UserInfo`类了。

```c#
public class UserInfoController : Controller
    {
        public IActionResult Index()
        {
            UserInfo userInfo = new UserInfo { Id = 1, Name = "张三", Email = "zhangsan@126.com" };
            return View();
        }
    }
```

问题：怎样将数据返回给视图进行展示呢？

我们后面进行讲解。

### 2.7 `Action`方法

控制器中的方法返回的类型是`IActionResult`，是一个接口。对应的有很多的类实现了该接口。

默认的`View方法`对应的类型是`ViewResult`，它最终实现了`IActionResult`接口。

`ViewResult`表示返回的是一个视图。除了返回视图，还可以返回什么类型的内容。

![](images\Action返回类型.png)

以上是最常用的，其实`Asp.net core MVC`中支持的有十几中返回的类型。

下面看一下`RedirectToActionResult`

```c#
public IActionResult Details()
        {
          //  return RedirectToAction("Index"); // 跳转到当前控制器下的Index方法
       	 return RedirectToAction("Index","Home"); // 跳转到Home控制器下的`Index`方法
        }
```

输入地址`http://localhost:5099/userInfo/details`进行测试。

```c#
 public IActionResult Details()
        {
            /* return RedirectToAction("Index","Home");*/
            return Redirect("/home/index");

        }
```

上面通过`Redirect`方法进行跳转，指定跳转到的路径。

```c#
public IActionResult Details()
        {
            /* return RedirectToAction("Index","Home");*/
            /*return Redirect("/home/index");*/
            List<UserInfo> users = new List<UserInfo> 
            {
               new UserInfo(){
                   Id = 1,
                Name = "张三",
                Email = "zhangsan@126.com"},
               new UserInfo()
               {
                    Id = 2,
                Name = "李四",
                Email = "lisi@126.com"
               }
            };
            return Json(users);

        }
```

输入地址`http://localhost:5099/userInfo/details`进行测试。

这里可以安装一个浏览器的插件`jsonview插件`，方便在浏览器中查看`json`格式。

```c#
  public IActionResult Details()
        {
            /* return RedirectToAction("Index","Home");*/
            /*return Redirect("/home/index");*/
            /* List<UserInfo> users = new List<UserInfo> 
             {
                new UserInfo(){
                    Id = 1,
                 Name = "张三",
                 Email = "zhangsan@126.com"},
                new UserInfo()
                {
                     Id = 2,
                 Name = "李四",
                 Email = "lisi@126.com"
                }
             };
             return Json(users);*/
            return Content("hello world"); // 返回一个字符串

        }
```

```c#
 public IActionResult Details()
        {
            /* return RedirectToAction("Index","Home");*/
            /*return Redirect("/home/index");*/
            /* List<UserInfo> users = new List<UserInfo> 
             {
                new UserInfo(){
                    Id = 1,
                 Name = "张三",
                 Email = "zhangsan@126.com"},
                new UserInfo()
                {
                     Id = 2,
                 Name = "李四",
                 Email = "lisi@126.com"
                }
             };
             return Json(users);*/
            /*  return Content("hello world");*/
            var stream = new MemoryStream(Encoding.ASCII.GetBytes("Hello World"));
     // 通过文件流下载
            return new FileStreamResult(stream, new MediaTypeHeaderValue("text/plain"))
            {
                FileDownloadName = "test.txt" // 下载后文件的名称
            };

        }
```

`MediaTypeHeaderValue`指定下载文件的类型。注意该类的命名空间：`using Microsoft.Net.Http.Headers;`

```c#
public FileResult DownloadFile()  
{  
     return File("/Files/File Result.pdf", "text/plain", "File Result.pdf");  
}  

public FileContentResult DownloadContent()  
{  
            var myfile = System.IO.File.ReadAllBytes("wwwroot/Files/FileContentResult.pdf");  
            return new FileContentResult(myfile, "application/pdf");  
}  
```

### 2.8 `Razor`视图

```c#
<h1>
    @{
        var i = 1;
        var j = 2;
        var sum = i + j;
        @sum
    }
</h1>
```

```c#
 @{
        List<string> list = new List<string>();
        list.Add("hello");
        list.Add("abc");
        list.Add("ddd");
       
    }
    <ul>
            
        @foreach(string s in list)
        {
            <li>@s</li>
        }
      
    </ul>
```

以上是循环的写法

判断的写法：

```c#
 <ul>
            
        @foreach(string s in list)
        {
            @if (s.Contains("a"))
            {
                <li>@s</li>
            }
        
        }
      
    </ul>
```

`@Razor`视图使用不多。

### 2.9 视图传值

 可以将控制器中的数据，传递给视图中进行展示。

 **(1) `ViewData`方式传值**

```c#
public IActionResult ShowUserList()
        {
            List<UserInfo> users = new List<UserInfo>
            {
                new UserInfo { Id = 1,Name="zhangsan",Email="zhangsan@126.com"},
                new UserInfo { Id = 2,Name="lisi",Email="lisi@126.com"},
                new UserInfo { Id = 3,Name="wangwu",Email="wangwu@126.com"}
            };
            ViewData["UserList"] = users; // 
            return View();
        }
```

针对`ShowUserList`方法创建视图

在视图中的代码如下所示：

```c#
@using WebApplication1.Models; // 导入了命名空间

<table>
    <tr>
       
            <th>编号</th>
            <th>姓名</th>
            <th>邮箱</th>
     
    </tr>
    @foreach (var student in (List<UserInfo>)ViewData["UserList"]!) // 将ViewData中的数据类型转换成List
    {
        <tr>
            <td>
                @student.Id
            </td>
            <td>
                @student.Name
            </td>
            <td>
                @student.Email
            </td>
        </tr>
    }

</table>
```

**(2)`ViewBag`** 

`ViewBag`本质上就是`ViewData`，只是多了层`Dynamic`,个人根据自己的习惯选择`ViewBag,ViewData`.

```
了解什么是Dynamic动态类型首先我们了解静态类型，在我们平时定义一个int i=1就是静态类型，静态类型就是我们在没有编译的时候已经明确的知道他是一个int类型，动态语言是我们在运行时才会知道的类型。所以我们在编写动态类型的时候是无法使用vs的智能提示，因为编译器也不知道他是一个什么类型。该类型的作用是绕过编译时类型检查

```

```c#
 public IActionResult ShowUserList()
        {
            List<UserInfo> users = new List<UserInfo>
            {
                new UserInfo { Id = 1,Name="zhangsan",Email="zhangsan@126.com"},
                new UserInfo { Id = 2,Name="lisi",Email="lisi@126.com"},
                new UserInfo { Id = 3,Name="wangwu",Email="wangwu@126.com"}
            };
            ViewBag.UserList = users; // 这里的UserList是任意指定的
            return View();
        }
```

视图中数据的展示

```c#
  @foreach (var student in ViewBag.UserList!) // 这里不需要进行类型的转换。
    {
        <tr>
            <td>
                @student.Id
            </td>
            <td>
                @student.Name
            </td>
            <td>
                @student.Email
            </td>
        </tr>
    }
```

**(3) `ViewModel`传值**

```c#
public IActionResult ShowUserList()
        {
            List<UserInfo> users = new List<UserInfo>
            {
                new UserInfo { Id = 1,Name="zhangsan",Email="zhangsan@126.com"},
                new UserInfo { Id = 2,Name="lisi",Email="lisi@126.com"},
                new UserInfo { Id = 3,Name="wangwu",Email="wangwu@126.com"}
            };
           /* ViewBag.UserList = users;*/
            return View(users); // 这里将数据做我了View`方法的参数`
        }
```

视图进行介绍

```c#
@using WebApplication1.Models;
@model List<UserInfo> // 指定了数据类型，一定要与控制器中View方法的参数类型保持一致,注意model是小写
<table>
    <tr>
       
            <th>编号</th>
            <th>姓名</th>
            <th>邮箱</th>
     
    </tr>
    @foreach (var student in Model) // Model的类型就是 List<UserInfo>,注意：这里的Model的首字母是大写的。
    {
        <tr>
            <td>
                @student.Id
            </td>
            <td>
                @student.Name
            </td>
            <td>
                @student.Email
            </td>
        </tr>
    }

</table>
```

`ViewModel`就是视图要展示的数据，视图展示什么数据，我们就给其传递相应的数据。

使用`ViewModel`的时候，在输出数据的时候是智能提示的（`@student.Id`，这里有智能提示）,而`ViewBag`是没有的。

关于`View`这个方法，我们在这里再稍微强调一下：

`View`方法是有不同的重载，如果不给改方法传递参数,表示呈现当然`方法`对应的视图页面。

下面看一下`View`方法的另外一种重载的写法：

```c#
 public IActionResult ShowUserList()
        {
          /*  List<UserInfo> users = new List<UserInfo>
            {
                new UserInfo { Id = 1,Name="zhangsan",Email="zhangsan@126.com"},
                new UserInfo { Id = 2,Name="lisi",Email="lisi@126.com"},
                new UserInfo { Id = 3,Name="wangwu",Email="wangwu@126.com"}
            };*/
           /* ViewBag.UserList = users;*/
            return View();
        }
        public IActionResult Test()
        {
            List<UserInfo> users = new List<UserInfo>
            {
                new UserInfo { Id = 1,Name="zhangsan",Email="zhangsan@126.com"},
                new UserInfo { Id = 2,Name="lisi",Email="lisi@126.com"},
                new UserInfo { Id = 3,Name="wangwu",Email="wangwu@126.com"}
            };
            return View("ShowUserList",users);
        }
```

这里我们在`UserInfo`这个控制器中，又创建了一个`Test`方法，在该方法中创建了`List`集合。

然后`View`方法中第一个参数是字符串`ShowUserList`,表示展示的是`ShowUserList`这个方法对应的视图，并且给改视图中传递了`List`集合中的数据。

这样在`ShowUserList`这个方法中就没有必要创建`List`集合了。

在浏览器的地址栏中输入:`http://localhost:5099/userInfo/test`

会访问`UserInfo`控制器中的`test`方法，但是最终在页面中展示的是`ShowUserList`方法对应的视图。这里我们并没有创建`Test`视图。

这种方式简单了解一下

## 3、  `http`请求

###   3.1  表单提交方式

在这一小节中，我们来看一下表单提交。

在`UserInfoController.cs`中创建一个`ShowForm`方法

```c#
 public IActionResult ShowForm()
        {
            return View();
        }
```

对应的视图

```html
<form method="post" action="/UserInfo/AddForm">
   用户名： <input type="text" name="username" autocomplete="off"/>
   密码：<input type="password" name="userpwd"/>
   <input type="submit" value="登录"/>
</form>
```

这里采用`post`请，请求的地址是`/UserInfo/AddForm`,注意：表单元素一定要添加`name`属性，服务端通过该属性接收用户在表单中输入的数据。

下面在`UserInfo`控制器中创建`AddForm`这个方法来接收表单提交过滤的数据。

```c#
  public IActionResult AddForm()
        {
            var userName = Request.Form["username"];
            var password = Request.Form["userPwd"];
            if(userName=="admin" && password == "123")
            {
                return Content("登录成功");
            }
            else
            {
                return Content("用户名密码错误");
            }
        }
```

这里通过`Request.Form`进行接收，方括号中的内容是表单元素`name`属性的值。

如果表单以`get`方式进行提交，应该怎样进行接收呢？

```c#
<form method="get" action="/UserInfo/AddForm">
   用户名： <input type="text" name="username" autocomplete="off"/>
   密码：<input type="password" name="userpwd"/>
   <input type="submit" value="登录"/>
</form>
```

```c#
 public IActionResult AddForm()
        {
            var userName = Request.Query["username"];
            var password = Request.Query["userPwd"];
            if(userName=="admin" && password == "123")
            {
                return Content("登录成功");
            }
            else
            {
                return Content("用户名密码错误");
            }
        }
```

这里通过`Request.Query`来进行接收。

`Get`请求与`Post`请求的区别？

```
get请求发送数据的时候，数据会挂在URL的后面，并且在URL后面添加一个“?”，"?"后面是数据。这样会导致发送的数据回显在浏览器的地址栏上。（get请求在“请求行”上发送数据）所以，需要向服务器发送安全性要求比较高的数据的时候，例如登录，不能使用get请求。

 post请求发送数据的时候，在请求体当中发送。不会回显到浏览器的地址栏上。也就是说post发送的数据，在浏览器地址栏上看不到。（post在“请求体”当中发送数据）
 
     get请求只能发送普通的字符串。并且发送的字符串长度有限制，不同的浏览器限制不同。这个没有明确的规范。
    get请求无法发送大数据量。
    post请求可以发送任何类型的数据，包括普通字符串，流媒体等信息：视频、声音、图片。
    post请求可以发送大数据量，理论上没有长度限制。
    
 get请求比较适合从服务器端获取数据。
 post请求比较适合向服务器端传送数据。
 
  get请求支持缓存。
   任何一个get请求最终的“响应结果”都会被浏览器缓存起来。
   实际上，你只要发送get请求，浏览器做的第一件事都是先从本地浏览器缓存中找，找不到的时候才会去服务器上获取。这种缓存机制目的是为了提高用户的体验。
   
      post请求不支持缓存
        post请求之后，服务器“响应的结果”不会被浏览器缓存起来。因为这个缓存没有意义。
        
        
     GET请求和POST请求如何选择，什么时候使用GET请求，什么时候使用POST请求？
    怎么选择GET请求和POST请求呢？衡量标准是什么呢？你这个请求是想获取服务器端的数据，还是想向服务器发送数据。如果你是想从服务器上获取资源，建议使用GET请求，如果你这个请求是为了向服务器提交数据，建议使用POST请求。
    大部分的form表单提交，都是post方式，因为form表单中要填写大量的数据，这些数据是收集用户的信息，一般是需要传给服务器，服务器将这些数据保存/修改等。
    如果表单中有敏感信息，还是建议适用post请求，因为get请求会回显敏感信息到浏览器地址栏上。（例如：密码信息），`post`只是相对安全
    做文件上传，一定是post请求。要传的数据不是普通文本。
    其他情况都可以使用get请求。
    不管你是get请求还是post请求，发送的请求数据格式是完全相同的，只不过位置不同，格式都是统一的：
        name=value&name=value&name=value&name=value     
```

不光有`GET,Post`请求，还有`delete,put`请求等，后面在进行讲解。

### 3.2 `http`协议

不管是浏览器器向服务器发送数据，还是服务器向浏览器返回数据，走的协议是`http`无状态协议(是应用层协议)。

``

```
  什么是协议？
协议实际上是某些人，或者某些组织提前制定好的一套规范，大家都按照这个规范来，这样可以做到沟通无障碍。

协议就是一套规范，就是一套标准。由其他人或其他组织来负责制定的。

我说的话你能听懂，你说的话，我也能听懂，这说明我们之间是有一套规范的，一套协议的，这套协议就是：中国普通话协议。我们都遵守这套协议，我们之间就可以沟通无障碍。

在网络中，数据的相互传递也要遵循相应的协议。
简单理解：数据的组织形式就是协议。
```

**`什么是Http协议`？**

 HTTP协议：是`W3C`制定的一种**超文本传**输协议，规定了浏览器和服务器之间数据传输的规则

```
（通信协议：发送消息的模板提前被制定好。）
 W3C：

        万维网联盟组织
        负责制定标准的：HTTP HTML4.0 HTML5 XML DOM等规范都是W3C制定的。
       
 什么是超文本？

        超文本说的就是：不是普通文本，比如流媒体：声音、视频、图片等。
        HTTP协议支持：不但可以传送普通字符串，同样支持传递声音、视频、图片等流媒体信息。
  Http协议特点：
       第一： 基于TCP协议：面向链接，安全
       第二： 基于请求-响应模型的：一次请求对应一次响应
       第三：http协议是无状态协议.
    
        
```

```
 
 http协议一大特点就是无状态性： 每当有新的请求发送时,就会有对应的新响应产 生。协议本身并不保留之前一切的请求或响应报文的信息。这是为了更快地处理大量事务,确保协议的可伸缩性,而特意把HTTP协议设计成 如此简单的。可是,随着Web的不断发展,因无状态而导致业务处理变得棘手 的情况增多了。比如,用户登录到一家购物网站,即使他跳转到该站的 其他页面后,也需要能继续保持登录状态。针对这个实例,网站为了能 够掌握是谁送出的请求,需要保存用户的状态
```

**`HTTP`协议包括的内容**

总体上包括`请求协议`和`响应协议`（所以说`http`协议是一个请求响应的协议）

```
 请求协议

     浏览器 向 WEB服务器发送数据的时候，这个发送的数据需要遵循一套标准，这套标准中规定了发送的数据具体格式（发送的数据我们也叫 做请求报文）。
响应协议
     WEB服务器 向 浏览器发送数据的时候，这个发送的数据需要遵循一套标准，这套标准中规定了（服务器返回给浏览器的数据也叫响应报 文）
```

**请求协议的组成**

![](images\图片1.jpg)

**请求报文**

通过`谷歌`浏览器中的`network`中的`Headers`来进行查看。

下面我们来看一下请求头（在`get`请求中没有请求体，在`post`请求中会有请求体）



**`**General**`:**

```
通用头即可以包含在HTTP请求中，也可以包含在HTTP响应中。通用头的作用是描述HTTP协议本身。

Request URL：请求地址
Request Method:请求方法
Status Code：状态码
Remote Address:Remote Address 来自 TCP 连接，表示与服务端建立 TCP 连接的设备 IP
Referrer-Policy：控制请求头中referrer的内容
```

**`Request Headers`**(请求头)

```
Accept： 表明客户同端可接受的请求回应的媒体类型范围列表
Accept-Encoding：客户端所能识别的编码压缩格式
Accept-Language：客户端所能识别的语言
User-Agent：表明用户所使用的浏览器标识，主要用于统计的目的；
Connection：keep-alive 长连接
```

**将登录表单，修改成`post`请求，查看请求体。**(通过`Payload`选项查看)

**响应报文**

![](images\图片2.jpg)

**`Response Headers`**

```
Content-Type：服务端所返回的数据体的内容类型，如：“Content-Type: text/html; charset=gb2312
Date: Fri, 24 Mar 2023 03:47:08 GMT
Server: Kestrel //服务端 务端返回的用于标识自己的一些信息
Transfer-Encoding: chunked //服务端向客户端传输数据所采用的传输模式(仅在HTTP1.1中出现)
// 分块传输编码（Chunked transfer encoding）是超文本传输协议（HTTP）中的一种数据传输机制，允许HTTP由网页服务器发送给客户端应用（ 通常是网页浏览器）的数据可以分成多个部分。分块传输编码只在HTTP协议1.1版本（HTTP/1.1）中提供。
```

**`Response`**

​    响应体，通过`Resopnse`选项查看

**Status Code**（状态码）

前面我么看到了状态码是200，表示服务端成功了处理了这次浏览器的请求

![](images\3_r.jpg)

```
403(Forbidden) 对请求资源的访问被服务器拒绝了，一般是未获得文件系统的访问授权，问权限出现某些问题。
404(Not Found) 浏览器地址错误。服务器找不到对应资源。
```

![](images\19.png)







### 3.3 `https`简介

  `http`协议传输的数据都是没有加密的，为了保证数据能够加密传输，网景公司涉及了`SSL(Secure Sockets Layer)协议`用于对`HTTP`协议传输的数据进行加密。从而诞生了`HTTPS`。现在的`HTTPS`都是用的`TLS`（`Transport Layer Security·`）协议。

```
在SSL/TLS出现之前，很多应用层协议（http、ftp、smtp等）都存在着网络安全问题，例如大家所熟知的http协议，在传输过程中使用的是明文信息，传输报文一旦被截获便会泄露传输内容；传输过程中报文如果被篡改，无法轻易发现；无法保证消息交换的对端身份的可靠性。为了解决此类问题，人们在应用层和传输层之间加入了SSL/TLS协议。


TLS（Transport Layer Security，安全传输层)，TLS是建立在传输层TCP协议之上的协议，服务于应用层，它的前身是SSL（Secure Socket Layer，安全套接字层），它实现了将应用层的报文进行加密后再交由TCP进行传输的功能。

```

**`HTTPS`默认端口号是`443`,`http`协议默认端口号是80.**

为什么要使用`https`协议：

`HTTP`请求过程中，客户端与服务器之间没有任何身份确认的过程，数据全部明文传输，“裸奔”在互联网上，所以很容易遭到黑客的攻击

![](images\21.jpg)

可以看到，客户端发出的请求很容易被黑客截获，如果此时黑客冒充服务器，则其可返回任意信息给客户端，而不被客户端察觉，所以我们经常会听到一词“劫持”.

而且黑客还可以劫持用户通过浏览器发送给服务器的一些敏感数据，例如：用户名和密码等。这样就非常的危险了。

所以说,`http`协议是不安全的，没有加密。

`https`协议：安全，对请求报文和响应报文做了加密。

为了防止上述现象的发生，我们想到的一个办法就是对传输的信息加密。（即使黑客截获，也无法破解）

我们可以使用:"对称加密"的方式来对传输的信息进行加密。

**所谓对称加密**：使用同一个密钥来对信息进行加密和解密。（从字面上解释，密钥是秘密信息的钥匙。掌握了密钥就可以获得保密的信息。具体来说，密钥是一组信息编码，它参与密码的“运算”，并对密码的“运算”起特定的控制作用）

![](images\4.png)

在上图中，把明文数据通过密钥1结合加密算法进行加密以后，生成的密文，如果需要进行解密，也 需要通过密钥1结合对应的加密算法进行解密。

**对称加密的特点：**

​      加密解密使用相同密钥

 	高效，适用于大量数据的加密场景，例如对视频文件进行加密，相比较于非对称加密来讲，效率要高。

​    算法公开，安全性取决于密钥大小，但密钥越大效率越低，需要在安全和效率中做权衡。

**对称加密的缺点**

算法本身是安全的，但是使用场景不够安全，因为加密和解密都是使用了同一个密钥。

   例如：客户端使用了对称加密以后，把请求报文加密以后，发送给服务端，服务端要进行解密，必须使用同一个密钥，所以说客户端必须要把密钥也要发送给服务端。在网络进行传输的过程中，黑客完全可以获取到秘钥，从而进行解密。

所以说，对称加密的使用场景不够安全。

**非对称加密**

使用能够**匹配的一对密钥**来**分别**对数据进行加密和解密。这两个密钥是公开密钥(`public key`,简称公钥)和私有密钥(`private key`简称私钥)。公钥可以分享给其它人，而私钥只能自己知道

```
公钥加密的数据，只有私钥可以解密
私钥加密的数据，只有公钥可以解密
如果是公钥可以解密的数据，那一定是私钥加密的
如果是私钥可以解密的数据，那一定是公钥加密的
```

算法：`RSA`,`ECC`,`Rabin`,`D-H`等。

特点：安全性高

缺点：加密复杂，效率低，耗时较长

使用场景：

​         (1) 加密：对数据进行加密
​         (2) 签名：证明数据是谁发的。

下面我们看一下：非对称加密用法

​    ![](images\8.png)

![](images\522.png)

以上就是非对称加密来实现对数据加密传递。

公钥是通过网络传输的，即使黑客知道也没有问题，因为通过公钥加密的内容，只能通过我的私钥进行解密。确保了数据的安全性。



关于非对称加密的第二个应用场景就是：私钥签名

![](images\812.png)

注意：`明文的hash`值作为明文的唯一标识。（`hash介绍：https://zhuanlan.zhihu.com/p/79978978`）

### 3.5 `https`原理

（1）下面来看一下`请求报文`与`响应报文`是怎样来进行数据的加密来保证 传输的安全性的。

![](images\20.png)

这里我们首先想到的就是使用对称加密算法：

浏览器使用自己的私钥把请求报文加密后，通过网络发送给服务器，服务器为了能够进行解密，浏览器需要把私钥也要传递给服务器。

这样就存在安全隐患，黑客完全可以截取私钥，进行数据的解密，完成数据的篡改。

（2）下面我们再来考虑使用非对称加密算法：

浏览器想把请求报文加密后发给服务器，就需要使用到服务器的公钥，所以在服务器端会生成公钥和私钥。

当服务器生成公钥以后，可以通过网络传递客户端，客户端接收到以后通过服务端发送过滤的公钥进行加密，加密后传递给服务端，服务端在通过自己的私钥进行解密。

但是这样做也有问题：服务器将公钥通过网络传递浏览器，那么黑客就可以截取服务器传递给浏览器的公钥，然后黑客在将自己的公钥发送给浏览器，那么这时候浏览器使用了黑客的公钥对请求包文进行了加密，然后向服务器进行发送，在通过网络进行发送的过程中，黑客可以截取到，截取到以后，黑客就可以使用自己的私钥来对加密后的请求包文件进行解密了。

![](images\618.png)

(3)

为了解决上面出现的这个问题，我们就需要让浏览器接受到服务端发送过来的公钥以后做一个判断，判断浏览器接受到公钥就是服务器发送的，而不是被黑客篡改的。

![](images\917.png)

这里需要一个认证机构，当浏览器接受到公钥以后，要去这个认证机构去验证一下是不是服务器发送的。

这个认证机构必须要有公信力才可以，当然，有很多大公司都认可的认证机构。当然，认证机构是比较多的，有一级也有二级，组织结构类似一颗树。

![](images\950.png)

服务器需要将生成的`公钥`以及服务器域名，认证时长等等服务器相关的信息，交给认证机构。

认证机构为了进行校验，它自己也会生成一个公钥和私钥。咱们自己使用的`windows`系统中其实默认已经保留了一级认证机构(跟节点)生成的公钥

![](images\555.png)

认证机构将公钥交给了用户的电脑以后，会使用自己的私钥对`服务器的公钥，服务器域名`等信息进行加密，生成服务器的证书。

把生成的证书交给服务器，服务器会存储该证书

![](images\949.png)

通过上图，我们可以看到认证机构生成的服务器证书，又交给了服务器，服务器将证书进行了保存。

当浏览器真正向服务器发送请求报文之前，会先向服务器要证书，服务器会将证书发送给浏览器，浏览器就获取到了服务器的证书。

我们知道服务器证书中包含了服务器公钥和服务器的域名。

浏览器既然已经获取到了服务器的证书（加密的），就可以进行解密了，怎样进行解密呢？

我们知道这里是通过认证机构的私钥加密生成服务器证书的，那浏览器就需要使用认证机构的公钥来解密服务器的证书。而机构的公钥已经存在用户的电脑中了。

这样，浏览器通过认证机构的公钥对接受到的服务器证书进行解密，得到了服务器公钥和服务器域名等信息，如下图所示：

![](images\011.png)

**浏览器能够通过机构公钥来对服务器证书进行解密，就说明服务器的证书就是通过认证机构通过私钥加密的。就说明服务器证书就是服务器发送的**。这样浏览器完成对服务器证书解密以后，获取到服务器公钥，这样浏览器就可以使用服务器公钥来对请求报文进行加密了。

但是，在前面我们说过非对称加密的缺点是:效率低，耗时较长.

如果请求报文比较大，那么在进行加密的时候，耗费的时间就会比较长。 这样会浏览器请求服务器以及得到服务器响应的时间变长，而导致用户长时间等待，但是关键问题是用户不愿意等待。

所以说，浏览器并不会直接使用服务器公钥对请求报文进行加密，就是担心请求 报文中数据太大。导致用户体验差。

问题是：怎样对比较大的数据进行加密，还要让其效率比较高呢？

使用对称加密。

这时候浏览器自己也会生成一个对称加密的密钥，我们也可以叫做会话密钥。

所谓的会话密钥的意思是：**只要浏览器与服务器所建立的请求响应链接的通道断掉了，这个会话密钥也就会丢弃。**

这样带来的一个问题就是：如果浏览器端使用会话密钥来对请求报文进行加密，就必须要将会话密钥发送给服务端，服务端才能够进行解密。这样又回到了以前所提出的问题：将会话密钥通过网络发送给服务器，也会被黑客所截获。

所以说这里，浏览器不能直接将会话密钥发送给服务器，而是通过浏览器所获取到的**服务器公钥**来对会话密钥来进行加密，然后发送给服务器，服务器接受到以后，可以使用服务器的私钥来进行解密，这样服务器就可以获取到浏览器的会话密钥了。

![](images\022.png)

如上图所示：在浏览器中会生成对称加密的密钥（会话密钥），然后与服务器公钥进行加密，加密后的会话密钥通过网络发送给服务器，

服务器就会接受到浏览器发送过滤的加密后的会话密钥（实际就是对称加密的密钥）。由于会话密钥是通过服务器公钥进行加密的，所以在服务器接受到加密后的会话密钥以后，就可以使用服务器自己的私钥来进行解密。这样服务器就会得到会话密钥了。

如下图所示：

![](images\548.png)

现在浏览器端有对称加密的密钥（会话密钥），服务器端也有浏览器所生成的对称加密的密钥。

所以下面浏览器端就可以使用对称加密的方式来对请求报文进行加密了，这样提升了速度。然后在将加密后的内容发送服务器，服务器使用浏览器发送过来的会话密钥（称加密的密钥）来对请求报文进行解密。

同样，服务器也会使用浏览器的会话密钥来对响应报文进行加密，加密完以后，返回给浏览器，浏览器会使用自己的会话密钥对响应报文进行解密。

这样浏览器与服务器整个请求响应的过程传递的报文数据都是加密后的了。

### 3.6：`HttpContext`上下文

线程内唯一对象。

所谓`HttpContext`上下文：其实就是交待了当前请求的环境信息，当前上下文中包含了你的请求信息(`request`)与响应信息`Response`,也就是当前请求的来龙去脉。

通过前面的学习，我们知道，接收表单中发送过来的数据，可以通过`Request`来进行接收，将响应报文返回到客户端的时候，可以使用`Response`.

`Request`与`Response`都是来自于`HttpContext`这个对象中。

在这一小节中，我们来讨论一下关于`HttpContext`对象的创建。

在`控制器`中可以直接获取`HttpContext`。为什么还要创建呢？

因为在`ControllerBase`这个父类中定义了一个`HttpContext`类型的属性叫做`HttpContext`.

所以在控制器中可以使用`HttpContext`.

但是在其他的一些类中也需要使用`HttpContext`来获取请求的报文数据，就需要创建了。

例如：在项目中创建一个`Services`文件夹，假设该文件夹中存放的都是业务类。

在该文件夹中创建接口`IUserInfoService.cs`，代码如下所示：

```c#
 public interface IUserInfoService
    {
        public List<UserInfo> GetUserList();
    }
```

创建`UserInfoService.cs`类

```c#
 public class UserInfoService : IUserInfoService
    {
        public List<UserInfo> GetUserList()
        {
            HttpContext httpContext = new DefaultHttpContext();

            return null;
        }
    }
```

假如在`GetUserList`方法中，需要使用`HttContext`，这里我们可以将其创建出来。

但是问题是，这里我们这里创建出来的`HttpContext`对象，能否获取到浏览器发送的请求报文数据吗？

获取不到。因为这里所创建的`HttpContext`对象与发送请求的时候所创建的`HttpContext`对象没有任何的关系。

怎样解决这个问题呢？

第一种方式：既然在控制器对应的方法中可以获取到带有请求报文信息的`HttpContext`对象，那么我们将其作为参数传递到`GetUserList`方法中就可以了。

```c#
 public interface IUserInfoService
    {
        public List<UserInfo> GetUserList(HttpContext context);
    }
```

接口中声明的方法`GetUserList`中添加了参数。

```c#
public class UserInfoService : IUserInfoService
    {
        public List<UserInfo> GetUserList(HttpContext context)
        {
            var str = context.Request.Query["msg"];

            return null;
        }
    }
```

具体实现中，我们通过`Request.Query`方式接收通过地址栏中传递过来的参数`msg`

下面修改`UserInfoController.cs`控制中的代码：

```c#
   public IActionResult GetMsg()
        {
            IUserInfoService userInfoService = new UserInfoService();
            userInfoService.GetUserList(HttpContext);
            return Content("ok");
        }
```

在业务对应的`GetUserList`方法中打上断点，测试看一下能否接收到数据。

```
http://localhost:5099/userInfo/getmsg?msg=abc
```

输入以上的地址进行测试，发现可以。



第二种方式：

使用`依赖注入`的方式来创建`HttpContext`

先修改`IUserInfoService`接口中 的代码

```c#
public interface IUserInfoService
    {
        public List<UserInfo> GetUserList();
    }
```

这里定义的方法中不需要参数。

这里我们指定的的接口是`IHttpContextAccessor`,该接口提供了对当前`HttpContext`访问的的权限。

```c#
public class UserInfoService : IUserInfoService
    {
        private readonly IHttpContextAccessor _httpContextAccessor;
        public UserInfoService(IHttpContextAccessor _httpContextAccessor)
        {
            this._httpContextAccessor = _httpContextAccessor;
        }
        public List<UserInfo> GetUserList()
        {
            var str = _httpContextAccessor.HttpContext?.Request.Query["msg"];

            return null;
        }
    }
```

这里我们需要完成对`IHttpContextAccessor`接口的注入。

下面修改`Program.cs`文件中的代码：

```c#
builder.Services.AddControllersWithViews();

/*builder.Services.AddSingleton<IHttpContextAccessor,HttpContextAccessor>();*/

builder.Services.AddHttpContextAccessor(); // 这里将IHttpContextAccessor的添加到了容器中
builder.Services.AddScoped<IUserInfoService, UserInfoService>(); //这里将业务类也添加到容器中，这里生命周期是Scoped，也就是每一次Web请求都会创建一个UserInfoService对象。

var app = builder.Build();
```

下面返回到`UserInfoController.cs`

```c#
   public class UserInfoController : Controller
    {
        private readonly IUserInfoService userInfoService;
        public UserInfoController(IUserInfoService userInfoService) { 
          this.userInfoService = userInfoService;
        }
        
```

完成了`UserInfoService`的注入

```c#
  public IActionResult GetMsg()
        {
            /*  
              IUserInfoService userInfoService = new UserInfoService();*/
            /*  userInfoService.GetUserList(HttpContext);*/
            userInfoService.GetUserList();
            return Content("ok");
        }
```

在`GetMsg`方法中调用`GetUserList`方法。

打上断点，输入地址进行测试。

## 4、模型绑定

我们知道，不管是`get`请求还是`post`请求，在控制器的方法中，我们需要通过`Request`方式来进行接收。

当然，我们可以通过模型绑定的方式来简化接收的过程。

如下代码所示：

在`About.cshtml`视图中添加如下链接：

```c#
    <a href="/userInfo/detail/2">详情</a>
```

我们可以看到这链接是符合路由规则的。

在`UserInfoController.cs`控制器中创建`detail`方法，来接收参数2.

代码如下所示：

```c#
   public IActionResult Detail(int id)
        {
           
            return Content("hello"+id);
        }
```

这里会自动将数字2，传递给参数`id`.（这里参数的名字一定要与路由规则中定义的表示参数的名字保持一致）

这是最简单的一种模型绑定的方式。

### 4.1 `Model`自动绑定

视图中表单标签的`name`属性与`Model`对象中的属性如果名称一样，则会自动绑定(`Model-Binding`).

自动绑定底层原理使用的是反射的技术。

在`Models`中添加两个实体类，如下所示

```c#
namespace WebApplication1.Models
{
    public class Product
    {
        public int Id { get; set; }
        public string? ProductName { get;set; }
        public decimal Price { get; set; }
        public Category? ProudctCategory { get; set; }
    }
}

```

以上是`Product`商品实体类

```c#
  public class Category
    {
        public int Id { get; set; } 
        public string? CategoryName { get; set; }
    }
```

上面创建的是`Category`这个实体类

创建`ProductController.cs`这个控制器

```c#
 public class ProductController : Controller
    {
        public IActionResult Index()
        {
            return View();
        }
        public IActionResult Create()
        {
            List<Category> categories = new List<Category>();
            categories.Add(new Category() { Id = 1, CategoryName = "大家电" });
            categories.Add(new Category() { Id = 2, CategoryName = "小家电" });
            return View(categories);  
        }
     [HttpPost]
        public IActionResult Submit(Product product) // 注意product参数的类型
        {
          var pId = Request.Form["ProudctCategory"];
            var productName = product.ProductName;
            return Content("添加商品成功"+pId);
        }
    }
```

`create`方法中创建商品类别信息。并且交给对应的视图进行展示。

在`Submit`方法中接收`create`视图中表单提交过滤的数据。我们可以看到`Submit`方法的参数类型是`Product`.

这样在表单中输入的商品信息会自动填充到`product`这个参数中。

当商品类别编号，无法自动填充过来的时候，我们可以通过``Request.Form`来进行接收。

`create`方法对应的视图代码如下所示：（注意：表单元素中的`name`属性的值和实体类中的属性名字要保持一致）

```html
@using WebApplication1.Models;
@model List<Category>;
<form method="post" action="/product/submit">
    <table>
        <tr>
            <td>
                商品名称：<input type="text" name="ProductName"/>
            </td>

        </tr>
        <tr>
            <td>
                商品价格:<input type="number" name="Price" />
            </td>
        </tr>
       <tr>
            <td>
                商品分类：<select name="ProudctCategory">
                    @foreach (var category in Model)
                    {
                        <option value="@category.Id">@category.CategoryName</option>
                    }
                </select>
            </td>
        </tr>
        <tr>
            <td>
                <input type="submit" value="添加商品"/>
            </td>
        </tr>
    </table>
</form>
```

在`Submit`方法中打上断点进行测试。

### 4.2 特性绑定

**`BindAttribute`**

表示有选择性的绑定

绑定所有的属性(默认行为，所以这里可以不用添加`Bind`这个特性)

```c#
  public IActionResult Submit([Bind]Product product){
      
      return Content("ok");
  }
```

也可以指定，只绑定哪些属性

```c#
  public IActionResult Submit([Bind("Price")]Product product)
        {
  }
```

**`BindNeverAttribute`**

该属性作用在`Model`的属性上，表示此属性不应该被绑定。

```c#

    public class Product
    {
        [BindNever] // 表示Id永远不会被绑定
        public int Id { get; set; }
        public string? ProductName { get;set; }
        public decimal Price { get; set; }
      public Category? ProudctCategory { get; set; }
    }
```

**`BindRequiredAttribute`**

作用在`Model`的属性上，与`BindNever`刚好相反，表示某个属性必须要绑定。

当然，默认情况下，`Model`中的属性会进行绑定，所以一般不用添加`BindRequired`.

```c#
public class Product
    {
        [BindNever] // 表示Id永远不会被绑定
        public int Id { get; set; }
        public string? ProductName { get;set; }
        [BindRequired]
        public decimal Price { get; set; }
     public Category? ProudctCategory { get; set; }
    }
```

### 4.3  绑定来源

绑定来源最多的应用场景是后面所讲的`WebApi`

常用的绑定来源：表单域，请求正文(这个在`webapi`中应用)，路由参数，查询字符串参数，上传的文件

我们可以通过如下的属性来指定来源

`FromQuery`:从查询字符串中获取： `Request.Query`

`FromRoute`:从路由中获取数据: 	`Request.RouteValues`

`FromForm`:从表单域中获取值： `Request.Form`

`FromBody`--从请求正文中获取值：`Request.Body` (前端开发人员将数据封装到`body`)

`FromHeader`-从`Http`请求头中获取值：`Request.Headers`

注意：使用以上的方式的时候，一定要注意的一点就是不要将他们应用于每个操作方法的多个参数。如果有多个参数，请求多个参数封装到一个对象中(例如:`Product`就是封装的一个对象)。

```c#
public IActionResult Submit([FromQuery]Product,string productName,double price)
```

以上的写法中，`productName,price`有可能接收不到数据。

但是可以采用如下的写法：

```c#
public IActionResult Submit([FromQuery]Product,[FromHeaer]string productName)
```

**下面看一下`FromQuery`**

这里，我们先创建一个模型类`BindTest.cs`

```c#
namespace WebApplication1.Models
{
    public class BindTest
    {
        public int Id { get; set; }
        public string? Name { get; set; }
    }
}

```

在重新创建一个控制器来进行测试`BindController.cs`

```c#
using Microsoft.AspNetCore.Mvc;
using WebApplication1.Models;

namespace WebApplication1.Controllers
{
    public class BindController : Controller
    {
        public IActionResult Index([FromQuery]BindTest test) // 指定了FromQuery，从浏览器中获取参数
        {
            return Content(test.Name +","+test.Id);
        }

    }
}

```

浏览器中输入`http://localhost:5099/bind?id=1&name=zhangsan`

可以看到这里获取到了地址栏中传递过来的`id,name`参数的值。

**`FromBody`的使用**

`FromBody`一般应用在`WebApi`中。客户端如果是提交`json`数据的时候建议都加上`[FromBody]`

```
如果客户端提交的数据`Content-Type`不是`application/json`，会出错，如果要解决该错误，需要再接口上添加`[FromFrom]`
```

```c#
 public IActionResult BindBodyTest([FromBody] BindTest test)
        {
            return Json(test); // 这里我们返回的是JSON数据。
        }
```

下面通过`apifox`工具来进行测试

新创建一个接口测试。

这里输入服务端接口的地址，注意请求的方式是`post`请求。

```c#
{
    "id":"2",
    "name":"wangwu"
}
```

发送到服务端的数据是以上的`json`数据。

**`FromForm` 的使用**

使用表单数据绑定参数或者是属性。

```c#
 public class BindController : Controller
    {
       /* public IActionResult Index([FromQuery]BindTest test)
        {
            return Content(test.Name +","+test.Id);
        }*/
       public IActionResult BindBodyTest([FromBody] BindTest test)
        {
            return Json(test);
        }
     // 这里指定了[FromForm]
         public IActionResult BindFormTest([FromForm] BindTest test)
        {
            return Json(test);

        }

    }
```

在`apifox`工具中进行测试（`apifox`工具官方文档：`https://apifox.com/help/`）

![](images\212.png)

注意：这里选择了`form-data`

同时还要注意的一点就是：`FromForm`与`FromBody`不同点：

`FromForm`接收的是表单中的数据，所以类型是`application/x-www-form-urlencoded`或者是`form-data`(不仅发送表单中的文本数据，还可以进行上传),这里其实也是表单默认提交数据的类型。

`FromBody`表示客户端发送的是`json`数据。

**`FromRoute`使用**

这种方式是从路由中来获取数据。

```c#
  public IActionResult BindRouteTest([FromRoute] BindTest test)
        {
            return Json(test);
        }
```

在浏览器 中输入`http://localhost:5099/bind/bindroutetest/8`来进行 测试。

注意：这里输入的地址符合我们定义的路由规则，所以只能匹配到`id`

**`FromHeader`使用**

可以实现从请求头中获取数据。

```c#
   public IActionResult BinHeaderTest([FromHeader] BindTest test)
        {
            return Json(test);
        }
```

```c#
 public class BindTest
    {
        [FromHeader]
        public int Id { get; set; }
        [FromHeader]
        public string? Name { get; set; }
    }
```

这里为了能够接收到数据，需要给实体中的属性添加`[FromHeader]`特性

下面返回到`apifox`工具中进行测试

![](images\128.png)

注意这里不能传递中文，如果要传递中文需要通过`js`进行编码

## 5、文件上传与下载

### 5.1 单文件上传

官方文档:`https://learn.microsoft.com/zh-cn/aspnet/core/mvc/models/file-uploads?view=aspnetcore-2.2#upload-large-files-with-streaming`

`https://learn.microsoft.com/zh-cn/aspnet/core/mvc/models/file-uploads?view=aspnetcore-7.0`

在文件上传的时候，我们需要使用到`IFormFile`这个接口。

在项目中创建控制`UploadFileController.cs`，为`Index`方法创建对应的视图，在该视图中创建上传文件的表单。

```c#
        public IActionResult Index()
        {
            return View();
        }
```

```html
<form method="post" enctype="multipart/form-data" action="/UploadFile/SingleFileUp">
    <input type="file" name="file"/>
    <input type="submit" value="文件上传"/>
</form>
```

这里上传文件的方式是`post`,同时上传文件的编码方式是`multipart/form-data`

在`UploadFile`这个控制器中创建`SingleFileUp`这个方法。

```c#
 public async Task<IActionResult> SingleFileUp(IFormFile file) { 
        
          // 构建上传的文件名称
          string fileName = Guid.NewGuid().ToString()+"."+Path.GetExtension(file.FileName);
            // 构建文件存储的路径
            var filePath = Path.Combine(webHostEnvironment.ContentRootPath, "upload", fileName);
              Console.WriteLine("contentRootPaht = "+ webHostEnvironment.ContentRootPath);
            using (FileStream fileStream = new FileStream(filePath,FileMode.Create,FileAccess.Write))
            {
               await file.CopyToAsync(fileStream);
                return Content("上传成功");
            }

        }
```

`SingleFileUp`方法的参数类型是`IFormFile`这个接口类型。同时参数的名称是`file`.注意：这里的参数名称要与表单中文件上传域的`name`属性值保持一致

在构建上传的文件名称的时候，为了保证上传文件名称的唯一性，这里使用了`Guid`，当然也可以使用其他的方式。

下面构建存储的路径，这里进行了路径的拼接使用了`Path.Combine`方法。

这里需要获取物理路径

```c#
private readonly IWebHostEnvironment webHostEnvironment;
        public UploadFileController(IWebHostEnvironment webHostEnvironment)
        {
            this.webHostEnvironment = webHostEnvironment;
        }
```

这里注入了`IWebHostEnvironment`接口服务，该接口中包含了服务器的信息，例如：目录，网站名称的。

下面通过`FileStream`对象中的`CopyToAsync`方法完成了文件的上传操作。

当然，这里我们可以做一个判断，如果用户没有选择上传的文件，而是直接单击了上传按钮，这时候给出相应的错误提示。

当然，这种判断可以通过`js`来判断，但是服务端也要进行判断。这样更严谨。因为浏览器端可以禁用`js`.

```c#
 public async Task<IActionResult> SingleFileUp(IFormFile file) {
     // 这里添加了判断，如果`file`为null,表示表单中没有选择上传的文件。
            if (file !=null )
            {
                // 构建上传的文件名称
                string fileName = Guid.NewGuid().ToString() + "." + Path.GetExtension(file.FileName);
                // 构建文件存储的路径
                var filePath = Path.Combine(webHostEnvironment.ContentRootPath, "upload", fileName);
                Console.WriteLine("contentRootPaht = " + webHostEnvironment.ContentRootPath);
                using (FileStream fileStream = new FileStream(filePath, FileMode.Create, FileAccess.Write))
                {
                    await file.CopyToAsync(fileStream);
                    return Json(new { StatusCode = 200, Content = "上传成功" });
                }
            }
            else
            {
                return Json(new { StausCode = 505, Content = "请选择上传的文件" });
            }
        
          

        }
```

在上面的代码中，返回到浏览器的信息，我们修改了`Json`方法，目的就是返回`json`格式的数据。

但是，发现中文会出现乱码的形式。

针对这种情况，我们需要修改一下配置：

在`Program.cs`文件中，添加如下的配置：

```c#
// 在AddControllersWithViews()方法后面调用了AddJsonOptions方法，在该方法中完成了，`JSON`序列化的配置，使用的编码是`Unicode`，然后指定的范围是All,包含所有的编码方式。
builder.Services.AddControllersWithViews().AddJsonOptions(options =>
{
    options.JsonSerializerOptions.Encoder = JavaScriptEncoder.Create(UnicodeRanges.All);
});
```

同**时还要注意的一点就是一定要对上传的文件类型进行判断**，防止上传`.exe`等文件给服务器造成安全隐患。

### 5.2 文件上传大小限制

如果上传的文件过大，对服务器资源的消耗也会变大，所以在项目中一般会上传的文件大小做一定的限制。

```
对于 Kestrel 托管的应用，默认的最大请求正文大小为 30,000,000 个字节，约为 28.6 MB。 使用 MaxRequestBodySizeKestrel 服务器选项自定义此限制：
public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
        .UseStartup<Startup>()
        .ConfigureKestrel((context, options) =>
        {
            // Handle requests up to 50 MB
            options.Limits.MaxRequestBodySize = 52428800;
        });
```

```
IIS 服务器的请求报文的限制
默认的请求限制 (maxAllowedContentLength) 为 30,000,000 个字节，约为 28.6 MB。 在 web.config 文件中自定义此限制。 在下面的示例中，此限制设置为 50 MB（52,428,800 个字节）：
通过在 Startup.ConfigureServices 中设置 IISServerOptions.MaxRequestBodySize 来提高 HTTP 请求的最大请求正文大小。 在下面的示例中，此限制设置为 50 MB（52,428,800 个字节）：
services.Configure<IISServerOptions>(options =>
{
    options.MaxRequestBodySize = 52428800;
});
```

在`appsettings.json`配置文件中，指定上传文件的大小，例如:`2M`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "FileSizeLimit": 2097152 // 指定了文件上传的大小限制为2M
}

```

```c#
  private readonly IWebHostEnvironment webHostEnvironment;
        private readonly long fileSizeLimit; // 保存从配置文件中获取的文件大小限制
        public UploadFileController(IWebHostEnvironment webHostEnvironment,IConfiguration config)
        {
            this.webHostEnvironment = webHostEnvironment;
            // 获取从配置文件中指定文件的大小限制
            this.fileSizeLimit = config.GetValue<long>("FileSizeLimit");
            // Console.WriteLine("fileSizeLimit=" + fileSizeLimit);
        }
```

在`UploadFile`这个控制器中注入`ICofiguration`来获取配置文件中的信息

下面进行文件大小的判断

```c#
 public async Task<IActionResult> SingleFileUp(IFormFile file) {
            if (file !=null )
            {
                if(file.Length > fileSizeLimit){ // 进行文件大小的判断
                    return Json(new { StatusCode = 507, Content = "上传的文件最大只能是2M" });
                }
```

重启项目进行测试

### 5.3  多文件上传

在`UploadFileController`控制器中，创建`MoreUpload`方法，用于创建多文件上传的视图

```c#
  public IActionResult MoreUpload()
        {
            return View();    
        }
```

`MoreUpload.cshtml`视图文件中的代码如下所示：

```html
<form method="post" enctype="multipart/form-data" action="/UploadFile/MoreUpload">
    <input type="file" name="file"  multiple/>
    <input type="submit" value="文件上传" />
</form>
```

这里修改了`action`属性的取值，让其指向了`/UploadFile/MoreUpload`

并且给文件上传域添加了`multiple`属性，表示在弹出的文件选择框中，按住`ctrl`键，可以选择多个文件。

```c#
 [HttpPost] // 添加了HttpPost
        public async Task<IActionResult> MoreUpload(IFormFile[] file)   // file参数的名字一定要与文件上传域的名称保持一致，并且类型是`IFormFile`数组
        { 
            foreach(var photoFile in file)
            {
                string fileName = Guid.NewGuid().ToString() + "." + Path.GetExtension(photoFile.FileName);
                var filePath = Path.Combine(webHostEnvironment.ContentRootPath, "upload", fileName);
                using (FileStream fileStream = new FileStream(filePath, FileMode.Create, FileAccess.Write))
                {
                    await photoFile.CopyToAsync(fileStream);

                }

            }
            return Json(new { StatusCode = 200, Content = file.Length+"个文件上传成功" }); 

        }
```

由于这里我们接收文件的方法也叫做`MoreUpload`，与呈现视图的方法重名了，所以我们这里添加了`[HttpPost]`这个特性，表示只能接收`post`请求。

对应的参数`file`一定要文件上传域的`name`属性的值保持一致，并且它的类型是`IFormFile`这个数组。

下面遍历`数组`，每循环一次就上传一个文件。

重新生成项目进行测试。

### 5.4  文件上传与其他表单元素连用

文件上传并不是单独的使用，也是与其他的表单元素一块联用的,例如在添加商品的时候，顺便上传商品的图片

这里我们修改一下`Models/Product.cs`这个实体类

```c#
public class Product
    {
        [BindNever] // 表示Id永远不会被绑定
        public int Id { get; set; }
        public string? ProductName { get;set; }
        [BindRequired]
        public decimal Price { get; set; }
         public Category? ProudctCategory { get; set; }
        public IFormFile? ProductImage { get; set; } // 这里我们添加了一个ProductImage属性，类型是IFormFile接口
    }
```

`ProductImage`这个属性中存储的就是用户上传的图片文件。

下面修改`Views/Product/create.html`视图

```c#
@using WebApplication1.Models;
@model List<Category>;
<form method="post" action="/product/submit" enctype="multipart/form-data">
    <table>
        <tr>
            <td>
                商品名称：<input type="text" name="ProductName"/>
            </td>

        </tr>
        <tr>
            <td>
                商品价格:<input type="number" name="Price" />
            </td>
        </tr>
        <tr>
            <td>
                商品分类：<select name="ProudctCategory">
                    @foreach (var category in Model)
                    {
                        <option value="@category.Id">@category.CategoryName</option>
                    }
                </select>
            </td>
        </tr>
        <tr>
            <td>
                <input type="file" name="ProductImage" />
            </td>
        </tr>
        <tr>
            <td>
                <input type="submit" value="添加商品"/>
            </td>
        </tr>
    </table>
</form>
```

在上面的代码中添加了`enctype="multipart/form-data"`

同时添加了文件上传域

```html
<td>
                <input type="file" name="ProductImage" />
            </td>
```

注意：这个文件上传域的`name`属性一定要与`Product.cs`这个实体类中的`ProductImage`属性名字保持一致。

下面修改`ProductController.cs`这个控制器中的`submit`方法中的内容

```c#
 public async Task<IActionResult> Submit(Product product) // 这里参数的类型是Product类型，会进行模型的绑定
        {
          var pId = Request.Form["ProudctCategory"];
            var productName = product.ProductName;

            // 构建上传的文件名称
            // 注意：product.ProductImage属性中存储的是用户上传的文件信息
            string fileName = Guid.NewGuid().ToString() + "." + Path.GetExtension(product.ProductImage!.FileName);
            // 构建文件存储的路径
            var filePath = Path.Combine(webHostEnvironment.ContentRootPath, "upload", fileName);
            using (FileStream fileStream = new FileStream(filePath, FileMode.Create, FileAccess.Write))
            {
                // 注意：product.ProductImage属性中存储的是用户上传的文件信息
                await product.ProductImage.CopyToAsync(fileStream);

            }
            return Content("添加商品成功"+pId);
        }
```

不要忘记进行注入：

```c#
public class ProductController : Controller
    {

        private readonly IWebHostEnvironment webHostEnvironment;
       
        public ProductController(IWebHostEnvironment webHostEnvironment, IConfiguration config)
        {
            this.webHostEnvironment = webHostEnvironment;
           
            
        }
```

最后进行测试。

### 5.5  展示图片文件

在这小节中，我们看一下文件下载

在`UploadFileController.cs`控制器中添加一个方法，该方法呈现一个展示的视图页面。

```c#
 // 文件下载
        public IActionResult ShowDownFile()
        {
            return View();
        }
```

对应的`ShowDownFile`方法对应的视图代码，如下所示：

```html
<a href="/UploadFile/DownloadFile?filename=20a16e21-c89c-4250-8948-84b736139044.jpg">查看</a>
```

这里就是添加了一个下载的链接，指定了下载的文件名。

下面看一下`DownloadFile`方法的具体实现。在`UploadFile`控制器中创建该方法

```c#
 public async Task<IActionResult> DownloadFile(string filename)
        {
            var filePath = Path.Combine(webHostEnvironment.ContentRootPath, "upload", filename);
            var memoryStream = new MemoryStream();
            using (var stream = new FileStream(filePath, FileMode.Open))
            {
                await stream.CopyToAsync(memoryStream);
            }

            memoryStream.Position = 0;
            string fileExt =Path.GetExtension(filename);
            //获取文件的ContentType
            var provider = new FileExtensionContentTypeProvider();
            var type = provider.Mappings[fileExt];
            Console.WriteLine("type=" + type);
            return File(memoryStream,type,Path.GetFileName(filePath) );
        }
```

在上面的代码中，接收传递过来的要下载的文件名，然后拼接对应的路径。

读取下载的文件，将其读取到`memoryStream`内存流中。

读取完以后，让流的位置回到最开始。

下面获取上传的文件扩展名、然后创建`FileExtensionContentTypeProvider`对象，通过该对象中的`Mapping`方法结合下载文件的扩展名，可以获取要下载的文件的`Content-type`,也就是文件的类型。

然后通过`File`对内存流中的文件进行展示操作。



如果想要进行下载，修改如下代码：

```c#
 public async Task<IActionResult> DownloadFile(string filename)
        {
            // 找到文件，打开文件，将文件写到内存流中
            string filePath = Path.Combine(_environment.ContentRootPath, "wwwroot", "upload", filename);
            var stream = new MemoryStream();
            using (FileStream fileStream = new FileStream(filePath, FileMode.Open))
            {
                await fileStream.CopyToAsync(stream);
            }

            stream.Position = 0;
            /*string ext = Path.GetExtension(filename); // .jpg
            // 指定类型
            var provider = new FileExtensionContentTypeProvider();
            var type = provider.Mappings[ext]; // image/jpeg
            Console.WriteLine("type=" + type);*/
            // return File(stream, type);
            return new FileStreamResult(stream, new MediaTypeHeaderValue("image/jpeg"))
            {
                FileDownloadName = filename // 下载后文件的名称
            };
        }
```

注意:` MediaTypeHeaderValue`需要 导入`using Microsoft.Net.Http.Headers;`命名空间

## 6、模型校验（了解）

###   6.1 客户端校验

为了保证数据的正确性与严谨性，客户端与服务端都需要提供数据的校验

`.net core`中提供了一套自己的数据校验模式。(在实际开发中应用相对来讲比较少)

重新创建一个`MVC`项目进行演示，这里创建的是已经有`MVC`结构的项目

在`Models`文件夹中创建一个模型类

```c#
using System.ComponentModel.DataAnnotations;

namespace WebApplication2.Models
{
    public class UserInfoDTO
    {
        public int Id { get; set; }
        [Required(ErrorMessage ="请输入账号")]
        [StringLength(16,MinimumLength =3,ErrorMessage ="账号是3-16位")]
        public string? Account { get; set; }
        [Required(ErrorMessage ="请输入密码")]
        [StringLength(16,MinimumLength =6,ErrorMessage ="密码长度是6-16位")]
        public string? Pwd { get; set; }
        [Required(ErrorMessage ="请输入确认密码"),Compare("Pwd",ErrorMessage ="密码与确认密码不一致")]
        public string? ConfirmPwd { get; set; }
        [Required(ErrorMessage ="请输入昵称")]
        public string? NickName { get; set; }
        [Required(ErrorMessage ="请输入邮箱")]
        [RegularExpression("^[A-Za-z0-9\u4e00-\u9fa5]+@[a-zA-Z0-9_-]+(.[a-zA-Z0-9_-]+)+$",ErrorMessage ="邮箱格式错误")]
       public string? Email { get; set; }

    }
}

```

创建一个控制器器`UserInfo`，在该控制器中创建一个`create`方法，针对该方法创建一个视图

```c#
  public IActionResult Create()
        {
            return View();
        }
```

创建的视图如下所示：

```c#
@model UserInfoDTO // 引入实体类
@using (Html.BeginForm("CreateUser","UserInfo",FormMethod.Post,new {id="form1"}))
{
    <table>
        <tr>
            <td>
                @Html.Label("Account","账号")
            </td>
            <td>
                @Html.TextBoxFor(p=>p.Account,new{ autocomplete="off"})
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.Account) //展示错误信息
            </td>
        </tr>
        <tr>
            <td>
                @Html.Label("Pwd","密码")
            </td>
            <td>
                @Html.PasswordFor(p=>p.Pwd)
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.Pwd)
            </td>
        </tr>

        <tr>
            <td>
                @Html.Label("ConfirmPwd","重复密码")
            </td>
            <td>
                @Html.PasswordFor(p=>p.ConfirmPwd)
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.ConfirmPwd) 
            </td>
        </tr>
        <tr>
            <td>
                @Html.Label("NickName","昵称")
            </td>
            <td>
                @Html.TextBoxFor(p=>p.NickName,new{ autocomplete="off"})
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.NickName)
            </td>
        </tr>
        <tr>
            <td>
                @Html.Label("Email","邮箱")
            </td>
            <td>
                @Html.TextBoxFor(p=>p.Email,new{ autocomplete="off"})
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.Email)
            </td>
        </tr>
        <tr>
            <td>
                <input type="submit" value="添加"/>
            </td>
        </tr>
    </table>
}

    @section Scripts
    {
    <script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>

    }

```

在上面的代码中视图代码中，我们需要使用`HTML`的辅助标签。`TextBoxFor`会生成一个文本框，并且是强类型，关联实体类中某个具体的属性。

注意：这里还需要引入负责校验的`js`文件，并且一定要放在`@section Scripts`中。

启动项目进行测试(注意：这里一定要选择新创建的项目)

通过查看生成的`html`代码，我们就明白了以上校验的实现原理，就是给表单中的标签，添加了相应的属性，然后在`js`文件中会读取这些属性进行校验。

### 6.2 服务端校验

在上一小节中，我们实现的校验是客户端校验，这一小节我们来看一下服务端校验。

在讲解服务端校验以前，我们还需要对客户端校验做一下完善。

例如：校验错误信息，一般会展示为红色。

通过查看返回的`HTML`代码，我们知道了错误信息都是放在了`span`标签中的。

所以在`Create.cshtml`这个视图中添加对应的`css`样式就可以了，如下所示：

```c#
@model UserInfoDTO
<style> // 添加了样式
    table span{
        color:red;
    }
</style>
@using (Html.BeginForm("CreateUser","UserInfo",FormMethod.Post,new {id="form1"}))
{
```

下面看一下服务端校验

在`UserInfoController.cs`文件中创建`CreateUser`这个方法。

```c#
  public IActionResult CreateUser(UserInfoDTO userInfo)
        {
            // 只有当UserInfoDTO中属性全部通过了校验，IsValid属性才会为true
            if (ModelState.IsValid)
            {
                return Content("ok");
            }
            ModelState.AddModelError("","数据输入错误!!");//第一个参数是key,可以不用填写
            return View("Create",userInfo); // 如果服务端没有通过校验，重新展示`create`视图，同时把数据在传递到该视图中，这样不需要用户重新填写表单，用户体验性好。
        }
```

`AddModelError`方法中指定的是服务端的错误信息，怎样展示呢？

返回到`Create.cshtml`这个视图中，添加如下代码：

```c#
@using (Html.BeginForm("CreateUser","UserInfo",FormMethod.Post,new {id="form1"}))
{
    // 如果传递false,客户端校验的错误信息也会展示在这个位置,默认值是false/
    @Html.ValidationSummary(true)
```

这里可以添加`false`来进行演示一下。

这里打上断点，进行演示。

在输入正确的情况下，发现`IsValid`属性确实为`true`.

这里怎样演示`AddModelError`方法返回的服务端的错误信息呢？

这里，我们可以在添加一个业务，判断用户名是否重名。

修改后的`CreateUser`方法的代码如下所示：

```c#
public IActionResult CreateUser(UserInfoDTO userInfo)
        {
            // 只有当UserInfoDTO中属性全部通过了校验，IsValid属性才会为true
            if (ModelState.IsValid)
            {
                if (userInfo.Account == "admin")
                {
                    ModelState.AddModelError("", "用户名已经存在!!");
                    return View("Create", userInfo);
                }
                return Content("ok");
            }
            ModelState.AddModelError("","数据输入错误!!");
            return View("Create",userInfo);
        }
```

如果接收到的账号名是`admin`，这里给出一个“用户名已经存在的错误提示信息”。

https://docs.fluentvalidation.net/en/latest/aspnet.html

## 7、`Asp.net Core`中依赖注入的使用

在前面的课程中，我们主要是在控制台中演示了怎样使用依赖注入，在这一小节中，我们看一下怎样在`.net core mvc`中怎样使用依赖注入。

当然，我们也可以在`WinForm`中使用。也就是依赖注入可以应用到`.net core`的任何项目中。

在这一小节中，我们看一下在`Asp.net core mvc`项目中实现依赖注入与控制台中的区别。

第一：在`Asp.net core`项目中一般不需要自己创建`ServiceCollection,IServiceProvider`.在`Program.cs`的`builder.Build()`方法之前向`builder.Services`中注入。

第二：在`Controller`中可以通过构造方法注入服务。

在项目的跟目录下面创建`Test`目录

在该目录下面创建`TestAdd.cs`类。该类中的代码如下所示：

```c#
 public class TestAdd
    {
        public int Add(int num1, int num2) { return num1 + num2; }
    }
```

在`Program.cs`中添加到容器中

```c#
builder.Services.AddScoped<TestAdd>();
```

在控制器的构造方法中注入服务

```c#
 public class TestController : Controller
    {
         private readonly TestAdd testAdd;
        public TestController(TestAdd testAdd)
        {
          
            this.testAdd = testAdd; 
        }
```

在对应的方法中进行测试，调用`testAdd`中的`Add`方法

```c#
  public IActionResult Test3() {
            int sum = testAdd.Add(3, 6);
            return Content(sum.ToString());
        }
```

启动项目进行测试



## 8、`AutoMapper`应用

### 8.1 `AutoMapper`使用1

`AutoMapper`是一个库，可以实现的功能就是将一个对象映射到另外一个对象中,实现了一种自动映射的功能。

```
UserInfo 10个属性
UserInfo userInfo = myDbContext.Users.Where().FirstOrDefaultAsyc();

UserInfoDto 5个属性
{
Id,
UserName
UserEmail
UserPhone，
UserAddress
}

// MVC --Model(ViewModel)
UserInfoDto  userInfoDto =new UserInfoDto();
userInfoDto.UserName = userInfo.UserName
userInfoDto.UserEmail = userInfo.UserEmail;

return View(userInfoDto)


```



例如：如果`EF Core`中某个模型类中有10个属性，但是页面中只会展示5个属性对应的值，这时候，我们可以将`EF Core`中对应的模型类，映射成另外一个只需要5个属性的类。（如果自己实现映射，一般都是使用到了反射技术）

官方文档：`http://automapper.org/`

案例文档：`https://docs.automapper.org/en/latest/`

安装：

```
 Install-Package AutoMapper.Extensions.Microsoft.DependencyInjection
```

在安装以上包的时候，一定要注意选择新创建的项目。

下面看一下具体的实现。

在`Models`目录下面创建`UserInfoEditDTO.cs`这个实体类，该类中的代码，如下所示：

```c#
public class UserInfoEditDTO
    {
        public int Id { get; set; }
        [Required(ErrorMessage = "请输入账号")]
        [StringLength(16, MinimumLength = 3, ErrorMessage = "账号是3-16位")]
        public string? Account { get; set; }       

        [Required(ErrorMessage = "请输入昵称")]
        public string? NickName { get; set; }
        [Required(ErrorMessage = "请输入邮箱")]
        [RegularExpression("^[A-Za-z0-9\u4e00-\u9fa5]+@[a-zA-Z0-9_-]+(.[a-zA-Z0-9_-]+)+$", ErrorMessage = "邮箱格式错误")]
        public string? Email { get; set; }

    }
```

在上面的代码中，没有包含密码与重复密码的属性。

也就是说，这里在进行编辑用户信息的时候，不需要用户名密码，也就是不对密码进行修改。

在上一小节中，我们创建了一个表单，是用来添加用户信息的，并且完成了校验操作。

先在如果我们要进行用户信息的编辑操作，并且不对用户的密码进行编辑。像这种情况，还是使用`UserInfoDTO.cs`这个类就会有问题，

因为，这个类中包含了对`用户密码`的校验，如果我们还是使用`UserInfoDTO.cs`这个实体类，在编辑的时候，表单在服务端无法校验通过。

**但是，这里我们最终数据完成修改保存的时候，使用的还是`UserInfoDTO.cs`这个实体类**。所以这里我们需要将`UserInfoEditDTO`

这个类映射成`UserInfoDTO.CS`这个类。

在项目的中创建目录：

`Profiles`，在该目录下面创建一个文件叫做`UserInfoProfile.cs`

该文件中完成相应的映射配置

```c#
public class UserInfoProfile:Profile // 这里需要继承Profile
    {
        public UserInfoProfile() {
            // 创建映射关系(将`UserInfoEditDTO`映射成UserInfoDTO)
            CreateMap<UserInfoEditDTO,UserInfoDTO>();
        }

    }
```

将`UserInfoProfile`注入到容器中。修改`Program.cs`文件中的代码

```c#
// Add services to the container.
builder.Services.AddControllersWithViews();
/*builder.Services.AddAutoMapper(g =>
{
    g.AddProfile<UserInfoProfile>();
});
*/
builder.Services.AddAutoMapper(typeof(UserInfoProfile));
```

这里有两种写法，上面一种可以添加更多的配置，下面一种是简单的写法，使用的是默认的配置。

下面修改`UserInfo`控制器中的代码

```c#

    public class UserInfoController : Controller
    {
        private readonly IMapper mapper;
        public UserInfoController(IMapper mapper)
        {
            this.mapper = mapper;
        }
```

这里完成了对`IMpper`的注入操作。

同时创建`Eidt`方法，用来呈现修改用户信息的表单，这里假设修改的用户编号是1。

```c#
 public IActionResult Edit()
        {
            UserInfoEditDTO user =new UserInfoEditDTO{
                Id = 1,
                Account = "admin",
                Email = "admin@126.com",
                NickName = "aaa"
            };
            return View(user);
        }
```

对应的视图代码：

```c#
@model UserInfoEditDTO // 注意这里导入的是UserInfoEditDTO
<style>
    table span {
        color: red;
    }
</style>
    // 这里的方法名换成了EditUser
@using (Html.BeginForm("EditUser", "UserInfo", FormMethod.Post, new { id = "form1" }))
{
               
    @Html.ValidationSummary(true)
    @Html.HiddenFor(p=>p.Id); // 这里创建了一个隐藏域来保存用户的编号
    <table>
        <tr>
            <td>
                @Html.Label("Account","账号")
            </td>
            <td>
                @Html.TextBoxFor(p=>p.Account,new{ autocomplete="off"})
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.Account)
            </td>
        </tr>
        
        <tr>
            <td>
                @Html.Label("NickName","昵称")
            </td>
            <td>
                @Html.TextBoxFor(p=>p.NickName,new{ autocomplete="off"})
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.NickName)
            </td>
        </tr>
        <tr>
            <td>
                @Html.Label("Email","邮箱")
            </td>
            <td>
                @Html.TextBoxFor(p=>p.Email,new{ autocomplete="off"})
            </td>
            <td>
                @Html.ValidationMessageFor(p=>p.Email)
            </td>
        </tr>
        <tr>
            <td>
                <input type="submit" value="修改" />
            </td>
        </tr>
    </table>
}
@section Scripts
    {
    <script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>

    }

```

`EditUser`方法的实现，如下所示：

```c#
  public IActionResult EditUser(UserInfoEditDTO userInfo)
        {
            var user =mapper.Map<UserInfoEditDTO,UserInfoDTO>(userInfo);
            if (ModelState.IsValid)
            {
                //这里需要将user传递到数据层（在修改之前进行判断）
                return Json(user);  // 可以看到user中包含了密码，但是值是null,所以在把user传递到数据层进行更新的时候，需要进行判断。
            }
            ModelState.AddModelError("", "数据输入错误!!");
            return View("Edit", userInfo);
        }
```

这里我们接收到编辑表单提交过滤的数据后，通过`Map`方法，映射到了`UserInfoDTO`中。

### 8.2  `AutoMapper`应用2

**(1) `Profile`的配置**

处理手动添加`profile`，我们还可以自动扫描`profile` 程序集。

```c#
builder.Services.AddAutoMapper(g =>
{
/*g.AddProfile<UserInfoProfile>();*/
g.AddMaps(new [] { "WebApplication2" }); // 自动扫描WebApplication2这个程序集下面继承了Profile的类。
});

/*builder.Services.AddAutoMapper(typeof(UserInfoProfile));*/
```

**（2） 前缀命名方式**

如果`Model`中实体类中的属性名含有一定的前缀(原有的项目不规范)。

我们自己定义的`ViewModel`中的属性名没有前缀，那么两者之间能够进行映射码？

为了进行测试，在项目中再次创建一个目录 :`AutomapModels`

在该目录中创建一个`Product.cs`类文件，该文件中的测试代码如下所示：

```c#
namespace WebApplication2.AutomapModels
{
    public class Product
    {
        public string? ShopProductName { get;set; }
        public string? ShopProductInfo { get; set; }
    }
    public class ProductTwo
    {
        public string? ProductName { get; set;}
        public string? ProductInfo { get; set;}
    }
}

```

可以看到`Product`这个类中的属性名称都是有前缀`Shop`的，那么能否映射到`ProductTwo`这个类中相应的属性上呢？

下面修改`Profiles/UserInfoProfile.cs`中的映射关系，如下：

```c#
public class UserInfoProfile:Profile // 注意：一个数据库对应一个profile
    {
        public UserInfoProfile() {
            // 创建映射关系
            CreateMap<UserInfoEditDTO,UserInfoDTO>();
            RecognizePrefixes("Shop"); // 去掉前缀
            CreateMap<Product, ProductTwo>(); // 配置映射关系
        }


    }
```

在上面的配置中，我们通过`RecognizePrefixes`方法去掉了前缀，同时完成了相应的映射关系。

下面进行测试。

```c#
public class TestController : Controller
    {
        private readonly IMapper mapper;
        public TestController(IMapper mapper)
        {
            this.mapper = mapper;
        } 
        public IActionResult Index()
        {
            return View();
        }
        public IActionResult Test1()
        {
            var product = new Product
            {
                ShopProductInfo = "好的商品",
                ShopProductName = "电脑",
            };
           var p = mapper.Map<Product, ProductTwo>(product);
            return Json(p);

        }
    }
```

这里创建了一个`Test`控制器。

创建了`Test1`这个方法，然后将`Product`映射成`ProductTwo`，发现是可以的。

去掉后缀的方式是：

```
RecognizePostfixes("后缀")
```

**(3) 集合映射**

```c#
  public IActionResult Test2() {
           List<Product> products = new List<Product>();
            products.Add(new Product
            {
                ShopProductInfo = "abc",
                ShopProductName = "ddd",
            });
            products.Add(new Product
            {
                ShopProductName = "fff",
                ShopProductInfo = "wwww",
            });
            var toList = mapper.Map<List<Product>,List<ProductTwo>>(products);
            return Json(toList);
        }
```

在上面的代码中，我们创建了`products`这个`List`集合。

然后通过`Map`方法，实现了`List<Product>`到`List<ProductTwo>`的映射。

**(4) 手动控制成员的映射**

我们在`AutomapModels`这个目录下面创建`Student.cs`这个类文件，该文件中的代码如下所示：

```c#
namespace WebApplication2.AutomapModels
{
    public class Student
    {
        public int Id { get; set; }
        public string? Name { get; set; }
        public string? Sex { get; set; }
    }
    public class StudentTwo
    {
        public int StuId { get; set; }
        public string? StuName { get; set; }

        public string? Gender { get; set; }
    }
}

```

这里的`Student`类与`StudentTwo`类，发现所有的属性名字不一样，而且没有规律可循。

应该采用如下的映射方式。

修改`Profiles/UserInfoProfile.cs`文件中的代码，如下所示：

```c#
 public UserInfoProfile() {
            // 创建映射关系
            CreateMap<UserInfoEditDTO,UserInfoDTO>();
            RecognizePrefixes("Shop");            
            CreateMap<Product, ProductTwo>();
        // 配置没有规律可言，而且名字又不一样的属性配置，如果有规律，并且属性名一样，则不需要这样配置。
     // 当然假如有10个属性，只有3个属性名不一样，其他都一样，只需要配置3个就可以了。
            CreateMap<Student, StudentTwo>().ForMember(dest=>dest.StuId,opt=>opt.MapFrom(source=>source.Id)).ForMember(dest=>dest.StuName,opt=>opt.MapFrom(source=>source.Name)).ForMember(dest=>dest.Gender,opt=>opt.MapFrom(source=>source.Sex));   
        }

```

这里就是将`Student`映射到`StudentTwo`.`dest`表示目标对象，也就是`StudentTwo`,`source`表示来源对象，也就是`Student`

这里是分别对每个属性进行映射的操作。

下面测试一下：

创建一个`Test3`方法，如下代码：

```c#
 public IActionResult Test3()
        {
            Student stu = new Student() { 
               Id = 1,
               Name = "Test",
               Sex = "男"
            };
            var userTo = mapper.Map<Student,StudentTwo>(stu);
            return Json(userTo);
        }
```

通过输出的结果，可以看到`Student`类中的属性的值都映射到了`StudentTwo`中各个属性上。

**（5）嵌套类映射**

某些成员可能是一个类，那么这个类也要配置映射。

下面修改`AutomapModels`目录下的`Product.cs`文件中的代码，如下所示：

```c#
public class Product
    {
        public string? ShopProductName { get;set; }
        public string? ShopProductInfo { get; set; }
        public Student? student { get; set; } // 这里添加了student属性，类型是Student类
    }
    public class ProductTwo
    {
        public string? ProductName { get; set;}
        public string? ProductInfo { get; set;}
        public StudentTwo? student { get; set; } // 这里添加了student属性，类型是StudentTwo
    }
```

注意：在`Profiles/UserInfoProfile.cs`文件中，需要对`Prodct与ProductTwo`之间的映射进行配置，也需要对`Student`与`StudentTwo`之间的映射也要进行配置，当然，在前面我们已经完成了这些内容的配置，下面直接返回到控制器中创建方法进行测试。

```c#
 public IActionResult Test4()
        {
            var product = new Product()
            {
                ShopProductName = "abc",
                ShopProductInfo = "ddd",
                student = new Student() // 这里给student属性之间赋值了一个对象
                {
                    Id = 1,
                    Name = "Test",
                    Sex = "男"
                }
            };
            var two = mapper.Map<Product, ProductTwo>(product); // 完成了映射
            return Json(two);
        }
```

返回到浏览器中进行测试。

**（6）相互映射**

在`AutomapModels`文件夹下面在创建一个类文件`UserEntity.cs`,该文件中的代码，如下所示：

```c#
 public class UserEntity
    {
        public Guid UserId { get; set; }
        public string? UserName { get; set; }
        public int Age { get; set; }
        public int Sex { get; set; }
        public int IsActive { get; set; }
        public DateTime CreateDate { get; set; }
    }
    public class UserCreateInput
    {
        public string? UserName { get; set; }
        public int Age { get; set; }
        public int Sex { get; set; }
    }

    public class UserCreateOutput
    {
        public Guid UserId { get; set; }
        public string? UserName { get; set; }
        public int IsActive { get; set; }
    }
```

修改`UserInfoProfile.cs`中的配置

```c#
 public UserInfoProfile() {
            // 创建映射关系
            CreateMap<UserInfoEditDTO,UserInfoDTO>();
            RecognizePrefixes("Shop");            
            CreateMap<Product, ProductTwo>();
            CreateMap<Student, StudentTwo>().ForMember(dest=>dest.StuId,opt=>opt.MapFrom(source=>source.Id)).ForMember(dest=>dest.StuName,opt=>opt.MapFrom(source=>source.Name)).ForMember(dest=>dest.Gender,opt=>opt.MapFrom(source=>source.Sex));
	
     // 完成双向映射，需要使用ReverseMap方法
            CreateMap<UserCreateInput, UserEntity>().ReverseMap();

        }
```

返回到控制器中进行测试，如下代码所示：

```c#
 public IActionResult Test5()
        {
            //输入参数UserCreateInput模拟
            UserCreateInput input = new UserCreateInput
            {
                UserName = "小张",
                Age = 20,
                Sex = 1
            };
            //对输入参数UserCreateInput进行映射，映射成实体UserEntity
            UserEntity user = mapper.Map<UserCreateInput, UserEntity >(input);

            user.UserId = Guid.NewGuid();
            user.IsActive = 1;
            user.CreateDate = DateTime.Now;
          /*  user.UserName = "小李";*/
            //对实体UserEntity进行映射，映射成输出参数UserCreateInput
            var output = mapper.Map<UserCreateInput>(user);
            return Json( new { output, user });

        }
```

在上面的代码中，我们创建了`UserCreateInput`对象，给该对象中的属性赋值，这里就相当于，获取用户的输入。

下面我们要将`UserCreateInput`映射到`UserEntity`，将其传递到数据层，进行数据的插入，在插入之前，将`UserEntity`中的其他属性

确定好值就可以了。

下面我们又将`UserEntity`映射到了`UserCreateInput`,这就相当于视图只展示`UserCreateInput`中的内容。



**（7）映射继承**

需要采用如下的方式进行映射：

```c#
var configuration = new MapperConfiguration( c=>{
    c.CreateMap<ParentSource,ParentDestination>().Include<ChildSource,ChildDestination>();
});
```

这里需要先进行父类的映射，同时需要通过`Include`方法，包含子类的映射

这里不演示，关于其他的配置可以参考文档。

## 9、 缓存`Cache`

缓存（caching）是系统优化中简单又有效的工具，只要简单几行代码或者几个简单的配置，我们就可以利用缓存让系统的性能得到极大的提升

### 9.1 什么是缓存

缓存是一个用来保存数据的区域，从缓存区域中读取数据的速度比从数据源读取数据的速度快很多。在从数据源（如数据库）获取数据之后，我们可以把数据保存到缓存中，如下图所示：

![](images\016.png)

下次再需要获取同样数据的时候，我们可以直接从缓存中获取之前保存的数据，而不需要再去数据源获取数据。

如下图所示：

![](images\109.png)

由于从缓存中读取数据的速度比从数据源中读取数据的速度更快，因此使用缓存能提高系统数据的获取速度。如果从缓存中获取了要获取的数据，就叫作“缓存命中”；多次请求中，命中的请求占全部请求的百分比叫作“命中率”；如果数据源中的数据保存到缓存后，发生了变化，就会导致“缓存数据不一致”。



问题：什么样式的数据适合使用缓存？

### 9.2  客户端响应缓存

假如浏览器向服务器请求`/Person/test4/1`这个路径，如果服务器端给浏览器端的响应报文头中`cache-control`的值为`max-age=20`，则表示服务器指示浏览器端“可以缓存这个响应内容20s”。在20s内，如果用户要求浏览器再次向`/Person/1`发送请求的话，浏览器就可以直接使用保存的缓存内容，而不是向服务器再次发出请求。

在`ASP.NET Core`中，我们一般不需要手动控制响应报文头中的`cache-control`，只要给需要进行缓存控制的控制器的操作方法添加`ResponseCacheAttribute`这个`Attribute`即可，`ASP.N ET Core`会根据`ResponseCacheAttribute`的设置来生成合适的`cache-control	响应报文头。

下面进行演示

```c#
 [HttpGet]
        [ResponseCache(Duration =20)]
        public IActionResult Test4(int id) {
            return Content(DateTime.Now.ToString()+"abc");
        
        }
```

当我们第1次访问这个路径的时候，服务器端返回了当前的时间，从响应报文头中，我们看到了`cache-control`响应报文头，其中的`max-age`的值就是20，浏览器看到这个报文头之后，就会把响应内容缓存20s。

我们短时间内第2次向这个路径发送请求。我们发现，这次响应的【大小】中显示的是【磁盘缓存】，这表明这次响应是直接从浏览器缓存中获取的。因此这次的响应内容和第1次请求获得的响应内容一样。

稍等片刻，等20s的缓存时间过期之后，我们第3次向发送请求，。可以看到，这一次响应中的【大小】显示的是【`75B`】，而非【磁盘缓存】，这表明这次的响应内容不是直接从浏览器缓存中获取的。

默认情况下，`[ResponseCache]`设置只通过生成`cache-control`响应报文头来控制客户端缓存。如果客户端不支持客户端缓存，这个设置也是不生效的，毕竟是否使用缓存、如何使用缓存都是由客户端决定的，`cache-control`响应报文头只是一个“**建议**”而已。

### 9.3 内存缓存

内存缓存就是一种把缓存的数据放到了应用程序内存中的机制。

内存缓存中保存的是一系列的键值对，就像`Dictionary`类型一样，每个不同的缓存内容具有不同的“缓存键”，每个缓存键对应一个“缓存值”。我们可以设置缓存的键值对，也可以根据缓存键取出缓存中保存的缓存值。

内存缓存的数据保存在当前运行的网站程序的内存中，是和进程相关的。因为在`Web`服务器中，多个不同网站是运行在不同的进程中的，所以不同网站的内存缓存是不会互相干扰的，而且网站重启后，内存缓存中的所有数据也就都被清空了。



在使用内存缓存的时候，我们主要使用`IMemoryCache接口`

![](images\756.png)

在进行开发的时候，经常用到的就是“尝试获取缓存值，如果获取不到缓存值，则从数据源获取数据，然后将其保存到缓存中”这样的操作，而且一般从数据源获取数据都是比较消耗资源的，因此获取数据的方法通常都是异步方法。所以这里我们主要看一下`GetOrCreateAsync`方法的使用



下面看一下这些方法的应用（这里可以新创建一个项目进行演示）

在`Models`目录下面创建一个`Book.cs`类，代码如下：

```c#
namespace WebApplication4.Models
{
    public class Book
    {
        public int Id { get; set; }
        public string? Title { get; set; }
    }
}

```

同时在`Models`目录下面创建一个`DbContext.cs`，代码如下所示：

```c#
public class DbContext
    {
        public static Book? GetById(int id)
        {
            switch (id)
            {
                case 0:
                    return new Book() {Id=0,Title="C#入门" };
                case 1:
                    return new Book() { Id = 1, Title = "C#高级" };
                case 2:
                    return new Book() { Id = 2, Title = ".net core" };
                default:
                    return null;

            }
        }
    }
```

说明：这里的`DbContext`并没有真正的链接数据库，为了简单，这里只是进行了模拟的操作。

在`Program.cs`文件中将缓存服务填充的容器中。

```c#
builder.Services.AddControllersWithViews();
builder.Services.AddMemoryCache(); // 添加服务。
```

下面在`TestController`控制器中注入服务，进行测试。

```c#
public class TestController : Controller
    {
        private readonly IMemoryCache memoryCache; // 这里先将IMemoryCache注入进来
        public TestController(IMemoryCache memoryCache)
        {
            this.memoryCache = memoryCache;
        }

        public IActionResult Index()
        {
            return View();
        }
    // 该方法还没有使用缓存，每次请求，都是从数据库中进行查询
        public IActionResult Test(int id)
        {
            Book? book = DbContext.GetById(id);
            if(book == null)
            {
               return Json(new {StatusCode = 404,Msg = $"找不到编号{id}的书" });
            }
            else
            {
                return Json(new { StatusCode = 200, book });
            }
        }
    }
```

输入地址`http://localhost:5122/test/test/10`没有找到，

输入`http://localhost:5122/test/test/1`可以找到对应的书

为了演示`GetOrCreateAsync`这个异步的方法，我们需要把`DbContext.cs`这个类中再来添加一个异步的方法。

```c#
 public class DbContext
    {
     // 这里的GetByIdAsync方法只是模拟了异步的操作
        public static Task<Book?> GetByIdAsync(int id)
        {
            var result = GetById(id);
            return Task.FromResult(result);
        } 


        public static Book? GetById(int id)
        {
            switch (id)
            {
                case 0:
                    return new Book() {Id = 0,Title="C#入门" };
                case 1:
                    return new Book() { Id = 1, Title = "C#高级" };
                case 2:
                    return new Book() { Id = 2, Title = ".net core" };
                default:
                    return null;

            }
        }
    }
```

下面返回到控制器中修改`Test`方法中的代码

```c#
 public async Task<IActionResult> Test(int id) // 修改成Task
        {
            /* Book? book = DbContext.GetById(id);
             if(book == null)
             {
                 return Json(new {StatusCode = 404,Msg = $"找不到编号{id}的书" });
             }
             else
             {
                 return Json(new { StatusCode = 200, book });
             }*/
     
            // GetOrCreateAsync方法：从缓存中获取数据，如果获取到了直接返回，如果没有从缓存中获取，执行后面的回调方法，从数据库中查询数据。
            // 将查询到的数据返回并且将数据保存到缓存中。
           // 注意：这里的key，这里是让每一本书都有一个单独的缓存的key. 如果换成了book，会出现什么情况呢？可以演示一下
          // 当然，这个key的取值，根据自己的实际情况来确定。
            Book? book = await memoryCache.GetOrCreateAsync("book" + id, async (e) =>
            {              
                return await DbContext.GetByIdAsync(id);
            });
            if(book == null)
            {
               
                return Json(new { StatusCode = 404, Msg = $"找不到编号{id}的书" });
            }
            else
            {
                return Json(new { StatusCode = 200, book });
            }
        }
```

在`DbContext`中的`GetById`方法中打上断点进行测试。

### 9.4 缓存过期时间策略

在上一小节中，我们将数据放在了缓存中，缓存中的数据是不会过期的，除非应用程序重新启动或者是调用了`Remove`方法进行了删除,或者是调用`Set`方法修改缓存。（例如，向数据库中添加了一条记录或者是删除了一条记录，对应的完成缓存的修改，这也是比较常用的方式）

但是有一个问题：当数据库中的数据发生了变化，而缓存中的保存的还是旧数据，这就会出现缓存中的数据与数据库中的数据不一致的情况。

我们可以通过设置缓存的过期时间来解决缓存数据不一致的问题，当过期时间到来的时候，对应的缓存数据会从缓存中被清除。过期策略有“绝对过期时间”和“滑动过期时间”两种。绝对过期时间指的是自设置缓存之后的指定时间后，缓存项被清除；滑动过期时间指的是自设置缓存之后的指定时间后，如果对应的缓存数据没有被访问，则缓存项被清除，而如果在指定的时间内，对应的缓存数据被访问了一次，则缓存项的过期时间会自动续期。

我么先来看一下**绝对过期时间的**用法。

在`GetOrCreateAsync`方法的回调方法中有一个`ICacheEntry`类型的参数`e`，通过该参数，我们可以对当前的缓存进行更加详细的设置。在该该参数中有一个属性`AbsoluteExpirationRelativeToNow`,该属性的类型是`TimeSpan`类型。通过该属性可以用来设置缓存的绝对过期时间。

代码如下所示：

```c#
  Book? book = await memoryCache.GetOrCreateAsync("book" + id, async (e) =>
            {
                e.AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(10); // 指定了绝对过期时间，10秒钟以内都是有效的。
              
                return await DbContext.GetByIdAsync(id);
            });
```

在`DbContext`中的`GetById`方法中打上断点进行测试。

**`滑动过期时间`**

滑动过期时间指的是自设置缓存之后的指定时间后，如果对应的缓存数据没有被访问，则缓存项被清除，而如果在指定的时间内，对应的缓存数据被访问了一次，则缓存项的过期时间会自动延续。

我们可以通过`ICacheEntry`的`SlidingExpiration`属性来设置。如下代码所示：

```c#
 Book? book = await memoryCache.GetOrCreateAsync("book" + id, async (e) =>
            {
                e.SlidingExpiration = TimeSpan.FromSeconds(10);// 设置滑动过期时间
              
                return await DbContext.GetByIdAsync(id);
            });
```

。

综上所述，我们在选择内存缓存的过期时间策略的时候，如果缓存项的条数不多或者大部分缓存数据被访问的频率都差不多的话，我们可以使用绝对过期时间策略；如果只有部分数据访问频率比较高并且数据库中的数据不会被更新的话，我们可以使用滑动过期时间策略；

当然，无论用哪种过期时间策略，程序中都会存在缓存数据不一致的情况。对于有的系统，这种数据不一致的情况是可以接受的，比如我们把文章的点击量放到缓存中，就会存在文章被访问后没有立即显示新的点击量，而是几秒后等对应缓存项过期之后才更新显示，这个一般来讲是可以接受的。但是在有的系统中，这种延时是无法接受的，比如银行系统中用户的余额如果在用户转账后没有立即更新，则会有非常大的影响。对于这种无法接受缓存延时的系统，如果对应的从数据源获取数据的频率不高的话，可以不用缓存；如果我们需要用缓存提升性能的话，可以通过其他机制获取数据源改变的消息，再通过代码调用`IMemoryCache`的`Set`方法更新缓存。比如，在数据库系统中，我们可以通过触发器等机制来实现当数据库中的数据发生更新的时候，触发我们编写的程序来更新缓存中的代码。

### 9.5 缓存穿透问题

在使用内存缓存的时候，如果处理不当，我们容易遇到“缓存穿透”的问题。我们注意到，`IMemoryCache`接口中有一个`Get(object key)`方法，它用来根据缓存键`key`查找缓存值，如果找不到缓存项，则方法会返回null等默认值。了解到这点，有的开发人员就用如代码如下所示的方法来使用缓存。

```c#
  public async Task<ActionResult<Book?>> Demo5(int id) // 10007
  {
    string cacheKey = "Book" + id;             //缓存键
    Book? b = memCache.Get<Book?>(cacheKey); "null"
     if(b==null)                                //如果缓存中没有数据
    {
                                                //查询数据库，然后写入缓存
        b = await dbCtx.Books.FindAsync(id);
         
        //  memCache.Set(cacheKey, b);
        //  if(b==null){
              /// memCache.Set(cacheKey, "null");// "Book10005","null"  
		//}else{
           //   memCache.Set(cacheKey, b);
         // } 
      
        
    }
    if(b==null)                                //如果仍然没找到数据
       return NotFound("找不到这本书");
    else
        
       return b;
 }
```

上面的程序的逻辑很简单：首先从缓存中查询是否有图书ID对应的缓存内容，如果`Get`方法返回`null`，则说明缓存中没有对应的数据，需要我们去数据库中查询，并且把查询的结果写入缓存。如果`b`仍然为`null`，说明缓存和数据库中都没有这条数据，程序就向客户端报告“这条数据找不到”。

这个程序能够正常执行，但是存在一个缺陷。对于大部分正常请求，客户端发送的`ID`都是存在的图书`ID`，因此这些图书的信息都会保存到缓存中，之后无论有多少次针对这个`ID`的访问，程序都不再需要查询数据库，因此数据库的压力非常小。但是针对在数据库中不存在的图书`ID`，在缓存中是不会保存任何信息的,所以从缓存中查询的结果赋值给变量b的时候，`b`的是`null`，这样又查询数据库了。

如果有恶意的用户使用不存在的图书`ID`发送大量的请求，这样的请求就会一致执行数据库查询的代码，因此数据库就会承受非常大的压力，甚至可能会导致数据库服务器的崩溃，这种问题就叫做缓存穿透。

缓存穿透是由于“查询不到的数据用null表示”导致的，因此解决的思路也很简单，就是我们把“查不到”也当成数据放入缓存

在日常开发中只要使用`GetOrCreateAsync`方法即可，因为这个方法会把`null`也当成合法的缓存值.这样就可以避免缓存穿透的问题了。

### 9.6 缓存雪崩问题

在使用缓存的时候，有时会有在很短时间内，程序把一大批数据从数据源加入缓存的情况。比如为了提升网站的运行速度，我们会对数据进行“预热”，也就是在网站启动的时候把一部分数据从数据库中读取出来并加入缓存。如果这些数据设置的过期时间都相同，到了过期时间的时候，缓存项会集中过期，因此又会导致大量的数据库请求，这样数据库服务器就会出现周期性的压力，这种陡增的压力甚至会把数据库服务器“压垮”（崩溃），当数据库服务器从崩溃中恢复后，这些压力又压了过来，从而造成数据库服务器反复崩溃、恢复，这就是数据库服务器的“雪崩”。

解决这个问题的思路也很简单，那就是写缓存时，在基础过期时间之上，再加一个随机的过期时间，这样缓存项的过期时间就会均匀地分布在一个时间段内，就不会出现缓存集中一个时间点全部过期的情况了。

例如：每条数据存到缓存中的时候，时间是随机，例如5到10秒之间。有可能100条是5秒过期，50条是6秒过期，300条是8秒过期。

也就是存储到缓存中的数据过期时间分布到了一个时间段内。

```c#
  Book? book = await memoryCache.GetOrCreateAsync("book" + id, async (e) =>
            {
               // 过期时间，分布到了100,200
                e.AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(Random.Shared.Next(100,200));
              
                return await DbContext.GetByIdAsync(id);
            });
```



在使用内存缓存的时候，我们除了要规避缓存雪崩等问题，还有其他一些问题需要注意。内存缓存中保存的是被缓存对象的引用，因此我们可以把任意.NET对象保存到内存缓存中，不过在实际使用的时候，有一些问题需要注意。比如`IQueryable、IEnumerable`等类型可能存在延迟加载的问题，如果把这两种类型的变量指向的对象保存到内存缓存中，在把它们取出来再去执行的时候，如果它们延迟加载时需要的对象已经被释放，就会执行失败。因此，这两种类型的变量指向的对象在保存到内存缓存之前，最好将其转换为数组或者List<T>类型，从而强制数据立即加载。





## 10、 `Filter`

`Filter`（筛选器，也可以称作过滤器），是`Asp.net Core`中提供的一种面向切面编程的机制(`AOP`)。

可以实现在`.net core`特定的位置执行我们自己定义的代码，比如在控制器中方法执行之前进行数据校验等。

在`Asp.net core`中的`Filter`分为5种类型，分别是`Authorization filter(授权筛选器),Resource filter（资源筛选器）,Action filter（操作筛选器）,Exception filter（异常筛选器）,Result filter（结果筛选器）`

在进行项目开发的时候，我们一般配置授权策略或编写自定义授权策略，而不是编写自定义授权筛选器，只有在需要自定义授权框架时才会用到自定义授权筛选器。类似的道理也适用于资源筛选器和结果筛选器

所以这里，我们重点看一下`异常筛选器`和`操作筛选器`

所有筛选器一般有同步和异步两个版本，比如同步操作筛选器实现`IActionFilter`接口，而异步操作筛选器实现`IAsyncActionFilter`接口。在大部分场景下，异步筛选器的性能更好，而且可以支持在实现类中编写异步调用的代码,所以建议大家使用异步方式。



### 10.1  异常筛选器

当系统中出现未经处理的异常的时候，异常筛选器就会执行，我们可以在异常筛选器中对异常进行处理。（如果不这样处理，按照传统的处理方式，需要再控制器的方法中，通过`try...catch`来进行处理，这样后期难以维护，同时写大量重复代码）

我们先来看一下`.net core mvc`怎样展示异常信息的。

```c#
 public IActionResult Test6()
        {
            int i = 10;
            int j = 0;
            double n = i / j;
            return Content(n.ToString());
        }
```

执行上面的代码，会出现异常，整个页面中会出现堆栈的错误信息。这是不行的，会暴露我们服务器的信息。

我们希望能够呈现出我们自己定义的错误提示信息，并且能够将错误的堆栈信息保存到日志文件中，方便后续的调试维护。

在项目中创建`Filters`文件夹，在该文件夹中创建`MyExceptionFilter.cs`,该类中的代码如下所示：

```c#
public class MyExceptionFilter : IAsyncExceptionFilter // 这里实现了IAsyncExceptionFilter接口
    {
        private readonly IWebHostEnvironment webHostEnvironment;
        public MyExceptionFilter(IWebHostEnvironment webHostEnvironment)
        {
            this.webHostEnvironment = webHostEnvironment;
        }
        public Task OnExceptionAsync(ExceptionContext context)
        {
            // ExceptionContext:中有三个属性
            // Exception :代表异常信息对象
            // ExceptionHandled:该属性值为true,表示当前的异常已经处理了，则其他的ExceptionFilter不会在进行处理.但是当前我们创建的MyExceptionFilter只是处理异常，不记录到日志中，你想通过另外一个Filter来完成日志的记录，就不能设置改属性的值为true
            // Result:该属性的类型是IActionResult接口，表示该属性的值可以返回给客户端,生成的是json格式
            string msg = "";
            if (webHostEnvironment.IsDevelopment()) // 开发环境
            {
                msg=context.Exception.ToString(); // 记录完整的错误堆栈信息
            }
            else
            {
                msg = "服务端发生了未处理的异常"; // 在生产环境返回的信息
                
            }
            // ObjectResult是.net core中内置的类，实现了IActionResult接口
            ObjectResult objectResult = new ObjectResult(new { code = 500, message = msg });
            context.Result = objectResult;
            context.ExceptionHandled = true;    
            return Task.CompletedTask;
        }
    }
```

将`MyExceptionFilter`注入到容器中。

```c#
builder.Services.Configure<MvcOptions>(opt => {

    opt.Filters.Add<MyExceptionFilter>();
});

```

当我们启动项目的时候，这时候是开发环境，访问前面的`Test6`方法，出现异常，对应的异常堆栈信息展示到浏览器中。

下面测试生产环境。在项目名称上右击，选择--“属性”，在弹出的窗口中选择“调试--常规”，单击“打开调试启动配置文件`UI`”,去掉`环境变量中`的配置。

再次启动项目，这时候是生产环境，对应的浏览器中，展示的就是`服务端发生了未处理的异常`

**下面添加日志功能，将异常信息记录到日志中（`NLog`）。**

在项目中安装日志所需要的包：

```
Install-Package Microsoft.Extensions.Logging // 这是日志系统的核心包，不管是将日志输出到控制台还是文件等，都需要安装
Install-Package NLog.Extensions.Logging 
```

在项目的跟目录下面创建`nlog.config`配置文件，并且“选择较新则复制”。

该文件中的配置信息：

```c#
<?xml version="1.0" encoding="utf-8" ?>
<!-- XSD manual extracted from package NLog.Schema: https://www.nuget.org/packages/NLog.Schema-->
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd" xsi:schemaLocation="NLog NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      internalLogFile="console-example-internal.log"
      internalLogLevel="off" >

	<!-- the targets to write to -->
	<targets>
		<!-- write logs to file -->
		<!--这里修改了fileName属性的值，日志文件都放在了logs目录下面，同时文件名称以log-为前缀，假设日期作为日志文件的名称-->
		<target xsi:type="File" name="logfile" fileName="logs/log-${shortdate}.log"
				layout="${longdate}|${level}|${message} |${all-event-properties} ${exception:format=tostring}" />
		
		
	</targets>

	<!-- rules to map from logger name to target -->
	<!--这里修改了rules规则-->
	<!--SystemFile:表示命名空间-->
	<rules>
		<logger name="*" minlevel="Warn" writeTo="logfile"/>
		
		
	</rules>
</nlog>
```

注入服务(`Program`)：

```c#
builder.Services.Configure<MvcOptions>(opt => {

    opt.Filters.Add<MyExceptionFilter>();
});
// 将日志注入到容器中
builder.Services.AddLogging(log =>
{
    log.AddNLog();
});
```

```c#
  public class MyExceptionFilter : IAsyncExceptionFilter
    {
        private readonly IWebHostEnvironment webHostEnvironment;
        private readonly ILogger<MyExceptionFilter> logger;
        public MyExceptionFilter(IWebHostEnvironment webHostEnvironment, ILogger<MyExceptionFilter> logger)
        {
            this.webHostEnvironment = webHostEnvironment;
            this.logger = logger;
        }
```

在上面的代码中，注入了`ILogger`

```c#
 public Task OnExceptionAsync(ExceptionContext context)
        {
           
       // 将获取到异常信息写到日志中
            Exception exception = context.Exception;
            logger.LogError(exception.ToString());
     
            string msg = "";
            if (webHostEnvironment.IsDevelopment())
            {
                msg=context.Exception.ToString();
            }
            else
            {
                msg = "服务端发生了未处理的异常";
                
            }
            // ObjectResult是.net core中内置的类，实现了IActionResult接口
            ObjectResult objectResult = new ObjectResult(new { code = 500, message = msg });
            context.Result = objectResult;
            context.ExceptionHandled = true;    
            return Task.CompletedTask;
        }
```

启动项目进行测试。日志文件在`.bin/debug`目录下面。

### 10.2 `ActionFilter`基本使用

`ActionFilter`(操作筛选器)，可以在控制器的方法执行的时候，都会被执行，我们可以在`ActionFilter`中完成控制器中方法执行之前与执行之后的一些操作。

操作筛选器一般实现`IAsyncActionFilter`接口,，这个接口中定义了`OnActionExecutionAsync`方法

```c#
Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
```

其中，context参数代表`Action`执行的上下文对象，从`contex`t中我们可以获取请求的路径、参数值等信息；`next`参数代表下一个要执行的操作筛选器。一个项目中可以注册多个操作筛选器，这些操作筛选器组成一个链，上一个筛选器执行完了再执行下一个。`nex`t就是一个用来指向下一个操作筛选器的委托，如果当前的操作筛选器是最后一个筛选器的话，`next`就会执行要执行的控制器方法.

![](images\533.png)

当控制器中的方法执行完毕以后，又会执行最后一个筛选器3，然后在执行筛选器2，筛选器1.

在`Filters`目录中创建`MyActionFilter1.cs`，该文件中的代码，如下所示：

```c#
public class MyActionFilter1 : IAsyncActionFilter
    {
        public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
        {
            Console.WriteLine("MyActionFilter1--开始执行之前");
            // next 方法用来执行下一个ActionFilter,如果这是最后一个ActionFilter,它就会执行控制器中实际的方法。
            // next 方法之前的代码是在执行控制器中方法执行之前要执行的代码，而next方法之后的代码是在控制器中方法执行之后要执行的代码。
            ActionExecutedContext r = await next();
            if(r.Exception != null)
            {
                Console.WriteLine("MyActionFilter1--执行失败");
            }
            else
            {
                Console.WriteLine("MyActionFilter1--执行成功");
            }

        }
    }
```

`next`方法的返回值是控制器中方法的执行结果，返回值类型是`ActionExecutedContext`,如果控制器中的方法执行的时候出现了未处理的异常，那么`ActionExecutedContext`的`Exception`属性就是异常对象。

`ActionExecutedContext`的`Result`属性就是操作方法的执行结果。

下面将其添加到容器中。

```c#
builder.Services.Configure<MvcOptions>(opt => {

    opt.Filters.Add<MyExceptionFilter1>();
    opt.Filters.Add<MyActionFilter1>();
});
```

下面在`Test`控制器中在创建一个测试的方法`Test7`,代码如下所示：

```c#
   public IActionResult Test7()
        {
            Console.WriteLine("Test7");
            return Content("hello world");
        }
```

下面在控制台中查看结果，因为这里为了方便查看执行的过程，使用了`Console.WriteLine`方法来打印结果。（注意：由于我们启动项目的时候，首页控制器中对应的方法会被执行，也会执行上面我们定义的`ActionFilter`）

在`Filters`目录下面在创建一个`MyActionFilter2.cs`,该类中的代码如下所示：

```c#
  public class MyActionFilter2: IAsyncActionFilter
    {
        public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
        {
            Console.WriteLine("MyActionFilter2--开始执行之前");
            // next 方法用来执行下一个ActionFilter,如果这是最后一个ActionFilter,它就会执行控制器中实际的方法。
            // next 方法之前的代码是在执行控制器中方法执行之前要执行的代码，而next方法之后的代码是在控制器中方法执行之后要执行的代码。
            ActionExecutedContext r = await next();

            if (r.Exception != null)
            {
                Console.WriteLine("MyActionFilter2--执行失败");
            }
            else
            {
                Console.WriteLine("MyActionFilter2--执行成功");
            }

        }
    }
```

下面将其添加到容器中完成注册

```c#
builder.Services.Configure<MvcOptions>(opt => {

    opt.Filters.Add<MyExceptionFilter1>();
    opt.Filters.Add<MyActionFilter1>();
    opt.Filters.Add<MyActionFilter2>();
});
```

重新访问`Test`控制器中的`test7`方法，来查看`ActionFilter`的执行链情况。

### 10.3 `ActionFilter`案例

####   10.3.1 `TransactionScope`事务

我们知道，控制器中的方法，最终会调用数据层中的方法，完成数据库的操作。

例如：有一个回款的业务场景，我们需要用户`A`的钱数减去对应的值，然后在给`B`用户添加对应的钱数。这个操作就需要使用到事务。

我们知道，数据库事务有一个非常重要的特性，那就是“原子性”，它保证了我们对数据库的多个操作要么全部成功、要么全部失败，进而帮助我们保证业务数据的正确性。但是，事务的使用是比较麻烦的，需要我们手工启用、提交及回滚事务，**我们的业务代码中会充斥着事务管理的代码**。本小节将实现一个对于数据库操作自动启用事务的操作筛选器。

我们可以使用`TransactionScope`简化事务代码的编写。`TransactionScope`是`.NET`中用来标记一段支持事务的代码的类。`EF Core`对`TransactionScope`提供了天然的支持，当一段使用`EF Core`进行数据库操作的代码放到`TransactionScope`声明的范围中的时候，这段代码就会自动被标记为“支持事务”。



`TransactionScope`实现了`IDisposable`接口，如果一个`TransactionScope`的对象没有调用`Complete`就执行了`Dispose`方法，则事务会被回滚，否则事务就会被提交。`TransactionScope`还支持嵌套式事务，也就是多个`TransactionScope`嵌套，只有最外层的`TransactionScope`提交了事务，所有的操作才生效；如果最外层的`TransactionScope`回滚了事务，那么即使内层的`TransactionScope`提交了事务，最终所有的操作仍然会被回滚。

```
关于嵌套的理解；
A() 方法有数据库操作
B()  有数据库操作
C() 有数据库操作

D(){
  A()
  C()
}
E(){
 
}
Main(){
// 开启事务
  TransactionScope{
   D()
   E();  --。假如A方法中也开始事务（属于内层事务），并且提交了，但是Main函数中的事务（属于外层事务）回滚了，则整个事务回滚，也就是A方法中的事务最终也会回滚，即使提交了也无效
  }
  
}
```

这里新创建一个`MVC`项目进行测试。

在新创建的`MVC`项目中安装`EF Core`的包

```
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
```

在`Models`目录下面创建一个实体类`Book.cs`

```c#
  public class Book
    {
        public int Id { get; set; }
        public string? Name { get; set; }
        public double? Price { get; set; }
    }
```

在创建一个`Person.cs`实体类

```c#
 public class Person
    {
        public int Id { get; set; }
        public string? Name { get; set; }
        public int Age { get; set; };
    }
```

同时创建一个`MyDbContext.cs`类，代码如下所示：（这里使用默认的配置）

```c#
  public class MyDbContext:DbContext
    {
        public DbSet<Book> Books { get; set; }
        public DbSet<Person> Persons { get; set; }
        public MyDbContext(DbContextOptions<MyDbContext>opt):base(opt)
        {
            
        }
      
    }
```

将其注入到容器中

```c#
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext<MyDbContext>(opt =>
{
    opt.UseSqlServer("server=.;database=Test1;uid=sa;password=123456;TrustServerCertificate=true");
});

```

将`DbContext`添加到容器中，这里暂时不将数据库链接字符串，写到配置文件中，为了简单。

创建`Test`控制器，在`Test`控制器中添加测试的方法：

```c#
 public class TestController : Controller
    {
        private readonly MyDbContext ctx;
        public TestController(MyDbContext ctx)
        {
            this.ctx = ctx;
        }
        public IActionResult Index()
        {
            return View();
        }
        public IActionResult Test()
        {
            ctx.Books.Add(new Book { Name = ".net core", Price = 89 });
            ctx.Persons.Add(new Person { Name = "zhangsan", Age = 18 });
            ctx.SaveChanges();
            return Content("ok");
        }
    }
```

在上面的代码中，我们先将`MyDbContext`注入进来。

然后在`Test`方法中添加对应的信息。注意：当执行`SaveChanges`方法的时候，会默认的开启事务，保证两条记录要么都插入成功，要么都不插入。

一会我们在修改业务需求。

下面先进行数据库的迁移操作

```
Add-Migration Int
Update-database
```

为了能够演示错误，我们打开数据库，修改表`Books,Persons`中的字段的长度。

把`Books`表中的`Name`字段的数据类型修改为`nvarchar(3)`，这样输入比较长的内容会出现错误。

同样把`Persons`表中的`Name`字段的类型也修改为`nvarchar(3)`

下面执行`Test`这个方法

发现程序出错了，没有插入数据

然后把`Test`方法中的代码，修改成如下的形式：

```c#
 public IActionResult Test()
        {
            ctx.Books.Add(new Book { Name = "ff", Price = 89 });
            ctx.Persons.Add(new Person { Name = "zhangsan", Age = 18 });
            ctx.SaveChanges();
            return Content("ok");
        }
```

这里`Book`的`Name`属性修改成了`ff`，符合字段类型的长度 ，但是`person`的`Name`不符合，再次执行该方法。

程序出错了，没有插入成功，表示以上操作是在一个事务中。

把上面的代码再修改成如下的形式：

```c#
  public IActionResult Test()
        {
            ctx.Books.Add(new Book { Name = "ff", Price = 89 });
            ctx.SaveChanges();
      
            ctx.Persons.Add(new Person { Name = "zhangsan", Age = 18 });
            ctx.SaveChanges();
            return Content("ok");
        }
```

**由于业务场景的需求，需要执行两次`SaveChanges`方法来进行保存。**

第一个`SaveChanges`方法没有出现错误，信息成功插入。

第二个`SaveChanges`方法出现了错误，信息没有插入、

说明以上两个操作没有在同一个事务中。

现在继续修改上面的代码，把以上的操作放在一个`TransactionScope`中。

```c#
public IActionResult Test()
        {
            using (TransactionScope tx = new TransactionScope())
            {
                ctx.Books.Add(new Book { Name = "ff", Price = 89 });
                ctx.SaveChanges();
                ctx.Persons.Add(new Person { Name = "zhangsan", Age = 18 });
                ctx.SaveChanges();
                  tx.Complete(); // 提交事务
                return Content("ok");
            }
        }
```

执行上面的代码，发现没有数据插入(在测试之前，先将数据表中上次插入的记录删除)

上面的代码执行的时候，第二个`SaveChanges`方法还是会抛出异常，但是两个数据表中都没有插入数据，说明以上操作是在一个事务中。

也就说明了只要有一个错误，整个事务都会进行回滚操作。

下面把`Person`中的`Name`属性修改正确看一下两条记录能否插入到数据库中。

这时候发现没有问题。

**当然，这里还需要注意一个问题，就是在异步模式下关于`TransactionScope`的使用问题**

```c#
public async Task<IActionResult> Test() // 异步
        {
    // 需要添加TransactionScopeAsyncFlowOption.Enabled
            using (TransactionScope tx = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled))
            {
                ctx.Books.Add(new Book { Name = "ff", Price = 89 });
               await ctx.SaveChangesAsync(); // 异步
                ctx.Persons.Add(new Person { Name = "zh", Age = 18 });
              await  ctx.SaveChangesAsync(); // 异步
                tx.Complete();
                return Content("ok");
            }
        }
```

在异步的模式下需要给`TransactionScope`构造方法传递`TransactionScopeAsyncFlowOption.Enabled`

为什么呢？

原因：前面我们写的同步的代码都是运行在同一个线程中的，而当异步模式的时候，会产生多线程的情况。

所以这里会通过`TransactionScopeAsyncFlowOption`这个枚举类型中的的`Enabled`属性，启用跨线程连续任务的事务流。

该枚举的文档:`https://learn.microsoft.com/zh-cn/dotnet/api/system.transactions.transactionscopeasyncflowoption?view=net-7.0`

现在的问题：如果使用事务的时候，每次都在控制器的方法中添加`TransactionScope`的代码就比较麻烦了。

为了解决这个问题，我们可以使用`ActionFilter`来进行解决。

#### 10.3.2 `Action Filter`封装`TransactionScope`

在我们所创建的控制器方法中，有可能有些方法不使用事务，这时候，我们可以给这些方法添加一个自定义的`NoTransactionalAttribute`(标识)

在项目中添加一个`Attributes`目录，在该目录下面创建`NoTransactionalAttribute.cs`，该类中的代码如下所示：

```c#
namespace WebApplication3.Attributes
{
    [AttributeUsage(AttributeTargets.Method)]
    public class NoTransactionalAttribute:Attribute
    {
    }
}

```

下面在项目中创建`filters`目录，在该目录下面创建`TransactionScopeFilter.cs`类，该类中的代码如下所示：

```c#
  public class TransactionScopeFilter : IAsyncActionFilter
    {
        public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
        {
            /* context.ActionDescriptor: 该属性中定义的是当前被执行的Action方法的描述信息*/
            /* context.ActionArguments: 该属性中定义的是当前被执行的Action方法的参数信息 */
            /* ControllerActionDescriptor :中定义了当前执行的方法名，控制器名 ，继承了ActionDescriptor*/
            ControllerActionDescriptor controllerActionDescriptor = context.ActionDescriptor as ControllerActionDescriptor;
            bool isTransactionScope = false; // 是否进行事务控制
            if (controllerActionDescriptor != null)
            {
                // 判断当前执行的控制器的方法上是否标注了NoTransactionalAttribute,如果标注了这里是true
                // 反射
                //GetCustomAttributes(要搜索的特性类型，是否搜索该成员的继承链以查找这些特性)
                bool hasNoTransactionalAttribute = controllerActionDescriptor.MethodInfo.GetCustomAttributes(typeof(NoTransactionalAttribute), false).Any();// Any:表示方法上至少标注一个NoTransactionalAttribute,如果标注了为true
                isTransactionScope = !hasNoTransactionalAttribute; // 如果方法上标注了NoTransactionalAttribute，不会进行事务的控制。
                if (isTransactionScope)
                {
                    // 进行事务控制
                    using (TransactionScope ts = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled))
                    {
                        // 执行控制器中具体的方法
                        var result = await next();
                        if(result.Exception == null)
                        {
                            ts.Complete();// 控制器中的方法执行没有错误，则提交事务
                        }
                    }
                }
                else
                {
                    // 不进行事务的管理控制，则直接执行控制器中的方法
                    await next();
                }

            }
        }
    }
```

对上面所创建的`filter`进行注册

```c#
builder.Services.AddDbContext<MyDbContext>(opt =>
{
    opt.UseSqlServer("server=.;database=Test1;uid=sa;password=123456;TrustServerCertificate=true");
});
// 注册TransactionScopeFilter
builder.Services.Configure<MvcOptions>(opt =>
{
    opt.Filters.Add<TransactionScopeFilter>();
});

```

返回到控制器的`Test`方法中进行测试。

```c#
 [NoTransactional]
        public async Task<IActionResult> Test()
        {
           
                ctx.Books.Add(new Book { Name = "ff", Price = 89 });
               await ctx.SaveChangesAsync();
                ctx.Persons.Add(new Person { Name = "zhaaa", Age = 18 });
              await  ctx.SaveChangesAsync();
                
                return Content("ok");
            
        }
```

上面添加了特性`NoTransactional`,这时候没有启用事务的管理，所以`ff`这本书会插入到数据库中。但是在执行插入`zhaaa`用户的时候会出错，不会插入到数据库中。

去掉该特性后，会启用事务管理，所以以上两条记录都不会插入到数据库中。

可以在`TransactionScopeFilter.cs`文件中打上断点进行调试。

### 10.4 `ActionFilter`案例2

我们在`ActionFilter`中添加的代码不仅可以在控制器中的方法之前或者是之后执行，还可以在满足条件的时候终止控制器中方法的执行。

我们知道，在`ActionFilter`中，我们通过`await next()`来执行下一个`ActionFilter`，如果没有下一个`ActionFilter`，程序就会执行控制器中的方法。如果我们不调用`await next()`方法，就可以终止控制器中方法的执行了。

在本小节中，我们将会通过开发一个实现请求限流器功能的`ActionFilter`来演示一下怎样终止控制器中方法的执行。

为了避免恶意客户端频繁发送大量请求而消耗服务器资源，我们要实现`1秒`钟之内最多有一个来自同一个`IP`地址的请求。

当然实际情况不会1秒钟，这里只是为了做测试。

在`filters`目录下面创建`RateLimitActionFilter.cs`文件，该文件中的代码如下所示：

```c#
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.Extensions.Caching.Memory;

namespace WebApplication3.filters
{
    public class RateLimitActionFilter : IAsyncActionFilter
    {
        private readonly IMemoryCache _memoryCache;//注入缓存
        public RateLimitActionFilter(IMemoryCache memoryCache) {
          this._memoryCache = memoryCache;
        }
        public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
        {
            // 获取用户的ip地址
            string ip = context.HttpContext.Connection.RemoteIpAddress!.ToString();
            // 指定缓存的key
            string cacheKey = $"lastVist_{ip}";
            // 从缓存中获取用户上次访问服务器的时间

            long? lastTick = _memoryCache.Get<long>(cacheKey);
            // 如果缓存中不存在上一次访问的时间或者是上次访问的时间距离现在已经超过了1秒钟，那么会 让用户访问控制器中的方法
            // 所以这里调用了next方法。
            // 如果我们能够从缓存中获取时间，说明用户是在1秒钟内又访问了，这时候cache中有时间，这时候返回状态码429，表示访问太频繁，这里没有执行next方法，从而不会执行控制器中的方法。
            //  Environment.TickCount64:当前的时间的毫秒数
            if (lastTick == null || Environment.TickCount64 - lastTick > 1000)
            {
                // 这里设置缓存的绝对过期时间是10毫秒，原因是：有可能用户访问了一个方法后，没有在访问其他的方法，这时候10秒以后清空缓存。避免长期不访问的用户，占用缓存的内存，造成资源的浪费。
                _memoryCache.Set(cacheKey, Environment.TickCount64, TimeSpan.FromSeconds(10));
                 await next();
            }
            else
            {
                context.Result = new ObjectResult("访问太频繁！！") { StatusCode = 429 };
                
            }

        }
    }
}

```

完成容器的添加

```c#
builder.Services.Configure<MvcOptions>(opt =>
{
    opt.Filters.Add<RateLimitActionFilter>(); // 这里建议放在最前面，当限流了以后 就不会执行后面的Filter了，节省资源
    opt.Filters.Add<TransactionScopeFilter>();
});
builder.Services.AddMemoryCache(); // 添加缓存服务
var app = builder.Build();

```

下面进行测试。

```c#
 public IActionResult Test2() {
            return Content("hello");
        }
```

## 11、中间件

### 11.1 什么是中间件

我们知道，在浏览网站或者使用手机`App`加载内容的时候，浏览器或者手机`App`其实在向`Web``服务器发送`HTTP`请求。服务器在收到`HTTP`请求后会对用户的请求进行一系列的处理，比如检查请求的身份验证信息、处理请求报文头、检查是否存在对应的服务器端响应缓存、找到和请求对应的控制器类中的操作方法等，当控制器类中的操作方法执行完成后，服务器也会对响应进行一系列的处理，比如保存响应缓存、设置缓存报文头、设置``CORS`报文头、压缩响应内容等。这一系列操作如果全部硬编码到`Asp.net core` 中，会使得代码的耦合度太高，无法做到按需组装处理逻辑。因此`Asp.net core`基础框架，只是完成了报文解析等一些必要的工作，其他的工作都是由不同的中间件来完成。

![](images\657.png)

`ASP.NET Core`中的中间件则指`ASP.NET Core`中的一个组件。每个中间件由前逻辑、`next`、后逻辑3部分组成，前逻辑为第一段要执行的逻辑代码，`next`为指向下一个中间件的调用，后逻辑为从下一个中间件返回所执行的逻辑代码。每个`HTTP`请求都要经历一系列中间件的处理，每个中间件对请求进行特定的处理后，再将其转到下一个中间件，最终的业务逻辑代码执行完成后，响应的内容也会按照请求处理的相反顺序进行处理，然后形成`HTTP`响应报文返回给客户端。

这些中间件组成一个`管道（pipeline）`，整个`ASP.NET Core`的执行过程就是`HTTP`请求和响应按照中间件组装的顺序在中间件之间流转的过程。开发人员可以对组成管道的中间件按照需要进行自由组合，比如调整中间件的顺序、添加或者删除中间件、自定义中间件等。

说完以上内容，感觉管道与`Filter`是非常相似的，那么它们之间到底有什么不同的呢?

其实在这里我们也可以总结出一点：就是中间件相比于`Filter`是更底层的应用。

具体的区别我们后面再进行分析。

### 11.2 中间件常见概念

要进行中间件的开发，我们需要先了解3个重要的概念：`Map`、`Use`和`Run`。`Map`用来定义一个管道可以处理哪些请求，`Use`和`Run`用来定义管道，一个管道由若干个`Use`和一个`Run`组成，每个`Use`引入一个中间件，而`Run`用来执行最终的核心应用逻辑。`Map、Use`和`Run`的关系如下图所示。

![](images\413.png)

当用户请求`/test1`这个路径的时候，请求就被放到“管道1”进行处理，经过两个`Use`引入的中间件，最后在`Run中`执行完请求。一个管道中可以包含多个`Use`，一般只包含一个`Run`，而且`Run`被放到最后，因为一个`Use`引入的中间件可以把请求转给下一个中间件，但是一旦执行`Run`，处理就终止了。也就是说，`Map`是用来引入请求的，请求来到管道之后，由组成管道的多个`Use`负责对请求进行预处理及请求处理完成后的扫尾工作，`Run负`责主要的业务规则.

### 11.3 中间件执行流程

本小节中，我们将通过简单的案例了解`Map、Use`和`Run`在`ASP.NET Core`中的不同作用。

如果我们创建一个`ASP.NET Core MVC`或者`ASP.NET Core Web AP`I项目，向导会自动帮我们创建模板代码，这些模板代码中会自动帮我们引入一些中间件。为了能够更清晰地了解中间件，我们创建一个空的`ASP.NET Core`项目，然后手动添加中间件。

```c#
  var builder = WebApplication.CreateBuilder(args);
  var app = builder.Build();
  app.Map("/test", async appbuilder => {
        appbuilder.Use(async (context, next) => {
               context.Response.ContentType = "text/html";
               await context.Response.WriteAsync("1  Start<br/>");
               await next.Invoke();
               await context.Response.WriteAsync("1  End<br/>");
           });
       appbuilder.Use(async (context, next) => {
               await context.Response.WriteAsync("2  Start<br/>");
               await next.Invoke();
               await context.Response.WriteAsync("2  End<br/>");
           });
       appbuilder.Run(async ctx => {
               await ctx.Response.WriteAsync("hello middleware <br/>");
           });
     });

//该Map没有中间件
app.MapGet("/", () => "Hello World!");

app.Run();

```

演示上面的程序

在上面的代码中，使用`Map`方法定义了所有对`/test`请求都是有内部定义的管道来进行处理。

在管道的内部，请求会有两个通过`Use`引入的两个中间件来处理。

管道中`Use`的声明顺序就是中间件执行的顺序，一个请求过来的时候，会先执行第一个`Use`声明的中间件，然后再执行第二个`Use`声明的中间件。最后执行`Run`函数。

在中间件中，我们可以使用`await next.Invoke()`来执行下一个中间件；由于`Run`方法不会再把请求向后传递，因此`Run`方法中不需要也不能够再执行`next.Invoke`.

当然`Run`方法执行完毕以后，响应会按照请求**的相反顺序执**行`Use`的`await next.Invoke()`之后的代码，

所以这时候，当`Run`执行结束以后，会依次执行` await context.Response.WriteAsync("2  End<br/>");`和` await context.Response.WriteAsync("1  End<br/>");`

需要注意的是，按照微软的建议**，如果我们在一个中间件中使用`ctx.Response.WriteAsync`等方式向客户端发送响应，我们就不能再执行`next.Invoke`把请求转到其他中间件了。**因为其他中间件中有可能对`Response`进行了更改，比如修改响应状态码、修改报文头或者向响应报文中写入其他数据，这样就会造成响应报文体被损坏的问题.

所以说，在上面的示例代码中，我们在向报文体中写入内容后，又执行`next.Invoke`方法是不推荐的做法，这里我们只是为了做一个演示，让大家能够更好的理解中间件的执行流程

### 11.4  中间件封装

如果在`Use`方法中定义的中间件代码比较简单，我们可以直接将其写到`Use`方法内部。但是如果中间件的代码比较复杂，或者是需要重复的使用一个中间件的话，最好把中间件的代码封装到一个单独的类中，这样的类我们称之为"中间件类"。

下面看一下构建中间件类的基本要求：

```
中间件类是一个普通的.Net 类，它不需要继承任何父类或者实现任何的接口，但是这个类需要有一个构造方法，构造方法中至少要有一个RequestDelegate类型的参数，这个参数用来指向下一个中间件。这个类还需要定义一个名字为`Invoke`或者是`InvokeAsync`的方法，该方法中至少有一个`HttpContext`类型的参数，方法的返回值必须是`Task`类型，中间类的构造方法和`Invoke或者是InvokeAsync`方法还可以定义其他的参数，其他参数会通过依赖注入自动赋值。
```

在项目中创建一个`MiddleWares`文件夹，在该文件夹中创建`TestMiddleWare.cs`文件，该文件中代码如下所示：

```c#
namespace WebApplication5.MiddleWares
{
    public class TestMiddleWare
    {
        private readonly RequestDelegate next;
        public TestMiddleWare(RequestDelegate next)
        {
            this.next = next;
        }
        public async Task InvokeAsync(HttpContext context)
        {
            context.Response.WriteAsync("TestMiddleWare start <br/>");
            await next.Invoke(context); // 执行下一个中间件
            context.Response.WriteAsync("TestMiddleWare end <br/>");
        }
    }
}

```

这里我们按照要求，封装了一个中间件类。

怎样使用呢？

`Program.cs`文件中修改代码：

```c#
  appbuilder.Use(async (context, next) => {
               await context.Response.WriteAsync("2  Start<br/>");
               await next.Invoke();
               await context.Response.WriteAsync("2  End<br/>");
           });
      appbuilder.UseMiddleware<TestMiddleWare>(); // 这里使用了我们自已定义的`TestMiddleWare`这个中间件。
       appbuilder.Run(async ctx => {
               await ctx.Response.WriteAsync("hello middleware <br/>");
           });
```

启动项目，可以看到，我们所创建的中间件起作用了。

以上就是中间件类的基本实现方式。

下面，我们再来做一个简单的案例，校验访问网站的用户的年龄

在`MiddleWares`文件夹下面创建`CheckMiddleWare.cs`这个类，该类中的代码如下所示：

```c#
 public class CheckMiddleWare
    {
        private readonly RequestDelegate next;
        public CheckMiddleWare(RequestDelegate next)
        {
            this.next = next;
        }
         public async Task InvokeAsync(HttpContext context)
        {
            if (context.Request.Query["age"].Count>0)
            {
                int age = Convert.ToInt32(context.Request.Query["age"]);
                if (age >= 18)
                {
                    context.Items["age"] = age;
                    await next(context); // 执行下一个中间件 
                }
                else
                {
                    context.Response.StatusCode = 401;
                }
            }
            else
            {
                await next(context);
            }     

        }
    }
```

下面使用该中间件

```c#
var builder = WebApplication.CreateBuilder(args);
  var app = builder.Build();
  app.Map("/test", async appbuilder => {
      appbuilder.UseMiddleware<CheckMiddleWare>(); // 这里使用CheckMiddleWare这个中间件
      /*  appbuilder.Use(async (context, next) => {
               context.Response.ContentType = "text/html";
               await context.Response.WriteAsync("1  Start<br/>");
               await next.Invoke();
               await context.Response.WriteAsync("1  End<br/>");
           });
       appbuilder.Use(async (context, next) => {
               await context.Response.WriteAsync("2  Start<br/>");
               await next.Invoke();
               await context.Response.WriteAsync("2  End<br/>");
           });
      appbuilder.UseMiddleware<TestMiddleWare>();*/
       appbuilder.Run(async ctx => {
           ctx.Response.ContentType = "text/plain; charset=utf-8"; // 指定返回到客户端信息的编码方式
           if (ctx.Items["age"]!=null)
           {
               int age = Convert.ToInt32(ctx.Items["age"]);               

               await ctx.Response.WriteAsync($"您的年龄是{age},可以访问本网站");
           }
           else
           {
               await ctx.Response.WriteAsync("请输入您的年龄！！");
           }
        
           });
     });
```

在上面的代码中，如果我们发送请求`/test`，就会执行我们创建的`CheckMiddleWare`中间件，然后进行校验用户的年龄。

但是这时候，没有传递`age`参数，中间件中`InvokeAsync`方法中的如下判断就不成立了：

```c#
 if (context.Request.Query["age"].Count>0)
```

这时候直接执行`else`中的代码，` await next(context);`，进入下一个中间件执行，但是这里也没有下一个中间件了，就直接进入了`Run`方法中。这时候`ctx.Items["age"]`中没有值，从而在页面中看到的信息是:`请输入您的年龄！！`

，但是输入`http://localhost:5246/test?age=19`就可以看到页面中展示的信息了。

如果输入`http://localhost:5246/test?age=17` ，执行的是中间件类中的` context.Response.StatusCode = 401;`

返回的状态码就是`401`,表示“未授权”.同时该语句后面没有执行`await next(context)`，请求就不会被传递到其他的中间件中，因此也不会执行`Run`方法中的代码，这个请求就被终止了。

**当我们把数据放入到`context.Items`中的时候，在`Run`方法中也可以从`context.Items`中获取数据，说明`HttpContext.Items`在同一个请求中是共享的，所以可以用它来实现在多个中间件之间传递数据**

除了常用的根据路径进行请求匹配的`Map`方法，`ASP.NET Core`中还提供了其他的Map方法，比如匹配`GET`请求的`MapGet`方法、匹配POST请求的`MapPost`方法。通过`MapWhen`方法中的类型为`Func<HttpContext,bool>`的参数还可以使用自定义的过滤条件来进行请求的匹配

```c#
  app.MapWhen(ctx=>ctx.Request.Headers["AAA"]=="123", async appbuilder => { });
  app.MapWhen(ctx => ctx.Request.Path.StartsWithSegments("/api"), async appbuilder =>
 { });
```

上面的第1行代码定义了一个所有“报文头中`AAA`的值为123”的请求对应的管道，而第2行代码定义了一个所有请求路径以`“/api”`开头的请求对应的管道。

### 11.5 模拟`MVC`框架

通过前面的学习，我们知道`.net core`就是一个平台，而`MVC`是有一个个的中间件组合而成，用来处理`http`请求。

这里我们自己模拟一个简单的`MVC`框架，继续体会`中间件的`应用。

注意：这里的代码能够看懂就可以了。

这里包含了对静态文件处理的中间件，对控制器中方法处理的中间件，以及404中间件。

####   11.5.1  静态文件处理

我们知道，`MVC`框架在处理`wwwroot`文件夹（该文件夹存放的都是静态文件）下的文件的时候，是通过中间件来完成的，下面看一下具体的处理过程。

新创建一个类库项目（`MiniMVC`，保证该项目是一个类库项目，右击选择属性---应用程序--常规--输出类型是类库项目），该该类库项目中创建一个`MyStaticFilesMiddleware.cs`，这个就是用来处理静态文件的中间件。

该中间件的代码如下所示：

```c#
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore;
namespace MiniMVC
{
    public class MyStaticFileMiddleware
    {
        /// <summary>
        /// 对网站中的静态文件进行处理的中间件
       
            private readonly RequestDelegate next;
            private readonly IWebHostEnvironment hostEnv;

            public MyStaticFileMiddleware(RequestDelegate next, IWebHostEnvironment hostEnv)
            {
                this.next = next;
                this.hostEnv = hostEnv;
            }

            public async Task InvokeAsync(HttpContext context)
            {
                string path = context.Request.Path.Value ?? "";
                //根据路径获取wwwroot文件夹下的静态文件
                var file = hostEnv.WebRootFileProvider.GetFileInfo(path);
                if (!file.Exists || !ContentTypeHelper.IsValid(file))
                {
                    await next.Invoke(context); // 如果找不到文件，或者是不是一个合法的静态文件，就执行下一个中间，也就是NotFound中间件
                    return;
                }
                context.Response.ContentType = ContentTypeHelper.GetContentType(file);
                context.Response.StatusCode = 200;
                using var stream = file.CreateReadStream();
                byte[] bytes = await ToArrayAsync(stream);
                await context.Response.Body.WriteAsync(bytes); // 如果找到了静态文件，直接返回给客户端，不需要在执行其他的中间件，所以这里就不需要再调用next方法了
            }

            private static async Task<byte[]> ToArrayAsync(Stream stream)
            {
                using MemoryStream memStream = new MemoryStream();
                await stream.CopyToAsync(memStream);
                memStream.Position = 0;
                byte[] bytes = memStream.ToArray();
                return bytes;
            }
        }
    
}
```

注意：在新创建的类库项目`MiniMVC`中，无法使用`IWebHostEnvironment`，这时候需要单击该类库项目的名称，在打开的页面中，将

```
<Project Sdk="Microsoft.NET.Sdk">
```

修改为:

```
<Project Sdk="Microsoft.NET.Sdk.Web">
```

保存，重新加载项目就可以了。



以下是`ContentTypeHelper.cs`类中的代码。

```c#
using Microsoft.Extensions.FileProviders;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace MiniMVC
{
    public class ContentTypeHelper
    {
        private static readonly Dictionary<string, string> data
            = new(StringComparer.OrdinalIgnoreCase);
        static ContentTypeHelper()
        {
            data[".html"] = "text/html; charset=utf-8";
            data[".htm"] = "text/html; charset=utf-8";
            data[".txt"] = "text/plain; charset=utf-8";
            data[".jpg"] = "image/jpeg";
            data[".jpeg"] = "image/jpeg";
            data[".png"] = "image/png";
            data[".js"] = "application/x-javascript; charset=utf-8";
            data[".css"] = "text/css";
        }

        /// <summary>
        /// 判断一个文件是否是合法的静态文件
        /// </summary>
        /// <param name="file"></param>
        /// <returns></returns>
        public static bool IsValid(IFileInfo file)
        {
            if (file.IsDirectory)
            {
                return false;
            }
            string extension = Path.GetExtension(file.Name);
            return data.ContainsKey(extension);
        }

        /// <summary>
        /// 获取一个文件对应的ContentType
        /// </summary>
        /// <param name="file"></param>
        /// <returns></returns>
        public static string GetContentType(IFileInfo file)
        {
            string extension = Path.GetExtension(file.Name);
            return data[extension];
        }
    }
}

```

下面，我们自己再重新创建一个新的`Asp.net core`项目，注意：这里不使用微软提供好的`MVC`模版。因为这里我们需要再`.net core`中使用我们自己搭建的`MVC`，来处理浏览器的请求。

这里我们引入类库项目,然后进行配置，看一下能否处理静态文件。

在`wwwroot`目录下面添加一个`html`网页，叫做`show.html`

在该网页中插入图片，写入文字。然后启动项目，输入该网页文件的名称就可以访问了。

#### 11.5.2  未找到资源处理

如果所请求的资源不存在，也是单独的交给一个中间件进行处理。

在`MiniMVC`这个类库项目中创建`NotFoundMiddleware.cs`文件，该文件中的代码如下所示：

```c#
using Microsoft.AspNetCore.Http;

namespace MiniMVC
{
    public class NotFoundMiddleware
    {
        /// <summary>
        /// 如果一个请求不能被管道中任何一个中间件处理，也就是请求的地址不存在，
        /// 则ASP.NET Core会向客户端写入状态码为404的响应。
        /// 为了能够显示自定义的报错信息，开发了这个中间件类。
        /// 我们一般把其他中间件放到前面，而把NotFoundMiddleware放到管道中的最后。
        /// 这样，如果任何一个中间件能够处理这个请求，这个请求都会被处理，
        /// 然后短路请求，而如果没有任何一个中间件能够处理这个请求，
        /// 这个请求就会最终由NotFoundMiddleware处理。
        /// </summary>
        private readonly RequestDelegate next;

        public NotFoundMiddleware(RequestDelegate next)
        {
            this.next = next;
        }

        public async Task InvokeAsync(HttpContext context)
        {
            context.Response.StatusCode = 404;
            context.Response.ContentType = "text/html;charset=utf-8";
            await context.Response.WriteAsync("没有找到你所访问的页面");
        }
    }
}

```

进行注册：

```c#
using MiniMVC;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.UseMiddleware<MyStaticFileMiddleware>(); 
app.UseMiddleware<NotFoundMiddleware>(); // 添加了NotFoundMiddleware中间件。
```

启动项目进行测试

#### 11.5.3 处理控制器和方法

创建一个`MVC`空项目，然后修改`Prgram.cs`文件中的代码

```c#
using WebApplication11.Middlewares;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.UseMiddleware<MyStaticFileMiddleware>();
app.UseMiddleware<NotFoundMiddleware>();
app.MapGet("/", () =>
{

    return "Hello World";
});


app.Run();

```

同时在项目中创建一个`wwwroot`文件夹，在该文件夹中创建一个记事本文件，通过浏览器进行访问。

通过这个例子，可以看到`MVC`就是一个中间件。



### 11.6 调整内置中间件的顺序

中间件的组装顺序是非常重要的。本节看一下`Asp.net Core MVC`项目默认生成的代码（这里重新创建一个新的`MVC`项目）

项目代码中默认启用了`StaticFiles`中间件(处理静态文件)，因此如果我们请求的路径能够匹配`wwwroot`文件夹中的静态文件，就会返回这个文件的内容。我们在`wwwroot`文件夹下创建`Home`文件夹，在`Home`文件夹下再创建`Index`文件夹，最后，在`Index`文件夹下再创建`index.html`文件，文件中写入显示“这是静态文件`index.html`”字符串的网页内容。

我们知道默认生成的`ASP.NET Core MVC` 项目还存在一个`HomeController`控制器，该控制器中有`Index`方法。如果生成的项目中没有这个控制器，请创建一个这样的控制器。

然后启动项目，分别访问`/home/index`和`/home/index/index.html`

可以看到，当我们访问`/Home/Index/`的时候，请求被`MVC`的中间件处理，因此执行了`HomeController`中的`Index`方法；当我们访问`/Home/Index/index.html`的时候，由于这个请求在`wwwroot`文件夹下有对应的静态文件，因此这个请求被`StaticFiles中`间件处理，程序输出了`index.html`文件的内容。

`ASP.NET Core`中内置了一个`DefaultFiles`中间件，当执行这个中间件的时候，如果**客户端访问一个文件夹的路径**，程序会尝试检查`wwwroot`对应的路径下是否有默认的文件（比如`default.htm、default.html、index.htm、index.html`）等，如果存在这样的文件的话，请求也会被终止，并且输出默认文件的内容。

接下来，我们在`Program.cs`中的`app.UseStaticFiles`之前加上`app.UseDefaultFiles`，然后执行程序并且分别访问`/Home/Index/`和`/Home/Index/index.html`，访问结果都是输出`“这是静态文件index.html”`。因为`UseDefaultFiles`、`UseStaticFiles`这两个中间件被放在`ASP.NET Core MVC`的核心中间件`UseRouting`之前，所以`/Home/Index`/也被`DefaultFiles和StaticFiles`这两个中间件处理了。

如果我们把`UseDefaultFiles、UseStaticFiles`这两个中间件移动到`UseRouting`中间件之后，再执行程序并且分别访问`/Home/Index/`和`/Home/Index/index.html`这两个路径，访问结果都是输出`HomeController`的`Index`方法的内容。因为`UseRoutin`g中间件放到了`UseDefaultFiles、UseStaticFiles`之前，而这两个请求都被`MVC`中间件处理了。通过这个案例，我们再次认识到，中间件的组装顺序非常重要，在使用它们的时候一定要注意仔细阅读文档中关于中间件组装顺序的说明。



### 11.7 中间件与`Filter`的区别

我们在学习中间件的过程中，可能会感觉中间件和我们前面所学习的`Filter`非常相似，它们都是通过`next`串起来的一系列组合，并且都可以在请求处理的前后执行代码，都可以通过不执行`next`来进行请求的终止。

问题是：它们两者之间有什么区别？

我们知道，中间件是`Asp.net core`中提供的功能，而`Filter`是`Asp.net Core Mvc`提供的功能。

我们知道`MVC`是一个中间件，所以说`Filter`属于`MVC`中间件提供的功能。

因此，中间件和`Filter`的关系如下图所示：

![](images\211.png)

因此，中间件和筛选器所处的层级是不同的，中间件是一个基础的概念，而筛选器是`MVC`中间件中的机制。所以，中间件可以处理所有的请求，无论是针对控制器的请求还是针对静态文件等的请求，而筛选器只能处理对控制器的请求；由于中间件运行在一个更底层、更抽象的级别，

中间件和筛选器可以完成很多相似的功能，比如我们既可以编写“未处理异常中间件”，也可以编写“未处理异常筛选器”，但是未处理异常中间件可以处理所有管道中的异常，而未处理异常筛选器只能处理`ASP.NET Core MVC`中的异常；同样地，我们既可以编写“请求限流中间件”，也可以编写“请求限流筛选器”，但是请求限流中间件可以对所有请求进行限流，而请求限流筛选器只能对控制器的访问进行限流。

由于中间件工作在比筛选器更低的层级中，因此在实现同样的功能的时候，中间件的运行效率更高。比如，我们要实现“请求限流”，如果通过中间件实现，对于超限的请求，我们可以在中间件中对其进行截断；如果通过筛选器的话，超限的请求也会被管道中的多个中间件处理，其中包括`MVC`中间件的处理，从而浪费更多的服务器处理资源。

![](images\821742.png)



总之，在开发一个对请求进行前后逻辑编程的组件的时候，优先选择使用中间件；但是如果这个组件只针对`MVC`或者需要调用一些与`MVC`相关的类的时候，就只能选择筛选器。

在中间件中也可以获取控制器相关的信息。



```c#
 public class MyTestMiddleWare
    {
        private readonly RequestDelegate next;
        public MyTestMiddleWare(RequestDelegate next)
        {
            this.next = next;
        }

	public async Task InvokeAsync(HttpContext context, ILogger<MyExceiptionMiddleWare> logger)
        {
            
                //GetEndpoint() 方法返回一个 Endpoint 对象，该对象包含了关于路由匹配的信息。
                var endpoint = context.GetEndpoint();
                if (endpoint != null)
                {
                    var controllerAc = endpoint!.Metadata.GetMetadata<ControllerActionDescriptor>();
                    var attribute = controllerAc!.MethodInfo.GetCustomAttribute(typeof(NoTransactionScopeAttribute));

                    Console.WriteLine("ActionName=" + controllerAc.ActionName);
                    Console.WriteLine("ControllerName=" + controllerAc.ControllerName);
                }

                await next.Invoke(context);
            }
 }
```

注意：以上中间件要放在`UseRouting`中间件的后面，否则无法获取路由的信息。

```bash
app.UseRouting();
app.UseMiddleware<MyTestMiddleWare>();
```

在实际项目中，中间件和过滤器可以结合使用。例如：

- 使用中间件处理全局的日志记录和异常处理。
- 使用过滤器处理控制器或方法级别的授权和模型验证。

### 11.8异常处理中间件

这里创建一个具有`MVC`模版的项目进行演示

![](images\656.png)

为了进行测试。修改`Program.cs`文件中的代码

```c#
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
}
else
{
    app.UseExceptionHandler("/Product/Error");
}
```

在开发环境中，所访问的控制器中的方法如果出现了错误，会跳转到`/Product/Error`



处理异常如下所示：

```c#
// Configure the HTTP request pipeline.
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
}
else
{

    app.UseExceptionHandler((configuration) =>
    {
        configuration.Run(async context =>
        {
            // 用于 程序内部异常 可以捕获 异常页面中的 路径 错误消息
            var exHandler = context.Features.Get<IExceptionHandlerPathFeature>()!;
            var ex = exHandler.Error;
            if (ex != null)
            {
                // 可以记录日志，跳转到错误页面
                //  context.Response.Redirect("/error");
                await context.Response.WriteAsJsonAsync(new { code = 500, errPath = exHandler.Path, msg = $"服务器内部错误" });
            }
        });
    });
}
```

```c#


```

自定义异常处理中间件

```c#
  public class MyExceptionMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly ILogger<MyExceptionMiddleware> _logger;
        public MyExceptionMiddleware(RequestDelegate next, ILogger<MyExceptionMiddleware> logger)
        {
            _logger = logger;
            _next = next;

        }
        public async Task InvokeAsync(HttpContext context)
        {
            try
            {
                await _next(context);
            }
            catch (Exception e)
            {
                await Handler(context, e);
            }
        }
        private async Task Handler(HttpContext context, Exception exception)
        {
            //异常处理，此处返回json类型
            context.Response.ContentType = "application/json";
            var errorResponse = new ErrorResponse
            {
                Success = false // 表示没有处理成功
            };

            context.Response.StatusCode = (int)HttpStatusCode.InternalServerError;
            errorResponse.Message = exception.Message;
            _logger.LogError(exception.Message);
            var resStr = JsonConvert.SerializeObject(errorResponse);
            await context.Response.WriteAsync(resStr);
            // await context.Response.WriteAsync(exception.Message);

        }
    }
    public class ErrorResponse
    {
        public bool Success { get; set; } = true;
        public string? Message { get; set; }
    }
```

使用：

```c#
app.UseMiddleware<MyExceptionMiddleware>();// 使用自定义异常处理中间件

app.UseStaticFiles();

app.UseRouting();
```



## 12、路由

当浏览器端发送了请求以后，找到对应的控制器和方法，是通过路由完成的。

```
// 匹配到合适的路由
app.UseRouting();

// 定义路由的规则
app.MapControllerRoute(
    name: "default", 
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

**属性路由**

```c#
// 匹配到合适的路由
/*app.UseRouting();*/

app.UseAuthorization();

// 定义路由的规则
/*app.MapControllerRoute(
    name: "default", 
    pattern: "{controller=Home}/{action=Index}/{id?}");*/
app.MapControllers();
```

在`Program.cs`文件中我们使用了`MapControllers`,用来实现属性路由。

`TestController.cs`中的代码如下所示

```c#
namespace WebApplication7.Controllers
{
    [Route("/Test")]
    public class TestController : Controller
    {
        [Route("Index")]
        public IActionResult Index()
        {
          /*  return View();*/
          return Content("Index");
        }
        [Route("Test/{id}")]
        public IActionResult Test(int id)
        {
            return Content("Test"+id);
        }
    }
}

```

以上写法比较麻烦

可以采用如下的写法：

```c#
namespace WebApplication7.Controllers
{
    [Route("[controller]/[action]/{id?}")] 
    public class TestController : Controller
    {
        public IActionResult Index()
        {
          /*  return View();*/
          return Content("Index");
        }
       
        public IActionResult Test(int id)
        {
            return Content("Test"+id);
        }
    }
}
```

`http://localhost:5160/test/index`

输入`index`方法名以后才能访问该方法。

## 13、状态保持

### 13.1  `Cookie`

#### 13.1.1 `Cookie`基本使用

![](images\348.png)

`cookie:`一小段文本，明文。存储在客户端的浏览器内存里面或者磁盘。`cookie`是跟网站相关，百度可以往客户端写`cookie`，`sina`也可写`cookie`，但是百度只能读取跟百度网站相关的`cookie`。
`cookie`会随着请求网站一块发送到服务端【如果请求百度的时候，那么就把百度的cookie放到请求报文里面去，然后发送到服务端。】

`cookie可`以设置一个Path来限制某个路径下面的页面才会把`cookie`发送到后台。
比如：请求图片，请求一个`css、js`，为了提高性能，可以通过 `path`设置页面的所在路径，来控制`cookie`的发送。

```c#
 CookieOptions options = new CookieOptions();
                options.Expires = DateTime.Now.AddMinutes(3);
                options.Path = "product";
```

` Cookie`的域：浏览器往后台发送数据时候，要把`cookie`放到请求报文里面去，发送到后台。
那么有个问题：请求是子域的网页，那么主域的`cookie`会不会发送到服务器呢？
答案：是的。一块发送。如果请求时主域页面，子域的`cooki`e是不会发送到后台的。
如果子域想让请求主域页面的时候也一块发送到后台，设置当前`Cookie`的域为主域可以了。

`cookie`是通过响应报文的方式写到前台。最终写入`Cookie`是通过响应报文头来的

在`TestController.cs`文件中创建`ShowForm`方法，代码如下所示：（实现记录用户的操作）

```c#
   public IActionResult ShowForm() {
            if (Request.Cookies["userName"]!=null)
            {
                ViewBag.userName = Request.Cookies["userName"];
            }
            return View();
        }
```

对应的视图

```html
<form method="post" action="/Test/SetCookie">
    用户名 <input type="text" name="userName" value="@ViewBag.userName" />
   密码 <input type="password" name="userPwd"/>
   <input type="submit" value="登录"/>
</form>
```

`SetCookie`方法的实现，如下所示：

```c#
    public IActionResult SetCookie() {
          string? userName =  Request.Form["userName"];
            string? userPwd = Request.Form["userPwd"];
            if(userName == "admin" && userPwd == "123")
            {
                CookieOptions option = new CookieOptions();
                option.Expires = DateTime.Now.AddMinutes(3);
             
                Response.Cookies.Append("userName", userName, option);
                return Content("ok");
            }
            else
            {
                return Content("用户名密码错误");
            }
         

        }
```

启动项目进行测试，查看报文（请求报文头）。

在`Application`中查看`Cookie`信息的存储。

在生命周期内，访问其他方法，也会带上这个`cookie`信息。

```c#
 public IActionResult Test2()
        {
            if (Request.Cookies["userName"] != null)
            {
                return Content(Request.Cookies["userName"]!.ToString());
            }
            else
            {
                return View();
            }

                
        } public IActionResult Test2()
        {
            return View();  
        }
```

在`Test2`中可以获取到`Cookie`.

#### 13.1.2 封装处理

创建`CookieHelper.cs`文件(在`MVC`项目中创建一个`Untils`文件夹)，该文件中的代码如下所示：

```c#
namespace WebApplication7
{
    public class CookieHelper
    {
        /// <summary>
        /// 获取Cookie信息
        /// </summary>
        /// <param name="context">请求上下文</param>
        /// <param name="key">键</param>
        /// <returns></returns>
        public static string Get(HttpContext context,string key)
        {
            return context.Request.Cookies[key]!;
        }
        /// <summary>
        /// 设置cookie的信息
        /// </summary>
        /// <param name="key">键</param>
        /// <param name="value">值</param>
        /// <param name="expireTime">过期时间</param>
        public static void Set(HttpContext context,string key, string value,int? expireTime) { 
            CookieOptions options = new CookieOptions();
            if (expireTime.HasValue)
            {
                 options.Expires = DateTime.Now.AddMinutes(expireTime.Value);
            }

            context.Response.Cookies.Append(key, value, options);
        }
        /// <summary>
        /// 删除cookie数据
        /// </summary>
        /// <param name="key"></param>
        public static void Remove(HttpContext context,string key)
        {
            context.Response.Cookies.Delete(key);
        }
    }
}

```

进行测试：

```c#
public IActionResult ShowForm() {
            /*  if (Request.Cookies["userName"]!=null)
              {
                  ViewBag.userName = Request.Cookies["userName"];
              }*/
            if (CookieHelper.Get(HttpContext, "userName") != null)
            {
                ViewBag.userName = CookieHelper.Get(HttpContext, "userName");
            }
            return View();
        }
        public IActionResult SetCookie() {
          string? userName =  Request.Form["userName"];
            string? userPwd = Request.Form["userPwd"];
            if(userName == "admin" && userPwd == "123")
            {
                /*  CookieOptions option = new CookieOptions();
                  option.Expires = DateTime.Now.AddMinutes(30);
                *//*  option.Path = "/Test/ShowForm";*//*
                  Response.Cookies.Append("userName", userName, option);*/
                CookieHelper.Set(HttpContext, "userName", userName, 20);
               
                return Content("ok");
            }
            else
            {
                return Content("用户名密码错误");
            }
         

        }
```

### 13.2 `Session`

#### 13.2.1 `Session`基本使用

![](images\817.png)

启用`Session`

```c#
builder.Services.AddControllersWithViews();
builder.Services.AddSession(); // 添加Session到容器中
var app = builder.Build();

app.UseSession();// 使用Session中间件
app.MapControllers();
```

在控制器中进行测试

```c#
 public IActionResult  Login()
        {
            return View();
        }
```

以上方法对应的视图

```html
<form method="post" action="/Test/CheckLogin">
    用户名:<input type="text" name="userName" />
    密码:<input type="password" name="userPwd" />
    <input type="submit" value="登录" />
</form>
```

```c#
 public IActionResult CheckLogin() {
            var userName = Request.Form["userName"];
            var userPwd = Request.Form["userPwd"];
            if(userName == "admin" && userPwd == "123")
            {
                HttpContext.Session.SetString("username", userName!);
                return Redirect("/test/ShowSession");
            }
            else
            {
                return Content("OK");
            }
            
        }
        public IActionResult ShowSession() {
          string name = HttpContext.Session.GetString("username")!;
            if (!string.IsNullOrEmpty(name))
            {
                return Content(name);
            }
            else {
                return Content("请登录才能够访问!");
            }
        }
```

#### 13.2.2 `Session` 相关的配置

![](images\155.png)

#### 13.2.3   存储序列化对象

`Session`在实际应用中大部分情况下存储的还是对象，就像上一小节中，我们一般都是将登录成功的用户信息存储到`session`中。

问题是怎样将对象存储到`session`对象中呢？

安装包：

```
Install-Package Newtonsoft.JSON
```

在`Models`文件夹下面创建`UserInfo.cs`这个实体类，该类中的代码如下所示：

```c#
 public class UserInfo
    {
        public int Id { get; set; } 
        public string? Name { get; set; }    
        public string? Email { get; set; }       
    }
```

修改控制器中的代码

```c#
 public IActionResult CheckLogin() {
            var userName = Request.Form["userName"];
            var userPwd = Request.Form["userPwd"];
            if(userName == "admin" && userPwd == "123")
            {
            /*    HttpContext.Session.SetString("username", userName!);*/
               UserInfo userInfo = new UserInfo() { Id = 1,Name = "zhangsan",Email = "zhangsan@126.com" };
                
               var userJSON = JsonConvert.SerializeObject(userInfo);
                HttpContext.Session.SetString("userInfo", userJSON);
                
                return Redirect("/test/ShowSession");
            }
            else
            {
                return Content("OK");
            }
            
        }
```

在上面的代码中，通过`JsonConvert.SerializeObject`方法，将对象序列化为`JSON`格式的字符串，然后存储到`Session`中。

下面看一下怎样进行获取？

```c#
 public IActionResult ShowSession() {
            /*string name = HttpContext.Session.GetString("username")!;*/
            var userJson = HttpContext.Session.GetString("userInfo");
            var userInfo = JsonConvert.DeserializeObject<UserInfo>(userJson!);
            if (userInfo!=null)
            {
                return Json(userInfo);
            }
            else {
                return Content("请登录才能够访问!");
            }
        }
```

在上面的代码中是通过` JsonConvert.DeserializeObjec`把`json`格式的字符串转换成对应的对象。

启动项目进行测试。

#### 13.2.4  封装处理

如果在向`Session`中存储对象和去数据的时候，都进行序列化和反序列化，写起来比较麻烦。

可以进行封装的处理。

创建一个`SessionHelper.cs`类（在`Untils`文件夹中创建该类），该类中的代码：

```c#
 public class SessionHelper
    {
        public static void Set<T>(HttpContext context,string key,T obj)
        {
            context.Session.SetString(key,JsonConvert.SerializeObject(obj));
        }
        public static T GET<T>(HttpContext context,string key)
        {
            return JsonConvert.DeserializeObject<T>(context.Session.GetString(key)!)!;
        }
    }
```

控制器中的代码的修改：

```c#
  public IActionResult CheckLogin() {
            var userName = Request.Form["userName"];
            var userPwd = Request.Form["userPwd"];
            if(userName == "admin" && userPwd == "123")
            {
            /*    HttpContext.Session.SetString("username", userName!);*/
               UserInfo userInfo = new UserInfo() { Id = 1,Name = "zhangsan",Email = "zhangsan@126.com" };

                /* var userJSON = JsonConvert.SerializeObject(userInfo);
                  HttpContext.Session.SetString("userInfo", userJSON);*/
                SessionHelper.Set(HttpContext,"userInfo",userInfo);
                return Redirect("/test/ShowSession");
            }
            else
            {
                return Content("OK");
            }
            
        }
```

```c#
 public IActionResult ShowSession() {
            /*string name = HttpContext.Session.GetString("username")!;*/
            /*var userJson = HttpContext.Session.GetString("userInfo");
            var userInfo = JsonConvert.DeserializeObject<UserInfo>(userJson!);*/
          var userInfo =  SessionHelper.GET<UserInfo>(HttpContext, "userInfo");
            if (userInfo!=null)
            {
                return Json(userInfo);
            }
            else {
                return Content("请登录才能够访问!");
            }
        }
```

下面启动项目进行测试

#### 13.2.5  `Protobuf`序列化

![](images\637.png)

```
     XML、JSON是目前常用的数据交换格式，它们可读性较好。但序列化后的数据字节很大，序列化和反序列化的时间较长，数据传输效率不高。

        Protobuf和Xml、Json序列化的方式不同，采用了二进制字节的序列化方式，用字段索引和字段类型通过算法计算得到字段之前的关系映射，从而达到更高的时间效率和空间效率，特别适合对数据大小和传输速率比较敏感的场合使用。

```

第一步：给`Models/UserInfo.cs`实体类添加标识，如下所示：

```c#
using ProtoBuf;

namespace WebApplication7.Models
{
    [ProtoContract]
    public class UserInfo
    {
        [ProtoMember(1)]
        public int Id { get; set; }
        [ProtoMember(2)]
        public string? Name { get; set; }
        [ProtoMember(3)]
        public string? Email { get; set; }
        
    }
    
 
}
```

序列化的类需要通过 `[ProtoContract]` 进行标识，里面的属性/字段则需要使用`[ProtoMember(x)]`标识，因为在序列化的时候，将使用整数x替换字段名称，这样能够节省大量内存

对于字段标识符，有以下几点需要注意：

- 它们必须是正整数（为了更好的可移植性，x应该 <= 536870911 并且不再 19000-19999 范围内）
- **在单个类中，它们必须是唯一的**
- 标识符不能与任何继承标识符冲突
- 数字越小占用的内存也越小，因此不要从100000 这种很大的值开始
- 标识符十分重要，修改成员名称没有关系，但修改标识符就相当于修改了数据

第二步：对所封装的`SessionHelper.cs`类中的代码进行修改：

```c#
using Newtonsoft.Json;
using ProtoBuf;

namespace WebApplication7
{
    public class SessionHelper
    {
        /*  public static void Set<T>(HttpContext context,string key,T obj)
          {
              context.Session.SetString(key,JsonConvert.SerializeObject(obj));
          }
          public static T GET<T>(HttpContext context,string key)
          {
              return JsonConvert.DeserializeObject<T>(context.Session.GetString(key)!)!;
          }*/
        public static void Set<T>(HttpContext context, string key, T obj)
        {
            if(obj == null)
            {
                return ;
            }
            // 流的本质就是二进制数据
            using (var ms = new MemoryStream())
            {
                // 将obj对象序列到ms内存流中。
                Serializer.Serialize(ms, obj);
                context.Session.Set(key,ms.ToArray()); // 这里的Set方法的第二个参数就是byte数组
            }
        }
        public static T? GET<T>(HttpContext context, string key)
        {
            var buffer = context.Session.Get(key);
            if(buffer != null)
            {
                using (var ms = new MemoryStream(buffer))
                {
                    return Serializer.Deserialize<T>(ms);
                }
            }
            return default;
        }
    }
}

```

控制器中方法的代码不需要修改，启动项目进行测试。

思考题：假设有三个控制器，每个控制器中有10个方法，都需要登录以后才能够访问，也就是`Session`中必须有值，应该怎样进行处理。

## 14、验证码

控制器中的代码：

```c#
 public IActionResult CreateImageCode() {

            string code = CreateRandomCode(5);
            HttpContext.Session.SetString("imgCode",code);
        
            return File(CreateValidateGraphic(code), "image/Jpeg");
        }

        private string CreateRandomCode(int codeCount)
        {
            string allChar = "0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,W,X,Y,Z";
            string[] allCharArray = allChar.Split(',');
            string randomCode = "";
            int temp = -1;
            Random rand = new Random();
            for (int i = 0; i < codeCount; i++)
            {
                if (temp != -1)
                {
                    rand = new Random(i * temp * ((int)DateTime.Now.Ticks));
                }
                int t = rand.Next(35);
                if (temp == t)
                {
                    return CreateRandomCode(codeCount);
                }
                temp = t;
                randomCode += allCharArray[t];
            }
            return randomCode;
        }
        /// <summary>
        /// 创建验证码的图片
        /// </summary>
        public byte[] CreateValidateGraphic(string validateCode)
        {
            using (Bitmap image = new Bitmap((int)Math.Ceiling(validateCode.Length * 16.0), 27))
            {
                using (Graphics g = Graphics.FromImage(image))
                {
                    try
                    {
                        //生成随机生成器
                        Random random = new Random();
                        //清空图片背景色
                        g.Clear(Color.White);
                        //画图片的干扰线
                        for (int i = 0; i < 25; i++)
                        {
                            int x1 = random.Next(image.Width);
                            int x2 = random.Next(image.Width);
                            int y1 = random.Next(image.Height);
                            int y2 = random.Next(image.Height);
                            g.DrawLine(new Pen(Color.Silver), x1, y1, x2, y2);
                        }
                        Font font = new Font("Arial", 13, (FontStyle.Bold | FontStyle.Italic));
                        // 线性渐变画刷
                        LinearGradientBrush brush = new LinearGradientBrush(new Rectangle(0, 0, image.Width, image.Height),
                         Color.Blue, Color.DarkRed, 1.2f, true);
                        g.DrawString(validateCode, font, brush, 3, 2);
                        //画图片的前景干扰点
                        for (int i = 0; i < 100; i++)
                        {
                            int x = random.Next(image.Width);
                            int y = random.Next(image.Height);
                            image.SetPixel(x, y, Color.FromArgb(random.Next()));
                        }
                        //画图片的边框线
                        g.DrawRectangle(new Pen(Color.Silver), 0, 0, image.Width - 1, image.Height - 1);
                        //保存图片数据
                        MemoryStream stream = new MemoryStream();
                        image.Save(stream, ImageFormat.Jpeg);
                        //输出图片流
                        return stream.ToArray();
                    }
                    finally
                    {
                        g.Dispose();
                        image.Dispose();
                    }
                }
                  
            }
              
        }
```

![](images\5.jpg)

`views/Test/Login.cshtml`登录表单中的代码：

```html
<form method="post" action="/Test/CheckLogin">
    用户名:<input type="text" name="userName" /> <br/>
    密码:<input type="password" name="userPwd" /> <br/>
    验证码:<input type="text" name="userCode"/><br/>
    <img src="/test/CreateImageCode" onclick="this.src='/test/CreateImageCode?d='+new Date()" />
    <input type="submit" value="登录" />
</form>
```

下面继续修改`CheckLogin`方法中的代码需要判断验证码是否正确。

```c#
 public IActionResult CheckLogin() {
            var userName = Request.Form["userName"];
            var userPwd = Request.Form["userPwd"];
            var userCode = Request.Form["userCode"]; // 接收验证码
            if(HttpContext.Session.GetString("imgCode") == "")
            {
                return Content("验证码不能为空!!");
            }
     // 在验证码的比较中需要忽略大小写
            if(!string.Equals(HttpContext.Session.GetString("imgCode"),userCode,StringComparison.CurrentCultureIgnoreCase))
            {
                return Content("验证码输入错误!!");
            }
            if(userName == "admin" && userPwd == "123")
            {
            /*    HttpContext.Session.SetString("username", userName!);*/
               UserInfo userInfo = new UserInfo() { Id = 1,Name = "zhangsan",Email = "zhangsan@126.com" };

                /* var userJSON = JsonConvert.SerializeObject(userInfo);
                  HttpContext.Session.SetString("userInfo", userJSON);*/
                SessionHelper.Set(HttpContext,"userInfo",userInfo);
                return Redirect("/test/ShowSession");
            }
            else
            {
                return Content("OK");
            }
            
        }
```



## 15、`AJAX`应用

### 15.1   什么是`Ajax`

什么是`AJAX`?

```
Ajax 是浏览器中的技术：用来实现客户端网页请求服务器的数据。
它的英文全称是 Asynchronous Javascript And  XML
```

![](images\505.png)

![](images\557.png)

### 15.2 使用`axios` 发送`get`请求



新建一个`MVC`项目(`WebApplication8`)，创建一个`UserInfoController.cs`,为所对应的`Index`方法创建视图。

视图中的代码如下所示

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <!-- 必须先导入 axios 的库文件，然后就可以调用 axios() 函数了 -->
    <script src="/js/axios.js"></script>

    <script>
        // =================================== 目标 ===================================
        // 发起 GET 请求，获取图书列表的数据
        // 

        axios({
            // 请求的url地址
            url: '/UserInfo/GetBooks',
            // 请求方式： get post delete put patch
            method: 'get'
            
        }).then(function (result) {
            // 该回调函数会在请求成功的时候会来执行
            // 形参 result（对象） 里面包含有 服务器响应回来的结果（data属性中）
            console.log('该回调函数会在请求成功的时候会来执行')
            console.log(result)
            console.log(result.data) // 服务器响应回来的结果
        })
    </script>
</body>

</html>
```

这里需要把`axios.js`这个文件添加到`wwwroot`目录下的`js`目录中。

```c#
 public IActionResult GetBooks()
        {
            List<Book>list = new List<Book>()
            {
                new Book(){Id = 1, Title ="C#高级", Author = "张三",Description = "包含c#高级知识点",Price = 80 },
                new Book(){Id = 2, Title ="Vue高级", Author = "李四",Description = "包含Vue高级知识点",Price = 70 },
                new Book(){Id = 3, Title =".Net Core高级", Author = "王五",Description = "包含.Net Core高级知识点",Price = 90 }
               
            };
            return Json(new { code = 200, data = list });
        }
```

`Models/Book.cs`实体类的代码如下所示：

```c#
    public class Book
    {
        public int Id { get; set; }
        public string? Title { get; set; }
        public string? Description { get; set; }
        public string? Author { get; set; }
        public double Price { get; set; }
    }
}
```

启动项目进行测试。

15.3 

```html
<script>
        // =================================== 目标 ===================================
        // 发起 GET 请求，获取图书列表的数据
        // 

        axios({
            // 请求的url地址
            url: '/UserInfo/GetBook',
            // 请求方式： get post delete put patch
            method: 'get',
           // params 参数是用来指定查询条件
            params:{
                id:12,
                  // bookname: '红楼梦'
            }
        }).then(function (result) {
            
            console.log(result.data) // 服务器响应回来的结果
        })
    </script>
```

`GetBook`方法的实现如下所示：

```c#
        public IActionResult GetBook(int id)
        {
            List<Book> list = new List<Book>()
            {
                new Book(){Id = 1, Title ="C#高级", Author = "张三",Description = "包含c#高级知识点",Price = 80 },
                new Book(){Id = 2, Title ="Vue高级", Author = "李四",Description = "包含Vue高级知识点",Price = 70 },
                new Book(){Id = 3, Title =".Net Core高级", Author = "王五",Description = "包含.Net Core高级知识点",Price = 90 }

            };
           var book = list.Where(b=>b.Id == id).FirstOrDefault();
            if(book != null)
            {
                return Json(new {code = 200, data = book});
            }
            else
            {
                return Json(new {code = 404 ,msg = "没有找到对应的书籍!!"});
            }

        }
```

启动项目进行测试。

### 15.3  查询参数的本质

```html
<script>
    // =================================== 查询参数的本质 =================================== 
    // 1. 查询参数会拼接到url地址后面，使用  ?  符号隔开
    // 2. 查询参数的键和值之间使用  =    进行分隔
    // 3. 并且多个查询参数之间使用  &   符号进行分隔



    axios({
      url: '/UserInfo/GetBook',
      method: 'get',

      // params的查询参数，也可以直接这样书写url地址
      // url: '/UserInfo/GetBook?id=2&age=19',

      // params 参数是用来指定查询条件
      params: {
        // 查询id为2的那一本书
        id: 2,
        age: 19,
        bookname: '红楼梦'
      }
    }).then((res) => {
      console.log(res)
    })


    // =================================== URL 编码处理 ===================================
    //  了解即可 （axios 会自动帮我们处理好编码）
    // encodeURI()  编码
    // decodeURI()  解码

    console.log(encodeURI('西游记')) // %E8%A5%BF%E6%B8%B8%E8%AE%B0
    console.log(decodeURI('%E8%A5%BF%E6%B8%B8%E8%AE%B0'))
  </script>
```

### 15.4 `使用axios发起POST请求`

```c#
<button id="btnPOST">新增数据</button>
    <!-- 必须先导入 axios 的库文件，然后就可以调用 axios() 函数了 -->
    <script src="/js/axios.js"></script>

    <script>
        document.querySelector('#btnPOST').addEventListener('click', function () {
            axios({
                method: 'post',
                url: '/userInfo/addbook',               
                data: {
                    // 发送给服务器的数据
                    Title: 'React',
                    Author: '马六',
                    Description: 'React 高级编程',
                    Price:79
                }
            }).then(({ data: res }) => {
                console.log(res) // 对应的是啥？服务器响应回来的数据
            })
        })
    </script>
```

以上是视图中的代码

```c#
  public IActionResult AddBook([FromBody] Book book) // 注意：这里必须添加FromBody 才可以进行模型的绑定
        {
           int maxId = list.Max(b=>b.Id);
            book.Id = maxId+1;
            list.Add(book);
            return Json(new { code = 200, book });
        }
```

以上是控制器中`AddBook`方法中的代码

同时上面`list`数据源也定义在最上面

```c#
 public class UserInfoController : Controller
    {
        List<Book> list = new List<Book>()
            {
                new Book(){Id = 1, Title ="C#高级", Author = "张三",Description = "包含c#高级知识点",Price = 80 },
                new Book(){Id = 2, Title ="Vue高级", Author = "李四",Description = "包含Vue高级知识点",Price = 70 },
                new Book(){Id = 3, Title =".Net Core高级", Author = "王五",Description = "包含.Net Core高级知识点",Price = 90 }

            };
        public IActionResult Index()
        {
            return View();
        }
```

### 15.5  测试POST的请求体和查询参数

```html
 <script>
  
 
    // 注意：在浏览器中，GET 请求比较特殊：它只有查询参数，没有请求体

    // get请求方式：数据写在 params（查询参数，数据放到了url地址后面）
    // post请求方式：数据写在data（数据在请求体）

    axios({
      method: 'get',
      url: 'http://www.xxx.top:3009/api/get',
      params: {
        a: 1,
        b: 2
      },

      // 发送get请求，在data中传递数据，写了白写
      data: {
        c: 3,
        d: 4
      }
    }).then(({ data: res }) => {
      console.log(res)
    })


    // 注意点：
    //  对于 axios 在使用的时候，method url data params 这些都是固定的配置，单词不能写错
    //  对于params data里面写啥，具体看后面学习的接口文档
    /* axios({
      method: 'post',
      url: 'http://www.xxxx.top:3009/api/post',

      // 查询参数
      params: {
        a: 1,
        b: 2
      },

      // 1. 当请求方式为post的时候，既可以带params查询参数，也可以带data请求体数据
      // 2. 当请求方式为get的时候，可以写params查询参数，不可以写data
      data: {
        c: 3,
        d: 4
      }
    }).then(({ data: res }) => {
      console.log(res)
    }) */
     
    
  </script>
```

### 15.6  用户登录

在控制器中创建一个`Login`方法，如下所示：

```c#
 public IActionResult Login()
        {
            return View();
        }
```

以上方法对应的视图中的代码，如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css">
    <link rel="stylesheet" href="/css/login.css"> <!--引入了样式-->
</head>

<body>
    <div class="login-box">
        <div class="form-group">
            <label for="username">Account</label>
            <!-- 账号 -->
            <input type="text" class="form-control" id="username" autocomplete="off">
            <small id="emailHelp" class="form-text text-muted">The available account is <strong>admin</strong></small>
        </div>
        <div class="form-group">
            <!-- 密码 -->
            <label for="password">Password</label>
            <input type="password" class="form-control" id="password">
            <small id="emailHelp" class="form-text text-muted">The available password is <strong>123456</strong></small>
        </div>
        <button type="submit" class="btn btn-primary" id="btnLogin">Submit</button>
    </div>

    <script src="/js/axios.js"></script>

    <script>
        // 请求方式 POST
        // 参数:  username 用户名     password  密码  ==> 请求体参数，写在data中

        // 步骤
        //  1. 给按钮注册click
        //  2. 获取输入框的值 ==> value属性
        //  3. 使用axios发送请求，之后根据响应结果，做提示

        // 1.
        document.querySelector('#btnLogin').addEventListener('click', function () {
            // 2.
            let username = document.querySelector('#username').value
            let password = document.querySelector('#password').value
            // console.log(username, password)

            // 3.
            axios({
                method: 'post', // post 无论大小写都是可以的
                url: '/userInfo/UserLogin',
                data: {
                    // 对象属性简写
                    username,
                    password
                }
            }).then(({ data: res }) => {
                // 请求成功

                console.log(res) // res 服务器响应回来的数据

                // 200 是业务状态码（不是写死的，从响应体数据里面去看）
                if (res.code === 200) {
                    // 登录成功
                    alert('恭喜你，登录成功了，稍后跳转去首页')
                    // location.href = 'http://www.jd.com'
                } else {
                    // 登录失败
                    alert(res.msg)
                }
            })
        })
    </script>
</body>

</html>
```

`UserLogin`这个方法中的代码如下所示：

```c#
      public IActionResult UserLogin([FromBody] JsonObject value) {

           var list = value.ToList();
             if (list.Count == 0) return Json(new {code = 500,msg = "请输入用户名和密码" } );
            var username = list[0].Value!.ToString();
            var password = list[1].Value!.ToString();


            if (username == "admin" && password == "123456")
            {
                return Json(new { code = 200 });
            }
            else
            {
                return Json(new { code = 403, msg = "用户名密码错误!!" });
            }
        }
```

`JsonObject`:表示可变 `JSON `对象。实现了`[IEnumerable]`

启动项目进行测试

### 15.7 `form-serialize`插件应用

当表单的元素非常多的情况下，我们如果还是通过`document`的方式一个一个的获取，就比较麻烦了，这里可以使用`form-serialize`这个插件来快速的获取表单元素，非常的方便。

这一小节，我们来看一下该插件的使用。

在控制器中创建一个方法

```c#
  public IActionResult ShowFow()
        {
            return View();
        }
```

对应的视图中的代码如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css">
    <link rel="stylesheet" href="/css/login.css">
</head>

<body>
    <div class="login-box">
        <form><!---注意：这里添加了form标签-------------------------------------->
            <div class="form-group mb-3">
                <label for="username">Account</label>
                <!---------------- 账号:这里添加了name属性----------------->
                <input type="text" class="form-control" name="username" id="username" autocomplete="off" />
                <small id="emailHelp" class="form-text text-muted">The available account is <strong>admin</strong></small>
            </div>
            <div class="form-group mb-3">
                <!-- ------------------密码这里添加了name属性 -------------------------->
                <label for="password">Password</label>
                <input type="password" class="form-control" name="password" id="password" />
                <small id="emailHelp" class="form-text text-muted">The available password is <strong>123456</strong></small>
            </div>
            <!----------------------这里修改成了submit---------------------------->
            <button type="submit" class="btn btn-primary" id="btnLogin">Submit</button>
        </form>
    </div>

    <script src="/js/axios.js"></script>
    <script src="/js/form-serialize.js"></script><!------------------引入了form-serialize插件------------------------->
    <script>
             // 引入form-serialize插件，提供 serialize 函数，从而获取表单数据
        // serialize(form表单的DOM对象)
            // 都可以获取到表单数据
        // serialize(form)  // 'username=admin&password=123456'
        // serialize(form, { hash: true })  // js对象 {username: 'admin', password: '123456'}
        document.querySelector('form').addEventListener('submit', function (e) {
            // 2.
            e.preventDefault() //------------------------------------阻止默认行为

            // 提交的时候，serialize插件来获取表单数据
            let data = serialize(this, {
                // {} 配置对象 hash 配置，可以将 收集到的表单数据是个js对象格式
                hash: true
            })
            console.log("data =", data)

            // 3.
           
            axios({
                method: 'post',
                url: '/userInfo/UserLogin',
                // 这个data不能省，否则没有提交数据给服务器
                data  // 完整的写法 data:data,由于同名，所以可以省略
            }).then(({ data: res }) => {
                console.log(res)
            })
           
        })
    </script>
</body>

</html>
```

### 15.8  `FormData` 基本使用

概念：`FormData` 是浏览器提供的一个 `WebAPI`，它以键值对的方式存储数据(二进制数据)

应用场景：`FormData + Ajax` 技术实现文件上传的功能

文档:`https://developer.mozilla.org/zh-CN/docs/Web/API/FormData/Using_FormData_Objects`

```
FormData 是一个构造函数，new FormData() 即可得到 FormData 对象：
const fd = new FormData() // 创建一个空白的 FormData 对象，里面没有包含任何数据。
调用 FormData 对象的 append(键, 值) 方法，可以向空白的 FormData 中追加键值对数据，其中：
 键表示数据项的名字，必须是字符串
 值表示数据项的值，可以是任意类型的数据
 
 
fd.append('username', '张三') // 键是 username，值是字符串类型
fd.append('age', 20) // 键是 age， 值是数字类型
fd.append('avatar', 图片文件) // 键是 avatar， 值是文件类型
 
```

在控制中创建一个方法，如下所示：

```c#
 public IActionResult ShowFormData()
        {

            return View();
        }
```

该方法对应的视图代码如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <input type="file" id="iptFile" accept="image/*">
    <script>
        let iptFile = document.querySelector('#iptFile')

        // =========================== FormData的基本使用 ===========================

        // FormData 是构造函数，new FormData得到其实例对象

        let fd = new FormData() // 空的

        // fd.append(键, 值) // 键 必须是字符串类型

        fd.append('username', 'zs')
        fd.append('age', 19)

        // fd存选择好的文件数据

        // 文件域有change事件（监听文件域的change事件），当选择的文件发生了改变就会触发change事件
        iptFile.addEventListener('change', function () {
            // console.log('change事件触发了，文件改变了')

            // 如何去获取选择的文件 ==> FormData存文件
            // 需要借助于文件域的files属性，这存在用户选择的文件
            console.log(this.files)
           fd.append('photo', this.files[0])

             fd.forEach((value, key) => {
               console.log(key, value)
             })
        })

            // 可以配合 forEach方法来遍历输出
            //  第一个形参value 值，第二个形参key 键
            // fd.forEach((value, key) => {
            //   console.log(key, value)
            // })
    </script>
</body>

</html>
```

### 15.9  `FormData`实现文件上传

在控制器中创建一个方法

```c#
 public IActionResult ShowFileUp()
        {
            return View();
        }
```

对应的视图中的代码如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>案例-头像上传</title>
    <link rel="stylesheet" href="/lib//bootstrap/dist/css/bootstrap.css">
    <style>
        .thumb-box {
            text-align: center;
            margin-top: 50px;
        }

        .thumb {
            width: 250px;
            height: 250px;
            object-fit: cover;
            border-radius: 50%;
        }
    </style>
</head>

<body>
    <div class="thumb-box">
        <!-- 头像 -->
        <img src="" class="img-thumbnail thumb" alt="">
        <div class="mt-2">
            <!-- 文件选择框 -->
            <!-- accept 属性表示可选择的文件类型 -->
            <!-- image/* 表示只允许选择图片类型的文件 -->
            <input type="file" id="iptFile" accept="image/*" style="display: block;">
            <!-- 选择头像图片的按钮 -->
            <button class="btn btn-primary" id="btnChoose">选择 & 上传图片</button>
        </div>
    </div>
    <script src="/js/axios.js"></script>
    <script>
      

        let btnChoose = document.querySelector('#btnChoose')
        let iptFile = document.querySelector('#iptFile')
        let img = document.querySelector('.thumb')

        // 功能
        //  1. 点击按钮，弹出文件选择框  ==> 模拟点击文件选择器，从而实现弹框来选择文件
        //  2. 实现文件的上传功能

        btnChoose.addEventListener('click', function () {
            iptFile.click()
        })

        // FormData 存文件  ==> axios 发请求 (看接口文档)
        iptFile.addEventListener('change', function () {
            // 用户选择的文件，该如何拿到？
            console.log(this.files[0])

            // 当this.files[0] 是undefined的时候，表示用户未选中文件，以下代码不用执行
            if (!this.files[0]) {
                return // 阻止后续代码的执行
            }

            // FormData 构造函数 new一起使用
            let fd = new FormData()
            fd.append('avatar', this.files[0])

            // axios 发请求代码
            axios({
                method: 'post',
                // 请求的url地址一定要从接口文档中去复制
                url: '/userInfo/fileupload',
                // data的值是fd（把FormData存的数据给发送到服务器上）
                data: fd
            }).then(({ data: res }) => {
                console.log(res)

                // 更换图片（以下写法有问题，res.url 缺少根路径）
                // img.src = res.url // error

                img.src = `http://localhost:5050/${res.url}`
            })
        })
    </script>
</body>

</html>
```

`FileUpload`方法中的代码，如下所示：

```c#
 private readonly IWebHostEnvironment webHostEnvironment;

        public UserInfoController(IWebHostEnvironment webHostEnvironment)
        {
            this.webHostEnvironment = webHostEnvironment;
        }
   ///注意需要在构造函数中注入IWebHostEnvironment


public async Task<IActionResult> FileUpload() {
            var file = Request.Form.Files["avatar"]; // 接收上传的图片文件
            if (file == null) return Json(new { code = 500, msg = "请选择上传文件" });
            string fileName = Guid.NewGuid().ToString()  + Path.GetExtension(file.FileName);
            // 构建文件存储的路径（一定要放在wwwroot目录下面）
            var filePath = Path.Combine(webHostEnvironment.ContentRootPath, "wwwroot/upload", fileName);
          
            using (FileStream fileStream = new FileStream(filePath, FileMode.Create, FileAccess.Write))
            {
                await file.CopyToAsync(fileStream);
                return Json(new { code=200, url="upload/"+fileName }); // 将上传成功的图片路径进行返回
            }

        }
```

注意：由于这时候的`IFormFile `无法获取到`FormData`中的数据，所以不能写成`FileUpload(IFormFile file)`的形式，所以这里通过`Request.Form.Files`来进行接收。

同时，还要注意，我们需要把上传成功的图片的路径返回，然后视图中进行展示，所以上传成功的图片文件需要放到`wwwroot`目录下面。

因为中间件`app.UseStaticFiles();`处理的就是`wwwroot`中的静态文件

启动项目进行测试。

### 15.10  `AJAX`案例--图书管理

####   15.10.1  图书列表展示

在控制器中创建方法

```c#
public ActionResult BookList() {
            return View();
        }
```

视图中的代码，如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <!-- 引入 lib 目录下的 bootstrap 样式表 -->
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css">
    <style>
        :root {
            font-size: 15px;
        }

        body {
            padding-top: 15px;
        }
    </style>
</head>

<body>

    <!-- 栅格系统 -->
    <div class="container-fluid">
        <!-- 栅格系统中的一行 -->
        <div class="row">
            <!-- 左侧的表格，占了 8 列 -->
            <div class="col-sm-8">
                <table class="table table-bordered table-striped table-dark table-hover text-center">
                    <thead>
                        <!-- 表头行 -->
                        <tr>
                            <th scope="col">Id</th>
                            <th scope="col">书名</th>
                            <th scope="col">作者</th>
                            <th scope="col">价格</th>
                            <th scope="col">简介</th>
                            <th scope="col">操作</th>
                        </tr>
                    </thead>
                    <tbody>
                        <!-- 表格中的每一行 -->
                        <!-- <tr>
                          <th scope="row">xxx</th>
                          <td>xxx</td>
                          <td>xxx</td>
                          <td>xxx</td>
                          <td>
                            <button type="button" class="btn btn-link btn-sm btn-del">删除</button>
                          </td>
                        </tr> -->
                    </tbody>
                </table>
            </div>

            <!-- 右侧的添加区域，占了 4 列 -->
            <div class="col-sm-4">
                <!-- 添加图书的卡片 -->
                <div class="card text-white bg-secondary sticky-top">
                    <div class="card-header">添加新图书</div>
                    <form class="card-body bg-light" id="addForm">
                        <!-- 书名 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">书名</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书名称" name="title">
                        </div>
                        <!-- 作者 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">作者</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入作者名字" name="author">
                        </div>
                        <!-- 出版社 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">简介</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书简介" name="description">
                        </div>

                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">价格</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书价格" name="price">
                        </div>
                        <!-- 添加按钮 -->
                        <button class="btn btn-dark" type="submit">添加</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <script src="/js/form-serialize.js"></script>
    <script src="/js//axios.js"></script>
    <script>
        // 功能
        // 1. 渲染数据
        // 2. 添加数据
        // 3. 删除数据

        let tbody = document.querySelector('tbody')
        let addForm = document.querySelector('#addForm')

        // 功能1. 渲染数据 ==> 发送ajax请求，获取图书数据，展示到 tbody
        axios({
            method: 'get',
            url: '/userInfo/getbooks'
        }).then(({ data: res }) => {
            console.log(res)

            if (res.status !== 200) {
                // 获取失败了
                alert(res.msg)
            } else {
                // 获取成功了 ==> 遍历res.data数组（forEach + map）
                tbody.innerHTML = res.data.map(item => `
                  <tr>
                    <th scope="row">${item.id}</th>
                    <td>${item.title}</td>
                    <td>${item.author}</td>
                    <td>${item.price}</td>
                       <td>${item.description}</td>
                    <td>
                      <button type="button" class="btn btn-link btn-sm btn-del">删除</button>
                    </td>
                  </tr>
                `).join('')
            }
        })
    </script>
</body>

</html>
```

下面定义`GetBooks`方法来获取图书

```c#
 public IActionResult GetBooks()
        {
            if (list.Count > 0)
            {
                return Json(new { status = 200, data = list });
            }
            else
            {
                return Json(new { status = 404, msg = "没有图书数据" });
            }
            
            
        }
```

#### 15.10.2  添加图书

先修改视图中的代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <!-- 引入 lib 目录下的 bootstrap 样式表 -->
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css">
    <style>
        :root {
            font-size: 15px;
        }

        body {
            padding-top: 15px;
        }
    </style>
</head>

<body>

    <!-- 栅格系统 -->
    <div class="container-fluid">
        <!-- 栅格系统中的一行 -->
        <div class="row">
            <!-- 左侧的表格，占了 8 列 -->
            <div class="col-sm-8">
                <table class="table table-bordered table-striped table-dark table-hover text-center">
                    <thead>
                        <!-- 表头行 -->
                        <tr>
                            <th scope="col">Id</th>
                            <th scope="col">书名</th>
                            <th scope="col">作者</th>
                            <th scope="col">价格</th>
                            <th scope="col">简介</th>
                            <th scope="col">操作</th>
                        </tr>
                    </thead>
                    <tbody>
                        <!-- 表格中的每一行 -->
                        <!-- <tr>
                          <th scope="row">xxx</th>
                          <td>xxx</td>
                          <td>xxx</td>
                          <td>xxx</td>
                          <td>
                            <button type="button" class="btn btn-link btn-sm btn-del">删除</button>
                          </td>
                        </tr> -->
                    </tbody>
                </table>
            </div>

            <!-- 右侧的添加区域，占了 4 列 -->
            <div class="col-sm-4">
                <!-- 添加图书的卡片 -->
                <div class="card text-white bg-secondary sticky-top">
                    <div class="card-header">添加新图书</div>
                    <form class="card-body bg-light" id="addForm">
                        <!-- 书名 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">书名</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书名称" name="title">
                        </div>
                        <!-- 作者 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">作者</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入作者名字" name="author">
                        </div>
                        <!-- 出版社 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">简介</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书简介" name="description">
                        </div>

                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">价格</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书价格" name="price">
                        </div>
                        <!-- 添加按钮 -->
                        <button class="btn btn-dark" type="submit">添加</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <script src="/js/form-serialize.js"></script>
    <script src="/js//axios.js"></script>
    <script>
        // 功能
        // 1. 渲染数据
        // 2. 添加数据
        // 3. 删除数据

        let tbody = document.querySelector('tbody')
        let addForm = document.querySelector('#addForm')
     

            // 功能1. 渲染数据 ==> 发送ajax请求，获取图书数据，展示到 tbody
            axios({
                method: 'get',
                url: '/userInfo/getbooks'
            }).then(({ data: res }) => {
                console.log(res)

                if (res.status !== 200) {
                    // 获取失败了
                    alert(res.msg)
                } else {
                    // 获取成功了 ==> 遍历res.data数组（forEach + map）
                   render(res);
                }
            })
       
        //------------------------------------封装了向表格中追加数据的操作。
       function  render(res){

            tbody.innerHTML = res.data.map(item => `
                                          <tr>
                                            <th scope="row">${item.id}</th>
                                            <td>${item.title}</td>
                                            <td>${item.author}</td>
                                            <td>${item.price}</td>
                                               <td>${item.description}</td>
                                            <td>
                                              <button type="button" class="btn btn-link btn-sm btn-del">删除</button>
                                            </td>
                                          </tr>
                                        `).join('')
        }

        // ---------------------------------------------------------------------功能2. 添加数据
        //  步骤
        //  1. 监听form的submit事件--
        //  2. 阻止其默认行为
        //  3. 表单数据收集到 ==> serialize()
        //  4. axios 发送请求

        // 1.
        addForm.addEventListener('submit', function (e) {
            // 2.
            e.preventDefault()

            // 3.
            // let data = serialize(this, { hash: true }) // js对象
            let data = serialize(this) // 键值对的字符串
            console.log("data=",data)

            // 4.
            axios({
                method: 'post',
                url: '/userInfo/addbookinfo',
                data
            }).then(({data:res}) => {
                console.log("res = ", res)

                if (res.status !== 201) {
                    // 添加失败了
                    alert(data.msg)
                } else {
                    // 添加成功
                    // 做啥
                    //  1. 重新渲染所有图书展示到tbody中
                   render(res)
                    
                    //  2. 清空表单   表单form有reset方法实现重置效果
                    addForm.reset()
                }
            })
        })
    </script>
</body>

</html>
```

注意：

1、添加成功后，需要也要展示到表格中，所以上面的代码中，我们把向表格中追加数据的操作都封装到一个`render`方法中了。

2、在上面发送到服务端的数据是`  let data = serialize(this) // 键值对的字符串`并不是`js`对象，所以在对应的控制器中的`AddBookInfo`方法中，就不需要添加`[FromBody] `。现在前端发送的数据格式是`键值对的字符串`，也就是传统的`Form`格式。

下面实现`AddBookInfo`这个方法。

```c#
 /// <summary>
        /// 添加图书[FromBody] 
        /// </summary>
        /// <returns></returns>
        public IActionResult AddBookInfo(Book book) 
        {
            int maxId = list.Max(b => b.Id);
            book.Id = maxId+1;
            list.Add(book);
            return Json(new { status = 201, data =  list });
        }
```

启动项目进行测试。

如果，前端发送的数据是`js`对象。

```js
addForm.addEventListener('submit', function (e) {
            // 2.
            e.preventDefault()

            // 3.
            let data = serialize(this, { hash: true }) // -----------------------------------js对象
           // let data = serialize(this) // 键值对的字符串
```

以上向服务端发送的数据是`js`对象的形式。

```c#
  /// <summary>
        /// 添加图书
        /// </summary>
        /// <returns></returns>
        public IActionResult AddBookInfo([FromBody] Book book) 
        {
            int maxId = list.Max(b => b.Id);
            book.Id = maxId+1;
            list.Add(book);
            return Json(new { status = 201, data =  list });
        }
```

这里在接收传递过来的`js`对象的时候，需要添加`[FromBody]`

#### 15.10.3  删除图书

下面先修改视图中的代码，如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <!-- 引入 lib 目录下的 bootstrap 样式表 -->
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css">
    <style>
        :root {
            font-size: 15px;
        }

        body {
            padding-top: 15px;
        }
    </style>
</head>

<body>

    <!-- 栅格系统 -->
    <div class="container-fluid">
        <!-- 栅格系统中的一行 -->
        <div class="row">
            <!-- 左侧的表格，占了 8 列 -->
            <div class="col-sm-8">
                <table class="table table-bordered table-striped table-dark table-hover text-center">
                    <thead>
                        <!-- 表头行 -->
                        <tr>
                            <th scope="col">Id</th>
                            <th scope="col">书名</th>
                            <th scope="col">作者</th>
                            <th scope="col">价格</th>
                            <th scope="col">简介</th>
                            <th scope="col">操作</th>
                        </tr>
                    </thead>
                    <tbody>
                        <!-- 表格中的每一行 -->
                        <!-- <tr>
                          <th scope="row">xxx</th>
                          <td>xxx</td>
                          <td>xxx</td>
                          <td>xxx</td>
                          <td>
                            <button type="button" class="btn btn-link btn-sm btn-del">删除</button>
                          </td>
                        </tr> -->
                    </tbody>
                </table>
            </div>

            <!-- 右侧的添加区域，占了 4 列 -->
            <div class="col-sm-4">
                <!-- 添加图书的卡片 -->
                <div class="card text-white bg-secondary sticky-top">
                    <div class="card-header">添加新图书</div>
                    <form class="card-body bg-light" id="addForm">
                        <!-- 书名 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">书名</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书名称" name="title">
                        </div>
                        <!-- 作者 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">作者</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入作者名字" name="author">
                        </div>
                        <!-- 出版社 -->
                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">简介</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书简介" name="description">
                        </div>

                        <div class="input-group mb-3">
                            <div class="input-group-prepend">
                                <span class="input-group-text">价格</span>
                            </div>
                            <input type="text" class="form-control" placeholder="请输入图书价格" name="price">
                        </div>
                        <!-- 添加按钮 -->
                        <button class="btn btn-dark" type="submit">添加</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <script src="/js/form-serialize.js"></script>
    <script src="/js//axios.js"></script>
    <script>
        // 功能
        // 1. 渲染数据
        // 2. 添加数据
        // 3. 删除数据

        let tbody = document.querySelector('tbody')
        let addForm = document.querySelector('#addForm')
     

            // 功能1. 渲染数据 ==> 发送ajax请求，获取图书数据，展示到 tbody
            axios({
                method: 'get',
                url: '/userInfo/getbooks'
            }).then(({ data: res }) => {
                console.log(res)

                if (res.status !== 200) {
                    // 获取失败了
                    alert(res.msg)
                } else {
                    // 获取成功了 ==> 遍历res.data数组（forEach + map）
                   render(res);
                }
            })
       
       function  render(res){

            tbody.innerHTML = res.data.map(item => `
                                          <tr>
                                            <th scope="row">${item.id}</th>
                                            <td>${item.title}</td>
                                            <td>${item.author}</td>
                                            <td>${item.price}</td>
                                               <td>${item.description}</td>
                                            <td>
                                                      <button type="button" class="btn btn-link btn-sm btn-del" data-id="${item.id}" >删除</button>
                                            </td>
                                          </tr>
                                        `).join('')
        }

        // 功能2. 添加数据
        //  步骤
        //  1. 监听form的submit事件
        //  2. 阻止其默认行为
        //  3. 表单数据收集到 ==> serialize()
        //  4. axios 发送请求

        // 1.
        addForm.addEventListener('submit', function (e) {
            // 2.
            e.preventDefault()

            // 3.
            let data = serialize(this, { hash: true }) // js对象
           // let data = serialize(this) // 键值对的字符串
            console.log("data=",data)

            // 4.
            axios({
                method: 'post',
                url: '/userInfo/addbookinfo',
                data
            }).then(({data:res}) => {
                console.log("res = ", res)

                if (res.status !== 201) {
                    // 添加失败了
                    alert(data.msg)
                } else {
                    // 添加成功
                    // 做啥
                    //  1. 重新渲染所有图书展示到tbody中
                   render(res)
                    
                    //  2. 清空表单   表单form有reset方法实现重置效果
                    addForm.reset()
                }
            })
        })


        // -----------------------------------------------功能3： 删除图书
        // 给删除按钮注册click ==> 采取事件委托做法（删除按钮动态创建）
        // 做法： 把事件委托给父元素或祖先元素
        // 原理：事件冒泡
        // 触发事件的具体元素是谁：e.target
        // 自定义属性（规范做法）
        //    标签上使用data- 自定义属性
        //    js中使用dataset属性操作

        tbody.addEventListener('click', function (e) {
            console.log(e.target)

            // 判断
            // if(e.target.tagName === 'BUTTON'){}

            // 更加具体些
            if (e.target.classList.contains('btn-del')) {
                // if成立，说明拥有 btn-del 类名，点击的是删除按钮

                // 点击删除按钮的时候，需要将自定义属性的值取出来
                // console.log(e.target.dataset) // {id: 1}
                if(confirm("确定要删除")){
                    let id = e.target.dataset.id
                    console.log(id)

                    // 发送ajax请求，告诉服务器，需要删除哪一本书
                    axios({
                        method: 'delete',
                        url: '/userInfo/delbook',
                        params: {
                            // 需要删除的图书id ==> 在删除按钮上使用自定义属性存图书的id
                            id
                        }
                    }).then(({ data: res }) => {
                        if (res.status !== 200) {
                            // 删除失败
                            alert(res.msg)
                        } else {
                            // 删除成功
                            render(res)
                        }

                    })
                }
                
            }
        })
    </script>
</body>

</html>
```

注意：在进行删除的时候，需要将要删除的图书的编号传递到服务端，所以这里添加了自定义属性

```html
 <td>
                                                      <button type="button" class="btn btn-link btn-sm btn-del" data-id="${item.id}" >删除</button>
                                            </td>
```

以上代码中添加了自定义属性`data-id`

控制器中的代码：

```c#
 public IActionResult DelBook(int id)
        {
           var book = list.Where(b=>b.Id==id).FirstOrDefault();
            if(book == null)
            {
                return Json(new { status = 201, msg = "删除失败" });
            }
            else
            {
                list.Remove(book);
                return Json(new { status = 200,data = list });
            }
        }
```

启动项目进行测试

### 15.11  `XMLHttpRequest`对象

`jquery`

####    15.11.1  发送`get`请求

创建一个方法

```c#
   public IActionResult GetView() { return View(); }
```

对应的`GetView`视图中的代码如下所示：

```c#
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <script>
        // =========================== 目标: 使用xhr发起GET请求 ===========================
        // 接口地址:/UserInfo/ApiGet
        // 请求方式： get

        // 步骤：
        // 1.创建一个xhr对象
        let xhr = new XMLHttpRequest()

        // 2.设置请求方式和请求地址 xhr.open("请求方式", "请求地址")
        xhr.open('get', '/userInfo/apiget?a=1&b=2&c=3')

        // 3.发送请求
        // xhr.send(请求体的数据)
        // 因为get请求方式是没有请求体的，所以send的参数不写
        xhr.send()

        // 4.监听load(请求成功)事件 ==> 可以获取响应数据
        xhr.addEventListener('load', function () {
            console.log(xhr.response) // json字符串

            // JSON.parse()
            console.log(JSON.parse(xhr.response)) // js对象
        })
    </script>
</body>

</html>
```

启动项目进行测试，查看浏览器控制台中的打印结果

#### 15.11.2 发送`post`请求

在控制器中定义方法

```c#
 public IActionResult PostView()
        {
            return View();
        }
```

展示的`PostView`视图中的代码

```c#
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <script>
        // =========================== 目标: 使用xhr发起POST请求 ===========================
        //  接口地址: /userinfo/ApiPost
        //  请求方式：post

        // 步骤：
        // 1.创建一个xhr对象
        let xhr = new XMLHttpRequest()

        // 2.设置请求方式和请求地址 xhr.open("请求方式", "请求地址")
        xhr.open('post', '/userInfo/ApiPost')

        // 3.设置请求体对应的编码格式 对应的是key=value&key=value
        xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded')
        // xhr.setRequestHeader('Content-Type', 'application/json')

        // 4.发送请求  send(请求体数据)
        xhr.send('a=1&b=2') // 键值对字符串格式

        // xhr.send('{"name": "lw", "age": 19}') // json数据

        // 5.监听load(请求成功)事件
        xhr.addEventListener('load', function () {
            console.log(JSON.parse(xhr.response))
        })
    </script>
</body>

</html>
```

在控制器中创建`ApiPost`方法

```c#
 public IActionResult ApiPost()
        {
            var a = Request.Form["a"];
            var b = Request.Form["b"];
            return Json(new { a, b });
        }
```

启动项目进行测试，在浏览器的控制台中查看结果。

```html
 <script>
        // =========================== 目标: 使用xhr发起POST请求 ===========================
        //  接口地址: /userinfo/ApiPost
        //  请求方式：post

        // 步骤：
        // 1.创建一个xhr对象
        let xhr = new XMLHttpRequest()

        // 2.设置请求方式和请求地址 xhr.open("请求方式", "请求地址")
        xhr.open('post', '/userInfo/ApiPost')

        // 3.设置请求体对应的编码格式 对应的是key=value&key=value
      //  -----------------------------------xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded')
        xhr.setRequestHeader('Content-Type', 'application/json')

        // 4.发送请求  send(请求体数据)
       // ----------------------xhr.send('a=1&b=2') // 键值对字符串格式

        xhr.send('{"a": "abc", "b": 19}') // json数据

        // 5.监听load(请求成功)事件
        xhr.addEventListener('load', function () {
            console.log(JSON.parse(xhr.response))
        })
    </script>
```

在上面的代码中，我们将请求的编码格式修改成了`  xhr.setRequestHeader('Content-Type', 'application/json')`

发送的就是`json`数据:` xhr.send('{"a": "abc", "b": 19}')`

这时候控制器中的`ApiPost`方法的代码，修改成如下的形式：

```c#
   public IActionResult ApiPost([FromBody] JsonObject value)
        {
            /* var a = Request.Form["a"];
             var b = Request.Form["b"];*/
            var list = value.ToList();
            if (list.Count == 0) return Json(new { code = 500, msg = "请输入正确的数据" });
            var a = list[0].Value!.ToString();
            var b = list[1].Value!.ToString();
            return Json(new { a, b });
        }
```

启动项目，进行测试，在浏览器的控制台中查看结果。

### 15.12  请求体的数据编码格式说明

这里只是说明总结，不用演示

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>

<body>
  <form>
    <div>
      <!-- 用户名 -->
      <span>用户名：</span>
      <input type="text" name="username">
    </div>
    <div>
      <!-- 密码： -->
      <span>登录密码：</span>
      <input type="password" name="password">
    </div>
    <div>
      <!-- 提交按钮 -->
      <button>提交</button>
    </div>
  </form>

    <script src="/js/form-serialize.js"></script>
    <script src="/js/axios.js"></script>
  <script>
    // 请求体的数据编码格式不同，后端接收到的数据格式也会不同。
    // 1. application/x-www-form-urlencoded     表单中不包含文件上传的场景，适用于普通数据的提交
    // 2. application/json                      json数据传输
    // 3. multipart/form-data                   在于能实现异步上传文件

    // 接口地址: /userInfo/form
    // 请求方式: POST

    document.querySelector('form').addEventListener('submit', function (e) {
      e.preventDefault()

      // 在提交的时候，来获取表单数据

      // let data = serialize(this, { hash: true })
      // hash: true 的配置的作用：表单数据是个js对象格式
      // console.log(data) // {username: 'admo', password: 'qwddqwqwd'}

      let data2 = serialize(this)

      console.log(data2) // 表单数据是个字符串格式   
      // username=qwdw&password=wqdwqdqwd   键值对的字符串 格式 键=值&键=值&键=值

      axios({
        method: 'post',
        url: '/userInfo/form',
        // data 请求体数据

        // 以下写法，给服务器发送的数据是个json格式数据
        //  对应的Content-type: application/json
        // data: {
        //   username: 'admo',
        //   password: 'qwddqwqwd'
        // }

        // 以下写法，给服务器发送的数据是个键值对字符串格式的数据
        //  对应的Content-type: application/x-www-form-urlencoded
        // data: 'username=qwdw&password=wqdwqdqwd'

        data: data2
      }).then(({ data: res }) => {
        console.log(res)
      })
    })
  </script>
</body>

</html>
```

### 15.13 `axios`简化用法

这里也是说明，不用演示

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>

<body>
  <button id="btnGET_1">GET不带参数</button>
  <button id="btnGET_2">GET带参数</button>

  <button id="btnPOST_1">POST不带请求体</button>
  <button id="btnPOST_2">POST带请求体</button>

  <script src="/js/common.js"></script>
  <script src="/js/axios.js"></script>

  <script>
    // GET请求接口地址: http://www.xxx.top:3006/api/get
    // POST请求接口地址: http://www.xxx.top:3006/api/post

    // ======================== 配置全局请求的根路径 ======================== 
    axios.defaults.baseURL = 'http://localhost:5050/'

    // axios的简写形式
    // axios({
    //   // 配置对象 method  url params data
    // })

    // axios.get(url, config) // config 配置对象 是可选的
    //   axios.delete()  同 axios.get()

    // axios.post(url, data, config) // data config 都是可选的    data 请求体数据
    //    axios.put()  axios.patch()  同 axios.post()

    // ======================== 发送get请求，不带参数 ======================== 
    qs('#btnGET_1').addEventListener('click', function () {
      axios.get('/api/get').then(({ data: res }) => {
        console.log(res)
      })
    })

    // ======================== 发送get请求，带参数 ======================== 
    qs('#btnGET_2').addEventListener('click', function () {
      axios.get('/api/get', {
        // 配置对象
        params: {
          // 查询参数
          a: 1,
          b: 2
        }
      }).then(({ data: res }) => {
        console.log(res)
      })
    })

    // ======================== 发送post请求，不带参数 ======================== 
    qs('#btnPOST_1').addEventListener('click', function () {
      axios.post('/api/post').then(({ data: res }) => {
        console.log(res)
      })
    })

    // ======================== 发送post请求，带参数 ======================== 
    qs('#btnPOST_2').addEventListener('click', function () {
      axios.post('/api/post', {
        // 这个对象是data，放请求体数据
        username: 'lw',
        age: 19
      }, {
        // 配置对象
        timeout: 10000, // 超时时间
        params: {
          // 带查询参数
          a: 1,
          b: 2
        },
      }).then(({ data: res }) => {
        console.log(res)
      })
    })
  </script>
</body>

</html>
```

### 15.14 `JSON`数据说明

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>

<body>
  <script>
    /*
      目标: 把json数据转为js数据
            把js数据转为json数据
    */

    // ================== JSON的本质 ================== 
    //  1. JSON 本质是字符串，字符串里面可以有对象、数组
    //  2. 键名必须使用双引号包裹（不能没有双引号、不能去使用单引号、反引号）
    //  3. 值如果是字符串类型，也必须使用双引号
    //  4. JSON数据里面不能出现 undefined 、函数


    // ================== JS数据，转成JSON字符串 ================== 
    // JS对象
    let obj = { name: 'zs', age: 19 }
    // console.log(obj)
    // console.log(JSON.stringify(obj)) // '{"name":"zs","age":19}'


    // JS数组
    let arr = ['zs', 'ls', 'ww']
    // console.log(JSON.stringify(arr)) // '["zs","ls","ww"]'



    // ================== JSON数据，转成JS对象或数组  ================== 
    // JSON(对象格式)  ==> 转成JS对象
    let jsonStr1 = '{"name":"zs","age":19}'
    console.log(JSON.parse(jsonStr1)) // {name: 'zs', age: 19}


    // JSON(数组格式)  ==> 转成JS数组
    let jsonStr2 = '["zs","ls","ww"]'
    console.log(JSON.parse(jsonStr2))


    // ================== 序列化与反序列化 ==================
    //  序列化:   是js数据 转成 json字符串数据    方法： JSON.stringify()
    //  反序列化: 是json字符串数据 转成 js数据    方法： JSON.parse()


    // 演示错误
    // let jsonStr3 = '{"name":"zs", age:19}' // 该字符串的age属性没有使用双引号，不是json字符串，无法使用parse方法
    // console.log(JSON.parse(jsonStr3))  // error
  </script>
</body>

</html>
```

### 15.5  `XMLHttpRequest`对象发起`Post`请求--发送`JSON`

在控制器中，添加方法`ShowPostJson`

```c#
  public IActionResult ShowPostJson()
        {
            return View();
        }
```

以上方法对应的视图中的代码如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <script>
        /*
           目标: 使用xhr发起POST请求
                 接口地址: /userInfo/postjson
                 请求体数据格式为JSON数据
        */

        // js对象  ==> json数据 ==> 发给服务器
        let obj = {
            name: 'zs',
            age: 20
        }

        // 1. 创建一个xhr对象
        let xhr = new XMLHttpRequest()

        // 2. 设置请求方式和请求地址
        xhr.open('post', '/userInfo/postjson')


        // 3. 设置请求头 中 请求体数据的编码格式
        xhr.setRequestHeader('Content-Type', 'application/json')

        // 4. 发送请求
        //  需要自己来处理（把js对象处理成json数据，在发给服务器）
        xhr.send(JSON.stringify(obj))

        // 5. 监听load(请求成功)事件
        xhr.addEventListener('load', function () {
            console.log(xhr.response) // json数据 字符串    

            // 反序列化( 转成  js数据)
            console.log(JSON.parse(xhr.response))
        })
    </script>
</body>

</html>
```

下面在控制器中创建`PostJson`方法，该方法中的代码，如下所示：

```c#
  public IActionResult PostJson([FromBody] JsonObject value)
        {
            var result =value.ToList();
            return Json(new {code = 200,data = result });

        }
```

启动项目进行测试，在浏览器的控制台中查看服务端返回的结果。

### 15.6  梳理常见疑惑点

先在控制器中创建一个方法，如下所示：

```c#
public IActionResult ShowResult()
        {
            return View();
        }
```

以上`ShowResult`方法对应的视图代码如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <link rel="stylesheet" href="./css/bootstrap.min.css" />
    <link rel="stylesheet" href="./css/login.css" />
</head>

<body>
    <div class="login-box">
        <form>
            <div class="form-group mb-3">
                <label for="username">Account</label>
                <!-- 账号 -->
                <input type="text" class="form-control" name="username" id="username" autocomplete="off" />
                <small id="emailHelp" class="form-text text-muted">
                    The available account is
                    <strong>admin</strong>
                </small>
            </div>
            <div class="form-group mb-3">
                <!-- 密码 -->
                <label for="password">Password</label>
                <input type="password" class="form-control" name="password" id="password" />
                <small id="emailHelp" class="form-text text-muted">
                    The available password is
                    <strong>123456</strong>
                </small>
            </div>
            <button type="submit" class="btn btn-primary" id="btnLogin">Submit</button>
        </form>
    </div>
    <script src="/js/axios.js"></script>
    <script src="/js/form-serialize.js"></script>
    <script>
        // 请求体的数据编码格式不同，后端接收到的数据格式也会不同。
        // 1. application/x-www-form-urlencoded     表单中不包含文件上传的场景，适用于普通数据的提交
        // 2. application/json                      json数据传输
        // 3. multipart/form-data                   在于能实现异步上传文件

        // 接口地址: /userInfo/apiform
        // 请求方式: POST

        document.querySelector('form').addEventListener('submit', function (e) {
            e.preventDefault()

            // let data = serialize(this)
            // console.log(data) // 键值对字符串  username=admin&password=123456


            let data = serialize(this, { hash: true })
            console.log(data)   // js对象     {username: 'admin', password: '123456'}
        })


        let fd = new FormData()
        fd.append('username', 'lw')

        // axios 发送请求
        axios({
            method: 'post',
            url: '/userInfo/apiform',
            // params 查询参数
            params: {
                a: 1,
                b: 2
            },

            // 请求体数据
            // 注意： data的值必须是有{}，这是错误的认知
            //  data的值是js对象，axios 发送请求体数据的时候，发送的是json格式数据
            //  看请求报文里面的Content-Type的值  application/json
            // data: {
            //     c: 3,
            //     d: 4
            // }

            // 键值对字符串格式   键=值&键=值
            // data的值是键值对字符串格式，对应的Content-Type的值 application/x-www-form-urlencoded
            // data: 'c=3&d=4'

            // data请求体数据是FormData格式数据, 对应的Content-Type的值 multipart/form-data
            data: fd
        }).then(({ data: res }) => {
            console.log(res)
        })
    </script>
</body>

</html>
```

总结出，不同的数据格式发送到服务端以后，对应的应该怎样进行接收。

### 15.7  **`async与await`基本使用**

首先在控制器中创建一个方法,代码如下所示：

```c#
 public IActionResult ShowAsync()
        {
            return View();
        }
```

以上方法对应的视图代码如下所示：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <script src="/js/axios.js"></script>
    <script>
        // async await基本使用
        //  异步终极解决方案：async  await
        //  是一对关键字，需要配合使用


        // ============================== 核心 ==============================
        // 1. async用于修饰一个函数, 表示一个函数是异步的
        //     如果async函数内没有await, 那么async没有意义的, 全是同步的内容
        //     只有遇到了await开始往下, 才是异步的开始
        // 2. await 要用在 async 函数中
        // 3. await 后面一般会跟一个promise对象,  await会阻塞async函数的执行,
        //     直到等到 promise成功的结果(resolve的结果)
        // 4. await 只会等待 promise 成功的结果, 如果失败了会报错, 需要 try catch


        // ============================== 核心1 ==============================
        // 1. async用于修饰一个函数, 表示一个函数是异步的
        //     如果async函数内没有await, 那么async没有意义的, 全是同步的内容
        //     只有遇到了await开始往下, 才是异步的开始

        // async function fn() {
        //     let num = await 1 + 10 // await 后面如果是表达式 ，await的结果就是该表达式的值
        //     console.log(num)  // 11
        // }
        // fn()
        // console.log(2)


        // ============================== 核心2 ==============================
        // await 要用在 async 函数中

        // function fn() {
        //     // error: await is only valid in async functions
        //     let num = await 1 + 10
        //     console.log(num)  // 11
        // }
        // fn()
        // console.log(2)


        // ============================== 核心3 ==============================
        // await 后面一般会跟一个promise对象,  await会阻塞async函数的执行,
        //     直到等到 promise成功的结果(resolve的结果)

        // axios.get('/userInfo/getbooks')
        // axios.get('/userInfo/getbooks').then(({data: res}) => {})

        // async function  fn() {
        //     let { data: res } = await axios.get('/userInfo/getbooks')
        //     console.log(res) // axios请求成功的结果（图书）

        //     // 获取新闻列表数据
        //     let { data: resNews } = await axios.get('/userInfo/news')
        //     console.log(resNews) // axios请求成功的结果（新闻）
        // }
        // fn()



        // ============================== 核心4 ==============================
        //   await 只会等待 promise 成功的结果, 如果失败了会报错, 需要 try catch

        // try catch 语法
        // try{
        //     // 放可以会出错的代码
        // }catch(e){
        //     // 一旦try中的代码报错了，会被catch捕获到，其中参数e就是错误消息
        // }

        async function fn() {

            try {
                let res = await axios.get('/userInfo /getbooks')
                console.log(res) // axios请求成功的结果（图书）
            } catch (e) {
                console.log(e) // 错误消息
                alert('获取失败，请稍后重试~~~')
            }
        }
        fn()
    </script>
</body>

</html>
```

