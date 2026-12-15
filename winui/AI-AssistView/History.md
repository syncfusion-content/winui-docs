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

![Conversation history in WinUI AI AssistView](aiassistview_images/winui-aiassistview-conversation-manager.webp)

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

![Navigation header in WinUI AI AssistView](aiassistview_images/winui-aiassistview-conversation-manager.webp)

## Conversation branching

A branch starts a new conversation from an earlier response. Use it to try a different follow-up question without changing the original conversation.

The user opens the **Message actions** menu (three dots) in the toolbar of an assistant response and selects **Branch in new chat**. The control then:

* creates a conversation that holds the messages up to and including that response, and opens it;
* adds the new conversation to the history list;
* shows **Continued from {name}** under the response that was branched. Selecting the name opens the original conversation.

The original conversation does not change.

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
        <syncfusion:SfAIAssistView x:Name="chat" ShowNavigationView="True" NavigationHeader="Conversations">
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}

{% endtabs %}

### Event

`ConversationCreated` is raised after a branch is created. `e.Conversation` is the new conversation. `e.Cause` is `User` when the user selected **Branch in new chat**. Use it to save the new conversation in your own storage.

![Conversation Branching in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_conversation_branching.png)

### Conversation title and export

The conversation manager sample above also turns on the conversation title and the export button. Both appear in a bar above the messages.

* **Title:** `ShowConversationTitle` shows the name of the open conversation at the top left. It is on by default. A new conversation shows "New chat" until it has a title.
* **Export:** `ShowExportButton` shows the export button at the top right. It is on by default.

Select the title to open a menu with these commands:

| Command | Result |
|---------|--------|
| Pin or Unpin | Moves the conversation to the pinned group, or back. |
| Rename | Turns the title into a text box. Press Enter to save the new title, or Esc to cancel. `MaxConversationTitleLength` sets the longest title. |
| Archive or Unarchive | Archives the conversation, or restores it. |
| Delete | Deletes the conversation. |

Select the export button, and then select **Copy as Markdown**. The control copies the whole conversation to the clipboard as Markdown.

To hide the bar items, set the properties to `False`:

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<syncfusion:SfAIAssistView x:Name="chat" ShowNavigationView="True" ShowConversationTitle="False" ShowExportButton="False">
</syncfusion:SfAIAssistView>

{% endhighlight %}

{% endtabs %}

### Conversation manager properties

The SfAIAssistView control provides the following properties to configure and manage conversations:

1. **Conversations**: Gets or sets the collection of conversations displayed in the navigation view.
2. **Messages**: Gets or sets the collection of messages displayed in the active conversation.
3. **ShowNavigationView**: Shows or hides the conversation navigation view.
4. **NavigationHeader**: Customizes the header text displayed in the navigation view.
5. **ShowConversationTitle**: Shows or hides the title of the active conversation.
6. **AllowTemporaryChat**: Enables users to start temporary conversations.
7. **ShowExportButton**: Shows or hides the conversation export button.
8. **EnableStopResponding**: Enables users to stop an ongoing AI response.

### Conversation item properties

The AssistConversationItem class represents an individual conversation in the history list. It provides the following properties:

1. **Title**: Specifies the title displayed for the conversation.
2. **DateTime**: Specifies the date and time used to organize conversations in the navigation view.
3. **IsPinned**: Specifies whether the conversation is pinned to the top of the navigation view.
4. **AssistItems**: Contains the messages associated with the conversation.