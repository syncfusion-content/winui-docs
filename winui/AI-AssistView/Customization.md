---
layout: post
title: Customization in WinUI AI AssistView | Syncfusion®
description: Learn how to get customize the Syncfusion® WinUI AI AssistView using the BannerTemplate, EmptyView, EmptyViewTemplate, and ViewTemplateSelector properties.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Customization in WinUI AI AssistView

This section explains how to customize the [SfAIAssistView](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) control to suit your application's requirements. Use the available customization options to display a banner above the chat list, render rich content before the conversation starts, and customize the appearance of AI responses through a template selector.

## BannerTemplate

The `BannerTemplate` property of [SfAIAssistView](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) lets you define the UI shown above the chat list. It is useful for displaying a welcome message, brand identity, or any custom header content. The banner area can host any WinUI element through a `DataTemplate`.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat"
    mc:Ignorable="d"
    Title="GettingStarted">
    <Grid x:Name="grid">
    <syncfusion:SfAIAssistView x:Name="aiAssistView"
                               CurrentUser="{Binding CurrentUser}"
                               InputPlaceholderText="Type your message here..."
                               Messages="{Binding Chats}">
        <syncfusion:SfAIAssistView.BannerTemplate>
            <DataTemplate>
                <StackPanel Orientation="Vertical"
                            VerticalAlignment="Bottom"
                            HorizontalAlignment="Center"
                            Margin="0,10,0,0">
                    <Viewbox Height="32" Width="32">
                        <Path Margin="4"
                               Data="M12.7393 0.396994C12.6915 0.170186 12.4942 0.00592917 12.2625 0.000156701C12.0307 -0.00561577 11.8255 0.14861 11.7665 0.372759L11.6317 0.88471C11.4712 1.49477 10.9948 1.97121 10.3847 2.13174L9.87276 2.26646C9.66167 2.32201 9.51101 2.50807 9.50058 2.72609C9.49014 2.94412 9.62234 3.14371 9.82715 3.21917L10.5469 3.48434C11.0663 3.67572 11.4646 4.10158 11.6208 4.63266L11.7703 5.14108C11.8343 5.35877 12.0369 5.50605 12.2637 5.49981C12.4906 5.49358 12.6847 5.3354 12.7367 5.11453L12.8292 4.72158C12.9661 4.1398 13.3904 3.66811 13.9545 3.47067L14.6652 3.22193C14.8737 3.14895 15.0096 2.94777 14.9995 2.72708C14.9894 2.50639 14.8356 2.31851 14.6213 2.26493L14.1122 2.13768C13.4624 1.97521 12.9622 1.45598 12.8242 0.800453L12.7393 0.396994ZM11.3796 2.78214C11.7234 2.57072 12.0165 2.28608 12.2378 1.94927C12.458 2.28452 12.7496 2.56851 13.0919 2.77995C12.7482 2.99134 12.4564 3.27526 12.2359 3.60987C12.015 3.2757 11.7229 2.99268 11.3796 2.78214ZM4.85357 10.4744C4.91635 10.6878 5.11235 10.8336 5.33379 10.8333L5.34711 10.8331C5.57393 10.8269 5.76811 10.6687 5.82009 10.4478L5.98446 9.74927C6.25825 8.5857 7.10693 7.64233 8.23516 7.24744L9.49856 6.80524C9.7035 6.73351 9.83872 6.53772 9.83322 6.32066C9.82772 6.1036 9.68277 5.9149 9.47446 5.85363L8.57059 5.58779C7.50843 5.2754 6.65671 4.47887 6.27396 3.43999L5.80255 2.16046C5.72974 1.96284 5.54135 1.83282 5.33236 1.83331C5.10615 1.83366 4.90757 1.98624 4.84972 2.20607L4.61022 3.11621C4.28914 4.33632 3.33626 5.2892 2.11615 5.61027L1.20601 5.84978C0.994926 5.90532 0.844266 6.09138 0.833828 6.3094C0.82339 6.52743 0.955587 6.72703 1.1604 6.80249L2.43993 7.2739C3.47881 7.65665 4.27534 8.50837 4.58773 9.57053L4.85357 10.4744ZM7.68415 6.38731C6.62743 6.82043 5.78274 7.636 5.309 8.65736C4.83249 7.63465 3.985 6.82144 2.92852 6.39092C3.98451 5.95938 4.83592 5.14232 5.31175 4.11073C5.78498 5.13721 6.63136 5.95377 7.68415 6.38731ZM11.9893 7.39699C11.9415 7.17019 11.7442 7.00593 11.5125 7.00016C11.2807 6.99438 11.0755 7.14861 11.0165 7.37276L10.8368 8.05536C10.6075 8.92687 9.92687 9.6075 9.05536 9.83684L8.37276 10.0165C8.16167 10.072 8.01101 10.2581 8.00058 10.4761C7.99014 10.6941 8.12233 10.8937 8.32715 10.9692L9.2868 11.3227C10.0289 11.5961 10.5978 12.2045 10.8209 12.9632L11.0203 13.6411C11.0843 13.8588 11.2869 14.006 11.5137 13.9998C11.7406 13.9936 11.9347 13.8354 11.9867 13.6145L12.11 13.0906C12.3056 12.2595 12.9118 11.5856 13.7176 11.3036L14.6652 10.9719C14.8737 10.8989 15.0096 10.6978 14.9995 10.4771C14.9894 10.2564 14.8356 10.0685 14.6213 10.0149L13.9426 9.84526C13.0141 9.61316 12.2997 8.87141 12.1025 7.93494L11.9893 7.39699ZM9.99771 10.543C10.6264 10.2254 11.1444 9.72499 11.4838 9.10985C11.8215 9.72215 12.3367 10.2219 12.9632 10.5402C12.3344 10.8584 11.8194 11.3576 11.4815 11.9678C11.1422 11.3576 10.6262 10.8597 9.99771 10.543Z"
                                Fill="Blue"/>
                    </Viewbox>
                    <TextBlock Text="AI Assist"
                               FontSize="20"
                               HorizontalAlignment="Center"
                               FontWeight="Bold"/>
                    <TextBlock Text="Your best AI Companion"
                               HorizontalAlignment="Center"
                               FontSize="16"/>
                </StackPanel>
            </DataTemplate>
        </syncfusion:SfAIAssistView.BannerTemplate>
    </syncfusion:SfAIAssistView>
</Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![BannerTemplate feature in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_bannertemplate.png)

## EmptyView and EmptyViewTemplate

By using the `EmptyView` and `EmptyViewTemplate` properties, the [SfAIAssistView](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) displays custom content (such as a welcome message, an image, or a call-to-action) when the conversation has no messages. This is useful for guiding the user before a chat begins.

The empty view is automatically displayed when the `Messages` collection is empty and either `EmptyView` or `EmptyViewTemplate` is defined. When a `BannerTemplate` is provided, the empty view is hidden and the banner is displayed instead.

### EmptyView

The `EmptyView` property accepts any object as its content, which is then displayed in the center of the AI AssistView when there are no messages.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat"
    mc:Ignorable="d"
    Title="GettingStarted">
    <Grid x:Name="grid">
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   EmptyView="How can I help you?"/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

### EmptyViewTemplate

The `EmptyViewTemplate` property allows you to customize the appearance of the empty view by specifying a `DataTemplate`. This is useful for displaying rich content, such as images, formatted text, or custom layouts, when no messages are available.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat"
    mc:Ignorable="d"
    Title="GettingStarted">
    <Grid x:Name="grid">
    <syncfusion:SfAIAssistView x:Name="AiAssistView" InputPlaceholderText="Type your message here...">
        <syncfusion:SfAIAssistView.EmptyViewTemplate>
            <DataTemplate>
                <StackPanel
                    Orientation="Vertical"
                    VerticalAlignment="Center"
                    HorizontalAlignment="Center">
                    <TextBlock Text="Hi, How can I help you?" FontSize="20" HorizontalAlignment="Center" FontWeight="Bold" Foreground="Black"/>
                    <TextBlock Text="Ask anything to get started." HorizontalAlignment="Center" FontSize="16" Foreground="Black"/>
                </StackPanel>
            </DataTemplate>
        </syncfusion:SfAIAssistView.EmptyViewTemplate>
    </syncfusion:SfAIAssistView>
</Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![EmptyViewTemplate feature in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_emptyviewtemplate.png)

## ViewTemplateSelector

The `ViewTemplateSelector` property of [SfAIAssistView](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) lets you choose a different `DataTemplate` for each chat item based on its runtime information. This is helpful when you want to render messages differently — for example, by showing the bot's reply through a Markdown viewer while keeping the user's messages as plain text. Use a custom `DataTemplateSelector` to return the appropriate template for each message type.

### Create a custom DataTemplateSelector

Create a selector that derives from `DataTemplateSelector` and returns a `DataTemplate` for each message. In this example, bot replies (`TextMessage` items with `Author.Name == "Bot"`) are rendered through the Markdown viewer (`BotTemplate`), and user messages are rendered as plain text (`UserTemplate`).

