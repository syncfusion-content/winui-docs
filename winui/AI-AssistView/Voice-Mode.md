---
layout: post
title: Voice Mode in WinUI AI AssistView | Syncfusion®
description: Learn how to use dictation, read aloud and hands-free voice mode in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Voice Mode in WinUI AI AssistView

The AI AssistView supports speech in three ways:

* **Dictation:** the user selects the microphone button in the input box and speaks. The control writes the words in the input box.
* **Read aloud:** the user selects the speaker button in the toolbar of a response, and the control reads the response.
* **Voice mode:** a hands-free conversation. The control listens, sends the request when the user pauses, waits for the answer and reads it aloud. Then it listens again.

By default the control uses the speech engines of Windows. You can replace them with your own engines.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). Then check the following:

* The computer needs a microphone and speakers.
* Turn on **Online speech recognition** in the Windows privacy settings. Windows uses this service for dictation.
* A packaged app needs the `microphone` capability in `Package.appxmanifest`.

If one of these is missing, the control raises the `SpeechError` event with the category `PermissionDenied`.

## Add speech to the chat

The following sample runs without an AI service. It turns on dictation and read aloud. The microphone button shows in the input box, and each response gets a speaker button. Replace the scripted answer in `Chat_PromptRequest` with a call to your own service.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="VoiceMode.MainWindow"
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
                                   IsSpeechInputEnabled="True"
                                   IsSpeechOutputEnabled="True"
                                   InputPlaceholderText="Type, or select the microphone and speak"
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

namespace VoiceMode
{
    // The microphone button (speech input) shows in the composer, and each response gets a read-aloud action
    // (speech output). Allow microphone access when Windows asks.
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
            chat.SpeechSynthesizer = new WindowsMediaSpeechSynthesizerAdapter();

            messages.Add(Ask("Give me three tips for a good presentation.", 2));
            messages.Add(Answer("Three tips:\n\n1. **Start with the point.** Say what you want the audience to take away.\n2. **Use fewer slides.** One idea per slide.\n3. **Practice out loud.** It shows you where you stumble.", 1));
            chat.Messages = messages;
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

Run the app. Select the microphone button and speak, or select the speaker button under a response. Allow the microphone access when Windows asks.

## Dictation

Set `IsSpeechInputEnabled` to `True` to show the microphone button in the input box. It is off by default because the microphone is private. Select the button, speak, and select the check mark to insert the words in the input box. Select the X to cancel.

| Property | Description |
|----------|-------------|
| `IsSpeechInputEnabled` | Shows the microphone button. The default is `False`. |
| `SpeechInputMode` | `Toggle` starts and stops dictation with a click. `PushToTalk` records while the user holds the button. The default is `Toggle`. |
| `AutoSubmitAfterDictation` | When `True`, the control sends the dictated text at once. The default is `False`, and the text waits in the input box. |
| `SilenceTimeout` | How long a silence can last before dictation ends. The default is 5 seconds. |
| `RecognitionLanguage` | The language of dictation and read aloud, as a BCP 47 tag, for example `en-US`. When it is empty, the control uses the language of the app. |

## Read aloud

The speaker button appears in the toolbar of each response when a speech synthesizer is available. Select it to hear the response. Select it again to stop. Set `IsSpeechOutputEnabled` to `False` to hide it.

| Member | Description |
|--------|-------------|
| `IsSpeechOutputEnabled` | Shows the speaker button. The default is `True`. |
| `ReadCodeBlocksAloud` | When `False`, a short spoken note replaces each code block. The default is `False`. |
| `CurrentSpeakingMessageId` | The identifier of the response that is being read, or `null`. |
| `StartReadAloudAsync(messageId)` | Reads a response from code. The task ends when the reading ends. |
| `StopReadAloud()` | Stops the reading. |

To change the text before it is read, or to stop it, handle `SpeechOutputStarting`. Set `e.SpokenText` to read other text, or set `e.Cancel` to `True`.

## Voice mode

Set `IsVoiceModeEnabled` to `True` to show the voice mode button next to the microphone. You can also call `EnterVoiceMode` from code, as the following sample does when the window opens. Voice mode needs a recognizer and a synthesizer.

While voice mode is open, the input box is replaced by a voice view. The control listens, sends the request when the user pauses, waits for the answer, reads it aloud and listens again. The `PromptRequest` event is raised for each spoken request, so the same handler works for typing and speaking.

The following sample turns on voice mode and the speaker button. It opens voice mode when the window loads, so the voice view is on the screen.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="VoiceMode.MainWindow"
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
                                   IsVoiceModeEnabled="True"
                                   IsSpeechOutputEnabled="True"
                                   Loaded="Chat_Loaded"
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

namespace VoiceMode
{
    // The voice button is enabled. The sample enters voice mode after the window opens
    // so the voice view is on screen. Allow microphone access when Windows asks.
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

