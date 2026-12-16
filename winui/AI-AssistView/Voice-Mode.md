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

* **Speech to text:** the user selects the microphone button in the input box and speaks. The control writes the words in the input box.
* **Text to speech:** the user selects the speaker button in the toolbar of a response, and the control reads the response aloud.
* **Voice mode:** a hands-free conversation. The control listens, sends the request when the user pauses, waits for the answer and reads it aloud. Then it listens again.

By default the control uses the speech engines of Windows. You can replace them with your own engines. See [Use your own speech engines](#use-your-own-speech-engines).

## Speech to text

Set `IsSpeechInputEnabled` to `True` to show the microphone button in the input box. It is off by default because the microphone is private. Select the button, speak, and select it again to stop. The control writes the recognized words in the input box, and the user can edit them before sending.

| Member | Description |
|--------|-------------|
| `IsSpeechInputEnabled` | Shows the microphone button. The default is `False`. |
| `SpeechInputMode` | `Toggle` starts and stops dictation with a click. `PushToTalk` records while the user holds the button. The default is `Toggle`. |
| `AutoSubmitAfterDictation` | When `True`, the control sends the dictated text at once. The default is `False`, and the text waits in the input box. |
| `SilenceTimeout` | How long a silence can last before dictation ends. The default is 5 seconds. |
| `RecognitionLanguage` | The language of speech to text and text to speech, as a BCP 47 tag, for example `en-US`. When it is empty, the control uses the language of the app. |
| `StartDictation()` | Starts dictation from code. |
| `StopDictation()` | Stops dictation and puts the words in the input box. |

The following sample turns on speech to text and handles its events.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="SpeechToText.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView
            x:Name="chat"
            IsSpeechInputEnabled="True"
            SpeechInputMode="Toggle"
            AutoSubmitAfterDictation="False"
            RecognitionLanguage="en-US"
            InputPlaceholderText="Type, or select the microphone and speak"
            SpeechInputStarted="Chat_SpeechInputStarted"
            SpeechInputEnded="Chat_SpeechInputEnded"
            SpeechError="Chat_SpeechError"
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

namespace SpeechToText
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        private readonly Author user = new Author { Name = "John" };
        private readonly Author bot = new Author { Name = "Bot" };

        public MainWindow()
        {
            this.InitializeComponent();
            // Add sample conversation messages.
            messages.Add(Ask("Give me three tips for a good presentation.", 2));
            messages.Add(Answer(
                "Three tips:\n\n" +
                "1. **Start with the point.** Say what you want the audience to take away.\n" +
                "2. **Use fewer slides.** One idea per slide.\n" +
                "3. **Practice out loud.** It shows you where you stumble.", 1));
            // Configure the AI AssistView.
            chat.CurrentUser = user;
            chat.Messages = messages;
        }

        // Raised when the user selects the microphone button and dictation starts.
        private void Chat_SpeechInputStarted(object sender, SpeechInputStartedEventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Dictation started in " + e.Language + " (" + e.Mode + ").");
        }

        // Raised when dictation ends. FinalText holds the recognized words.
        private void Chat_SpeechInputEnded(object sender, SpeechInputEndedEventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Dictation ended: " + e.Reason + ". Text: " + e.FinalText);
        }

        // Raised when the microphone is blocked or no speech engine is available.
        private void Chat_SpeechError(object sender, SpeechErrorEventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Speech error: " + e.Category);
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;
            // Add the user message.
            messages.Add(Ask(message.Text));
            // Simulate an AI response.
            chat.ShowTypingIndicator = true;
            await Task.Delay(400);
            chat.ShowTypingIndicator = false;
            // Replace this scripted reply with a call to your AI service.
            messages.Add(Answer(
                "This sample uses scripted answers. " +
                "Connect your AI service to generate responses."));
        }

        private TextMessage Ask(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }

        private TextMessage Answer(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = bot,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }
    }
}

{% endhighlight %}

{% endtabs %}

![Speech to Text in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_speech_to_text.png)

## Text to speech

The speaker button appears in the toolbar of each response when a speech synthesizer is available. Select it to hear the response. Select it again to stop. `IsSpeechOutputEnabled` is `True` by default. Set it to `False` to hide the button.

| Member | Description |
|--------|-------------|
| `IsSpeechOutputEnabled` | Shows the speaker button. The default is `True`. |
| `ReadCodeBlocksAloud` | When `False`, a short spoken note replaces each code block. The default is `False`. |
| `CurrentSpeakingMessageId` | The identifier of the response that is being read, or `null`. |
| `GetMessageId(message)` | Returns the identifier of a message. |
| `StartReadAloudAsync(messageId)` | Reads a response from code. The task ends when the reading ends. |
| `StopReadAloud()` | Stops the reading. |
| `SetSpokenTextProjection(messageId, text)` | Sets the text that is read for a response, for example a shorter summary. |

To change the text before it is read, or to stop it, handle `SpeechOutputStarting`. Set `e.SpokenText` to read other text, or set `e.Cancel` to `True`.

The following sample removes the Markdown marks from the spoken text, and reads each new response without waiting for the user.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="TextToSpeech.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView
            x:Name="chat"
            IsSpeechOutputEnabled="True"
            ReadCodeBlocksAloud="False"
            RecognitionLanguage="en-US"
            SpeechOutputStarting="Chat_SpeechOutputStarting"
            SpeechOutputStarted="Chat_SpeechOutputStarted"
            SpeechOutputEnded="Chat_SpeechOutputEnded"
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

