---
layout: post
title: Agent Selector and Agent Activity in WinUI AI AssistView | Syncfusion®
description: Learn how to show agent activity, agent modes, agent selector, plans, tool calls and approvals in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Agent Selector in WinUI AI AssistView

The agent Selector lets the user choose which AI agent handles the next prompt. It appears in the composer and allows users to switch between agents designed for different tasks, such as coding, writing, and research.

Each agent can have its own name, description, and availability. The selected agent determines which AI service or agent configuration processes the user's request.

## Show the Agent Selector

1. Create a collection of agent items and assign it to the agent collection property.
2. Set the selected agent to the agent that should be used first.
3. Enable the agent selector in the composer.
4. Handle the agent selection change event, if needed, to respond when the user selects another agent.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="AgentSelector.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView ShowAgentSelector="True" PromptRequest="Chat_PromptRequest"></syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Linq;
using System.Threading.Tasks;

namespace AgentSelector
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        
        public MainWindow()
        {
            this.InitializeComponent();
            // Create the built-in agent modes.
            var modes = new ObservableCollection<AssistAgentMode>(
                AssistAgentMode.CreateBuiltInModes());
            // Add sample conversation messages.
            messages.Add(Ask(
                "Help me plan a three-day trip to Lisbon.", 2));
            messages.Add(Answer(
                "Here is a simple outline:\n\n" +
                "- **Day 1**: Alfama, the castle, and an evening fado show.\n" +
                "- **Day 2**: Belem tower, the monastery, and the pastry shop.\n" +
                "- **Day 3**: A day trip to Sintra.\n\n" +
                "Want me to add restaurants and travel times?", 1));
            // Configure the AI AssistView.
            chat.CurrentUser = user;
            chat.Messages = messages;
            // Configure the agent selector.
            chat.AgentModes = modes;
            // Select the Plan agent by default.
            chat.SelectedAgentMode =
                modes.FirstOrDefault(m => m.Id == "plan")
                ?? modes.FirstOrDefault();
        }
 
        private async void Chat_PromptRequest(object sender,PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;
            // Add the user message.
            messages.Add(Ask(message.Text));
            // Simulate an AI response.
            chat.ShowTypingIndicator = true;
            await Task.Delay(400);
            messages.Add(Answer(
                "This sample uses scripted answers. " +
                "Connect your AI service to generate responses " +
                "based on the selected agent mode."));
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

![Agent selector in WinUI AI AssistView control](aiassistview_images/winui-aiassistview-agent-selector.webp)

## Reasoning in WinUI AI AssistView

Some models think before they answer. The AI AssistView shows this thinking in a collapsible block above the response. The block shows "Thinking" while the reasoning streams, and collapses when the answer starts.

### Enable reasoning

Set `ShowReasoning` to `True` to show the reasoning block and the reasoning options in the composer. Set `ReasoningEffort` to `Low`, `Medium` or `High` to choose the default effort. The user can change both in the composer.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="Reasoning.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat" ShowReasoning="True" ReasoningEffort="Medium" PromptRequest="Chat_PromptRequest">
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

namespace Reasoning
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();
        private CancellationTokenSource cancellation;

        public MainWindow()
        {
            this.InitializeComponent();
            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = chats;
            chat.PromptSuggestions = new ObservableCollection<string>
            {
                "A bat and a ball cost $1.10 together. The bat costs $1.00 more than the ball. How much is the ball?",
                "Is 221 a prime number?"
            };
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;
            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now });
            // e.ReasoningEffort is the effort that the user chose for this prompt.
            // Send it to your AI service together with the prompt.
            ReasoningEffort effort = e.ReasoningEffort;
            cancellation?.Cancel();
            var cts = cancellation = new CancellationTokenSource();
            var response = new TextMessage
            {
                Author = new Author { Name = "Bot" },
                DateTime = DateTime.Now,
                IsStreamingEnabled = true
            };
            chats.Add(response);
            try
            {
                // The control puts Reasoning chunks in the reasoning block and Text chunks in the response.
                await chat.StreamResponseAsync(response, GetChunksAsync(message.Text, cts.Token), cts.Token);
            }
            catch (OperationCanceledException){}
        }

        private void Chat_StopResponding(object sender, EventArgs e)
        {
            cancellation?.Cancel();
        }

        // Replace this method with the stream of your AI service.
        private async IAsyncEnumerable<AIResponseChunk> GetChunksAsync(string prompt, [EnumeratorCancellation] CancellationToken token)
        {
            string[] reasoning;
            string answer;
            if (prompt.Contains("221"))
            {
                reasoning = new[] { "Check small primes. ", "221 is not divisible by 2, 3, 5 or 7. ", "Try 13: 13 x 17 = 221." };
                answer = "No. 221 is **13 x 17**, so it is not prime.";
            }
            else
            {
                reasoning = new[] { "Let the ball cost x. ", "The bat costs x + 1.00. ", "So 2x + 1.00 = 1.10, and x = 0.05." };
                answer = "The ball costs **$0.05**.";
            }
            foreach (string step in reasoning)
            {
                yield return new AIResponseChunk(AIResponseChunkKind.Reasoning, step);
                await Task.Delay(500, token);
            }
            foreach (string word in answer.Split(' '))
            {
                yield return new AIResponseChunk(AIResponseChunkKind.Text, word + " ");
                await Task.Delay(60, token);
            }
        }
    }
}

