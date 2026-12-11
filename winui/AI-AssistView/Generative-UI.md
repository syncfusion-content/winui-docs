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

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. It shows an employee leave request form that is built from A2UI JSON. To use your own service, replace the scripted answer in `Chat_PromptRequest` with a call that returns A2UI JSON.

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
            <!-- The sparkle icon of the AI author, the banner and the typing indicator. -->
            <x:String x:Key="SparkleData">M12.7393 0.396994C12.6915 0.170186 12.4942 0.00592917 12.2625 0.000156701C12.0307 -0.00561577 11.8255 0.14861 11.7665 0.372759L11.6317 0.88471C11.4712 1.49477 10.9948 1.97121 10.3847 2.13174L9.87276 2.26646C9.66167 2.32201 9.51101 2.50807 9.50058 2.72609C9.49014 2.94412 9.62234 3.14371 9.82715 3.21917L10.5469 3.48434C11.0663 3.67572 11.4646 4.10158 11.6208 4.63266L11.7703 5.14108C11.8343 5.35877 12.0369 5.50605 12.2637 5.49981C12.4906 5.49358 12.6847 5.3354 12.7367 5.11453L12.8292 4.72158C12.9661 4.1398 13.3904 3.66811 13.9545 3.47067L14.6652 3.22193C14.8737 3.14895 15.0096 2.94777 14.9995 2.72708C14.9894 2.50639 14.8356 2.31851 14.6213 2.26493L14.1122 2.13768C13.4624 1.97521 12.9622 1.45598 12.8242 0.800453L12.7393 0.396994ZM11.3796 2.78214C11.7234 2.57072 12.0165 2.28608 12.2378 1.94927C12.458 2.28452 12.7496 2.56851 13.0919 2.77995C12.7482 2.99134 12.4564 3.27526 12.2359 3.60987C12.015 3.2757 11.7229 2.99268 11.3796 2.78214ZM4.85357 10.4744C4.91635 10.6878 5.11235 10.8336 5.33379 10.8333L5.34711 10.8331C5.57393 10.8269 5.76811 10.6687 5.82009 10.4478L5.98446 9.74927C6.25825 8.5857 7.10693 7.64233 8.23516 7.24744L9.49856 6.80524C9.7035 6.73351 9.83872 6.53772 9.83322 6.32066C9.82772 6.1036 9.68277 5.9149 9.47446 5.85363L8.57059 5.58779C7.50843 5.2754 6.65671 4.47887 6.27396 3.43999L5.80255 2.16046C5.72974 1.96284 5.54135 1.83282 5.33236 1.83331C5.10615 1.83366 4.90757 1.98624 4.84972 2.20607L4.61022 3.11621C4.28914 4.33632 3.33626 5.2892 2.11615 5.61027L1.20601 5.84978C0.994926 5.90532 0.844266 6.09138 0.833828 6.3094C0.82339 6.52743 0.955587 6.72703 1.1604 6.80249L2.43993 7.2739C3.47881 7.65665 4.27534 8.50837 4.58773 9.57053L4.85357 10.4744ZM7.68415 6.38731C6.62743 6.82043 5.78274 7.636 5.309 8.65736C4.83249 7.63465 3.985 6.82144 2.92852 6.39092C3.98451 5.95938 4.83592 5.14232 5.31175 4.11073C5.78498 5.13721 6.63136 5.95377 7.68415 6.38731ZM11.9893 7.39699C11.9415 7.17019 11.7442 7.00593 11.5125 7.00016C11.2807 6.99438 11.0755 7.14861 11.0165 7.37276L10.8368 8.05536C10.6075 8.92687 9.92687 9.6075 9.05536 9.83684L8.37276 10.0165C8.16167 10.072 8.01101 10.2581 8.00058 10.4761C7.99014 10.6941 8.12233 10.8937 8.32715 10.9692L9.2868 11.3227C10.0289 11.5961 10.5978 12.2045 10.8209 12.9632L11.0203 13.6411C11.0843 13.8588 11.2869 14.006 11.5137 13.9998C11.7406 13.9936 11.9347 13.8354 11.9867 13.6145L12.11 13.0906C12.3056 12.2595 12.9118 11.5856 13.7176 11.3036L14.6652 10.9719C14.8737 10.8989 15.0096 10.6978 14.9995 10.4771C14.9894 10.2564 14.8356 10.0685 14.6213 10.0149L13.9426 9.84526C13.0141 9.61316 12.2997 8.87141 12.1025 7.93494L11.9893 7.39699ZM9.99771 10.543C10.6264 10.2254 11.1444 9.72499 11.4838 9.10985C11.8215 9.72215 12.3367 10.2219 12.9632 10.5402C12.3344 10.8584 11.8194 11.3576 11.4815 11.9678C11.1422 11.3576 10.6262 10.8597 9.99771 10.543Z</x:String>

            <DataTemplate x:Key="AiIcon">
                <Path HorizontalAlignment="Center"
                      VerticalAlignment="Center"
                      Margin="4"
                      Data="{StaticResource SparkleData}"
                      Fill="{ThemeResource TextBoxForegroundHeaderThemeBrush}" />
            </DataTemplate>

            <DataTemplate x:Key="BannerTemplate">
                <StackPanel Orientation="Vertical" VerticalAlignment="Bottom" Margin="0,10,0,0">
                    <Viewbox Height="32" Width="32">
                        <Path Margin="4"
                              Data="{StaticResource SparkleData}"
                              Fill="{ThemeResource AccentFillColorDefaultBrush}" />
                    </Viewbox>
                    <TextBlock Text="AI Assist" FontSize="20" FontWeight="Bold" HorizontalAlignment="Center" />
                    <TextBlock Text="Your best AI Companion" FontSize="16" HorizontalAlignment="Center" />
                </StackPanel>
            </DataTemplate>

            <!-- Shows the replies of the assistant as plain Markdown text, without the grey box. -->
            <DataTemplate x:Key="ReplyTemplate">
                <Border Background="Transparent">
                    <md:SfMarkdownViewer Source="{Binding Text}" Background="Transparent" Padding="10,6,10,6" />
                </Border>
            </DataTemplate>
            <local:ReplySelector x:Key="ReplySelector" ReplyTemplate="{StaticResource ReplyTemplate}" />

            <syncfusion:Author x:Key="User" Name="John" />
            <syncfusion:Author x:Key="Bot" Name="Bot" ContentTemplate="{StaticResource AiIcon}" />

            <!-- Declare the template here, in compiled XAML. Building it with XamlReader.Load at run time cannot find the type. -->
            <DataTemplate x:Key="A2UITemplate">
                <syncfusion:A2UIContainerView />
            </DataTemplate>
        </Grid.Resources>

        <syncfusion:SfAIAssistView x:Name="chat"
                                   Margin="24"
                                   MaxWidth="1100"
                                   Background="#F3F3F3"
                                   CurrentUser="{StaticResource User}"
                                   BannerTemplate="{StaticResource BannerTemplate}"
                                   ViewTemplateSelector="{StaticResource ReplySelector}"
                                   InputPlaceholderText="Ask anything..."
                                   A2UITemplate="{StaticResource A2UITemplate}"
                                   UiActionInvoking="Chat_UiActionInvoking"
                                   UiActionInvoked="Chat_UiActionInvoked"
                                   PromptRequest="Chat_PromptRequest">
            <syncfusion:SfAIAssistView.TypingIndicator>
                <syncfusion:TypingIndicator Text="Generating">
                    <syncfusion:TypingIndicator.Author>
                        <syncfusion:Author Name="AI" ContentTemplate="{StaticResource AiIcon}" />
                    </syncfusion:TypingIndicator.Author>
                </syncfusion:TypingIndicator>
            </syncfusion:SfAIAssistView.TypingIndicator>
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
        private Author user;
        private Author bot;

        public MainWindow()
        {
            this.InitializeComponent();

            user = (Author)root.Resources["User"];
            bot = (Author)root.Resources["Bot"];
            ((ReplySelector)root.Resources["ReplySelector"]).Chat = chat;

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

    // Shows the replies of the assistant as plain Markdown text, without the grey box.
    // Generative UI cards are routed to the A2UITemplate of the chat.
    public sealed class ReplySelector : DataTemplateSelector
    {
        public DataTemplate ReplyTemplate { get; set; }
        public SfAIAssistView Chat { get; set; }

        protected override DataTemplate SelectTemplateCore(object item, DependencyObject container)
        {
            // The chat does not pick A2UITemplate by itself, so cards are routed to it here.
            if (item is IA2UIMessage)
                return Chat.EnableGenerativeUI ? Chat.A2UITemplate : null;
            if (item is TextMessage message && message.Author != Chat.CurrentUser)
                return ReplyTemplate;
            return null;
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app. The assistant answers with an **Employee leave request** form. Fill in the fields and select **Submit request** to raise an action. Send another prompt that contains the word `leave` to get a new form.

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