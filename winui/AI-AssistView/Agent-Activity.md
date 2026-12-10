---
layout: post
title: Agent Activity in WinUI AI AssistView | Syncfusion®
description: Learn how to show agent activity, agent modes, plans, tool calls and approvals in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Agent Activity in WinUI AI AssistView

An AI agent often does more than write text. It reasons, follows a plan, calls tools, asks to run actions and marks checkpoints. The AI AssistView shows this work inside the response, so the user can see what the agent did and step in when it needs approval.

Your application fills the `AgentActivities` collection of the response `TextMessage`. The control draws each activity and raises events when the run changes state.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample then runs without further setup. It plays a scripted agent run, so no AI service is needed. Replace the scripted run with calls to your own agent.

## Add the control

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   EnableStopResponding="True"
                                   AgentActivityDisplayMode="Show"
                                   ShowAgentSelector="True"
                                   EnforceModePolicy="True"
                                   PromptRequest="Chat_PromptRequest"
                                   ActionResolved="Chat_ActionResolved"
                                   StopResponding="Chat_StopResponding" />
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

namespace AgentActivity
{
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();
        private CancellationTokenSource cancellation;
        private TaskCompletionSource<bool> planAnswer;

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = chats;

            // Agent, Ask and Plan are the built-in modes.
            var modes = new ObservableCollection<AssistAgentMode>(AssistAgentMode.CreateBuiltInModes());

            // The Researcher is a custom agent that may use two tools only.
            modes.Add(new AssistAgentMode
            {
                Id = "researcher",
                DisplayName = "Researcher",
                Description = "Searches and reads sources. It cannot change anything.",
                Kind = AgentModeKind.Custom,
                AllowedTools = new List<string> { "web_search", "fetch_page" }
            });

            chat.AgentModes = modes;
            chat.SelectedAgentMode = modes[0];
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

            cancellation = new CancellationTokenSource();
            var token = cancellation.Token;

            var response = new TextMessage
            {
                Author = new Author { Name = "Bot" },
                DateTime = DateTime.Now,
                Text = string.Empty,
                Status = MessageStatus.Streaming,
                IsStreamingEnabled = true
            };
            chats.Add(response);

            try
            {
                await chat.StreamResponseAsync(response, RunAsync(response, token), token);
                response.Status = MessageStatus.Complete;
            }
            catch (OperationCanceledException)
            {
                response.Status = MessageStatus.Stopped;
            }
        }

        // The user answered a plan or an action, or restored a checkpoint.
        private void Chat_ActionResolved(object sender, ActionResolvedEventArgs e)
        {
            if (e.Kind == AgentActionKind.PlanApproval)
                planAnswer?.TrySetResult(e.Approved);
        }

        private void Chat_StopResponding(object sender, EventArgs e)
        {
            cancellation?.Cancel();
        }

        // The control shows each activity that is added to AgentActivities.
        private async IAsyncEnumerable<AIResponseChunk> RunAsync(TextMessage response, [EnumeratorCancellation] CancellationToken token)
        {
            // 1. Reasoning
            response.StatusText = "Thinking";
            var thought = new ReasoningActivity { State = ReasoningActivityState.Streaming, IsExpanded = true };
            response.AgentActivities.Add(thought);
            foreach (string chunk in Chunks("The user wants a short report. I will search for sources, then write the summary."))
            {
                thought.Text += chunk;
                await Task.Delay(70, token);
            }
            thought.State = ReasoningActivityState.Complete;
            thought.IsExpanded = false;

            // 2. Plan
            response.PlanTitle = "Research report";
            response.AgentActivities.Add(new StepActivity { Id = "search", Label = "Search for sources", Status = StepStatus.Pending });
            response.AgentActivities.Add(new StepActivity { Id = "write", Label = "Write the summary", Status = StepStatus.Pending });

            if (chat.SelectedAgentMode?.Kind == AgentModeKind.Plan)
            {
                planAnswer = new TaskCompletionSource<bool>(TaskCreationOptions.RunContinuationsAsynchronously);
                response.PlanState = PlanState.Proposed;
                response.StatusText = "Waiting for your approval of the plan";
                using (token.Register(() => planAnswer.TrySetCanceled()))
                {
                    if (!await planAnswer.Task)
                    {
                        response.Text = "I did not start. You rejected the plan.";
                        yield break;
                    }
                }
            }

            // 3. Step with a tool call
            response.UpdateStep("search", StepStatus.Running);
            response.StatusText = "Searching the web";
            var call = new ToolCallActivity
            {
                Id = "web",
                ToolName = "web_search",
                DisplayName = "Search the web",
                Origin = "Research tools",
                SideEffect = ToolSideEffect.ReadOnly,
                Arguments = "{\n  \"query\": \"how solar panels work\"\n}"
            };
            response.AgentActivities.Add(call);

            // The control decides: it runs the call, asks the user, or denies it, for example in Ask mode.
            call.Status = ToolCallStatus.AwaitingApproval;
            while (call.Status == ToolCallStatus.AwaitingApproval)
            {
                await Task.Delay(100, token);
            }

            if (call.Status != ToolCallStatus.Running)
            {
                response.UpdateStep("search", StepStatus.Skipped, "The tool was not allowed");
                response.UpdateStep("write", StepStatus.Skipped);
                response.Text = "I could not search the web, so I stopped here.";
                yield break;
            }

            await Task.Delay(1200, token);
            call.Result = "12 results. Best match: Solar Photovoltaic Technology Basics.";
            call.Status = ToolCallStatus.Succeeded;
            response.UpdateStep("search", StepStatus.Succeeded, "12 sources found");

            // 4. Answer
            response.UpdateStep("write", StepStatus.Running, "Writing");
            response.StatusText = "Writing the summary";
            foreach (string chunk in Chunks("A solar panel is a set of **photovoltaic cells**. Sunlight frees electrons in the silicon, and that flow is direct current."))
            {
                response.Text += chunk;
                await Task.Delay(45, token);
            }
            response.UpdateStep("write", StepStatus.Succeeded);
            response.StatusText = null;
        }

        private static IEnumerable<string> Chunks(string text)
        {
            string[] words = text.Split(' ');
            for (int i = 0; i < words.Length; i += 3)
            {
                yield return string.Join(" ", words.Skip(i).Take(3)) + (i + 3 < words.Length ? " " : string.Empty);
            }
        }
    }
}

{% endhighlight %}

{% endtabs %}

Run the app and send a prompt. The response shows the reasoning, the plan steps and a tool call. Select the **Plan** mode in the composer to see the plan approval card, or the **Ask** mode to see a tool call that the mode does not allow.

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
| `ToolCallActivity` | A tool call. See [Tools Call](https://help.syncfusion.com/winui/ai-assistview/tools-call). |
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