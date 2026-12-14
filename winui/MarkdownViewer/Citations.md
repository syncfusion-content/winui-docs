---
layout: post
title: Citations in WinUI Markdown Viewer | Syncfusion®
description: Learn how to add citations, preview sources, handle clicks, and customize citation styles in the Syncfusion® WinUI Markdown Viewer.
platform: WinUI
control: Markdown Viewer
documentation: ug
---

# Citations in WinUI Markdown Viewer

The WinUI Markdown Viewer supports interactive citations that reference sources within Markdown content. Users can preview source details, open referenced links, copy citation URLs, and view a list of cited sources.

## Adding citations

The `Citations` property allows you to add and manage citation sources using the `MarkdownCitation`. When a Markdown hyperlink URL matches a registered citation URL, the control displays it as an interactive citation marker. Hyperlinks that do not match registered citations are rendered as regular hyperlinks.

The following example demonstrates how to register citations and reference them in Markdown content.

{% tabs %}
{% highlight xaml %}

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
{% highlight C# %}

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
                "The Syncfusion WinUI Markdown Viewer renders formatted Markdown content " +
                "with headings, lists, tables, images, and interactive citations. " +
                "It allows users to preview source details, open referenced links, " +
                "and copy citation URLs directly from the preview cards. Explore more " +
                "features through [Syncfusion WinUI Controls](https://www.syncfusion.com/winui-controls) " +
                "and learn about customization using " +
                "[Syncfusion WinUI Documentation](https://help.syncfusion.com/winui/overview).\n\n" +
                "## Citation Features\n\n" +
                "- Display interactive citation markers within Markdown content.\n" +
                "- Show preview cards with source titles, domains, and descriptions.\n" +
                "- Open referenced URLs by clicking citation markers.\n" +
                "- Copy citation URLs directly from preview cards.\n" +
                "- Display a numbered list of cited sources below the content.";
        }
    }
}

{% endhighlight %}
{% endtabs %}

![Citation support in WinUI Markdown Viewer](images/markdown-viewer-citation.webp)

## Citation preview

The `ShowCitationPreview` property determines whether a citation preview card is displayed when users hover over a citation marker or navigate to it using the keyboard. The default value is `true`.

The preview card displays the source title, domain, and description, along with an option to copy the citation URL.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             ShowCitationPreview="True" />

{% endhighlight %}
{% highlight C# %}

markdownViewer.ShowCitationPreview = true;

{% endhighlight %}
{% endtabs %}

## Displaying citation sources

The `ShowCitationSources` property determines whether a numbered list of referenced citation sources is displayed below the Markdown content. Only citations referenced by matching Markdown hyperlinks are included in the source list. The default value is `false`.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             ShowCitationSources="True" />

{% endhighlight %}
{% highlight C# %}

markdownViewer.ShowCitationSources = true;

{% endhighlight %}
{% endtabs %}

## Handling citation clicks

The `CitationClicked` event is raised when users activate a citation marker or an entry in the citation sources list. The event arguments provide the citation URL and indicate whether the citation was activated from the preview title.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             CitationClicked="MarkdownViewer_CitationClicked" />

{% endhighlight %}
{% highlight C# %}

private void MarkdownViewer_CitationClicked(object sender, MarkdownCitationClickedEventArgs e)
{
    System.Diagnostics.Debug.WriteLine($"Citation: {e.Citation?.Title}, Number: {e.Number}");

    // e.Cancel = true; // Uncomment to prevent default navigation.
}

{% endhighlight %}
{% endtabs %}

## Customizing citation appearance

The `CitationStyle` property of the `MarkdownStyleSettings` allows you to customize the appearance of citation markers, including their foreground color, background color, font size, font weight, and font style.

The following example demonstrates how to customize the citation appearance.

{% tabs %}
{% highlight xaml %}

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
{% highlight C# %}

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

![Citation customization in WinUI Markdown Viewer](images/markdown-viewer-citation-customization.webp)

## Handling citation warnings

The `CitationWarning` event is raised when a citation contains a missing, duplicate, or invalid URL, or when the control fails to open a citation URL. You can handle this event to identify citation-related issues and implement appropriate error handling.

The `MarkdownCitationWarningCode` enumeration provides the following warning types:

- `MissingUrl` - Indicates that a citation does not contain a URL.
- `DuplicateUrl` - Indicates that multiple citations contain the same URL.
- `InvalidUrl` - Indicates that a citation contains an invalid or unsupported URL.
- `LaunchFailed` - Indicates that the citation URL could not be opened.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfMarkdownViewer x:Name="markdownViewer"
                             CitationWarning="MarkdownViewer_CitationWarning" />

{% endhighlight %}
{% highlight C# %}

private void MarkdownViewer_CitationWarning(object sender, MarkdownCitationWarningEventArgs e)
{
    System.Diagnostics.Debug.WriteLine($"Citation warning: {e.Code} - {e.Message}");
}

{% endhighlight %}
{% endtabs %}

Only absolute HTTP and HTTPS URLs and email links without credentials are supported for default navigation.