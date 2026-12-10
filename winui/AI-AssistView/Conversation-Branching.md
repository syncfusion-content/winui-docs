---
layout: post
title: Conversation Branching in WinUI AI AssistView | Syncfusion®
description: Learn how to start a new conversation from an earlier response with Branch in new chat in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Conversation Branching in WinUI AI AssistView

A branch starts a new conversation from an earlier response. Use it to try a different follow-up question without changing the original conversation.

The user opens the **Message actions** menu (three dots) in the toolbar of an assistant response and selects **Branch in new chat**. The control then:

* creates a conversation that holds the messages up to and including that response, and opens it;
* adds the new conversation to the history list;
* shows **Continued from {name}** under the response that was branched. Selecting the name opens the original conversation.

The original conversation does not change.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). Branching works with the navigation view, so read [History](https://help.syncfusion.com/winui/ai-assistview/history) first. The following sample runs without an AI service. Replace the scripted reply in `Chat_PromptRequest` with a call to your own service.

## Enable branching

Set `ShowNavigationView` to `True`. No other setting is needed. The sample adds one saved conversation, so that a response is available to branch from.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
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

## Rules

* A response has one branch. Branching the same response again opens the branch that already exists.
* Branching is not available while the assistant is typing.
* The **Message actions** button is part of the default response toolbar, and it shows only when `ShowNavigationView` is `True`. If you replace `ResponseToolbarItems`, as described in [Response Toolbar](https://help.syncfusion.com/winui/ai-assistview/response-toolbar), keep the item of type `MessageActions`.

## Event

`ConversationCreated` is raised after a branch is created. `e.Conversation` is the new conversation. `e.Cause` is `User` when the user selected **Branch in new chat**. Use it to save the new conversation in your own storage.