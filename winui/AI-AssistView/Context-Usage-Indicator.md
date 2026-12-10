---
layout: post
title: Context Usage Indicator in WinUI AI AssistView | Syncfusion®
description: Learn how to show how much of the model's context window is used with the context usage indicator in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Context Usage Indicator in WinUI AI AssistView

A model can read only a fixed number of tokens in one request. This limit is the context window. The context usage indicator shows in the composer how full the window is, so the user knows when to start a new conversation.

The indicator changes to a warning color at the warning threshold and to a critical color at the critical threshold. When the user selects it, a popup shows the input, cached input and output tokens, and the model name.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply with a call to your own service, and add the token counts that the service reports.

## Show the indicator

1. Create a `ContextUsage` object. Set `ContextWindowSize` to the window size of your model, and `ModelName` to its name.
2. Assign it to the `ContextUsage` property of the chat.
3. Set `ShowContextWindowUsage` to `True`.
4. After each response, add the tokens of the request to the `ContextUsage` object. The indicator updates by itself.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   ShowContextWindowUsage="True"
                                   ContextUsageWarningThreshold="80"
                                   ContextUsageCriticalThreshold="95"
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

namespace ContextUsageIndicator
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();

        // The numbers that the context usage indicator shows.
        private readonly ContextUsage contextUsage = new ContextUsage
        {
            ModelName = "Balanced",
            ContextWindowSize = 2000
        };

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = chats;
            chat.ContextUsage = contextUsage;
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

            string reply = "The context window is the number of tokens that a model can read in one request. " +
                           "It holds your prompt, the earlier messages and the answer.";
            chats.Add(new TextMessage { Author = new Author { Name = "Bot" }, DateTime = DateTime.Now, Text = reply });

            // Add the tokens that your service reports for this request. The indicator updates by itself.
            contextUsage.InputTokens += 300;
            contextUsage.CachedInputTokens += 90;
            contextUsage.OutputTokens += 120;
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app and send a few prompts. The indicator fills with each response.

## ContextUsage properties

| Property | Description |
|----------|-------------|
| `ContextWindowSize` | Size of the window in tokens. The indicator is hidden while this value is 0. |
| `InputTokens` | Input tokens used. Cached tokens are part of this number. |
| `CachedInputTokens` | Input tokens that came from the cache. |
| `OutputTokens` | Output tokens produced. |
| `ModelName` | The model name shown in the popup. |
| `IsEstimated` | Marks the counts as estimates. The popup then says "Estimated". |

Call `Reset()` to set every count back to 0 for a new conversation. The model name and the window size are kept.

## Thresholds

| Property | Description |
|----------|-------------|
| `ContextUsageWarningThreshold` | Percentage of the window at which the indicator shows the warning level. |
| `ContextUsageCriticalThreshold` | Percentage of the window at which the indicator shows the critical level. |