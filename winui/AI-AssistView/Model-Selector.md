---
layout: post
title: Model Selector in WinUI AI AssistView | Syncfusion®
description: Learn how to let the user choose the AI model in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Model Selector in WinUI AI AssistView

The model selector lets the user choose which AI model answers the next prompt. It appears in the composer. Each model has its own context window size, so the selector works together with the [context usage indicator](https://help.syncfusion.com/winui/ai-assistview/context-usage-indicator).

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply with a call to your own service, and send `model.Id` with the request.

## Show the model selector

1. Create a collection of `ModelSelectorItem` objects, and assign it to `Models`.
2. Set `SelectedModel` to the model that is used first.
3. Set `ShowModelSelector` to `True`.
4. Handle `ModelChanged` to keep the context usage indicator in step with the new model.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   ShowModelSelector="True"
                                   ShowContextWindowUsage="True"
                                   ModelChanging="Chat_ModelChanging"
                                   ModelChanged="Chat_ModelChanged"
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

namespace ModelSelector
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();
        private readonly ContextUsage contextUsage = new ContextUsage();
        private bool isBusy;

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = chats;

            var models = new ObservableCollection<ModelSelectorItem>
            {
                new ModelSelectorItem
                {
                    Id = "fast-mini",
                    DisplayName = "Fast Mini",
                    Description = "Quick answers, small context window.",
                    ContextWindowSize = 32000
                },
                new ModelSelectorItem
                {
                    Id = "balanced",
                    DisplayName = "Balanced",
                    Description = "Good quality at moderate speed.",
                    ContextWindowSize = 128000
                },
                new ModelSelectorItem
                {
                    Id = "deep-reasoning",
                    DisplayName = "Deep Reasoning",
                    Description = "Slower, thinks before answering.",
                    ContextWindowSize = 200000,
                    IsReasoningSupported = true
                },
                new ModelSelectorItem
                {
                    Id = "legacy",
                    DisplayName = "Legacy",
                    IsAvailable = false,
                    UnavailableReason = "Retired. Choose another model."
                }
            };

            chat.Models = models;
            chat.SelectedModel = models[1];

            // The context usage indicator follows the selected model.
            contextUsage.ModelName = models[1].DisplayName;
            contextUsage.ContextWindowSize = models[1].ContextWindowSize;
            chat.ContextUsage = contextUsage;
        }

        // Raised before the model changes. Set Cancel to keep the old model.
        private void Chat_ModelChanging(object sender, ModelChangingEventArgs e)
        {
            if (isBusy)
                e.Cancel = true;
        }

        // Raised after the model changed. Update the indicator for the new model.
        private void Chat_ModelChanged(object sender, ModelChangedEventArgs e)
        {
            if (e.NewModel == null)
                return;

            contextUsage.ModelName = e.NewModel.DisplayName;
            contextUsage.ContextWindowSize = e.NewModel.ContextWindowSize;
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

            // Capture the model now. A model change while the request runs must not change this response.
            ModelSelectorItem model = chat.SelectedModel;

            isBusy = true;
            chat.ShowTypingIndicator = true;
            await Task.Delay(1000);
            chat.ShowTypingIndicator = false;
            isBusy = false;

            // Replace the text with the answer of your AI service, called with model.Id.
            chats.Add(new TextMessage
            {
                Author = new Author { Name = "Bot" },
                DateTime = DateTime.Now,
                Text = $"This answer comes from **{model?.DisplayName}**.",
                ModelId = model?.Id
            });

            contextUsage.InputTokens += 300;
            contextUsage.OutputTokens += 120;
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app and select a model in the composer. The model **Legacy** is shown but cannot be selected, and the list gives the reason.

## ModelSelectorItem properties

| Property | Description |
|----------|-------------|
| `Id` | Unique identifier of the model. Send it to your service. |
| `DisplayName` | Name shown in the list. |
| `Description` | Short description under the name. |
| `ContextWindowSize` | Size of the context window, in tokens. |
| `IsReasoningSupported` | Marks a model that can show its reasoning. |
| `IsAvailable` | When `False`, the model is shown but the user cannot select it. |
| `UnavailableReason` | The text that explains why the model is not available. |

## Events

| Event | Description |
|-------|-------------|
| `ModelChanging` | Raised before the model changes. Set `Cancel` to `True` to keep the old model. The arguments have `OldModel` and `NewModel`. |
| `ModelChanged` | Raised after the model changed. `Cause` tells why: `Selection`, `ConversationSwitch` or `ModelListChanged`. |

Set `ModelId` on the `TextMessage` of each response, as the sample does. The control then knows which model produced the response. It also restores the model when the user opens a saved conversation.