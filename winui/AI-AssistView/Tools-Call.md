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

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. It simulates two tools, a calendar check and a reminder. Replace the simulated work with your own tools.

## Add the control

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="GettingStarted.MainWindow"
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
                                   AgentActivityDisplayMode="Show"
                                   InputPlaceholderText="Ask anything..."
                                   PromptRequest="Chat_PromptRequest"
                                   ToolApprovalResolved="Chat_ToolApprovalResolved">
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

namespace GettingStarted
{
    // Type "Remind me tomorrow at 9:00 to call the dentist." and send it. The assistant then
    // checks the calendar (a read-only tool that finishes by itself) and asks for approval to create the reminder
    // (a tool that writes data). Approve or deny it to show the result.
    public sealed partial class MainWindow : Window
    {
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();
        private Author user;
        private Author bot;
        private TextMessage reply;
        private bool running;

        public MainWindow()
        {
            this.InitializeComponent();

            user = (Author)root.Resources["User"];
            bot = (Author)root.Resources["Bot"];
            ((ReplySelector)root.Resources["ReplySelector"]).Chat = chat;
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

Run the app, type `Remind me tomorrow at 9:00 to call the dentist.` and send it. The `check_calendar` tool is read-only and runs at once. The `create_reminder` tool writes data, so an approval card appears. Approve or deny it to see the result.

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

![Tools Call in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_toolscall.png)