            messages.Add(Ask("What is the weather like for a walk this evening?", 2));
            messages.Add(Answer("It looks mild and dry this evening, around 18 degrees. A light jacket is enough.", 1));
            chat.Messages = messages;
        }

        private async void Chat_Loaded(object sender, RoutedEventArgs e)
        {
            await Task.Delay(1000);
            chat.EnterVoiceMode();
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

Run the app. Allow the microphone access when Windows asks. The voice view shows **Listening** and the hint to talk naturally and pause to send.

![Voice mode in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_voice_interaction.webp)

| Member | Description |
|--------|-------------|
| `IsVoiceModeEnabled` | Shows the voice mode button. The default is `False`. |
| `IsVoiceModeActive` | `True` while voice mode is open. |
| `VoiceSessionState` | The state of voice mode: `Off`, `Idle` (the microphone is off), `Listening`, `Thinking` or `Speaking`. |
| `EnterVoiceMode()` | Opens voice mode. |
| `ExitVoiceMode()` | Closes voice mode. The conversation is kept. |
| `InterruptVoiceResponse()` | Stops the answer that is being read, or the wait for it. |

## Events

| Event | Description |
|-------|-------------|
| `SpeechInputStarted` | Dictation started. `Mode`, `Language` and `StartTime` describe it. |
| `SpeechInputEnded` | Dictation ended. `Reason` tells why, for example `UserStopped` or `SilenceTimeout`. `FinalText` holds the words. |
| `SpeechOutputStarting` | A response is about to be read. Change `SpokenText` or set `Cancel`. |
| `SpeechOutputStarted` | Reading started. `MessageId` identifies the response. |
| `SpeechOutputEnded` | Reading ended. `Reason` tells why, for example `Completed` or `UserStopped`. |
| `SpeechError` | A speech error. `Category` is one of `NoSpeech`, `AudioCaptureFailed`, `NetworkFailed`, `LanguageUnsupported`, `PermissionDenied`, `RecognizerUnavailable` or `SynthesizerUnavailable`. |
| `SpeechCapabilityChanged` | A recognizer or synthesizer became available or unavailable. `IsInputAvailable` and `IsOutputAvailable` give the new state. |
| `VoiceModeEntered` | Voice mode opened. |
| `VoiceStateChanged` | The voice state changed. `OldState`, `NewState` and `Change` describe it. |
| `VoiceModeExited` | Voice mode closed. `Reason` is `Exited`, `Closed` or `Failed`. |

## Use your own speech engines

Implement `ISpeechRecognizerAdapter` and `ISpeechSynthesizerAdapter`, and assign them to `SpeechRecognizer` and `SpeechSynthesizer`. The control then uses your engines for dictation, read aloud and voice mode instead of the engines of Windows.

{% tabs %}

{% highlight c# %}

chat.SpeechRecognizer = new MyRecognizerAdapter();
chat.SpeechSynthesizer = new MySynthesizerAdapter();

{% endhighlight %}

{% endtabs %}
