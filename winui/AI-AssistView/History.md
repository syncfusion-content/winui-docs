---
layout: post
title: Conversation history in WinUI AI AssistView | Syncfusion®
description: Learn how to display, navigate, and manage multiple conversations using conversation history in the Syncfusion® WinUI AI AssistView control.
platform: WinUI
control: SfAIAssistView
documentation: ug
---

# Conversation history in WinUI AI AssistView

The `SfAIAssistView` supports conversation history for creating new chats, preserving previous conversations, and switching between archived conversations through a built-in navigation view.

## Show or hide the navigation view

The `ShowNavigationView` property controls the visibility of the conversation history navigation view. Its default value is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="aiAssistView"
                           ShowNavigationView="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" hl_lines="8" %}

using Microsoft.UI.Xaml;

namespace AIAssistViewHistoryWinUI
{
    public sealed partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            aiAssistView.ShowNavigationView = true;
        }
    }
}

{% endhighlight %}
{% endtabs %}

The built-in hamburger button collapses or expands the navigation view when it is visible.

## Conversation history

The SfAIAssistView control provides a History feature that allows you to display the conversation history from interactions with real-time AI. To disable this feature, set the ShowNavigationView property to false.

### Binding data into conversation history

The SfAIAssistView control provides the `Conversations` property to manually set the conversation history items source. This source also updates at runtime when new requests are made in the conversation.

### Define the view model

Create a view model with an `ObservableCollection<AssistConversationItem>` and populate each conversation with its associated messages.

{% tabs %}
{% highlight c# tabtitle="AIAssistViewModel.cs" %}

using System;
using System.Collections.ObjectModel;
using Syncfusion.UI.Xaml.Chat;

namespace AIAssistViewHistoryWinUI
{
    public class AIAssistViewModel
    {
        public ObservableCollection<object> Chats { get; set; }

        public Author CurrentUser { get; set; }

        public ObservableCollection<AssistConversationItem> Conversations { get; set; }

        public AIAssistViewModel()
        {
            CurrentUser = new Author() { Name = "User" };
            Chats = new ObservableCollection<object>();

            DateTime today = DateTime.Today;
            DateTime yesterday = today.Subtract(TimeSpan.FromDays(1));
            DateTime twoDaysAgo = today.Subtract(TimeSpan.FromDays(2));

            Conversations = new ObservableCollection<AssistConversationItem>()
            {
                CreateConversation(
                    "Scotland",
                    "Tell me about Scotland.",
                    "Scotland is known for its historic castles, landscapes, and cultural heritage.",
                    twoDaysAgo),

                CreateConversation(
                    "Coding practices",
                    "What are some good coding practices?",
                    "Use code reviews, unit testing, clear naming, and consistent coding standards.",
                    yesterday),

                CreateConversation(
                    "Syncfusion",
                    "What does Syncfusion provide?",
                    "Syncfusion provides UI controls and components for .NET applications.",
                    today)
            };
        }

        private AssistConversationItem CreateConversation(string title, string requestText, string responseText, DateTime dateTime)
        {
            return new AssistConversationItem()
            {
                Title = title,
                DateTime = dateTime,
                AssistItems = new ObservableCollection<object>()
                {
                    new TextMessage()
                    {
                        Text = requestText,
                        DateTime = dateTime,
                        Author = CurrentUser
                    },
                    new TextMessage()
                    {
                        Text = responseText,
                        DateTime = dateTime.AddMinutes(1),
                        Author = new Author() { Name = "Syncfusion AI" }
                    }
                }
            };
        }
    }
}

{% endhighlight %}
{% endtabs %}

### Bind conversations to SfAIAssistView

Set the root grid's `DataContext` in code-behind and bind the `Conversations` property to display the archived conversations in the navigation view. Set `ShowNavigationView` to `True` because the navigation view is hidden by default.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="AIAssistViewHistoryWinUI.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:AIAssistViewHistoryWinUI"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid x:Name="RootGrid" Padding="20">
        <syncfusion:SfAIAssistView
            x:Name="aiAssistView"
            Messages="{Binding Chats}"
            CurrentUser="{Binding CurrentUser}"
            Conversations="{Binding Conversations}"
            ShowNavigationView="True" />
    </Grid>
</Window>

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" hl_lines="9" %}

using Microsoft.UI.Xaml;

namespace AIAssistViewHistoryWinUI
{
    public sealed partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            RootGrid.DataContext = new AIAssistViewModel();
        }
    }
}

{% endhighlight %}
{% endtabs %}

