---
layout: post
title: Response Details in WinUI AI AssistView | Syncfusion®
description: Learn how to show the timing, token use and model of each AI response in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Response Details in WinUI AI AssistView

Response details show how an assistant response was produced: how long it took, how many tokens it used and which model answered. The AI AssistView shows a chip under the response. When the user selects the chip, a popup lists the measurements.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply with a call to your own service, and fill `ResponseMetrics` with the values that the service reports.

## Show response details

1. Set `IsResponseDetailsEnabled` to `True`.
2. Create a `ResponseMetrics` object for each response.
3. Assign it to the `Metrics` property of the response `TextMessage`.

The chip appears only on a response whose `Metrics` has a `Duration`. A response without `Metrics`, for example a failed call, shows no chip.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   IsResponseDetailsEnabled="True"
                                   ResponseDetailsSections="All"
                                   ResponseDetailsOpened="Chat_ResponseDetailsOpened"
                                   PromptRequest="Chat_PromptRequest" />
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

namespace ResponseDetails
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = chats;
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

            chat.ShowTypingIndicator = true;
            var clock = Stopwatch.StartNew();

            // Replace the next line with a call to your AI service.
            await Task.Delay(1800);
            clock.Stop();
            chat.ShowTypingIndicator = false;

            // Fill ResponseMetrics with the values that your service reports.
            // A value that you leave null is shown as a dash in the popup.
            var metrics = new ResponseMetrics
            {
                Duration = clock.Elapsed,
                TimeToFirstToken = TimeSpan.FromMilliseconds(540),
                InputTokens = 320,
                CachedInputTokens = 96,
                OutputTokens = 112,
                ReasoningTokens = 56,
                ModelId = "Balanced",
                CompletedAt = DateTimeOffset.Now
            };

            // The details chip appears on a response that has Metrics with a Duration.
            chats.Add(new TextMessage
            {
                Author = new Author { Name = "Bot" },
                DateTime = DateTime.Now,
                Text = "Select the details chip under this response to see its timing and token use.",
                ModelId = "balanced",
                Metrics = metrics
            });
        }

        // Raised when the user opens the details popup.
        private void Chat_ResponseDetailsOpened(object sender, ResponseDetailsOpenedEventArgs e)
        {
            Debug.WriteLine($"Details opened. Output tokens: {e.Metrics.OutputTokens}");
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app and send a prompt. Select the chip under the response to open the popup.

## Choose the groups to show

`ResponseDetailsSections` is a flags enumeration. Combine values to choose the groups in the popup, for example `ResponseDetailsSections="Timing, TokenUsage"`.

| Value | Content |
|-------|---------|
| `None` | Only the header. |
| `Timing` | The duration, first token time and speed. |
| `TokenUsage` | The input, cached input and output tokens. |
| `Footer` | The model and the response time. |
| `All` | Every group. This is the default. |

## ResponseMetrics properties

Every value is optional. A value that is `null` is shown as a dash, and a reported 0 is shown as 0.

| Property | Description |
|----------|-------------|
| `Duration` | Total time of the response. The chip needs this value. |
| `TimeToFirstToken` | Time until the first token arrived. |
| `OutputTokensPerSecond` | Generation speed. Leave it out and the control derives it. |
| `InputTokens` | Tokens sent to the model. Cached tokens are part of this number. |
| `CachedInputTokens` | Input tokens that came from the cache. |
| `OutputTokens` | Tokens that the model produced. |
| `ReasoningTokens` | Tokens that the model used to think. The row is hidden when this is `null`. |
| `IsUsageEstimated` | Marks the token counts as estimates. |
| `ModelId` | The model name shown in the footer. |
| `CompletedAt` | The time the response finished. |

## Event

The `ResponseDetailsOpened` event is raised when the user opens the popup. `e.Metrics` returns the metrics of that response.