{% tabs %}
{% highlight C# %}

using Syncfusion.UI.Xaml.Chat;

namespace GettingStarted
{
    public class ViewTemplateSelector : DataTemplateSelector
    {
        public DataTemplate UserTemplate { get; set; }
        public DataTemplate BotTemplate { get; set; }

        protected override DataTemplate SelectTemplateCore(object item, DependencyObject container)
        {
            if (item is ITextMessage msg)
            {
                if (msg.Author?.Name == "Bot")
                    return BotTemplate ?? UserTemplate;
                return UserTemplate;
            }
            return null;        
        }
    }
}

{% endhighlight %}
{% endtabs %}

### Create the ViewModel

Add a `ViewModel` that exposes `Chats` and `CurrentUser`, and populate it with a user `TextMessage` and a bot `TextMessage` whose `Text` contains Markdown formatting.

{% tabs %}
{% highlight C# %}

using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.ComponentModel;

namespace GettingStarted
{
    public class ViewModel : INotifyPropertyChanged
    {
        public ObservableCollection<object> Chats { get; set; }
        public Author CurrentUser { get; set; }

        public ViewModel()
        {
            Chats = new ObservableCollection<object>();
            CurrentUser = new Author { Name = "John" };
            GenerateMessages();
        }

        private void GenerateMessages()
        {
            string goalSuggest = "How do I set daily goals in my work day?";
            string goalSolution = "To stay focused and productive, try these steps for setting daily goals:\n\n" +
                                  "- **Identify Priorities**: List the most important tasks based on deadlines or significance.\n" +
                                  "- **Break Down Tasks**: Split larger tasks into smaller, manageable steps.\n" +
                                  "- **Set SMART Goals**: Make sure goals are Specific, Measurable, Achievable, Relevant, and Time-bound.\n";

            var user = new Author { Name = "John" };

            Chats.Add(new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now,
                Text = goalSuggest
            });

            Chats.Add(new TextMessage
            {
                Author = new Author { Name = "Bot" },
                DateTime = DateTime.Now,
                Text = goalSolution
            });
        }

        public event PropertyChangedEventHandler PropertyChanged;
        private void RaisePropertyChanged(string propertyName) =>
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}

{% endhighlight %}
{% endtabs %}

### Define the templates and apply the selector

Define the `UserTemplate` and `BotTemplate` properties within the custom `ViewTemplateSelector`. In this example, the `BotTemplate` renders bot responses using the  [SfMarkdownViewer](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Markdown.SfMarkdownViewer.html) control, allowing Markdown content to be displayed with rich formatting.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat"
    xmlns:markdown="using:Syncfusion.UI.Xaml.Markdown"
    mc:Ignorable="d"
    Title="GettingStarted">
    <Grid x:Name="grid">
        <Grid.DataContext>
            <local:ViewModel/>
        </Grid.DataContext>
        <Grid.Resources>
            <local:ViewTemplateSelector x:Key="viewTemplateSelector">
                <local:ViewTemplateSelector.UserTemplate>
                    <DataTemplate>
                        <Border
                                CornerRadius="6"
                                Padding="10,6"
                                HorizontalAlignment="Right"
                                MaxWidth="380">
                            <TextBlock Text="{Binding Text}"
                                       TextWrapping="Wrap"
                                       Foreground="Black"
                                       FontSize="14"/>
                        </Border>
                    </DataTemplate>
                </local:ViewTemplateSelector.UserTemplate>
                <local:ViewTemplateSelector.BotTemplate>
                    <DataTemplate>
                        <markdown:SfMarkdownViewer
                            Source="{Binding Text}"
                            Height="150"/>
                    </DataTemplate>
                </local:ViewTemplateSelector.BotTemplate>
            </local:ViewTemplateSelector>
        </Grid.Resources>
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   CurrentUser="{Binding CurrentUser}"
                                   InputPlaceholderText="Type your message here..."
                                   Messages="{Binding Chats}"
                                   ViewTemplateSelector="{StaticResource viewTemplateSelector}"
                                   IsResponseToolbarVisible="True"/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![ViewTemplateSelector feature in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_viewtemplateselector.png)

## InputPlaceHolderText

The `InputPlaceholderText` property of [SfAIAssistView](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) allows you to define placeholder text that appears in the input box before the user types a message. This is useful for guiding users with a hint or prompt, such as “Type your question here…”.

When set, the placeholder text is displayed until the user enters content in the input field.

{% tabs %}
{% highlight xaml %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat"
    mc:Ignorable="d"
    Title="GettingStarted">
    <Grid x:Name="grid">
        <syncfusion:SfAIAssistView x:Name="AiAssistView"
                                   InputPlaceholderText="Type your message here..."/>
    </Grid>
</Window>

{% endhighlight %}
{% endtabs %}

![InputPlaceHolderText feature in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_inputplaceholdertext.png)

## FileAttachment

Set the `ShowAttachmentButton` property of [SfAIAssistView](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) to `True` to show the attach button in the input area. The user selects one or more files, and the control shows them above the input box until the user sends the message.

To show files in a message from code, create a `ChatAttachment` for each file and add them to the `Attachments` property of a `TextMessage`.

| Member | Description |
|--------|-------------|
| `ShowAttachmentButton` | Shows or hides the attach button. |
| `MaxAttachmentCount` | Sets the number of files the user can attach to one message. |
| `MaxAttachmentSize` | Sets the largest file size, in bytes. |
| `AttachmentButtonClicked` | Raised when the user selects the attach button. Set `Handled` to `True` to use your own file picker. |
| `FilesSelected` | Raised after the user picks files in the built-in file picker. `FilePaths` holds the paths. |
| `SetAttachmentState` | Reports the upload state of an attachment: `Uploading`, `Uploaded` or `Failed`. |

The following sample shows a message with two attachments. It does not connect to an AI service. Replace the scripted reply with a call to your own service.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="FileAttachment.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid Background="#F3F3F3" RequestedTheme="Light">

        <syncfusion:SfAIAssistView
            x:Name="chat"
            Margin="24"
            MaxWidth="1100"
            Background="#F3F3F3"
            ShowAttachmentButton="True"
            MaxAttachmentCount="5"
            InputPlaceholderText="Ask a question or attach a file"
            AttachmentButtonClicked="Chat_AttachmentButtonClicked"
            FilesSelected="Chat_FilesSelected"
            PromptRequest="Chat_PromptRequest" />

    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.IO;
using System.Threading.Tasks;

namespace FileAttachment
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        private readonly Author user = new Author { Name = "John" };
        private readonly Author bot = new Author { Name = "Bot" };

        public MainWindow()
        {
            this.InitializeComponent();

            // Create two sample files so that the attachments show a name, a type and a size.
            // In your app, use the paths of real files.
            var report = CreateSampleFile("Q3-sales-report.pdf", 842);
            var chart = CreateSampleFile("revenue-chart.png", 215);

            // Add a request that already carries two attachments.
            var request = Ask("Please summarize the attached report and explain the revenue chart.", 3);
            request.Attachments = new List<ChatAttachment>
            {
                new ChatAttachment(report),
                new ChatAttachment(chart)
            };

            messages.Add(request);

            messages.Add(Answer(
                "I read both files.\n\n" +
                "**Q3-sales-report.pdf**\n" +
                "- Revenue grew 12% over Q2.\n" +
                "- The EMEA region led the growth.\n" +
                "- Support costs stayed flat.\n\n" +
                "**revenue-chart.png**\n" +
                "The chart shows a steady climb from July to September, " +
                "with the sharpest rise in August.", 2));

            // Configure the AI AssistView.
            chat.CurrentUser = user;
            chat.Messages = messages;

            // The largest file the user can attach, in bytes (10 MB).
            chat.MaxAttachmentSize = 10 * 1024 * 1024;
        }

        // Set Handled to True to replace the built-in file picker with your own.
        private void Chat_AttachmentButtonClicked(object sender, AttachmentButtonClickedEventArgs e)
        {
            e.Handled = false;
        }

        // Raised after the user picks files in the built-in file picker.
        private void Chat_FilesSelected(object sender, FilesSelectedEventArgs e)
        {
            foreach (string path in e.FilePaths)
            {
                System.Diagnostics.Debug.WriteLine("Selected: " + path);
            }
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;

            if (e.InputMessage is not TextMessage message)
                return;

            // Add the request together with its attachments.
            if (!messages.Contains(message))
                messages.Add(message);

            // Simulate an AI response.
            chat.ShowTypingIndicator = true;

            await Task.Delay(400);

            chat.ShowTypingIndicator = false;

            // Replace this scripted reply with a call to your AI service.
            messages.Add(Answer(
                "This sample uses scripted answers. " +
                "Connect your AI service to read the attached files."));
        }

        private static string CreateSampleFile(string name, int sizeInKb)
        {
            string folder = Path.Combine(Path.GetTempPath(), "AssistViewSampleFiles");
            Directory.CreateDirectory(folder);

            string path = Path.Combine(folder, name);
            if (!File.Exists(path))
                File.WriteAllBytes(path, new byte[sizeInKb * 1024]);

            return path;
        }

        private TextMessage Ask(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }

        private TextMessage Answer(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = bot,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }
    }
}

{% endhighlight %}

{% endtabs %}

![FileAttachment feature in WinUI AI AssistView control](aiassistview_images/winui-aiassistview-file-attachment.webp)

## Disclaimer text

Set `ShowDisclaimer` to `True` to show a short notice below the input box. Use `DisclaimerText` to set the text. The notice is hidden by default.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="DisclaimerText.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid Background="#F3F3F3" RequestedTheme="Light">

        <syncfusion:SfAIAssistView
            x:Name="chat"
            Margin="24"
            MaxWidth="1100"
            Background="#F3F3F3"
            ShowDisclaimer="True"
            DisclaimerText="AI-generated content may be incorrect. Check important information before you act on it."
            PromptRequest="Chat_PromptRequest" />

    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Threading.Tasks;

namespace DisclaimerText
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        private readonly Author user = new Author { Name = "John" };
        private readonly Author bot = new Author { Name = "Bot" };

        public MainWindow()
        {
            this.InitializeComponent();

            // Add sample conversation messages.
            messages.Add(Ask("Can I rely on this answer for a legal decision?", 2));

            messages.Add(Answer(
                "I can explain general ideas, but I am not a lawyer. " +
                "For a legal decision, please check with a qualified professional.", 1));

            // Configure the AI AssistView.
            chat.CurrentUser = user;
            chat.Messages = messages;
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;

            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            // Add the user message.
            messages.Add(Ask(message.Text));

            // Simulate an AI response.
            chat.ShowTypingIndicator = true;

            await Task.Delay(400);

            chat.ShowTypingIndicator = false;

            // Replace this scripted reply with a call to your AI service.
            messages.Add(Answer(
                "This sample uses scripted answers. " +
                "Connect your AI service to generate responses."));
        }

        private TextMessage Ask(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }

        private TextMessage Answer(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = bot,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }
    }
}

