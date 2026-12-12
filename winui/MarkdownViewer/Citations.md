---
layout: post
title: Citations in WinUI Markdown Viewer | Syncfusion®
description: Learn how to add citations, display source previews, show cited sources, handle citation clicks, and customize citations in the Syncfusion® WinUI Markdown Viewer control.
platform: WinUI
control: Markdown Viewer
documentation: ug
---

# Citations in WinUI Markdown Viewer

The WinUI Markdown Viewer supports interactive citations that reference sources within Markdown content. Users can preview source details, open referenced links, copy citation URLs, and view a list of cited sources.

## Adding citations

The `Citations` property allows you to register sources using the `MarkdownCitation` class. A Markdown hyperlink becomes a citation marker when its URL matches a registered citation URL. Other hyperlinks remain unchanged.

The following example demonstrates how to register citations and reference them in Markdown content.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="CitationDemo.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Markdown">

    <Grid Padding="20">
        <syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                                     ShowCitationPreview="True"
                                     ShowCitationSources="True" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Markdown;

namespace CitationDemo
{
    public sealed partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();

            markdownViewer.Citations.Add(new MarkdownCitation
            {
                Title = "Syncfusion WinUI Controls",
                SourceName = "Syncfusion",
                Url = "https://www.syncfusion.com/winui-controls",
                Description = "Explore Syncfusion WinUI controls and their features.",
                Kind = MarkdownCitationKind.Web
            });

            markdownViewer.Citations.Add(new MarkdownCitation
            {
                Title = "Syncfusion WinUI Documentation",
                SourceName = "Syncfusion",
                Url = "https://help.syncfusion.com/winui/overview",
                Description = "Official Syncfusion documentation for WinUI controls.",
                Kind = MarkdownCitationKind.Web
            });

            markdownViewer.Source =
                "# Markdown Viewer\n\n" +
                "The Syncfusion WinUI Markdown Viewer renders formatted Markdown " +
                "content with interactive citations. Explore its capabilities through " +
                "[Syncfusion WinUI Controls](https://www.syncfusion.com/winui-controls) " +
                "and learn how to integrate and customize the control using " +
                "[Syncfusion WinUI Documentation](https://help.syncfusion.com/winui/overview).\n\n" +
                "## Citation Features\n\n" +
                "- Display interactive citation markers.\n" +
                "- Show preview cards with source details.\n" +
                "- Open referenced URLs by clicking citation markers.\n" +
                "- Copy citation URLs from preview cards.\n" +
                "- Display a numbered list of cited sources.";
        }
    }
}

{% endhighlight %}
{% endtabs %}

![Citation support in WinUI Markdown Viewer](images/markdown-viewer-citation.webp)

## Citation preview

The `ShowCitationPreview` property controls whether a preview card appears when a citation marker is hovered over or receives keyboard focus. Its default value is `true`.

The preview card displays the source title, domain, and description, along with an option to copy the citation URL.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             ShowCitationPreview="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" %}

markdownViewer.ShowCitationPreview = true;

{% endhighlight %}
{% endtabs %}

Set the `ShowCitationPreview` property to `false` to hide citation preview cards.

## Displaying citation sources

The `ShowCitationSources` property controls whether a numbered list of cited sources is displayed below the Markdown content. Its default value is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             ShowCitationSources="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" %}

markdownViewer.ShowCitationSources = true;

{% endhighlight %}
{% endtabs %}

Only citations referenced by matching Markdown hyperlinks are included in the source list.

## Handling citation clicks

The `CitationClicked` event occurs when a citation marker or source list entry is activated. By default, the control opens the associated URL when it is valid. Set the `Cancel` property to `true` to prevent the default navigation.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             CitationClicked="MarkdownViewer_CitationClicked" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" %}

private void MarkdownViewer_CitationClicked(
    object sender, MarkdownCitationClickedEventArgs e)
{
    System.Diagnostics.Debug.WriteLine(
        $"Citation: {e.Citation?.Title}, Number: {e.Number}");

    // e.Cancel = true; // Uncomment to prevent default navigation.
}

{% endhighlight %}
{% endtabs %}

The event arguments also provide the citation URL and indicate whether the citation was activated from the preview title.

## Customizing citation appearance

The `CitationStyle` property of the `MarkdownStyleSettings` class allows you to customize  can modify the foreground color, background color, font size, font weight, and font style.

The following example demonstrates how to customize the citation appearance.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer">
    <syncfusion:SfMarkdownViewer.Settings>
        <syncfusion:MarkdownStyleSettings>
            <syncfusion:MarkdownStyleSettings.CitationStyle>
                <syncfusion:CitationSettings
                    Foreground="White"
                    Background="DarkBlue"
                    FontSize="13" />
            </syncfusion:MarkdownStyleSettings.CitationStyle>
        </syncfusion:MarkdownStyleSettings>
    </syncfusion:SfMarkdownViewer.Settings>
</syncfusion:SfMarkdownViewer>

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI;
using Microsoft.UI.Xaml.Media;
using Syncfusion.UI.Xaml.Markdown;

markdownViewer.Settings = new MarkdownStyleSettings
{
    CitationStyle = new CitationSettings
    {
        Foreground = new SolidColorBrush(Colors.White),
        Background = new SolidColorBrush(Colors.DarkBlue),
        FontSize = 13
    }
};

{% endhighlight %}
{% endtabs %}

## Handling citation warnings

The `CitationWarning` event occurs when citation data contains missing, duplicate, or invalid URLs, or when a citation URL cannot be opened.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             CitationWarning="MarkdownViewer_CitationWarning" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" %}

private void MarkdownViewer_CitationWarning(
    object sender, MarkdownCitationWarningEventArgs e)
{
    System.Diagnostics.Debug.WriteLine(
        $"Citation warning: {e.Code} - {e.Message}");
}

{% endhighlight %}
{% endtabs %}

The `MarkdownCitationWarningCode` enumeration provides the following warning types:

- `MissingUrl` - Indicates that a citation does not contain a URL.
- `DuplicateUrl` - Indicates that multiple citations contain the same URL.
- `InvalidUrl` - Indicates that a citation contains an invalid or unsupported URL.
- `LaunchFailed` - Indicates that the citation URL could not be opened.

Only absolute HTTP, HTTPS, and mailto URLs without credentials are supported for default navigation.