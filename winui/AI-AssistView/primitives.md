---
layout: post
title: Primitive Controls in WinUI AI AssistView | Syncfusion®
description: Learn how to use the standalone primitive controls of the Syncfusion® WinUI chat library, such as PromptInputView, ModelSelector, ApprovalCard, CitationViewer, ConversationManager, ToolsCallView, AgentSelector, AgentTrace, AgentActivityView and GenerativeUI.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Primitive Controls in WinUI AI AssistView

The primitive controls are the building blocks of the [SfAIAssistView](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Chat.SfAIAssistView.html) control. Each one works on its own, so you can place it in any page without an `SfAIAssistView`. Use them to build a custom chat or agent interface.

Every control only shows data and raises events. Your app owns the work: it sends the prompt, runs the tool and deletes the conversation.

All controls live in the `Syncfusion.UI.Xaml.Chat` namespace. Add the following namespace to each page that uses them:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat"

{% endhighlight %}
{% endtabs %}

The examples bind to a view model that holds the data. The snippets for the view model are shown with each control where they are needed. Each page sets its `DataContext` like this:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<Page.DataContext>
    <local:ViewModel/>
</Page.DataContext>

{% endhighlight %}
{% endtabs %}

## Prompt Input

`PromptInputView` is a composer where the user types a prompt. It has a send button, a stop button, an attach button and a voice mode button. While `IsBusy` is `true`, the send button turns into a stop button.

Set `ShowAttachButton` and `ShowVoiceModeButton` to show the optional buttons. The control raises events, and your code decides what each one does.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:PromptInputView x:Name="promptInput"
                            PlaceholderText="Ask anything"
                            IsBusy="{Binding PromptBusy}"
                            ShowAttachButton="True"
                            ShowVoiceModeButton="True"
                            PromptSubmitted="PromptInput_PromptSubmitted"
                            StopRequested="PromptInput_StopRequested"
                            AttachRequested="PromptInput_AttachRequested"
                            VoiceModeRequested="PromptInput_VoiceModeRequested"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

private CancellationTokenSource promptCancel = new CancellationTokenSource();

private ViewModel ViewModel => (ViewModel)this.DataContext;

private async void PromptInput_PromptSubmitted(object sender, PromptInputViewSubmittedEventArgs e)
{
    // The box is busy while a reply is produced, so the send button turns into a stop button.
    ViewModel.PromptBusy = true;
    try
    {
        await Task.Delay(1800, promptCancel.Token);
    }
    catch (TaskCanceledException)
    {
    }
    finally
    {
        ViewModel.PromptBusy = false;
        promptCancel = new CancellationTokenSource();
    }
}

private void PromptInput_StopRequested(object sender, EventArgs e)
{
    promptCancel.Cancel();
}

private void PromptInput_AttachRequested(object sender, EventArgs e)
{
    // A real app opens a file picker here.
    int next = promptInput.Attachments.Count + 1;
    promptInput.Attachments.Add(new PromptInputViewAttachment($"C:\\Reports\\Quarterly-{next}.pdf") { Description = $"{240 + next * 18} KB" });
}

private void PromptInput_VoiceModeRequested(object sender, EventArgs e)
{
    // Start your own voice capture here.
}

{% endhighlight %}

{% highlight c# tabtitle="ViewModel.cs" %}

private bool promptBusy;

public bool PromptBusy
{
    get => promptBusy;
    set
    {
        promptBusy = value;
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(PromptBusy)));
    }
}

public event PropertyChangedEventHandler PropertyChanged;

{% endhighlight %}
{% endtabs %}

![Prompt Input in WinUI AI AssistView control](primitives_images/winui-primitives-prompt-input.png)

## Model Selector

`ModelSelector` is a button that opens a list of models. It shows only when the `Models` collection has two or more items.

A model can be marked unavailable with a reason, and the user cannot select it. The `ModelChanging` event can cancel a change, for example while a reply is running. The `ModelChanged` event is raised after the change.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:ModelSelector Models="{Binding Models}"
                          SelectedModel="{Binding SelectorModel, Mode=TwoWay}"
                          Header="Model"
                          ModelChanging="ModelSelector_ModelChanging"
                          ModelChanged="ModelSelector_ModelChanged"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

private bool allowModelChange = true;