{% endhighlight %}

{% endtabs %}

### Stream the reasoning and the answer

`StreamResponseAsync` reads the chunks of your service. Each `AIResponseChunk` is either `Reasoning` or `Text`. The control puts reasoning chunks in the reasoning block and text chunks in the response.

To control the stream yourself, call `StartReasoning(message)`, `AppendReasoning(message, chunk)` and `CompleteReasoning(message)`.

### Read the user's choice

The `PromptRequest` event reports the effort that the user chose in `e.ReasoningEffort`. Send it to your AI service with the prompt. Set `e.Handled` to `True` because your code sends the prompt.

### Stop

Cancel the token in the `StopResponding` handler. See [Stop Responding](https://help.syncfusion.com/winui/ai-assistview/stop-responding).

![Reasoning in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_reasoning.png)

## Tools Call in WinUI AI AssistView

An AI agent can call tools, such as a note search or a file writer. The AI AssistView shows each tool call inside the response. A call that can change data waits on an approval card, so the user decides before the tool runs.

Your application adds a `ToolCallActivity` to the `AgentActivities` collection of the response and updates its `Status` as the tool runs.

### Add the control

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="ToolsCall.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:md="using:Syncfusion.UI.Xaml.Markdown"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   AgentActivityDisplayMode="Show"
                                   PromptRequest="Chat_PromptRequest"
                                   ToolApprovalResolved="Chat_ToolApprovalResolved">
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

namespace ToolsCall
{
    // Type "Remind me tomorrow at 9:00 to call the dentist." and send it. The assistant then
    // checks the calendar (a read-only tool that finishes by itself) and asks for approval to create the reminder
    // (a tool that writes data). Approve or deny it to show the result.
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        private TextMessage reply;
        private bool running;

        public MainWindow()
        {
            this.InitializeComponent();
            chat.Messages = messages;
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is ITextMessage input && !string.IsNullOrWhiteSpace(input.Text))
                await RunAsync(input.Text);
        }

        private void Chat_ToolApprovalResolved(object sender, ToolApprovalResolvedEventArgs e)
        {
            if (e.ToolCall.ToolName != "create_reminder" || reply == null)
                return;
            reply.StatusText = null;
            if (e.Decision == ToolApprovalDecision.Approved)
            {
                e.ToolCall.Result = "Reminder created";
                e.ToolCall.Duration = TimeSpan.FromMilliseconds(640);
                e.ToolCall.Status = ToolCallStatus.Succeeded;
                reply.Text = "Done. I will remind you to **call the dentist** tomorrow at 09:00.";
            }
            else
            {
                reply.Text = "Okay, I did not create the reminder.";
            }
            reply.Status = MessageStatus.Complete;
            running = false;
        }

        private async Task RunAsync(string prompt)
        {
            if (running)
                return;
            running = true;
            messages.Add(new TextMessage { Author = user, DateTime = DateTime.Now, Text = prompt });
            reply = new TextMessage { Author = bot, DateTime = DateTime.Now, Status = MessageStatus.Streaming };
            messages.Add(reply);
            // A read-only tool: it runs and finishes without asking.
            var check = new ToolCallActivity
            {
                Id = "t1",
                ToolName = "check_calendar",
                DisplayName = "Check calendar",
                Description = "Looks for events at the requested time.",
                Origin = "Calendar",
                SideEffect = ToolSideEffect.ReadOnly,
                Arguments = "{\n  \"date\": \"tomorrow\",\n  \"time\": \"09:00\"\n}",
            };
            reply.AgentActivities.Add(check);
            check.Status = ToolCallStatus.Running;
            reply.StatusText = "Checking your calendar";
            await Task.Delay(900);
            check.Result = "No events at 09:00";
            check.Duration = TimeSpan.FromMilliseconds(380);
            check.Status = ToolCallStatus.Succeeded;
            // A tool that writes data: it waits for the user's approval, and ToolApprovalResolved finishes the run.
            var create = new ToolCallActivity
            {
                Id = "t2",
                ToolName = "create_reminder",
                DisplayName = "Create reminder",
                Description = "Creates a reminder in the Reminders app.",
                Origin = "Reminders",
                SideEffect = ToolSideEffect.Write,
                Arguments = "{\n  \"text\": \"Call the dentist\",\n  \"when\": \"tomorrow at 09:00\"\n}",
            };
            reply.AgentActivities.Add(create);
            create.Status = ToolCallStatus.AwaitingApproval;
            reply.StatusText = "Waiting for your approval";
        }
    }
}

