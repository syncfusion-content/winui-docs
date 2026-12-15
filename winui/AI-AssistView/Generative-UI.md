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

## Enable generative UI

1. Define a `DataTemplate` that contains an `A2UIContainerView` in the XAML, and assign it to `A2UITemplate`. Do not build this template with `XamlReader.Load`, because it cannot find the type at run time.
2. Call `UseGenerativeUI()` on the chat in the constructor. It turns on `EnableGenerativeUI`.
3. Route generated messages to the template with a `DataTemplateSelector`, as the `ReplySelector` class in the sample does. The chat does not pick `A2UITemplate` by itself.
4. To use a Syncfusion control in a generated view, register it with `RegisterA2UIComponent`. The sample registers a text box and a combo box. The combo box needs the Syncfusion.Editors.WinUI NuGet package.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GenerativeUI.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:md="using:Syncfusion.UI.Xaml.Markdown"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid x:Name="root" Background="#F3F3F3" RequestedTheme="Light">
        <Grid.Resources>
            <DataTemplate x:Key="A2UITemplate">
                <syncfusion:A2UIContainerView />
            </DataTemplate>
        </Grid.Resources>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   A2UITemplate="{StaticResource A2UITemplate}"
                                   UiActionInvoking="Chat_UiActionInvoking"
                                   UiActionInvoked="Chat_UiActionInvoked"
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
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;
using System.Text.Json.Nodes;
using System.Threading.Tasks;

namespace GenerativeUI
{
    // The reply is an "Employee leave request" form built from A2UI JSON: text, input fields, a drop-down and a button.
    // The form is submitted with the button and then becomes read-only.
    public sealed partial class MainWindow : Window
    {
        private const string V = "\"version\":\"1.0\"";
        private const string Catalog = "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json";
        private const string Prompt = "Create a data form for Employee Leave Request";
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();
            messages.Add(Ask(Prompt, 1));
            messages.Add(LeaveForm());
            chat.Messages = messages;
            // The A2UITemplate is set in XAML first. UseGenerativeUI() builds its own template only when none is set.
            chat.UseGenerativeUI();
            chat.RegisterA2UIComponent("SyncfusionTextField", Def(TextField, "label", "placeholder"));
            chat.RegisterA2UIComponent("SyncfusionComboBox", Def(ComboBox, "label", "placeholder", "options", "value"));
        }

        private void Chat_UiActionInvoking(object sender, UiActionInvokingEventArgs e)
        {
            e.SubmissionSummary = "Submitted the employee leave request";
            e.SendsToAgent = true;
        }

        private async void Chat_UiActionInvoked(object sender, UiActionInvokedEventArgs e)
        {
            await Task.Delay(600);
            messages.Add(Answer("Thanks, I received your leave request and sent it to your manager."));
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            var prompt = e.InputMessage as TextMessage ?? Ask(((ITextMessage)e.InputMessage).Text);
            if (!messages.Contains(prompt))
                messages.Add(prompt);
            await Task.Delay(800);
            messages.Add(prompt.Text != null && prompt.Text.ToLowerInvariant().Contains("leave")
                ? LeaveForm()
                : Answer("Try: " + Prompt));
        }

        private TextMessage Ask(string text, int minutesAgo = 0) =>
            new TextMessage { Author = user, DateTime = DateTime.Now.AddMinutes(-minutesAgo), Text = text };

        private TextMessage Answer(string text, int minutesAgo = 0) =>
            new TextMessage { Author = bot, DateTime = DateTime.Now.AddMinutes(-minutesAgo), Text = text };

        // ----- the form, as A2UI components -----

        private static string Field(string id, string label) =>
            "{\"id\":\"" + id + "\",\"component\":\"SyncfusionTextField\",\"label\":\"" + label + "\"}";

        private static string Combo(string id, string label, params string[] items) =>
            "{\"id\":\"" + id + "\",\"component\":\"SyncfusionComboBox\",\"label\":\"" + label + "\",\"options\":["
            + string.Join(",", items.Select(i => "{\"value\":\"" + i + "\",\"text\":\"" + i + "\"}")) + "]}";

        private static string Text(string id, string text, string variant = null) =>
            "{\"id\":\"" + id + "\",\"component\":\"Text\"" + (variant == null ? "" : ",\"variant\":\"" + variant + "\"") + ",\"text\":\"" + text + "\"}";

