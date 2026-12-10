---
layout: post
title: Tools Call in WinUI AI AssistView | Syncfusion®
description: Learn how to show tool calls, ask the user to approve them, and edit tool arguments in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Tools Call in WinUI AI AssistView

An AI agent can call tools, such as a note search or a file writer. The AI AssistView shows each tool call inside the response. A call that can change data waits on an approval card, so the user decides before the tool runs.

Your application adds a `ToolCallActivity` to the `AgentActivities` collection of the response and updates its `Status` as the tool runs.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. It simulates two tools. Replace the simulated work with your own tools.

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
                                   ToolPermissionMode="Auto"
                                   AllowToolArgumentEditing="True"
                                   AgentActivityDisplayMode="Show"
                                   PromptRequest="Chat_PromptRequest"
                                   ToolApprovalResolved="Chat_ToolApprovalResolved"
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
using System.Diagnostics;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

namespace ToolsCall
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

        // Raised when the user, your code or a policy answers a tool call.
        private void Chat_ToolApprovalResolved(object sender, ToolApprovalResolvedEventArgs e)
        {
            Debug.WriteLine($"{e.ToolCall.ToolName}: {e.Decision} ({e.Cause})");
        }

        private void Chat_StopResponding(object sender, EventArgs e)
        {
            cancellation?.Cancel();
        }

        private async IAsyncEnumerable<AIResponseChunk> RunAsync(TextMessage response, [EnumeratorCancellation] CancellationToken token)
        {
            // A read-only tool. In Auto mode the control may run it without asking.
            bool found = await RunToolAsync(response, new ToolCallActivity
            {
                Id = "search",
                ToolName = "search_notes",
                DisplayName = "Search notes",
                Origin = "Notes",
                SideEffect = ToolSideEffect.ReadOnly,
                Arguments = "{\n  \"query\": \"quarterly report\"\n}"
            }, "3 notes found.", token);

            // A tool that changes data. The approval card lets the user edit the arguments first.
            bool saved = found && await RunToolAsync(response, new ToolCallActivity
            {
                Id = "save",
                ToolName = "write_file",
                DisplayName = "Write file",
                Description = "Saves the report to disk.",
                Origin = "Local files",
                SideEffect = ToolSideEffect.Write,
                Arguments = "{\n  \"path\": \"report.txt\"\n}",
                ApprovalReason = "The tool changes a file on this device."
            }, "File saved.", token);

            string text = saved ? "I found three notes and saved the report to **report.txt**."
                                : "I did not finish, because a tool call was not allowed.";
            foreach (string chunk in Chunks(text))
            {
                response.Text += chunk;
                await Task.Delay(45, token);
            }

            yield break;
        }

        // Adds the call to the response and waits for the control to run, or to deny, the call.
        private static async Task<bool> RunToolAsync(TextMessage response, ToolCallActivity call, string result, CancellationToken token)
        {
            response.AgentActivities.Add(call);
            call.Status = ToolCallStatus.AwaitingApproval;

            while (call.Status == ToolCallStatus.AwaitingApproval)
            {
                await Task.Delay(100, token);
            }

            if (call.Status != ToolCallStatus.Running)
                return false;

            await Task.Delay(1200, token);
            call.Result = result;
            call.Status = ToolCallStatus.Succeeded;
            return true;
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

Run the app and send a prompt. The `search_notes` tool is read-only and runs at once. The `write_file` tool changes a file, so an approval card appears. The user can edit the arguments, approve, or deny.

## How a call runs

1. Add the `ToolCallActivity` to `response.AgentActivities`.
2. Set `Status` to `AwaitingApproval`.
3. The control decides. It sets `Running` when the call may run, leaves `AwaitingApproval` while it waits for the user, or sets `Denied`.
4. When the status is `Running`, run the tool, and then set `Result` and `Status = Succeeded`. Use `ErrorMessage` and `Failed` when the tool fails.

`Status` uses these values: `StreamingArguments`, `Pending`, `AwaitingApproval`, `Running`, `Succeeded`, `Failed`, `Denied`, `Cancelled` and `Interrupted`.

## Permission mode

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

## Edit arguments

Set `AllowToolArgumentEditing` to `True` to let the user edit the arguments on the approval card before approving. Read the edited text from `call.Arguments` after the status changes to `Running`, or from `ToolApprovalResolvedEventArgs.EditedArguments` in the `ToolApprovalResolved` event.

## Approve or deny from code

| Member | Description |
|--------|-------------|
| `ApproveToolCall(id)` | Approves one call. |
| `DenyToolCall(id, reason)` | Denies one call. |
| `ResolveToolCalls(ids, decision, reason)` | Answers several calls at once. |
| `HasPendingApproval` | `True` while a call waits for an answer. |
| `AlwaysAllowedTools` | The tools that the user allowed always. |
| `RevokeAlwaysAllow(origin, toolName)` | Removes a tool from that list. |

## Events

| Event | Raised when |
|-------|-------------|
| `ToolApprovalRequested` | A call starts to wait for approval. |
| `ToolApprovalResolved` | The user, your code or a policy answers a call. `Cause` is `User`, `Programmatic`, `AlwaysAllowed` or `Policy`. |
| `ToolExecutionChanged` | The status of a call changes. |