{% endhighlight %}

{% endtabs %}

### How a call runs

1. Add the `ToolCallActivity` to `response.AgentActivities`.
2. Set `Status` to `AwaitingApproval`.
3. The control decides. It sets `Running` when the call may run, leaves `AwaitingApproval` while it waits for the user, or sets `Denied`.
4. When the status is `Running`, run the tool, and then set `Result` and `Status = Succeeded`. Use `ErrorMessage` and `Failed` when the tool fails.

`Status` uses these values: `StreamingArguments`, `Pending`, `AwaitingApproval`, `Running`, `Succeeded`, `Failed`, `Denied`, `Canceled` and `Interrupted`.

### Permission mode

`ToolPermissionMode` decides what the control does with a call that is set to ask.

| Value | Behavior |
|-------|----------|
| `Auto` | The call waits for the user, unless the user chose to always allow the tool. This is the default. |
| `Manual` | Every call waits for the user, even for a tool that the user allowed always. |
| `Bypass` | Every call is approved at once. A call that can delete or overwrite data still waits. |

Set `SideEffect` on each call to `ReadOnly`, `Write` or `Destructive`. The approval card shows it, so the user knows what the tool can change.

To apply your own rules, implement `IToolPermissionPolicy` and assign it to `ToolPermissionPolicy`. The policy returns `Ask`, `Allow` or `Block` for each call.

{% tabs %}