Selecting a conversation from the history replaces the current messages with the messages stored in its AssistItems collection. The built-in New Chat option starts a new conversation while preserving existing conversations that contain user requests in the conversation history.

![Conversation history in WinUI AI AssistView](aiassistview_images/winui_aiassistview_conversation_history.png)

## Customize the navigation header

The SfAIAssistView control provides the NavigationHeader property to set the header text for the navigation view. By default, this property is set to string.Empty.

{% tabs %}
{% highlight xaml tabtitle="MainWindow.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="aiAssistView"
                           NavigationHeader="Sync AI Assist" />

{% endhighlight %}
{% highlight c# tabtitle="MainWindow.xaml.cs" hl_lines="8" %}

using Microsoft.UI.Xaml;

namespace AIAssistViewHistoryWinUI
{
    public sealed partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            aiAssistView.NavigationHeader = "Sync AI Assist";
        }
    }
}

{% endhighlight %}
{% endtabs %}

![Navigation header in WinUI AI AssistView](aiassistview_images/winui_aiassistview_navigation_header.png)

## Conversation branching

A branch starts a new conversation from an earlier response. Use it to try a different follow-up question without changing the original conversation.

The user opens the **Message actions** menu (three dots) in the toolbar of an assistant response and selects **Branch in new chat**. The control then:

* creates a conversation that holds the messages up to and including that response, and opens it;
* adds the new conversation to the history list;
* shows **Continued from {name}** under the response that was branched. Selecting the name opens the original conversation.

The original conversation does not change.

### Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). Branching works with the navigation view described earlier on this page. The following sample runs without an AI service. Replace the scripted reply in `Chat_PromptRequest` with a call to your own service.

### Enable branching

Set `ShowNavigationView` to `True`. No other setting is needed. The sample adds one saved conversation, so that a response is available to branch from.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="ConversationBranching.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   ShowNavigationView="True"
                                   NavigationHeader="Conversations"
                                   PromptRequest="Chat_PromptRequest"
                                   ConversationCreated="Chat_ConversationCreated" />
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Diagnostics;
using System.Threading.Tasks;

namespace ConversationBranching
{
    public sealed partial class MainWindow : Window
    {
        private readonly Author user = new Author { Name = "John" };
        private readonly Author bot = new Author { Name = "Bot" };
        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = user;
            chat.Messages = chats;
            chat.Conversations = new ObservableCollection<AssistConversationItem>
            {
                CreateConversation(
                    "Trip to Scotland",
                    "Plan a three-day trip to Scotland.",
                    "Day 1: Edinburgh Castle and the Royal Mile. Day 2: a drive to the Highlands. Day 3: Loch Ness.")
            };
        }

        private AssistConversationItem CreateConversation(string title, string request, string response)
        {
            DateTime now = DateTime.Now;
            return new AssistConversationItem
            {
                Title = title,
                DateTime = now,
                AssistItems = new ObservableCollection<object>
                {
                    new TextMessage { Text = request, DateTime = now, Author = user },
                    new TextMessage { Text = response, DateTime = now.AddMinutes(1), Author = bot }
                }
            };
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = user });

            // Replace the next lines with a call to your AI service.
            chat.ShowTypingIndicator = true;
            await Task.Delay(1000);
            chat.ShowTypingIndicator = false;

            chats.Add(new TextMessage { Text = "This is a scripted reply to: " + message.Text, DateTime = DateTime.Now, Author = bot });
        }

        // Raised when a conversation is created. Cause is User when the user selects "Branch in new chat".
        private void Chat_ConversationCreated(object sender, ConversationCreatedEventArgs e)
        {
            Debug.WriteLine($"Conversation created: {e.Conversation.Title} ({e.Cause})");
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app and try it:

1. Select **Trip to Scotland** in the history list.
2. Hover over the response, select the three-dots button, and select **Branch in new chat**.
3. Ask a follow-up question in the new conversation, for example "Make it a five-day trip".

### Rules

* A response has one branch. Branching the same response again opens the branch that already exists.
* Branching is not available while the assistant is typing.
* The **Message actions** button is part of the default response toolbar, and it shows only when `ShowNavigationView` is `True`. If you replace `ResponseToolbarItems`, as described in [Response Toolbar](https://help.syncfusion.com/winui/ai-assistview/response-toolbar), keep the item of type `MessageActions`.

### Event

`ConversationCreated` is raised after a branch is created. `e.Conversation` is the new conversation. `e.Cause` is `User` when the user selected **Branch in new chat**. Use it to save the new conversation in your own storage.

![Conversation Branching in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_conversation_branching.png)