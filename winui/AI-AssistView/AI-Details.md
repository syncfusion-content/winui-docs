---
layout: post
title: AI Details in WinUI AI AssistView | SyncfusionÂ®
description: Learn how to show the context usage, choose the AI model and see the details of each response in the SyncfusionÂ® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# AI Details in WinUI AI AssistView

The AI AssistView can show details about the AI model and its work. The context usage indicator shows how much of the context window is used. The model selector lets the user choose the model. The response details show the time and tokens of each response.

The three features work together. The model selector sets the model name and window size for the context usage indicator, and the response details show the model of each response.

## Context Usage Indicator

A model can read only a fixed number of tokens in one request. This limit is the context window. The context usage indicator shows in the composer how full the window is, so the user knows when to start a new conversation.

The indicator changes to a warning color at the warning threshold and to a critical color at the critical threshold. When the user selects it, a popup shows the input, cached input and output tokens, and the model name.

### Show the indicator

1. Create a `ContextUsage` object. Set `ContextWindowSize` to the window size of your model, and `ModelName` to its name.
2. Assign it to the `ContextUsage` property of the chat.
3. Set `ShowContextWindowUsage` to `True`.
4. After each response, add the tokens of the request to the `ContextUsage` object. The indicator updates by itself.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="ContextUsageIndicator.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:md="using:Syncfusion.UI.Xaml.Markdown"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   ShowContextWindowUsage="True"
                                   ContextUsageWarningThreshold="80"
                                   ContextUsageCriticalThreshold="95"
                                   PromptRequest="Chat_PromptRequest">
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Threading.Tasks;

namespace ContextUsageIndicator
{
    // The indicator shows how much of the model's context window the conversation has used.
    // It changes at the warning (80%) and critical (95%) thresholds.
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();
            var usage = new ContextUsage
            {
                ModelName = "gpt-4o",
                ContextWindowSize = 128000,
                InputTokens = 96000,
                CachedInputTokens = 32000,
                OutputTokens = 9500,
                IsEstimated = true,
            };
            messages.Add(Ask("Summarize the planning notes from this quarter.", 4));
            messages.Add(Answer("Here is a summary of the planning notes:\n\n- **Scope** is agreed for the release.\n- **Milestones** are set for each week.\n- **Risks** have owners and due dates.", 3));
            chat.Messages = messages;
            chat.ContextUsage = usage;
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            var prompt = e.InputMessage as TextMessage ?? Ask(((ITextMessage)e.InputMessage).Text);
            if (!messages.Contains(prompt))
                messages.Add(prompt);
            await Task.Delay(400);
            messages.Add(Answer("This sample uses scripted answers. Connect your AI service in the PromptRequest event to get real responses."));
        }

        private TextMessage Ask(string text, int minutesAgo = 0) =>
            new TextMessage { Author = user, DateTime = DateTime.Now.AddMinutes(-minutesAgo), Text = text };

        private TextMessage Answer(string text, int minutesAgo = 0) =>
            new TextMessage { Author = bot, DateTime = DateTime.Now.AddMinutes(-minutesAgo), Text = text };
    }
}

{% endhighlight %}

{% endtabs %}

### ContextUsage properties

| Property | Description |
|----------|-------------|
| `ContextWindowSize` | Size of the window in tokens. The indicator is hidden while this value is 0. |
| `InputTokens` | Input tokens used. Cached tokens are part of this number. |
| `CachedInputTokens` | Input tokens that came from the cache. |
| `OutputTokens` | Output tokens produced. |
| `ModelName` | The model name shown in the popup. |
| `IsEstimated` | Marks the counts as estimates. The popup then says "Estimated". |

Call `Reset()` to set every count back to 0 for a new conversation. The model name and the window size are kept.

### Thresholds

| Property | Description |
|----------|-------------|
| `ContextUsageWarningThreshold` | Percentage of the window at which the indicator shows the warning level. |
| `ContextUsageCriticalThreshold` | Percentage of the window at which the indicator shows the critical level. |

![Context Usage Indicator in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_context_usage_indicator.png)

## Model Selector