{% highlight c# %}

public sealed class ReadOnlyAllowedPolicy : IToolPermissionPolicy
{
    public ToolPermission Evaluate(ToolCallActivity call, AssistAgentMode mode)
    {
        // Read-only tools run without asking. Other tools wait for the user.
        return call.SideEffect == ToolSideEffect.ReadOnly ? ToolPermission.Allow : ToolPermission.Ask;
    }
}

// In the MainWindow constructor:
chat.ToolPermissionPolicy = new ReadOnlyAllowedPolicy();

{% endhighlight %}

{% endtabs %}

### Edit arguments

Set `AllowToolArgumentEditing` to `True` to let the user edit the arguments on the approval card before approving. Read the edited text from `call.Arguments` after the status changes to `Running`, or from `ToolApprovalResolvedEventArgs.EditedArguments` in the `ToolApprovalResolved` event.

### Approve or deny from code

| Member | Description |
|--------|-------------|
| `ApproveToolCall(id)` | Approves one call. |
| `DenyToolCall(id, reason)` | Denies one call. |
| `ResolveToolCalls(ids, decision, reason)` | Answers several calls at once. |
| `HasPendingApproval` | `True` while a call waits for an answer. |
| `AlwaysAllowedTools` | The tools that the user allowed always. |
| `RevokeAlwaysAllow(origin, toolName)` | Removes a tool from that list. |

### Events

| Event | Raised when |
|-------|-------------|
| `ToolApprovalRequested` | A call starts to wait for approval. |
| `ToolApprovalResolved` | The user, your code or a policy answers a call. `Cause` is `User`, `Programmatic`, `AlwaysAllowed` or `Policy`. |
| `ToolExecutionChanged` | The status of a call changes. |

![Tools Call in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_tools_call.png)

## Agent Activity in WinUI AI AssistView

An AI agent often does more than write text. It reasons, follows a plan, calls tools, asks to run actions and marks checkpoints. The AI AssistView shows this work inside the response, so the user can see what the agent did and step in when it needs approval.

Your application fills the `AgentActivities` collection of the response `TextMessage`. The control draws each activity and raises events when the run changes state.

## Add the control

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="AgentActivity.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:md="using:Syncfusion.UI.Xaml.Markdown"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat" AgentActivityDisplayMode="Show" PromptRequest="Chat_PromptRequest">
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

namespace AgentActivity
{
    // Ask any question and the agent runs: reasoning streams, a plan with three steps appears, a search tool and a
    // page-read tool run inside the steps, and the answer streams in. The tools are scripted, so no AI service is needed.
    // Type "Research how solar panels work." and send it to start the run.
    public sealed partial class MainWindow : Window
    {
        private const string SolarAnswer =
            "A solar panel is a set of **photovoltaic cells**. When sunlight hits a cell, it knocks electrons loose inside the silicon. " +
            "The cell's electric field pushes those electrons in one direction, and that flow is **direct current**. " +
            "An inverter then turns it into the alternating current that your home uses.";

        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        private bool running;
        
        public MainWindow()
        {
            this.InitializeComponent();
            chat.Messages = messages;
            chat.ToolPermissionPolicy = new ReadOnlyAllowedPolicy();
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is ITextMessage input && !string.IsNullOrWhiteSpace(input.Text))
                await RunAsync(input.Text);
        }

        private async Task RunAsync(string prompt)
        {
            if (running)
                return;
            running = true;
            try
            {
                messages.Add(new TextMessage { Author = user, DateTime = DateTime.Now, Text = prompt });
                var reply = new TextMessage { Author = bot, DateTime = DateTime.Now, Status = MessageStatus.Streaming };
                messages.Add(reply);

                bool solar = prompt.IndexOf("solar", StringComparison.OrdinalIgnoreCase) >= 0;
                string topic = solar ? "how solar panels work" : prompt.TrimEnd('.', '?', '!');

                // 1. Reasoning streams first, then collapses to "Thought for ...".
                reply.StatusText = "Thinking";
                var thought = new ReasoningActivity { State = ReasoningActivityState.Streaming, IsExpanded = true };
                reply.AgentActivities.Add(thought);
                await Stream(t => thought.Text += t,
                    "The user wants to know about " + topic + ". I should find a reliable source first, read it, " +
                    "and then write a short summary in plain words. Three steps are enough.", 70);
                thought.State = ReasoningActivityState.Complete;
                thought.IsExpanded = false;

                // 2. The plan card with three steps.
                reply.PlanTitle = "Research report";
                foreach (var (id, label) in new[] { ("search", "Search for sources"), ("read", "Read the best result"), ("write", "Write the summary") })
                    reply.AgentActivities.Add(new StepActivity { Id = id, Label = label, Status = StepStatus.Pending });

                // 3. Step one runs a search tool.
                reply.UpdateStep("search", StepStatus.Running);
                reply.StatusText = "Searching the web";
                await RunTool(reply, "web", "web_search", "Search the web",
                    "{\n  \"query\": \"" + topic + "\"\n}", "12 results. Best match: energy.gov.", 1500);
                reply.UpdateStep("search", StepStatus.Succeeded, "12 sources found");

                // 4. Step two reads the best page.
                reply.UpdateStep("read", StepStatus.Running);
                reply.StatusText = "Reading the best result";
                await RunTool(reply, "page", "fetch_page", "Read page",
                    "{\n  \"url\": \"https://www.energy.gov/solar\"\n}", "Page read. 2,310 words.", 1300);
                reply.UpdateStep("read", StepStatus.Succeeded, "2,310 words read");

                // 5. Step three writes the answer, which streams into the reply.
                reply.UpdateStep("write", StepStatus.Running, "Writing");
                reply.StatusText = "Writing the summary";
                await Stream(t => reply.Text += t, solar ? SolarAnswer :
                    "Here is a short summary about **" + topic + "**. This sample runs a scripted agent, so the text is a placeholder. " +
                    "Connect your AI service in the PromptRequest event to get a real answer.", 45);
                reply.UpdateStep("write", StepStatus.Succeeded);

                reply.StatusText = null;
                reply.Status = MessageStatus.Complete;
            }
            finally
            {
                running = false;
            }
        }

        // Adds the tool call, lets the permission policy start it, and finishes it after a short delay.
        private static async Task RunTool(TextMessage reply, string id, string name, string display, string args, string result, int ms)
        {
            var call = new ToolCallActivity
            {
                Id = id,
                ToolName = name,
                DisplayName = display,
                Origin = "Research tools",
                SideEffect = ToolSideEffect.ReadOnly,
                Arguments = args,
            };
            reply.AgentActivities.Add(call);
            call.Status = ToolCallStatus.AwaitingApproval;
            await Task.Delay(ms);
            call.Result = result;
            call.Status = ToolCallStatus.Succeeded;
        }

        // Writes the text a few words at a time so it looks like a model writing.
        private static async Task Stream(Action<string> append, string text, int delayMs)
        {
            var words = text.Split(' ');
            for (int i = 0; i < words.Length; i += 3)
            {
                append(string.Join(" ", words.Skip(i).Take(3)) + (i + 3 < words.Length ? " " : string.Empty));
                await Task.Delay(delayMs);
            }
        }

        // Read-only tools run without asking, so the run does not stop for approval.
        private sealed class ReadOnlyAllowedPolicy : IToolPermissionPolicy
        {
            public ToolPermission Evaluate(ToolCallActivity call, AssistAgentMode mode) =>
                call.SideEffect == ToolSideEffect.ReadOnly ? ToolPermission.Allow : ToolPermission.Ask;
        }
    }
}

