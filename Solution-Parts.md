The solution is checked into the sitefinity_sample branch
[https://github.com/StateraRepository/USAS-MVC-Module/tree/sitefinity_sample](https://github.com/StateraRepository/USAS-MVC-Module/tree/sitefinity_sample)

A brief info on the solution elements

# Packages

With Sitefinity you can use Nuget packages for all of its dependancies. Please check the official documentation on the Sitefinity Nuget Package Source ([http://nuget.sitefinity.com/#/home](http://nuget.sitefinity.com/#/home)) as well as the Packages file of the SitefinityWebApp - has 1 dependency on Telerik.Sitefinity.All, which has added all the items below in the [packaged doc](https://github.com/StateraRepository/USAS-MVC-Module/blob/sitefinity_sample/StateraWeb/packages.config)

#Use of JavaScript

Sitefinity has utilities methods relying on ScriptManager to avoid double loading of scripts and styles. You can either use them or proceed on your own with standard approach of loading scripts. The reason for the heavy usage of ScriptManager is that Sitefinity can have many widgets in many pages in many combinations and our goal is to have a centralized way of managing that complexity.

`@Html.StyleSheet("http://kendo.cdn.telerik.com/2015.3.930/styles/kendo.common.min.css", "head")
@Html.StyleSheet("http://kendo.cdn.telerik.com/2015.3.930/styles/kendo.blueopal.min.css", "head")
@Html.Script(ScriptRef.JQuery, "top")
@Html.Script(ScriptRef.KendoAll, "top")
@Html.Script(Url.WidgetContent("http://kendo.cdn.telerik.com/2015.3.930/js/kendo.aspnetmvc.min.js"), "top")`

In the above example ([here](https://github.com/Sitefinity/feather-samples/blob/master/KendoBooksWidget/KendoBooksWidget/Mvc/Views/KendoBooks/Index.cshtml)is the full link), you can see how the scripts and styles can be invoked from the Widget and targeted for specific target zones of the Layout file being used in the applied layout file (link [here](https://github.com/Sitefinity/feather-packages/blob/master/Bootstrap/MVC/Views/Layouts/default.cshtml))

Alternative approach is to provide all scripts and style sin the page template (layout file) and that will also work.

The important thing to remember here is that Sitefinity has the mechanism for managing script dependencies and you can hook into those to reuse the whatever version of JQuery, Kendo is used from the out of the box widgets.

#Frontend Optimization 
You can use those and the sample shows how the System.Web.Optimization can be used.

However, we also recommend taking a look at other approaches like JS task running (GruntJS or Gulp), which do that as part of your deployment scripts, for better CI story as part of your deployment. This is how we do it in the Packages (link [here](https://github.com/Sitefinity/feather-packages/blob/master/Bootstrap/gruntfile.js)). You should also read the concept of Fronted Packages for full decoupling of the presentation logic in Sitefinity ([http://docs.sitefinity.com/feather-frontend-packages](http://docs.sitefinity.com/feather-frontend-packages))

#Using Ninject and DI
We also use Ninject for DI in Sitefinity. Since all MVC controller widgets are initialized from the FrontendControllerFactory, you will need a new one as shown in the sample ([https://github.com/StateraRepository/USAS-MVC-Module/blob/sitefinity_sample/StateraWeb/Core/NinjectControllerFactory.cs](https://github.com/StateraRepository/USAS-MVC-Module/blob/sitefinity_sample/StateraWeb/Core/NinjectControllerFactory.cs)).

The full documentation is [here](http://docs.sitefinity.com/feather-use-constructor-dependency-injections).

#Areas
As discussed, areas don't make sense in the context of Sitefinity. They are supported, but you have better means to separate the logic as your application grows using class libraries marked with ControllerContainer attribute (documentation [here](http://docs.sitefinity.com/feather-create-widgets))

In your cases this is the USAS.Samples.SitefinityMvc assembly, but you can create as many libraries as it makes sense. [https://github.com/StateraRepository/USAS-MVC-Module/tree/sitefinity_sample/USAS.Samples.SitefinityMvc](https://github.com/StateraRepository/USAS-MVC-Module/tree/sitefinity_sample/USAS.Samples.SitefinityMvc)

#Layouts

In Sitefinity, you have very flexible mechanic of managing the Layouts challenge. You can create as many layout files as you need in your resource package (documentation [here](http://docs.sitefinity.com/feather-base-page-templates-on-layout-files)) and those will become Sitefinity page templates, which you can use across sites and use with any widget, i.e. MVC controller. The samples shows how this is done with a custom [Statera template](https://github.com/StateraRepository/USAS-MVC-Module/blob/sitefinity_sample/StateraWeb/ResourcePackages/Statera/MVC/Views/Layouts/statera.cshtml)

#Custom EditorTemplate

This should also work within the Virtual file structure of the Feather Packages, but for some reason now it's not working if you paste the EditorTemplate views in the MVC/Views/Share/EditorTemplate folder or in other View locations. It only works if you paste the Editor template views in the root SitefinityWebApp folder "~\Views\Shared\EditorTemplates" as in the sample ([here](https://github.com/StateraRepository/USAS-MVC-Module/tree/sitefinity_sample/StateraWeb/Views/Shared/EditorTemplates)).

There used to be such an issue in the past, so soon the engineers might fix it (link [here](https://github.com/Sitefinity/feather/issues/2097))

#Ajax calls 

As discussed, you can use the AttributeRouting for complete control over the routing logic. You can still register custom routers as in any MVC application, but the Attribute routing is recommended fro giving you control over the routing logic over Sitefinity, i.e. before the Sitefinity PageRoute is being intercepted (documentation [here](http://docs.sitefinity.com/feather-use-the-relative-routes-api))

#Error Handling

This again works pretty much in the same way as in normal MVC app. You can register your global error handler attributes or use it per Actions. In the sample, the error handling logic is separated in a Core library, so you can reuse it across various MVC libraries ([https://github.com/StateraRepository/USAS-MVC-Module/tree/sitefinity_sample/USAS.Samples.Core/ExceptionHandling](https://github.com/StateraRepository/USAS-MVC-Module/tree/sitefinity_sample/USAS.Samples.Core/ExceptionHandling)) 