\xef\xbb\xbf---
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

## Conversation Manager

The conversation manager allows users to organize and manage their conversations in the AI AssistView control. It provides a navigation panel that displays saved conversations and supports operations such as creating, renaming, pinning, deleting, and branching conversations.

Conversations are organized based on their creation dates, while pinned conversations appear at the top of the navigation panel for quick access. Users can switch between conversations and continue their previous discussions.

### Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample demonstrates conversation management without connecting to an AI service. Replace the scripted reply with a call to your own service to generate responses.

### Show the conversation manager

1. Create a collection of AssistConversationItem objects containing conversation titles, dates, and messages.
2. Assign the collection to the Conversations property of the AI AssistView.
3. Set the Messages property to the messages of the initially displayed conversation.
4. Set ShowNavigationView to True to display the conversation navigation panel.
5. Set ShowConversationTitle to True to display the current conversation title.
6. Enable additional features such as temporary chat, export, and stopping responses using the corresponding properties.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="ConversationManager.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
 
    <Grid
        x:Name="root"
        Background="#F3F3F3"
        RequestedTheme="Light">
 
        <syncfusion:SfAIAssistView
            x:Name="chat"
            Margin="24"
            MaxWidth="1300"
            Background="#F3F3F3"
            ShowNavigationView="True"
            NavigationHeader="Sync AI Assist"
            InputPlaceholderText="Type your message here..."
            ShowConversationTitle="True"
            AllowTemporaryChat="True"
            ShowExportButton="True"
            EnableStopResponding="True"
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
 
namespace ConversationManager
{
    public sealed partial class MainWindow : Window
    {
        private readonly Author user = new Author { Name = "John" };
        private readonly Author bot = new Author { Name = "Bot" };
 
        private readonly ObservableCollection<AssistConversationItem> conversations =
            new ObservableCollection<AssistConversationItem>();
 
        public MainWindow()
        {
            this.InitializeComponent();
 
            // Create sample conversations.
            conversations.Add(Make(
                "Weekly planning template",
                0,
                true,
                "How do I plan my week so the important work gets done first?",
                "Start from your **deadlines**, not your to-do list. " +
                "Block the hardest work for your best hours and " +
                "keep one slot free for surprises."));
 
            conversations.Add(Make(
                "Best practices for API design",
                1,
                true,
                "What are the best practices for API design?",
                "Use RESTful resources, version the API, " +
                "document it with OpenAPI, and return " +
                "consistent error responses."));
 
            conversations.Add(Make(
                "Cloud migration strategy",
                2,
                false,
                "Outline a cloud migration strategy.",
                "Assess the current systems, choose the right " +
                "service model, migrate in phases, and review " +
                "costs after each phase."));
 
            conversations.Add(Make(
                "Database optimization tips",
                3,
                false,
                "How do I optimize a slow database?",
                "Index the columns you filter on, read the " +
                "execution plan, pool connections, and cache " +
                "data that rarely changes."));
 
            conversations.Add(Make(
                "Security considerations",
                5,
                false,
                "What should I check for application security?",
                "Use strong authentication, encrypt data in " +
                "transit and at rest, validate all input on " +
                "the server, and patch regularly."));
 
            conversations.Add(Make(
                "Performance tuning",
                8,
                false,
                "Where do I start with performance tuning?",
                "Profile first to find the real bottleneck. " +
                "Then improve algorithms, add caching, " +
                "and scale out if needed."));
 
            // Configure the AI AssistView.
            chat.CurrentUser = user;
            chat.Conversations = conversations;
 
            // Display the first conversation.
            chat.Messages = conversations[0].AssistItems;
        }
 
        // Create a conversation with sample messages.
        private AssistConversationItem Make(
            string title,
            int daysAgo,
            bool pinned,
            string question,
            string answer)
        {
            var when = DateTime.Now.AddDays(-daysAgo);
 
            return new AssistConversationItem
            {
                Title = title,
                DateTime = when,
                IsPinned = pinned,
 
                AssistItems = new ObservableCollection<object>
                {
                    new TextMessage
                    {
                        Author = user,
                        DateTime = when,
                        Text = question
                    },
 
                    new TextMessage
                    {
                        Author = bot,
                        DateTime = when.AddMinutes(1),
                        Text = answer
                    }
                }
            };
        }
 
        // Handle new user prompts.
        private async void Chat_PromptRequest(object sender,PromptRequestEventArgs e)
        {
            e.Handled = true;
 
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;
 
            if (chat.Messages is not ObservableCollection<object> messages)
             throw new InvalidOperationException("The active conversation does not contain a message collection.");

            messages.Add(new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now,
                Text = message.Text
            });
 
            // Simulate an AI response.
            chat.ShowTypingIndicator = true;
 
            await Task.Delay(400);
 
            chat.ShowTypingIndicator = false;
 
            messages.Add(new TextMessage
            {
                Author = bot,
                DateTime = DateTime.Now,
                Text = "This sample uses scripted answers. " +
                       "Connect your AI service to generate responses."
            });
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app. The navigation panel displays the saved conversations, with Weekly planning template and Best practices for API design pinned at the top. The remaining conversations are grouped by date.

Select a conversation to view its messages. Use the conversation menu to rename, pin, unpin, or delete a conversation.

![Conversation Manager in WinUI AI AssistView control](aiassistview_images/winui-aiassistview-conversation-manager.webp)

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

<syncfusion:SfAIAssistView x:Name="chat"
                           ShowNavigationView="True"
                           ShowConversationTitle="False"
                           ShowExportButton="False" />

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