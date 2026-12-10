---
layout: post
title: Prompt Suggestions in WinUI AI AssistView | Syncfusion®
description: Learn how to show starter prompts below the input box in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Prompt Suggestions in WinUI AI AssistView

Prompt suggestions are starter prompts that appear below the input box when the conversation is empty. They help the user begin without typing. They are different from the [Suggestions](https://help.syncfusion.com/winui/ai-assistview/suggestions) property, which shows follow-up replies after a response.

* The prompts appear only while `Messages` has no items. After the first message, they are hidden and the `Suggestions` row takes over.
* When the user selects a prompt, the control sends it at once. It raises `PromptRequest` with the prompt text, as if the user had typed it.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply in `Chat_PromptRequest` with a call to your own service.

## Show prompt suggestions

Assign a collection of strings to `PromptSuggestions`. If the collection implements `INotifyCollectionChanged`, such as `ObservableCollection<string>`, the prompts update when you add or remove items.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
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

namespace PromptSuggestions
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = chats;
            chat.PromptSuggestions = new ObservableCollection<string>
            {
                "What is WinUI?",
                "Summarize the benefits of XAML",
                "Give me three tips for writing clean code"
            };
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

            // Replace the next lines with a call to your AI service.
            chat.ShowTypingIndicator = true;
            await Task.Delay(1000);
            chat.ShowTypingIndicator = false;

            chats.Add(new TextMessage
            {
                Author = new Author { Name = "Bot" },
                DateTime = DateTime.Now,
                Text = "This is a scripted reply to: " + message.Text
            });
        }
    }
}

{% endhighlight %}

{% endtabs %}