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

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply with a call to your own service and pass the selected agent's identifier with the request.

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
 
    <Grid Background="#F3F3F3" RequestedTheme="Light">
 
        <syncfusion:SfAIAssistView
            x:Name="chat"
            Margin="24"
            MaxWidth="1100"
            Background="#F3F3F3"
            ShowAgentSelector="True"
            PromptRequest="Chat_PromptRequest" />
 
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
 
        private readonly Author user = new Author { Name = "John" };
        private readonly Author bot = new Author { Name = "Bot" };
 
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
 
            chat.ShowTypingIndicator = false;
 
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

Run the app and select the agent button in the input box. The list shows the available built-in agent modes. The Plan agent is selected by default. Select another agent to change the active mode for subsequent prompts.

![Agent selector in WinUI AI AssistView control](aiassistview_images/winui-aiassistview-agent-selector.webp)

## Agent Activity in WinUI AI AssistView

An AI agent often does more than write text. It reasons, follows a plan, calls tools, asks to run actions and marks checkpoints. The AI AssistView shows this work inside the response, so the user can see what the agent did and step in when it needs approval.

Your application fills the `AgentActivities` collection of the response `TextMessage`. The control draws each activity and raises events when the run changes state.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample then runs without further setup. It plays a scripted agent run, so no AI service is needed. Replace the scripted run with calls to your own agent.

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
        private Author user;
        private Author bot;
        private bool running;

        public MainWindow()
        {
            this.InitializeComponent();

            user = (Author)root.Resources["User"];
            bot = (Author)root.Resources["Bot"];
            ((ReplySelector)root.Resources["ReplySelector"]).Chat = chat;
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

![Agent Activity in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_agent_activity.png)

Run the app, type `Research how solar panels work.` and send it. The response shows the reasoning, a plan with three steps, and a search tool and a page-read tool that run inside the steps. Then the answer streams in.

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