The model selector lets the user choose which AI model answers the next prompt. It appears in the composer. Each model has its own context window size, so the selector works together with the [context usage indicator](#context-usage-indicator).

### Show the model selector

1. Create a collection of `ModelSelectorItem` objects, and assign it to `Models`.
2. Set `SelectedModel` to the model that is used first.
3. Set `ShowModelSelector` to `True`.
4. Handle `ModelChanged`, if needed, to react when the user chooses another model. For example, update the context usage indicator for the new model.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="ModelSelector.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:md="using:Syncfusion.UI.Xaml.Markdown"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat" ShowModelSelector="True" PromptRequest="Chat_PromptRequest"> 
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Linq;
using System.Threading.Tasks;

namespace ModelSelector
{
    // The model picker sits in the input area. Open it to show the list, including a reasoning model and one that is not available.
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();
            var models = new ObservableCollection<ModelSelectorItem>
            {
                new ModelSelectorItem { Id = "gpt-5-sol", DisplayName = "GPT-5 Sol", Description = "Best for complex reasoning", IsReasoningSupported = true, ContextWindowSize = 1000 },
                new ModelSelectorItem { Id = "gpt-5-terra", DisplayName = "GPT-5 Terra", Description = "Balanced speed and quality", IsReasoningSupported = true, ContextWindowSize = 1000 },
                new ModelSelectorItem { Id = "gpt-5-luna", DisplayName = "GPT-5 Luna", Description = "Fast answers for everyday questions", ContextWindowSize = 5000 },
                new ModelSelectorItem { Id = "gpt-5-nova", DisplayName = "GPT-5 Nova", IsAvailable = false, UnavailableReason = "Upgrade required" },
            };
            messages.Add(Ask("Explain what a context window is.", 2));
            messages.Add(Answer("A **context window** is the amount of text a model can read at one time, including your prompt, earlier messages and its own answer. When a conversation grows past the limit, the oldest text is dropped.", 1));
            chat.Messages = messages;
            chat.Models = models;
            chat.SelectedModel = models.First();
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            var prompt = e.InputMessage as TextMessage ?? Ask(((ITextMessage)e.InputMessage).Text);
            if (!messages.Contains(prompt))
                messages.Add(prompt);
            await Task.Delay(400);
            messages.Add(Answer("This sample uses scripted answers. Connect your AI service in the PromptRequest event to get real responses."));
        }

        private TextMessage Ask(string text, int minutesAgo = 0) =>
            new TextMessage { Author = user, DateTime = DateTime.Now.AddMinutes(-minutesAgo), Text = text };

        private TextMessage Answer(string text, int minutesAgo = 0) =>
            new TextMessage { Author = bot, DateTime = DateTime.Now.AddMinutes(-minutesAgo), Text = text };
    }
}

{% endhighlight %}

{% endtabs %}

![Model selector in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_model_selector.webp)

### ModelSelectorItem properties

| Property | Description |
|----------|-------------|
| `Id` | Unique identifier of the model. Send it to your service. |
| `DisplayName` | Name shown in the list. |
| `Description` | Short description under the name. |
| `ContextWindowSize` | Size of the context window, in tokens. |
| `IsReasoningSupported` | Marks a model that can show its reasoning. |
| `IsAvailable` | When `False`, the model is shown but the user cannot select it. |
| `UnavailableReason` | The text that explains why the model is not available. |

### Events

| Event | Description |
|-------|-------------|
| `ModelChanging` | Raised before the model changes. Set `Cancel` to `True` to keep the old model. The arguments have `OldModel` and `NewModel`. |
| `ModelChanged` | Raised after the model changed. `Cause` tells why: `Selection`, `ConversationSwitch` or `ModelListChanged`. |

Set `ModelId` on the `TextMessage` of each response. The control then knows which model produced the response. It also restores the model when the user opens a saved conversation.

## Response Details

Response details show how an assistant response was produced: how long it took, how many tokens it used and which model answered. The AI AssistView shows a chip under the response. When the user selects the chip, a popup lists the measurements.

### Show response details

1. Set `IsResponseDetailsEnabled` to `True`.
2. Create a `ResponseMetrics` object for each response.
3. Assign it to the `Metrics` property of the response `TextMessage`.

The chip appears only on a response whose `Metrics` has a `Duration`. A response without `Metrics`, for example a failed call, shows no chip.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="ResponseDetails.MainWindow"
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

### Choose the groups to show

`ResponseDetailsSections` is a flags enumeration. Combine values to choose the groups in the popup, for example `ResponseDetailsSections="Timing, TokenUsage"`.

| Value | Content |
|-------|---------|
| `None` | Only the header. |
| `Timing` | The duration, first token time and speed. |
| `TokenUsage` | The input, cached input and output tokens. |
| `Footer` | The model and the response time. |
| `All` | Every group. This is the default. |

### ResponseMetrics properties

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

### Event

The `ResponseDetailsOpened` event is raised when the user opens the popup. `e.Metrics` returns the metrics of that response.

![Response Details in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_response_details.png)