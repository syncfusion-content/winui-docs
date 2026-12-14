---
layout: post
title: Skills and Connectors in WinUI AI AssistView | Syncfusion®
description: Learn how to add connectors that give the assistant tools, and skills that act as reusable commands, in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Skills and Connectors in WinUI AI AssistView

* A **connector** gives the assistant a group of tools, such as web search or a world clock. The user turns each connector on or off.
* A **skill** is a reusable command, such as `/summarize`. The user runs it from the composer.

The user opens both lists from the composer. The user can also type `@` to pick a connector, or `/` to pick a skill.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. Replace the scripted reply in `Chat_PromptRequest` with a call to your own service.

## Show skills and connectors

Set `ShowSkillsConnectors` to `True`, and bind the `Connectors` and `Skills` collections.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="SkillsAndConnectors.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   EnableStopResponding="True"
                                   ShowSkillsConnectors="True"
                                   PromptRequest="Chat_PromptRequest"
                                   StopResponding="Chat_StopResponding" />
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Media;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using Windows.UI;

namespace SkillsAndConnectors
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

            chat.Connectors = new ObservableCollection<AssistConnector>
            {
                new AssistConnector
                {
                    Id = "web",
                    Name = "Web search",
                    Initials = "WS",
                    Kind = "OpenAI built-in",
                    Description = "Search the web for current information.",
                    BadgeBackground = new SolidColorBrush(Color.FromArgb(0xFF, 0x10, 0x7C, 0x10)),
                    IsEnabled = false,
                    Tools =
                    {
                        new AssistConnectorTool
                        {
                            Name = "web_search",
                            Description = "Searches the web and returns the top results.",
                            Permission = AssistToolPermission.UseConnectorDefault
                        }
                    }
                },
                new AssistConnector
                {
                    Id = "clock",
                    Name = "World clock",
                    Initials = "WC",
                    Kind = "App function",
                    Description = "Local time in any time zone.",
                    BadgeBackground = new SolidColorBrush(Color.FromArgb(0xFF, 0x00, 0x78, 0xD4)),
                    IsEnabled = true,
                    Tools =
                    {
                        new AssistConnectorTool
                        {
                            Name = "get_local_time",
                            Description = "Current date and time in an IANA time zone, for example Asia/Tokyo.",
                            Permission = AssistToolPermission.AlwaysAllow
                        }
                    }
                }
            };

            chat.Skills = new ObservableCollection<AssistSkill>
            {
                new AssistSkill
                {
                    Name = "Explain simply",
                    Command = "/explain",
                    Description = "Explain a topic for a beginner.",
                    ToolsSummary = "No tools · model only"
                },
                new AssistSkill
                {
                    Name = "Summarize",
                    Command = "/summarize",
                    Description = "Summarize the text in three bullets.",
                    ToolsSummary = "No tools · model only"
                }
            };
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

            // Replace the rest of this method with a call to your AI service.
            // Send the prompt, the enabled connectors and the skill command to the service.
            cancellation = new CancellationTokenSource();
            chat.ShowTypingIndicator = true;
            try
            {
                await Task.Delay(1000, cancellation.Token);

                AssistSkill skill = chat.Skills.FirstOrDefault(s => message.Text.StartsWith(s.Command, StringComparison.OrdinalIgnoreCase));
                string enabled = string.Join(", ", chat.Connectors.Where(c => c.IsEnabled).Select(c => c.Name));

                string text = skill != null
                    ? $"Running the **{skill.Name}** skill."
                    : "Here is a reply from the model.";
                text += $"\n\nEnabled connectors: {(enabled.Length > 0 ? enabled : "none")}.";

                chats.Add(new TextMessage { Author = new Author { Name = "Bot" }, DateTime = DateTime.Now, Text = text });
            }
            catch (OperationCanceledException)
            {
            }
            finally
            {
                chat.ShowTypingIndicator = false;
            }
        }

        private void Chat_StopResponding(object sender, EventArgs e)
        {
            cancellation?.Cancel();
        }
    }
}

{% endhighlight %}

{% endtabs %}

The control does not call a service. In `Chat_PromptRequest`, read `IsEnabled` of each connector and the skill command in the prompt, and send them to your AI service with the prompt.

## Connector properties

| Property | Description |
|----------|-------------|
| `Id` | Unique identifier of the connector. |
| `Name` | Name shown in the list. |
| `Initials` | Letters shown in the badge. |
| `Kind` | A short label that tells where the tools come from. |
| `Description` | One-line description. |
| `BadgeBackground` | Brush of the badge. |
| `IsEnabled` | Turns the connector on or off. |
| `Tools` | The `AssistConnectorTool` items of the connector. Each has a `Name`, a `Description` and a `Permission`, for example `UseConnectorDefault` or `AlwaysAllow`. |

## Skill properties

| Property | Description |
|----------|-------------|
| `Name` | Name shown in the list. |
| `Command` | The text the user types after `/`. |
| `Description` | One-line description. |
| `ToolsSummary` | Short text that tells which tools the skill uses. |

To show skills and connectors together with the conversation list, also set `Conversations` and `ShowNavigationView`. See [History](https://help.syncfusion.com/winui/ai-assistview/history).

![Skills And Connectors in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_skills_and_connectors.png)