namespace TextToSpeech
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();
            // Add sample conversation messages.
            messages.Add(Ask("Give me three tips for a good presentation.", 2));
            messages.Add(Answer(
                "Three tips:\n\n" +
                "1. **Start with the point.** Say what you want the audience to take away.\n" +
                "2. **Use fewer slides.** One idea per slide.\n" +
                "3. **Practice out loud.** It shows you where you stumble.", 1));
            // Configure the AI AssistView.
            chat.Messages = messages;
        }

        // Raised before a response is read. Change SpokenText to read other text,
        // or set Cancel to True to skip the reading.
        private void Chat_SpeechOutputStarting(object sender, SpeechOutputStartingEventArgs e)
        {
            e.SpokenText = e.SpokenText.Replace("**", string.Empty);
        }

        // Raised when the reading starts. MessageId identifies the response.
        private void Chat_SpeechOutputStarted(object sender, SpeechOutputStartedEventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Reading started: " + e.MessageId);
        }

        // Raised when the reading ends. Reason tells why, for example Completed or UserStopped.
        private void Chat_SpeechOutputEnded(object sender, SpeechOutputEndedEventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Reading ended: " + e.Reason);
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;
            // Add the user message.
            messages.Add(Ask(message.Text));
            // Simulate an AI response.
            chat.ShowTypingIndicator = true;
            await Task.Delay(400);
            chat.ShowTypingIndicator = false;
            // Replace this scripted reply with a call to your AI service.
            var reply = Answer(
                "This sample uses scripted answers. " +
                "Connect your AI service to generate responses.");
            messages.Add(reply);
            // Read the new response without waiting for the user to select the speaker button.
            await chat.StartReadAloudAsync(chat.GetMessageId(reply));
        }

        private TextMessage Ask(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }

        private TextMessage Answer(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = bot,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }
    }
}

{% endhighlight %}

{% endtabs %}

![Text to Speech in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_text_to_speech.png)

## Voice mode

Set `IsVoiceModeEnabled` to `True` to show the voice mode button next to the microphone. You can also call `EnterVoiceMode` from code, as the following sample does when the window loads.

While voice mode is open, the input box is replaced by a voice view. The control listens, sends the request when the user pauses, waits for the answer, reads it aloud and listens again. The request goes to the `PromptRequest` event, so the same handler serves typed and spoken requests. Voice mode needs speech output, so keep `IsSpeechOutputEnabled` as `True`.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="VoiceMode.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView
            x:Name="chat"
            IsVoiceModeEnabled="True"
            IsSpeechOutputEnabled="True"
            IsSpeechInputEnabled="True"
            Loaded="Chat_Loaded"
            VoiceModeEntered="Chat_VoiceModeEntered"
            VoiceStateChanged="Chat_VoiceStateChanged"
            VoiceModeExited="Chat_VoiceModeExited"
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

namespace VoiceMode
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();
            // Add sample conversation messages.
            messages.Add(Ask("What is the weather like for a walk this evening?", 2));
            messages.Add(Answer(
                "It looks mild and dry this evening, around 18 degrees. " +
                "A light jacket is enough.", 1));
            // Configure the AI AssistView.
            chat.Messages = messages;
        }

        // The voice mode button is on the input box. This sample also opens voice mode
        // from code, so the voice view is on the screen when the window opens.
        private async void Chat_Loaded(object sender, RoutedEventArgs e)
        {
            await Task.Delay(1000);
            chat.EnterVoiceMode();
        }

        private void Chat_VoiceModeEntered(object sender, EventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Voice mode opened.");
        }

        // The state is Idle, Listening, Thinking or Speaking.
        private void Chat_VoiceStateChanged(object sender, VoiceStateChangedEventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Voice state: " + e.OldState + " -> " + e.NewState);
        }

        private void Chat_VoiceModeExited(object sender, VoiceModeExitedEventArgs e)
        {
            System.Diagnostics.Debug.WriteLine("Voice mode closed: " + e.Reason);
        }

        // In voice mode, the control sends the spoken request here, waits for the reply
        // and reads the reply aloud.
        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;
            // Add the user message.
            messages.Add(Ask(message.Text));
            // Simulate an AI response.
            chat.ShowTypingIndicator = true;
            await Task.Delay(400);
            chat.ShowTypingIndicator = false;
            // Replace this scripted reply with a call to your AI service.
            messages.Add(Answer(
                "This sample uses scripted answers. " +
                "Connect your AI service to generate responses."));
        }

        private TextMessage Ask(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = user,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }

        private TextMessage Answer(string text, int minutesAgo = 0)
        {
            return new TextMessage
            {
                Author = bot,
                DateTime = DateTime.Now.AddMinutes(-minutesAgo),
                Text = text
            };
        }
    }
}

{% endhighlight %}

{% endtabs %}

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

![Voice mode in WinUI AI AssistView control](aiassistview_images/winui-aiassistview-voice-interaction.webp)

## Use your own speech engines

Implement `ISpeechRecognizerAdapter` and `ISpeechSynthesizerAdapter`, and assign them to `SpeechRecognizer` and `SpeechSynthesizer`. The control then uses your engines for dictation, read aloud and voice mode instead of the engines of Windows.

{% tabs %}

{% highlight c# %}

chat.SpeechRecognizer = new MyRecognizerAdapter();
chat.SpeechSynthesizer = new MySynthesizerAdapter();

{% endhighlight %}

{% endtabs %}