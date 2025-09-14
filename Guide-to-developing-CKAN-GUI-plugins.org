As of version [1.5.5](https://github.com/KSP-CKAN/CKAN/releases/tag/v1.5.5), the CKAN GUI supports external plugins which can modify and extend the interface and the behavior of the client. This guide is intended for .NET developers who wish to create their own plugins for `ckan.exe`.

This guide uses code from the [WebBrowser plugin sample](https://github.com/KSP-CKAN/CKAN-SamplePlugins/tree/main/WebBrowserPlugin), if you are ever in doubt look there first.

## Setting up your development environment

Windows users should use the latest available Visual Studio version (free edition is fine), Linux/OSX users should use [MonoDevelop](https://www.monodevelop.com/).

Compiling CKAN plugins requires the same setup as CKAN itself, so please follow [[this cross-platform CKAN build guide|Build-Environment]] to finish setting everything up.

## Creating a new project

After setting up your IDE, you should create a new C# .NET 4.0 project, please turn to either VS or MonoDevelop's documentation if you're unsure how to do this. You should name your project properly, plugin names should follow the CKAN identifier specification (i.e. ASCII, no spaces, no special characters except `-`). For this guide we've chosen `WebBrowserPlugin`. 

At this point you should have an empty (or almost empty) project. You should add two references now—one to `ckan.exe` and another to `System.Windows.Forms`. That's it, we're ready to write some code.

## The `IGUIPlugin` class

All plugins inherit from the abstract `IGUIPlugin` class. It's a very simple interface and is short enough to be listed here in full:

```csharp
public abstract class IGUIPlugin
{
    public abstract string GetName();
    public abstract ModuleVersion GetVersion();
    public abstract void Initialize();
    public abstract void Deinitialize();
}
```

For this guide we'll need only one source file, which we'll call `WebBrowserPlugin.cs`. The first thing to do it to setup our plugin class.

```csharp
using System.Windows.Forms;
using CKAN;
using CKAN.GUI;

namespace WebBrowserPlugin
{
    public class WebBrowserPlugin : IGUIPlugin
    {
        private static readonly string NAME = "Web Browser";
        private static readonly ModuleVersion VERSION = new ModuleVersion("v1.0.0");
        private TabController tabController;
       
        public override void Initialize() { }
        public override void Deinitialize() { }
        public override string GetName() { return NAME; }
        public override ModuleVersion GetVersion() { return VERSION; }
    }
}
```

This is the basic plugin setup. A few important points:

* The name of the namespace and the class should match the name of your plugin DLL e.g. `FooBar.dll` should contain `class FooBar.FooBar : IGUIPlugin`
* The name returned by `GetName()` is what's displayed to the user and can be any string
* The version string passed to `CKAN.ModuleVersion()` should be in the format "vX.Y.Z" where X, Y and Z are integers.

If we compile this now and add `WebBrowserPlugin.dll` to CKAN (either from the GUI or by copying it to `<GameRoot>/CKAN/Plugins`) it should detect it but as we have an empty `Initialize()` method our plugin still does nothing. Let's change that by adding some code:

```csharp
public override void Initialize()
{
    // GUI.Main.tabController is private, so sneak in with Reflection to access it
    tabController = typeof(Main).GetField("tabController",
                                          System.Reflection.BindingFlags.NonPublic
                                          | System.Reflection.BindingFlags.Instance)
                                .GetValue(Main.Instance) as TabController;

    // Create a new WebBrowser control
    var webBrowser = new WebBrowser();
    // Dock the control fully in the parent control
    webBrowser.Dock = DockStyle.Fill;
    // we want to open SpaceDock
    webBrowser.Url = new System.Uri("https://spacedock.info", System.UriKind.Absolute);
    // Don't bother the user with useless script errors
    webBrowser.ScriptErrorsSuppressed = true;

    var tabPage = new TabPage(); 
    // Name our TabPage to something unique
    tabPage.Name = "SpaceDockBrowserTabPage";
    // This is the tab name in the GUI
    tabPage.Text = "SpaceDock";

    // Add our WebBrowser control to the tab
    tabPage.Controls.Add(webBrowser);

    // here's where the magic happens
    // we add our tab page to CKAN's TabController
    // and we then we show it to the user
    // index 1 means this will be the second tab from left to right
    tabController.m_TabPages.Add("SpaceDockBrowser", tabPage);
    tabController.ShowTab("SpaceDockBrowser", 1, false);
}
```

At this point feel free to compile and test out the code above. You should see a second tab named "SpaceDock" in CKAN which embeds a working browser with <https://spacedock.info/> open. The last thing left to do is clean up after ourselves properly by implementing the `Deinitialize` method.

```csharp
public override void Deinitialize()
{
    // hide our tab if it's open currently
    tabController.HideTab("SpaceDockBrowser");
    // and remove it from the TabController
    tabController.m_TabPages.Remove("SpaceDockBrowser");
}
```

That's it, you now have a working CKAN plugin that you can publish on the forums for rep. If you have any questions or encounter any difficulties, please [submit an issue](https://github.com/KSP-CKAN/CKAN/issues/new).

More plugin samples can be found here: <https://github.com/KSP-CKAN/CKAN-SamplePlugins>