        private AssistUIMessage LeaveForm()
        {
            string components =
                "{\"id\":\"root\",\"component\":\"Column\",\"children\":[\"title\",\"intro\",\"name\",\"type\",\"duration\",\"rule\",\"submit\"]},"
                + Text("title", "Employee leave request", "h3") + ","
                + Text("intro", "Fill in the details below and submit the request to your manager.") + ","
                + Field("name", "Employee name") + ","
                + Field("type", "Leave type") + ","
                + Combo("duration", "Duration", "1 day", "3 days", "5 days", "10 days") + ","
                + "{\"id\":\"rule\",\"component\":\"Divider\"},"
                + "{\"id\":\"submit\",\"component\":\"Button\",\"variant\":\"primary\",\"child\":\"submit_t\",\"action\":{\"event\":{\"name\":\"submit\"}}},"
                + Text("submit_t", "Submit request");

            string surface = "leave-" + Guid.NewGuid().ToString("N").Substring(0, 6);
            var card = new AssistUIMessage { Author = bot, DateTime = DateTime.Now, Text = "Employee leave request form" };
            card.AppendA2UIBatch(
                ("[{" + V + ",\"createSurface\":{\"surfaceId\":\"__S__\",\"catalogId\":\"" + Catalog + "\"}},"
                + "{" + V + ",\"updateComponents\":{\"surfaceId\":\"__S__\",\"components\":[" + components + "]}},"
                + "{" + V + ",\"updateDataModel\":{\"surfaceId\":\"__S__\",\"path\":\"/\",\"value\":{\"name\":\"\",\"type\":\"\",\"start\":\"\",\"reason\":\"\"}}}]")
                .Replace("__S__", surface));
            return card;
        }

        // ----- Syncfusion controls registered as A2UI components -----

        private static GenerativeUIComponentDefinition Def(Func<GenerativeUIRenderContext, FrameworkElement> render, params string[] props)
        {
            var definition = new GenerativeUIComponentDefinition { Render = render };
            foreach (string p in props)
                definition.Props[p] = new GenerativeUIPropSchema { Type = "any" };
            return definition;
        }

        private static string Str(GenerativeUIRenderContext c, string key, string fallback = null) =>
            c.Props.TryGetValue(key, out JsonNode n) && n is JsonValue v && v.TryGetValue(out string s) ? s : fallback;

        private static string Value(JsonNode n) => n is JsonValue v ? (v.TryGetValue(out string s) ? s : v.ToString()) : n?.ToJsonString();

        private static StackPanel WithLabel(GenerativeUIRenderContext c, FrameworkElement control)
        {
            var panel = new StackPanel { Spacing = 4 };
            if (Str(c, "label") is string label)
                panel.Children.Add(new TextBlock { Text = label, FontWeight = Microsoft.UI.Text.FontWeights.SemiBold });
            panel.Children.Add(control);
            return panel;
        }

        private static FrameworkElement TextField(GenerativeUIRenderContext c)
        {
            var box = new TextBox
            {
                PlaceholderText = Str(c, "placeholder", string.Empty),
                MinWidth = 200,
                AllowFocusOnInteraction = true,
            };
            // Claim focus on press and stop the surrounding message list from handling the keys typed into the box.
            box.AddHandler(UIElement.PointerPressedEvent,
                new Microsoft.UI.Xaml.Input.PointerEventHandler((s, e) => box.Focus(FocusState.Pointer)), true);
            box.PreviewKeyDown += (s, e) => e.Handled = false;
            return WithLabel(c, box);
        }

        private sealed class Option
        {
            public Option(string text) { Text = text; }
            public string Text { get; }
        }

        private static FrameworkElement ComboBox(GenerativeUIRenderContext c)
        {
            var options = new List<Option>();
            if (c.Props.TryGetValue("options", out JsonNode n) && n is JsonArray array)
            {
                foreach (JsonNode o in array)
                    options.Add(new Option(o is JsonObject obj ? Value(obj["text"]) ?? Value(obj["value"]) : Value(o)));
            }

            return WithLabel(c, new Syncfusion.UI.Xaml.Editors.SfComboBox
            {
                ItemsSource = options,
                DisplayMemberPath = "Text",
                TextMemberPath = "Text",
                PlaceholderText = Str(c, "placeholder", "Select a value"),
                MinWidth = 200,
                HorizontalAlignment = HorizontalAlignment.Left,
            });
        }
    }
}

{% endhighlight %}

{% endtabs %}

## Add a generated view

Create an `AssistUIMessage` and call `AppendA2UIBatch` with a JSON batch. A batch creates a surface with `createSurface`, and then adds the components with `updateComponents`. Add an `updateDataModel` entry to give the components their data. In the sample, a component is an object with an `id`, a `component` name such as `Column`, `Text`, `Divider` or `Button`, and its properties. The sample also uses the two registered components, `SyncfusionTextField` and `SyncfusionComboBox`.

## Handle actions

A button in a generated view raises an action.

| Event | Use |
|-------|-----|
| `UiActionInvoking` | Set `SubmissionSummary`, the line that the thread records, and `SendsToAgent`. |
| `UiActionInvoked` | Answer after the action ran. |

To raise an action from your own code, call `TryInvokeUiAction`.

![Generative UI in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_generativeui.webp)