private void ModelSelector_ModelChanging(object sender, ModelSelectorChangingEventArgs e)
{
    // Keep the current model, for example while a reply is running.
    e.Cancel = !allowModelChange;
}

private void ModelSelector_ModelChanged(object sender, ModelSelectorChangedEventArgs e)
{
    // Use the new model for the next request.
}

{% endhighlight %}

{% highlight c# tabtitle="ViewModel.cs" %}

public ObservableCollection<ModelSelectorItem> Models { get; } = new ObservableCollection<ModelSelectorItem>
{
    new ModelSelectorItem { Id = "Claude Haiku", DisplayName = "Claude Haiku", Description = "Quick answers, small context window.", ContextWindowSize = 32000 },
    new ModelSelectorItem { Id = "Claude Sonnet", DisplayName = "Claude Sonnet", Description = "Good quality at moderate speed.", ContextWindowSize = 128000 },
    new ModelSelectorItem { Id = "deep-reasoning", DisplayName = "Deep Reasoning", Description = "Slower, thinks before answering.", ContextWindowSize = 200000, IsReasoningSupported = true },
    new ModelSelectorItem { Id = "Gpt-4o-mini", DisplayName = "Gpt-4o-mini", IsAvailable = false, UnavailableReason = "Retired. Choose another model." }
};

public ModelSelectorItem SelectorModel { get; set; }

{% endhighlight %}
{% endtabs %}

![Model Selector in WinUI AI AssistView control](primitives_images/winui-primitives-model-selector.png)

## Approval Card

`ApprovalCard` asks the user to approve a risky action. It shows a title, a source, a risk level, a description, a warning and the list of affected items.

The control only asks. Your app runs the action after the `Approved` event. Set `IsEditable` to `True` to show an edit button that raises `EditRequested`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:ApprovalCard Title="Delete old invoices"
                         Source="File tools"
                         Risk="High"
                         Description="Permanently removes the invoice files listed below."
                         Warning="This cannot be undone."
                         AffectedItems="{Binding AffectedItems}"
                         ApproveText="Delete"
                         RejectText="Keep"
                         IsEditable="True"
                         Approved="Approval_Approved"
                         Rejected="Approval_Rejected"
                         EditRequested="Approval_EditRequested"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

private void Approval_Approved(object sender, EventArgs e)
{
    // Run the action here.
}

private void Approval_Rejected(object sender, EventArgs e)
{
    // Leave everything unchanged.
}

private void Approval_EditRequested(object sender, EventArgs e)
{
    // Show your own editor.
}

{% endhighlight %}

{% highlight c# tabtitle="ViewModel.cs" %}

public IReadOnlyList<string> AffectedItems { get; } = new[]
{
    "invoices/2025-Q1.xlsx",
    "invoices/2025-Q2.xlsx",
    "invoices/archive/ (12 files)"
};

{% endhighlight %}
{% endtabs %}

![Approval Card in WinUI AI AssistView control](primitives_images/winui-primitives-approval-card.png)

## Citation Viewer

`CitationViewer` lists the sources behind an answer. Set `Text` to a Markdown string, and the control lists every `http` or `https` link in it. To control the list yourself, set `Sources` to a collection of `CitationItem` objects. When both are set, `Sources` wins.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:CitationViewer Text="{Binding CitationMarkdown}"/>

{% endhighlight %}

{% highlight c# tabtitle="ViewModel.cs" %}

public string CitationMarkdown { get; } =
    "Returns are accepted within 30 days. Keep the receipt for 30 days, see the [Receipt guide](https://help.contoso.com/receipts), " +
    "note the [Restocking fees](https://help.contoso.com/fees) and read about [Return shipping](https://fabrikam.com/shipping).";

// Optional: list the sources yourself instead of using Text.
public IList<CitationItem> CitationSources { get; } = new List<CitationItem>
{
    new CitationItem { Index = 3, Title = "Receipt guide", SiteName = "Contoso Help", Url = "https://help.contoso.com/receipts", Quote = "Keep the receipt for 30 days." },
    new CitationItem { Index = 4, Title = "Restocking fees", SiteName = "Contoso Help", Url = "https://help.contoso.com/fees", Quote = "A restocking fee applies after 14 days." },
    new CitationItem { Index = 5, Title = "Return shipping", SiteName = "Fabrikam", Url = "https://fabrikam.com/shipping", Quote = "Return shipping is free for members." }
};

{% endhighlight %}
{% endtabs %}

![Citation Viewer in WinUI AI AssistView control](primitives_images/winui-primitives-citation-viewer.png)

## Conversation Manager

`ConversationManager` shows saved conversations grouped as pinned, recent and archived. The user can rename, pin, archive or delete a conversation from its menu or by right-clicking it.

Each change raises an event. Your app saves the change in its own store.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:ConversationManager Conversations="{Binding Conversations}"
                                SelectedConversation="{Binding SelectedConversation, Mode=TwoWay}"
                                Header="Assistant"
                                ConversationChanged="Conversations_ConversationChanged"
                                ConversationUpdated="Conversations_ConversationUpdated"
                                ConversationDeleted="Conversations_ConversationDeleted"
                                NewConversationRequested="Conversations_NewConversationRequested"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

private void Conversations_ConversationChanged(object sender, ConversationManagerChangedEventArgs e)
{
    // The user selected another conversation. Load its messages.
}

private void Conversations_ConversationUpdated(object sender, ConversationManagerUpdatedEventArgs e)
{
    // A conversation was renamed, pinned or archived. Save it.
    string oldTitle = e.OldTitle;
}

private void Conversations_ConversationDeleted(object sender, ConversationManagerDeletedEventArgs e)
{
    // Remove the conversation from your store.
}

private void Conversations_NewConversationRequested(object sender, EventArgs e)
{
    // Create an empty conversation.
}

{% endhighlight %}

{% highlight c# tabtitle="ViewModel.cs" %}

public ObservableCollection<AssistConversationItem> Conversations { get; } = new ObservableCollection<AssistConversationItem>();

public AssistConversationItem SelectedConversation { get; set; }

{% endhighlight %}
{% endtabs %}

![Conversation Manager in WinUI AI AssistView control](primitives_images/winui-primitives-conversation-manager.png)

## Tools Call

`ToolsCallView` shows the tool calls an agent makes. Each `ToolCallActivity` has a name, a description, its arguments, a status and a result. A call in the `AwaitingApproval` status shows an approval card.

Set `AllowToolArgumentEditing` to `True` to let the user edit the arguments before approving. The `ToolApprovalResolved` event returns the decision. Your app runs the tool and sets the `Result` and `Status` of the call.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:ToolsCallView x:Name="toolsView"
                          ToolCalls="{x:Bind ToolCalls}"
                          AllowToolArgumentEditing="True"
                          ToolApprovalResolved="ToolsView_ToolApprovalResolved"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

public ObservableCollection<ToolCallActivity> ToolCalls { get; } = new ObservableCollection<ToolCallActivity>();

public MainPage()
{
    this.InitializeComponent();

    // A call that finished.
    var weather = new ToolCallActivity
    {
        Id = "weather",
        ToolName = "get_weather",
        DisplayName = "Get weather",
        Description = "Returns the forecast for a day.",
        Origin = "City guide",
        SideEffect = ToolSideEffect.ReadOnly,
        Arguments = "{\n  \"city\": \"Paris\",\n  \"day\": \"Saturday\"\n}",
        Status = ToolCallStatus.Running
    };
    ToolCalls.Add(weather);
    weather.Result = "Sunny, 24 C, light wind.";
    weather.Status = ToolCallStatus.Succeeded;

    // A call that waits for approval.
    ToolCalls.Add(new ToolCallActivity
    {
        Id = "query",
        ToolName = "database_query",
        DisplayName = "Run database query",
        Description = "Runs a read query on the analytics database.",
        Origin = "Analytics database",
        SideEffect = ToolSideEffect.Write,
        Arguments = "{\n  \"database\": \"analytics\",\n  \"query\": \"SELECT id, name, email FROM users WHERE active = true LIMIT 3\"\n}",
        ApprovalReason = "This tool runs a query on the production database.",
        Status = ToolCallStatus.AwaitingApproval
    });
}

private async void ToolsView_ToolApprovalResolved(object sender, ToolApprovalResolvedEventArgs e)
{
    var call = e.ToolCall;
    if (e.Decision != ToolApprovalDecision.Approved)
    {
        return;
    }

    // Run the tool, then report the result.
    await Task.Delay(1500);
    call.Result = "3 rows returned.";
    call.Status = ToolCallStatus.Succeeded;
}

{% endhighlight %}
{% endtabs %}

![Tools Call in WinUI AI AssistView control](primitives_images/winui-primitives-tools-call.png)

## Agent Selector

`AgentSelector` lets the user choose which agent handles the next prompt. It does not have modes of its own. Set `AgentModes` to the list of `AssistAgentMode` items and `SelectedAgentMode` to the first one to use.

Each mode can have a name, initials, a description, a model name, tags and an availability such as `Available` or `Busy`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:AgentSelector x:Name="agentSelector"
                          IsSelectorVisible="True"
                          HorizontalAlignment="Center"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

public MainPage()
{
    this.InitializeComponent();

    var agentModes = new ObservableCollection<AssistAgentMode>
    {
        new AssistAgentMode
        {
            Id = "general",
            DisplayName = "General assistant",
            Initials = "GA",
            Description = "Answers everyday questions and drafts content",
            ModelName = "Claude Sonnet",
            Availability = AssistAgentAvailability.Available,
            Tags = new[] { "Chat", "Summarize" },
            IsBuiltIn = true
        },
        new AssistAgentMode
        {
            Id = "research",
            DisplayName = "Research agent",
            Initials = "RA",
            Description = "Searches the web and cites sources",
            ModelName = "GPT-5",
            Availability = AssistAgentAvailability.Busy,
            StatusDetail = "3 tasks queued",
            Tags = new[] { "Chat", "Web search" },
            IsBuiltIn = true
        },
        new AssistAgentMode
        {
            Id = "reviewer",
            DisplayName = "Code reviewer",
            Initials = "CR",
            Description = "Reviews code and suggests improvements",
            ModelName = "Claude Opus",
            Availability = AssistAgentAvailability.Available,
            Tags = new[] { "Code", "Review" },
            IsBuiltIn = true
        }
    };

    agentSelector.AgentModes = agentModes;
    agentSelector.SelectedAgentMode = agentModes[0];
}

{% endhighlight %}
{% endtabs %}

![Agent Selector in WinUI AI AssistView control](primitives_images/winui-primitives-agent-selector.png)

## Agent Trace

`AgentTrace` shows a timeline of one agent run. Each span is a step of the run, such as a model call, a tool call or a sub-agent. A span shows its status, duration, tokens and cost.

Set `ShowAgentTrace` to `True` to show the trace. Set `ShowSlowestSpanMarker` to `True` to mark the slowest span. Call `Open` to open the trace panel in code. `Open` works only after `ShowAgentTrace` is `True` and the control is loaded. Call `Close` to close it.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:AgentTrace x:Name="traceView"
                       Trace="{Binding Trace}"
                       ShowAgentTrace="True"
                       ShowSlowestSpanMarker="True"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

private void OpenTrace_Click(object sender, RoutedEventArgs e)
{
    traceView.ShowAgentTrace = true;
    traceView.Open();
}

private void CloseTrace_Click(object sender, RoutedEventArgs e)
{
    traceView.Close();
}

{% endhighlight %}

{% highlight c# tabtitle="ViewModel.cs" %}

public AssistAgentTrace Trace { get; } = new AssistAgentTrace
{
    RunId = "run-4821",
    Title = "Book a hotel in Paris",
    Status = AssistTraceStatus.Succeeded,
    StartedAt = DateTimeOffset.Now.AddMinutes(-2),
    Elapsed = TimeSpan.FromSeconds(6.4),
    InputTokens = 4210,
    OutputTokens = 960,
    Cost = 0.0184m,
    IsCostEstimated = true,
    CurrencyCode = "USD",
    Spans = new List<AssistTraceSpan>
    {
        new AssistTraceSpan
        {
            Id = "run", Kind = AssistTraceSpanKind.Agent, Name = "Travel agent",
            Status = AssistTraceStatus.Succeeded, Start = TimeSpan.Zero, Duration = TimeSpan.FromSeconds(6.4)
        },
        new AssistTraceSpan
        {
            Id = "plan", ParentId = "run", Kind = AssistTraceSpanKind.ModelCall, Name = "Plan the trip",
            Model = "balanced", Status = AssistTraceStatus.Succeeded,
            Start = TimeSpan.Zero, Duration = TimeSpan.FromSeconds(1.1),
            InputTokens = 820, OutputTokens = 140, Cost = 0.0021m,
            InputPreview = "Book a hotel in Paris for two nights.",
            OutputPreview = "1. Find hotels. 2. Ask for approval. 3. Book."
        },
        new AssistTraceSpan
        {
            Id = "search", ParentId = "run", Kind = AssistTraceSpanKind.ToolCall, Name = "search_hotels",
            Status = AssistTraceStatus.Succeeded,
            Start = TimeSpan.FromSeconds(1.2), Duration = TimeSpan.FromSeconds(1.4),
            InputPreview = "{ \"city\": \"Paris\", \"nights\": 2 }",
            OutputPreview = "12 hotels found."
        }
    }
};

{% endhighlight %}
{% endtabs %}

N> The `AgentTrace` control also raises the `Opening`, `Opened`, `SpanToggled`, `SpanDetailsOpened` and `Closed` events. Handle them to follow what the user does in the timeline.

![Agent Trace in WinUI AI AssistView control](primitives_images/winui-primitives-agent-trace.png)

## Agent Activity

`AgentActivityView` shows what an agent did while it produced a response: its status, reasoning, plan and tool calls. Set `Message` to the response whose activity you want to show.

The `DisplayMode` property controls how much is shown. A tool call that waits for approval is always shown, in every display mode. Set `ShowPlan` to show the plan, and `IsToolsCallVisible` to show the tool calls.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:AgentActivityView Message="{Binding ActivityMessage}"
                              DisplayMode="Show"
                              ShowPlan="True"
                              IsToolsCallVisible="True"/>

{% endhighlight %}

{% highlight c# tabtitle="ViewModel.cs" %}

private TextMessage activityMessage;

public TextMessage ActivityMessage
{
    get => activityMessage;
    private set
    {
        activityMessage = value;
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(ActivityMessage)));
    }
}

public void StartRun()
{
    // The control follows every change made to this message while the run goes on.
    ActivityMessage = new TextMessage
    {
        Author = new Author { Name = "Assistant" },
        DateTime = DateTime.Now,
        Text = string.Empty,
        Status = MessageStatus.Streaming
    };
}

{% endhighlight %}
{% endtabs %}

![Agent Activity in WinUI AI AssistView control](primitives_images/winui-primitives-agent-activity.png)

## Generative UI

`GenerativeUI` draws a form from a JSON payload. The payload has a `root` element, a `data` object and an `elements` tree. Use `$bind` to link an input to a path in the data.

The control never runs an action. List the actions you accept in `AllowedActions`. When the user presses a button, the control raises the `Action` event only for an allowed action, and your code decides what to do.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<syncfusion:GenerativeUI x:Name="generated"
                         Title="Login"
                         Action="Generated_Action"/>

{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}

private const string LoginPayload = """
{
  "root": "card",
  "data": { "login": { "email": "", "password": "", "remember": false } },
  "elements": {
    "card":     { "type": "Card", "props": { "title": "Sign in" }, "children": ["email", "password", "remember", "signin"] },
    "email":    { "type": "TextInput", "props": { "name": "email", "label": "Email", "inputType": "Email", "placeholder": "name@example.com", "value": { "$bind": "/login/email" } } },
    "password": { "type": "TextInput", "props": { "name": "password", "label": "Password", "inputType": "Password", "value": { "$bind": "/login/password" } } },
    "remember": { "type": "Checkbox", "props": { "name": "remember", "label": "Remember me", "checked": { "$bind": "/login/remember" } } },
    "signin":   { "type": "Button", "props": { "label": "Sign in", "variant": "Primary" },
                  "on": { "press": { "action": "signIn", "params": { "email": { "$bind": "/login/email" }, "remember": { "$bind": "/login/remember" } } } } }
  }
}
""";

public MainPage()
{
    this.InitializeComponent();
    generated.AllowedActions = new List<string> { "signIn" };
    generated.Payload = LoginPayload;
}

private void Generated_Action(object sender, GenerativeUIActionEventArgs e)
{
    // e.Action is "signIn". e.Params holds the email and the remember value.
    // The password is not in the params. Read it from your own state.
}

{% endhighlight %}
{% endtabs %}

![Generative UI in WinUI AI AssistView control](primitives_images/winui-primitives-generative-ui.png)