{% endhighlight %}

{% endtabs %}

![Agent Activity in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_agent_activity.png)

## Display mode

Set `AgentActivityDisplayMode` to choose how much of the activity is visible.

| Value | Behavior |
|-------|----------|
| `Show` | Shows the status, reasoning, plan and tool calls in full. |
| `Summary` | Shows a one-line summary that the user can expand. |
| `Hide` | Hides the activity. A tool call that waits for approval is still shown. |

## Agent modes

An agent mode tells the control what the agent may do. The user picks a mode in the selector in the composer footer. Add the modes to `AgentModes`, set `ShowAgentSelector` to `True`, and bind `SelectedAgentMode`.

`AssistAgentMode.CreateBuiltInModes()` returns the Agent, Ask and Plan modes. Add a mode with `Kind = AgentModeKind.Custom` and `AllowedTools` to limit the tools of an agent. When `EnforceModePolicy` is `True`, the control rejects a tool call that the active mode does not allow.

| Mode kind | Behavior |
|-----------|----------|
| `Agent` | The agent can use every tool. |
| `Ask` | The agent only answers. No tool call is accepted. |
| `Plan` | The agent plans first, and the user approves the plan. |
| `Custom` | The agent can use only the tools in `AllowedTools`. |

You can also change the mode from code with `SelectAgentMode(idOrName)`.

## Activities

| Activity | Purpose |
|----------|---------|
| `ReasoningActivity` | The reasoning text of the agent. |
| `StepActivity` | One step of the plan, with a `Label`, a `Status` and an optional detail. Use `UpdateStep` on the response to change it. |
| `ToolCallActivity` | A tool call. |
| `ActionActivity` | An action that needs the user's permission. |
| `CheckpointActivity` | A named point that the user can restore. |

## Plan approval, actions and checkpoints

* **Plan:** Set `response.PlanState = PlanState.Proposed` after you add the steps. The plan card asks the user to approve, edit or reject the plan. The `ActionResolved` event reports the answer. Call `ResolvePlan(message, approve, reason)` to answer from code.
* **Action:** An `ActionActivity` waits for the user to allow or deny it. Call `ResolveAction(id, allow, reason)` to answer from code.
* **Checkpoint:** A `CheckpointActivity` lets the user restore an earlier state. Call `RestoreCheckpoint(id)` to restore from code.

## Events

| Event | Raised when |
|-------|-------------|
| `AgentStateChanged` | The state of the agent changes. |
| `AgentModeChanging` | The user selects another mode. The event can be canceled. |
| `AgentModeChanged` | The mode has changed. |
| `OrchestrationStateChanged` | The run phase changes, for example from `Streaming` to `AwaitingApproval`. |
| `ActionRequested` | A plan or an action waits for the user. |
| `ActionResolved` | The user answers a plan or an action, or restores a checkpoint. |
| `ExecutionCompleted` | The run ends. |