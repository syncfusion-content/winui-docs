---
layout: post
title: Getting Started with Syncfusion® A2UI for WinUI | Syncfusion®
description: Step-by-step guide to install Syncfusion® A2UI for WinUI and render your first A2UI v0.9 surface using Syncfusion® WinUI controls.
control: A2UI Getting Started
platform: WinUI
documentation: ug
---

# Getting Started with Syncfusion® A2UI for WinUI

This section explains the steps to add and configure [Syncfusion® A2UI for WinUI](https://a2ui.org/specification/v0.9-a2ui/) in a WinUI application. Follow the steps below to integrate the A2UI renderer and render A2UI v0.9 content using Syncfusion® WinUI controls.

The package converts streamed [A2UI v0.9](https://a2ui.org/specification/v0.9-a2ui/) messages into a `SurfaceModel` that is rendered as native WinUI controls, including `DataGrid`, `Chart`, `Scheduler`, `Calendar`, `TreeView`, `Gauges`, and more.

The runtime is composed of two NuGet packages:

- [Syncfusion.A2UI.Core](https://www.nuget.org/packages/Syncfusion.A2UI.Core): The framework-independent A2UI v0.9 engine.
- `Syncfusion.A2UI.WinUI`: The WinUI renderer that adds 40 Syncfusion® WinUI control adapters and 34 basic A2UI catalog primitives on top of the engine. The basic catalog combines the 18 A2UI v0.9 primitives with 16 Microsoft WinUI native controls. Register the combined catalog using `SyncfusionComponentRegistry.CombineCatalog()` and retrieve the associated renderer collection using `SyncfusionComponentRegistry.CombinedRenderers()`. Use the combined catalog and renderer collection to create the SurfaceHost, which processes A2UI messages and renders the resulting SurfaceModel through A2uiSurface.

> Syncfusion® A2UI for WinUI is currently in **preview (beta)** and will be published on NuGet under the package `Syncfusion.A2UI.WinUI` (with `Syncfusion.A2UI.Core` as a transitive dependency). 

{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install Visual Studio 2022 with the Windows desktop and platform tools required by the project.

## Step 1: Create a new WinUI project

1. Select **File > New > Project**.
2. Choose the appropriate **WinUI application** template.
3. Enter the project name and location.
4. Select .NET 8, .NET 10, or .NET 11, and create the project.

## Step 2: Install the Syncfusion® WinUI A2UI NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.A2UI.WinUI` and install the latest compatible version.
3. Restore and build the project.

{% endtabcontent %}
{% tabcontent Visual Studio Code %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install Visual Studio Code and C# Dev Kit.
3. Install the Windows desktop and platform tools required by the existing project.

## Step 1: Create a new WinUI project

Open the Command Palette, select **.NET: New Project**, and choose the appropriate WinUI template. For WinUI, an existing WinUI 3 project created with the Windows App SDK templates can also be used.

## Step 2: Install the Syncfusion® WinUI A2UI NuGet package

Open the integrated terminal in the project directory and run:

{% tabs %}
{% highlight powershell %}
dotnet add package Syncfusion.A2UI.WinUI
dotnet restore
dotnet build
{% endhighlight %}
{% endtabs %}

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install a Rider version that supports the selected target framework and Windows desktop project.
3. Install the Windows desktop and platform tools required by the project.

## Step 1: Create a new WinUI project

Create or open the WinUI solution and select .NET 8, .NET 10, or .NET 11 as the target framework.

## Step 2: Install the Syncfusion® WinUI A2UI NuGet package

1. Open **Manage NuGet Packages** for the project.
2. Search for `Syncfusion.A2UI.WinUI` and install the latest compatible version.
3. Restore and build the project.

{% endtabcontent %}
{% endtabcontents %}

> The required Syncfusion® WinUI control packages are restored with or referenced by the A2UI package according to its package dependencies. See [Supported Components](./supported-components) for the complete component catalog.

## Register the A2UI service


Open `App.xaml.cs` and register `SurfaceHost` in the application service collection. Create the combined Syncfusion WinUI catalog and renderer collection, and use them to initialize the host.
Also register `MainPage` and `MainWindow` so that they can be resolved through dependency injection.


{% tabs %}
{% highlight C# %}

using Microsoft.Extensions.DependencyInjection;
using Microsoft.UI.Xaml;
using Syncfusion.A2UI.WinUI.Hosting;
using Syncfusion.A2UI.WinUI.SyncfusionComponents;

namespace App1
{
    public partial class App : Application
    {
        private readonly ServiceProvider _services;
        private Window? _window;

        public App()
        {
            InitializeComponent();

            var services = new ServiceCollection();
            ConfigureServices(services);
            _services = services.BuildServiceProvider();
        }

        public static IServiceProvider Services
        {
            get
            {
                return ((App)Current)._services;
            }
        }

        protected override void OnLaunched(
            LaunchActivatedEventArgs args)
        {
            _window = _services.GetRequiredService<MainWindow>();
            _window.Activate();
        }

        private static void ConfigureServices(IServiceCollection services)
        {
            services.AddSingleton<SurfaceHost>(_ =>
            {
                var catalog = SyncfusionComponentRegistry.CombineCatalog("syncfusion-winui-a2ui-component");
                var renderers = SyncfusionComponentRegistry.CombinedRenderers();
                return new SurfaceHost(new[] { catalog }, renderers);
            });
            services.AddTransient<MainPage>();
            services.AddSingleton<MainWindow>();
        }
    }
}

{% endhighlight %}
{% endtabs %}

## Register the Syncfusion® license key

The Syncfusion® WinUI components require a valid license key to be registered before they render without a trial-license. The A2UI adapters call into the same components under the hood, so a registered key is required even when the UI is generated by an agent.

For instructions on generating and registering a license key, see [Register License Key in a WinUI  application](https://help.syncfusion.com/winui/licensing/overview).

{% tabs %}
{% highlight C# %}
using Syncfusion.Licensing;

SyncfusionLicenseProvider.RegisterLicense("YOUR LICENSE KEY");
{% endhighlight %}
{% endtabs %}

## Import the A2UI namespace


Add the following namespace to `MainPage.xaml`and `MainPage.xaml.cs` to use the A2UI surface control.

{% tabs %}
{% highlight XAML %}
xmlns:a2ui="using:Syncfusion.A2UI.WinUI.Hosting"
{% endhighlight %}
{% highlight C# %}
using System.Text.Json;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Syncfusion.A2UI.Core.Serialization
using Syncfusion.A2UI.WinUI.Hosting;
{% endhighlight %}
{% endtabs %}

## Render your first WinUI A2UI surface
Open `MainPage.xaml`and add an `A2uiSurface`. The surface hosts the WinUI controls generated from the processed A2UI messages
Add an `A2uiSurface` and bind it to the processed `SurfaceModel`.

Open `MainPage.xaml.cs`. Inject `SurfaceHost`, process the A2UI messages when the page loads, and display the generated surface in `OrdersSurface`.

{% tabs %}
{% highlight XAML %}

<ScrollViewer Grid.Row="1" HorizontalScrollBarVisibility="Auto" VerticalScrollBarVisibility="Auto" HorizontalScrollMode="Enabled" VerticalScrollMode="Enabled">
      <a2ui:A2uiSurface x:Name="OrdersSurface" MinWidth="300" MinHeight="500" HorizontalAlignment="Stretch" VerticalAlignment="Stretch" />
</ScrollViewer>
{% endhighlight %}
{% highlight C# %}

using System.Text.Json;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Syncfusion.A2UI.Core.Serialization;
using Syncfusion.A2UI.WinUI.Hosting;

namespace App1
{
    public sealed partial class MainPage : Page
    {
        private const string SurfaceId = "orders";

        private readonly SurfaceHost _host;
        private bool _surfaceLoaded;

        public MainPage(SurfaceHost host)
        {
            ArgumentNullException.ThrowIfNull(host);
            InitializeComponent();
            _host = host;
            Loaded += OnPageLoaded;
            Unloaded += OnPageUnloaded;
        }

        private void OnPageLoaded(object sender, RoutedEventArgs e)
        {
            if (_surfaceLoaded)
            {
                return;
            }
            _surfaceLoaded = true;
            RenderOrdersSurface();
        }

        private void RenderOrdersSurface()
        {
            try
            {
                DeleteExistingSurface();
                using JsonDocument document = JsonDocument.Parse(OrdersJson);
                var messages = A2uiJson.ParseMessages(document.RootElement);
                _host.Processor.ProcessMessages(messages);
                var surface =_host.Processor.Model.GetSurface(SurfaceId) ?? throw new InvalidOperationException($"The A2UI surface '{SurfaceId}' " + "was not created.");
                OrdersSurface.Host = _host;
                OrdersSurface.Surface = surface;
                OrdersSurface.Rebuild();
            }
            catch (JsonException exception)
            {
                ShowError("The A2UI JSON is invalid.", exception);
            }
            catch (Exception exception)
            {
                ShowError("The A2UI surface could not be rendered.", exception);
            }
        }

        private void DeleteExistingSurface()
        {
            try
            {
                _host.Processor.Model.DeleteSurface(
                    SurfaceId);
            }
            catch (KeyNotFoundException)
            {
                // The surface has not been created.
            }
            catch (InvalidOperationException)
            {
                // The surface is not currently registered.
            }
        }

        private void OnPageUnloaded(object sender, RoutedEventArgs e)
        {
            Loaded -= OnPageLoaded;
            Unloaded -= OnPageUnloaded;
            DeleteExistingSurface();
        }

        private static void ShowError(string message, Exception exception)
        {
            System.Diagnostics.Debug.WriteLine($"{message}{Environment.NewLine}" + exception);
        }

        private const string OrdersJson = """
        {
          "version": "v0.9",
          "messages": [
            {
              "version": "v0.9",
              "createSurface": {
                "surfaceId": "orders",
                "catalogId": "syncfusion-winui-a2ui-component",
                "sendDataModel": true
              }
            },
            {
              "version": "v0.9",
              "updateDataModel": {
                "surfaceId": "orders",
                "path": "/orders",
                "value": [
                  {
                    "OrderID": 10248,
                    "CustomerID": "VINET",
                    "Freight": 32.38,
                    "OrderDate": "1996-07-04",
                    "ShipCountry": "France"
                  },
                  {
                    "OrderID": 10249,
                    "CustomerID": "TOMSP",
                    "Freight": 11.61,
                    "OrderDate": "1996-07-05",
                    "ShipCountry": "Germany"
                  },
                  {
                    "OrderID": 10250,
                    "CustomerID": "HANAR",
                    "Freight": 65.83,
                    "OrderDate": "1996-07-08",
                    "ShipCountry": "Brazil"
                  },
                  {
                    "OrderID": 10251,
                    "CustomerID": "VICTE",
                    "Freight": 41.34,
                    "OrderDate": "1996-07-08",
                    "ShipCountry": "France"
                  },
                  {
                    "OrderID": 10252,
                    "CustomerID": "SUPRD",
                    "Freight": 51.30,
                    "OrderDate": "1996-07-09",
                    "ShipCountry": "Belgium"
                  },
                  {
                    "OrderID": 10253,
                    "CustomerID": "HANAR",
                    "Freight": 58.17,
                    "OrderDate": "1996-07-10",
                    "ShipCountry": "Brazil"
                  },
                  {
                    "OrderID": 10254,
                    "CustomerID": "CHOPS",
                    "Freight": 22.98,
                    "OrderDate": "1996-07-11",
                    "ShipCountry": "Switzerland"
                  },
                  {
                    "OrderID": 10255,
                    "CustomerID": "RICSU",
                    "Freight": 148.33,
                    "OrderDate": "1996-07-12",
                    "ShipCountry": "Switzerland"
                  },
                  {
                    "OrderID": 10256,
                    "CustomerID": "WELLI",
                    "Freight": 13.97,
                    "OrderDate": "1996-07-15",
                    "ShipCountry": "Brazil"
                  },
                  {
                    "OrderID": 10257,
                    "CustomerID": "HILAA",
                    "Freight": 81.91,
                    "OrderDate": "1996-07-16",
                    "ShipCountry": "Venezuela"
                  },
                  {
                    "OrderID": 10258,
                    "CustomerID": "ERNSH",
                    "Freight": 140.51,
                    "OrderDate": "1996-07-17",
                    "ShipCountry": "Austria"
                  },
                  {
                    "OrderID": 10259,
                    "CustomerID": "CENTC",
                    "Freight": 3.25,
                    "OrderDate": "1996-07-18",
                    "ShipCountry": "Mexico"
                  },
                  {
                    "OrderID": 10260,
                    "CustomerID": "OTTIK",
                    "Freight": 55.09,
                    "OrderDate": "1996-07-19",
                    "ShipCountry": "Germany"
                  },
                  {
                    "OrderID": 10261,
                    "CustomerID": "QUEDE",
                    "Freight": 3.05,
                    "OrderDate": "1996-07-19",
                    "ShipCountry": "Brazil"
                  },
                  {
                    "OrderID": 10262,
                    "CustomerID": "RATTC",
                    "Freight": 48.29,
                    "OrderDate": "1996-07-22",
                    "ShipCountry": "USA"
                  }
                ]
              }
            },
            {
              "version": "v0.9",
              "updateDataModel": {
                "surfaceId": "orders",
                "path": "/selectedRowJson",
                "value": ""
              }
            },
            {
              "version": "v0.9",
              "updateComponents": {
                "surfaceId": "orders",
                "components": [
                  {
                    "id": "root",
                    "component": "Column",
                    "children": [
                      "grid",
                      "selected-json"
                    ]
                  },
                  {
                    "id": "grid",
                    "component": "SyncfusionDataGrid",
                    "dataSource": {
                      "path": "/orders"
                    },
                    "columns": [
                      {
                        "mappingName": "OrderID",
                        "headerText": "Order ID",
                        "textAlign": "end",
                        "format": "N0"
                      },
                      {
                        "mappingName": "CustomerID",
                        "headerText": "Customer"
                      },
                      {
                        "mappingName": "Freight",
                        "headerText": "Freight",
                        "textAlign": "end",
                        "format": "C2"
                      },
                      {
                        "mappingName": "OrderDate",
                        "headerText": "Order Date"
                      },
                      {
                        "mappingName": "ShipCountry",
                        "headerText": "Ship Country"
                      }
                    ],
                    "selectionMode": "single",
                    "columnWidthMode": "auto"
                  },
                  {
                    "id": "selected-json",
                    "component": "Text",
                    "text": {
                      "path": "/selectedRowJson"
                    },
                    "variant": "caption"
                  }
                ]
              }
            }
          ]
        }
        """;
    }
}
{% endhighlight %}
{% endtabs %}

The page renders a Syncfusion® WinUI `SfDataGrid` populated with sample order data. The interface is driven by an A2UI v0.9 message list. No agent is involved in this example.

> In production, replace the embedded JSON with messages streamed from an [A2UI v0.9-compatible agent](https://a2ui.org/specification/v0.9-a2ui/).

## See also

- [Overview](./overview)
- [Supported Components](./supported-components)
- [A2UI v0.9 protocol](https://a2ui.org/specification/v0.9-a2ui/)