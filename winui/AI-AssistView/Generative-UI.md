---
layout: post
title: Generative UI in WinUI AI AssistView | Syncfusion®
description: Learn how to let the assistant answer with forms and views built from built-in components in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Generative UI in WinUI AI AssistView

Generative UI lets the assistant answer with an interactive view, such as a dashboard or a form, instead of plain text. The AI service describes the view as JSON, and the control builds it from built-in components. The format follows the A2UI specification.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. It answers the suggestion with a ready-made view. To use your own service, replace the scripted answer in `Chat_PromptRequest` with a call that returns A2UI JSON.

## Enable generative UI

1. Set `EnableGenerativeUI` to `True`.
2. Define a `DataTemplate` that contains an `A2UIContainerView`, and assign it to `A2UITemplate`.
3. Call `UseGenerativeUI()` on the chat in the constructor.
4. Route generated messages to the template with a `DataTemplateSelector`, as the `A2UiTemplateSelector` class in the sample does. The chat does not pick `A2UITemplate` by itself.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <Grid.Resources>
            <DataTemplate x:Key="A2UiMessageTemplate">
                <syncfusion:A2UIContainerView />
            </DataTemplate>
        </Grid.Resources>

        <syncfusion:SfAIAssistView x:Name="chat"
                                   EnableGenerativeUI="True"
                                   A2UITemplate="{StaticResource A2UiMessageTemplate}"
                                   PromptRequest="Chat_PromptRequest"
                                   UiActionInvoking="Chat_UiActionInvoking"
                                   UiActionInvoked="Chat_UiActionInvoked" />
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Threading.Tasks;

namespace GenerativeUI
{
    public sealed partial class MainWindow : Window
    {
        private const string Version = "\"version\":\"1.0\"";
        private const string Catalog = "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json";
        private static int surfaceCounter;

        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        private readonly Author assistant = new Author { Name = "Assistant" };

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = messages;
            chat.PromptSuggestions = new List<string> { "Create a sprint dashboard" };

            // Registers the generative UI components of the chat.
            chat.UseGenerativeUI();

            // The chat does not pick A2UITemplate by itself, so route generated messages to it.
            chat.Loaded += (s, e) =>
            {
                if (chat.ViewTemplateSelector is not A2UiTemplateSelector)
                    chat.ViewTemplateSelector = new A2UiTemplateSelector(chat, chat.ViewTemplateSelector);
            };
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage input || string.IsNullOrWhiteSpace(input.Text))
                return;

            messages.Add(new TextMessage { Text = input.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

            // Replace the next lines with a call to an AI service that returns A2UI JSON.
            chat.ShowTypingIndicator = true;
            await Task.Delay(1000);
            chat.ShowTypingIndicator = false;

            if (!input.Text.Contains("dashboard", StringComparison.OrdinalIgnoreCase))
            {
                messages.Add(new TextMessage { Author = assistant, Text = "Try the suggestion: Create a sprint dashboard.", DateTime = DateTime.Now });
                return;
            }

            string surface = "surface-" + (++surfaceCounter);
            string components =
                "{\"id\":\"root\",\"component\":\"Column\",\"children\":[\"title\",\"velocity\",\"risks\",\"rule\",\"refresh\"]}," +
                "{\"id\":\"title\",\"component\":\"Text\",\"variant\":\"h3\",\"text\":\"Sprint 24.3 dashboard\"}," +
                Stat("velocity", "Sprint velocity", "34 points") + "," +
                Stat("risks", "Open risks", "2") + "," +
                "{\"id\":\"rule\",\"component\":\"Divider\"}," +
                "{\"id\":\"refresh\",\"component\":\"Button\",\"variant\":\"primary\",\"child\":\"refresh_t\",\"action\":{\"event\":{\"name\":\"refresh\"}}}," +
                "{\"id\":\"refresh_t\",\"component\":\"Text\",\"text\":\"Refresh dashboard\"}";

            // A batch creates a surface, and then adds the components to it.
            var block = new AssistUIMessage { Author = assistant, Text = "Here is the requested view.", DateTime = DateTime.Now };
            block.AppendA2UIBatch(
                ("[{" + Version + ",\"createSurface\":{\"surfaceId\":\"__S__\",\"catalogId\":\"" + Catalog + "\"}}," +
                 "{" + Version + ",\"updateComponents\":{\"surfaceId\":\"__S__\",\"components\":[" + components + "]}}]")
                .Replace("__S__", surface));
            messages.Add(block);
        }

        // A button of a generated view was pressed. Set what the thread records.
        private void Chat_UiActionInvoking(object sender, UiActionInvokingEventArgs e)
        {
            e.SubmissionSummary = "Refreshed the dashboard";
            e.SendsToAgent = true;
        }

        // The action ran. Answer in the conversation.
        private async void Chat_UiActionInvoked(object sender, UiActionInvokedEventArgs e)
        {
            await Task.Delay(600);
            messages.Add(new TextMessage { Author = assistant, Text = "Thanks, the dashboard is up to date.", DateTime = DateTime.Now });
        }

        private static string Stat(string id, string label, string value) =>
            "{\"id\":\"" + id + "\",\"component\":\"Row\",\"justify\":\"spaceBetween\",\"children\":[\"" + id + "_l\",\"" + id + "_v\"]}," +
            "{\"id\":\"" + id + "_l\",\"component\":\"Text\",\"text\":\"" + label + "\"}," +
            "{\"id\":\"" + id + "_v\",\"component\":\"Text\",\"text\":\"**" + value + "**\"}";
    }

    // Shows IA2UIMessage items with A2UITemplate. Other messages use the selector that the chat already had.
    internal sealed class A2UiTemplateSelector : DataTemplateSelector
    {
        private readonly SfAIAssistView chat;
        private readonly DataTemplateSelector inner;

        public A2UiTemplateSelector(SfAIAssistView chat, DataTemplateSelector inner)
        {
            this.chat = chat;
            this.inner = inner;
        }

        protected override DataTemplate SelectTemplateCore(object item, DependencyObject container)
        {
            if (item is IA2UIMessage && chat.EnableGenerativeUI && chat.A2UITemplate != null)
                return chat.A2UITemplate;

            return inner?.SelectTemplate(item, container);
        }

        protected override DataTemplate SelectTemplateCore(object item)
        {
            if (item is IA2UIMessage && chat.EnableGenerativeUI && chat.A2UITemplate != null)
                return chat.A2UITemplate;

            return inner?.SelectTemplate(item);
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app and select the suggestion. The assistant answers with a dashboard. Press **Refresh dashboard** to raise an action.

## Add a generated view

Create an `AssistUIMessage` and call `AppendA2UIBatch` with a JSON batch. A batch creates a surface with `createSurface`, and then adds the components with `updateComponents`. Add an `updateDataModel` entry to give the components their data. In the sample, a component is an object with an `id`, a `component` name such as `Column`, `Row`, `Text`, `Divider` or `Button`, and its properties.

## Handle actions

A button in a generated view raises an action.

| Event | Use |
|-------|-----|
| `UiActionInvoking` | Set `SubmissionSummary`, the line that the thread records, and `SendsToAgent`. |
| `UiActionInvoked` | Answer after the action ran. |

To raise an action from your own code, call `TryInvokeUiAction`.