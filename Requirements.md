The project was too big to include in a zip file in email so I copied it up to GitHub.  You can find it here: https://github.com/StateraRepository/USAS-MVC-Module/
 
All of the references in the sample are included in NuGet so you should be able to run it immediately.  The sample uses Raven DB for storage so you’ll have to run the Raven.Server.exe found in the /packages/RavenDB.Server/tools folder in the project folder from the command line.  If it works correctly, you should see the status in the CMD
 
 
Once that’s running, you should be able to run the project and it will fire up the browser and display an empty grid.  From there, you should be able to add Partners, edit Partners, and delete Partners.
 
Although this project is a simple example, there are several MVC “features” that our sample project is using that we don’t want to lose when we convert this to a MVC widget.  They include:

1. **Packages** - Our project is utilizing numerous packages including Newtonsoft, Ninject, and Optimization.  The widget version of this controller will also need to be able to reference these within Sitefinity.
1. **Use of JavaScript** Our project is also utilizing numerous javascript libraries including Bootstrap, jQuery, Modernizer, and Validation.  These libarries will also need to be available to the widget version of our controller.
1. **Frontend Optimization** We’re bundling the scripts and styles in the Bundleconfig and then referencing those bundles within the common _Layout view.  We’ll want to replicate this within Sitefinity.
1. **Using Ninject and DI** We’re using Ninject to do dependency injection within the repository class that our controller calls.  We want to this functionality within Sitefinity as well.
1. **Areas** We want to be able to put our controllers inside of Areas within our project instead of putting everything inside of a common MVC folder.  This only works if we register the areas when the application starts so we need to figure out how to do that within sitefinity.
1. **Layouts** The primary view (GreekPartnerList.cshtml) uses a Kendo grid – which only works if all of the kendo scripts and CSS content are available.  All of these are currently resolved in the _Layout.cshtml in the base Views folder.  Note, in this case we’re referencing a Layout view that’s not in the same folder as primary view.  Is this possible in Sitefinity.
1. **Custom EditorTemplate** When the user clicks the Edit button in the grid, Kendo uses the EditorTemplate associated with the Model (GreekPartnerModel.cshtml).  Will this still work when this runs as a widget?
1. **Ajax calls** When the user clicks on the “What’s this” link in the EditorTemplate window, we perform an Ajax call that references a URL using “controller/action” format.  This only works because we’ve registered that route in the MVC route tables.  How do we setup the route table within Sitefinity so this works as a widget?
1. **Error Handling** When an error occurs (i.e. your RavenDB server stops), we want to capture and log the error in our custom error attribute defined the ExceptionHandling folder of our project.  How can we keep this functionality when running this controller as a widget?
 
To see the solutions fro each topic, please click on the various items above...