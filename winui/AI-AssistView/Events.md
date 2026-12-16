---
layout: post
title: Events in WinUI AI AssistView | Syncfusion®
description: Events in AI AssistView provide notifications for user interactions and AI response workflows, enabling customized behavior and functionality.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Events in WinUI AI AssistView

## PromptRequest event

This event notifies users when a prompt is submitted in the control. It can be used to validate user input before processing or trigger custom actions based on the prompt content. The input message and its details are passed through the PromptRequestEventArgs. This argument provides the following details:

InputMessage : Represents the input message value of the AI AssistView.
Handled : Boolean value indicating whether the input message in the Messages collection has been handled by the event.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView" 
                            CurrentUser="{Binding CurrentUser}"  
                            Messages="{Binding Chats}" PromptRequest="SfAIAssistView_PromptRequest"/>

{% endhighlight %} 
{% highlight C# %}

SfAIAssistView sfAIAssistView = new SfAIAssistView();
sfAIAssistView.PromptRequest += SfAIAssistView_PromptRequest;

private void SfAIAssistView_PromptRequest(object sender, Syncfusion.UI.Xaml.Chat.PromptRequestEventArgs e)
{
    IMessage message = e.InputMessage;
    bool handled = e.Handled;
}

{% endhighlight %}
{% endtabs %}

## Attachment events

Use these events with the [file attachment](https://help.syncfusion.com/winui/ai-assistview/customization) feature.

| Event | Raised when |
|-------|-------------|
| `AttachmentButtonClicked` | The user selects the attach button. Set `Handled` to `True` to use your own file picker. |
| `FilesSelected` | The user picks files in the built-in file picker. `FilePaths` holds the paths. |

The following code uses your own file picker, and reads the files that the user selects.

{% tabs %}

{% highlight C# %}

chat.AttachmentButtonClicked += (s, e) =>
{
    // Open your own file picker instead of the built-in one.
    e.Handled = true;
};

chat.FilesSelected += (s, e) =>
{
    foreach (string path in e.FilePaths)
    {
        System.Diagnostics.Debug.WriteLine("Selected: " + path);
    }
};

{% endhighlight %}

{% endtabs %}

## Conversation events

Use these events with [conversation history and branching](https://help.syncfusion.com/winui/ai-assistview/history).

| Event | Raised when |
|-------|-------------|
| `ConversationCreated` | A conversation is created, for example after the user selects **Branch in new chat**. `e.Conversation` is the new conversation. `e.Cause` is `User` for a user action. Use it to save the conversation in your own storage. |

The following code reads a conversation that the control creates.

{% tabs %}

{% highlight C# %}

chat.ConversationCreated += (s, e) =>
{
    // Save the new conversation in your own storage.
    System.Diagnostics.Debug.WriteLine("Created: " + e.Conversation.Title + " (" + e.Cause + ")");
};

{% endhighlight %}

{% endtabs %}

## Model and response details events

Use these events with the [model selector and response details](https://help.syncfusion.com/winui/ai-assistview/ai-details).

| Event | Raised when |
|-------|-------------|
| `ModelChanging` | The model is about to change. Set `Cancel` to `True` to keep the old model. The arguments have `OldModel` and `NewModel`. |
| `ModelChanged` | The model changed. `Cause` is `Selection`, `ConversationSwitch` or `ModelListChanged`. |
| `ResponseDetailsOpened` | The user opens the response details popup. `e.Metrics` returns the metrics of that response. |

The following code keeps the old model when the new one is not available, and reads the metrics of a response.

{% tabs %}

{% highlight C# %}

chat.ModelChanging += (s, e) =>
{
    // Keep the old model when the new one is not available.
    if (!e.NewModel.IsAvailable)
        e.Cancel = true;
};

chat.ModelChanged += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine("Model changed: " + e.Cause);
};

chat.ResponseDetailsOpened += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine("Response time: " + e.Metrics.Duration);
};

{% endhighlight %}

{% endtabs %}

## Generative UI events

Use these events with [generative UI](https://help.syncfusion.com/winui/ai-assistview/generative-ui).

| Event | Raised when |
|-------|-------------|
| `UiActionInvoking` | A button in a generated view is about to run its action. Set `SubmissionSummary`, the line that the thread records, and `SendsToAgent`. |
| `UiActionInvoked` | The action ran. Use it to answer. |

The following code sets the line that the thread records for a button action.

{% tabs %}

{% highlight C# %}

chat.UiActionInvoking += (s, e) =>
{
    // Set the line that the thread records, and send the action to the agent.
    if (e.ActionName == "submit")
    {
        e.SubmissionSummary = "Form submitted";
        e.SendsToAgent = true;
    }
};

chat.UiActionInvoked += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine("Action ran: " + e.ActionName);
};

{% endhighlight %}

{% endtabs %}

## Tool call events

Use these events with [tools call](https://help.syncfusion.com/winui/ai-assistview/agent-activity).

| Event | Raised when |
|-------|-------------|
| `ToolApprovalRequested` | A call starts to wait for approval. |
| `ToolApprovalResolved` | The user, your code or a policy answers a call. `Cause` is `User`, `Programmatic`, `AlwaysAllowed` or `Policy`. |
| `ToolExecutionChanged` | The status of a call changes. |

The following code reports when a tool call waits for approval and when it is answered.

{% tabs %}

{% highlight C# %}

chat.ToolApprovalRequested += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine("Waiting for approval: " + e.ToolCall.ToolName);
};

chat.ToolApprovalResolved += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine(e.ToolCall.ToolName + ": " + e.Decision + " (" + e.Cause + ")");
};

{% endhighlight %}

{% endtabs %}

## Agent events

Use these events with [agent modes and agent planning](https://help.syncfusion.com/winui/ai-assistview/agent-activity).

| Event | Raised when |
|-------|-------------|
| `AgentStateChanged` | The state of the agent changes. |
| `AgentModeChanging` | The user selects another mode. The event can be canceled. |
| `AgentModeChanged` | The mode has changed. |
| `OrchestrationStateChanged` | The run phase changes, for example from `Streaming` to `AwaitingApproval`. |
| `ActionRequested` | A plan or an action waits for the user. |
| `ActionResolved` | The user answers a plan or an action, or restores a checkpoint. |
| `ExecutionCompleted` | The run ends. |

The following code reports a mode change, the answer to a plan or an action, and the end of a run.

{% tabs %}

{% highlight C# %}

chat.AgentModeChanging += (s, e) =>
{
    // Set Cancel to True to keep the current mode.
    System.Diagnostics.Debug.WriteLine("Mode: " + e.OldMode.Id + " -> " + e.NewMode.Id);
};

chat.ActionResolved += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine(e.Kind + " approved: " + e.Approved);
};

chat.ExecutionCompleted += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine("Run ended: " + e.Outcome + ", " + e.ToolCalls + " tool calls");
};

{% endhighlight %}
{% endtabs %}

## Speech and voice mode events

Use these events with [speech to text, text to speech and voice mode](https://help.syncfusion.com/winui/ai-assistview/voice-mode).

| Event | Raised when |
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

The following code reads the dictated text, changes the text that is read aloud, handles a blocked microphone and follows the voice state.

{% tabs %}
{% highlight C# %}

chat.SpeechInputEnded += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine("Dictation ended: " + e.Reason + ". Text: " + e.FinalText);
};

chat.SpeechOutputStarting += (s, e) =>
{
    // Change the text that is read, or set Cancel to True to skip the reading.
    e.SpokenText = e.SpokenText.Replace("**", string.Empty);
};

chat.SpeechError += (s, e) =>
{
    if (e.Category == SpeechErrorCategory.PermissionDenied)
        System.Diagnostics.Debug.WriteLine("Allow microphone access in Windows settings.");
};

chat.VoiceStateChanged += (s, e) =>
{
    System.Diagnostics.Debug.WriteLine("Voice state: " + e.OldState + " -> " + e.NewState);
};

{% endhighlight %}

{% endtabs %}