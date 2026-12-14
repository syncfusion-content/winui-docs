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

### Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply with a call to your own service, and add the token counts that the service reports.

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
        </Grid.Resources>

        <syncfusion:SfAIAssistView x:Name="chat"
                                   Margin="24"
                                   MaxWidth="1100"
                                   Background="#F3F3F3"
                                   CurrentUser="{StaticResource User}"
                                   BannerTemplate="{StaticResource BannerTemplate}"
                                   ViewTemplateSelector="{StaticResource ReplySelector}"
                                   ShowContextWindowUsage="True"
                                   ContextUsageWarningThreshold="80"
                                   ContextUsageCriticalThreshold="95"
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
using System.Collections.ObjectModel;
using System.Threading.Tasks;

namespace ContextUsageIndicator
{
    // The indicator shows how much of the model's context window the conversation has used.
    // It changes at the warning (80%) and critical (95%) thresholds.
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        private Author user;
        private Author bot;

        public MainWindow()
        {
            this.InitializeComponent();

            user = (Author)root.Resources["User"];
            bot = (Author)root.Resources["Bot"];
            ((ReplySelector)root.Resources["ReplySelector"]).Chat = chat;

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

    // Shows the replies of the assistant as plain Markdown text, without the grey box.
    public sealed class ReplySelector : DataTemplateSelector
    {
        public DataTemplate ReplyTemplate { get; set; }
        public SfAIAssistView Chat { get; set; }

        protected override DataTemplate SelectTemplateCore(object item, DependencyObject container)
        {
            if (item is TextMessage message && message.Author != Chat.CurrentUser)
                return ReplyTemplate;
            return null;
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app. The indicator in the input box shows 105.5k of 128k tokens, which is above the warning threshold of 80%. It changes to the critical level at 95%. Select it to see the token counts.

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

### Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply with a call to your own service, and send `model.Id` with the request.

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
        </Grid.Resources>

        <syncfusion:SfAIAssistView x:Name="chat"
                                   Margin="24"
                                   MaxWidth="1100"
                                   Background="#F3F3F3"
                                   CurrentUser="{StaticResource User}"
                                   BannerTemplate="{StaticResource BannerTemplate}"
                                   ViewTemplateSelector="{StaticResource ReplySelector}"
                                   ShowModelSelector="True"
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
using System.Collections.ObjectModel;
using System.Linq;
using System.Threading.Tasks;

namespace ModelSelector
{
    // The model picker sits in the input area. Open it to show the list,
    // including a reasoning model and one that is not available.
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        private Author user;
        private Author bot;

        public MainWindow()
        {
            this.InitializeComponent();

            user = (Author)root.Resources["User"];
            bot = (Author)root.Resources["Bot"];
            ((ReplySelector)root.Resources["ReplySelector"]).Chat = chat;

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

    // Shows the replies of the assistant as plain Markdown text, without the grey box.
    public sealed class ReplySelector : DataTemplateSelector
    {
        public DataTemplate ReplyTemplate { get; set; }
        public SfAIAssistView Chat { get; set; }

        protected override DataTemplate SelectTemplateCore(object item, DependencyObject container)
        {
            if (item is TextMessage message && message.Author != Chat.CurrentUser)
                return ReplyTemplate;
            return null;
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app and select the model button in the input box. The list shows the four models. **GPT-5 Sol** and **GPT-5 Terra** are marked as reasoning models. **GPT-5 Nova** is shown but cannot be selected, and the list gives the reason.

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

### Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply with a call to your own service, and fill `ResponseMetrics` with the values that the service reports.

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