{% endhighlight %}

{% endtabs %}

![Disclaimer text in WinUI AI AssistView control](aiassistview_images/winui-aiassistview-disclaimer-text.webp)

## Edit request

The user can edit a request that was already sent. When the user points to a request, an edit button appears below it. Selecting the button turns the request into a text box. The user changes the text and sends it, or cancels with the Esc key.

When the user sends the edited text:

1. The control keeps the earlier text as a version of the request. The user can move between versions, and each version keeps its own reply.
2. The control raises the `PromptRequest` event with the edited request.
3. The reply that you add to `Messages` appears directly below the edited request.

Edit request is on by default, and no property is needed. Do not add the request to `Messages` in the `PromptRequest` handler. The control already holds it, and the control removes a duplicate copy of the request.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="EditRequest.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid Background="#F3F3F3" RequestedTheme="Light">

        <syncfusion:SfAIAssistView
            x:Name="chat"
            Margin="24"
            MaxWidth="1100"
            Background="#F3F3F3"
            InputPlaceholderText="Type your message here..."
            PromptRequest="Chat_PromptRequest" />

    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Threading.Tasks;

namespace EditRequest
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        private readonly Author user = new Author { Name = "John" };
        private readonly Author bot = new Author { Name = "Bot" };

        public MainWindow()
        {
            this.InitializeComponent();

            // Add sample conversation messages.
            messages.Add(Ask("Suggest a name for a note-taking app.", 2));
            messages.Add(Answer("How about **JotBox**?", 1));

            // Configure the AI AssistView.
            chat.CurrentUser = user;
            chat.Messages = messages;
        }

        // Raised for a new request and for an edited request.
        // Do not add the request to Messages. The control already holds it.
        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            // Simulate an AI response.
            chat.ShowTypingIndicator = true;

            await Task.Delay(400);

            chat.ShowTypingIndicator = false;

            // Replace this scripted reply with a call to your AI service.
            // For an edited request, the control places the reply directly below the request.
            messages.Add(Answer(
                "You asked: \"" + message.Text + "\". " +
                "This sample uses scripted answers."));
        }

        private TextMessage Ask(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }

        private TextMessage Answer(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = bot,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }
    }
}

{% endhighlight %}

{% endtabs %}

![Edit Request in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_edit_request.png)