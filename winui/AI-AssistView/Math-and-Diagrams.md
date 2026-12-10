---
layout: post
title: Math and Diagrams in WinUI AI AssistView | Syncfusion®
description: Learn how the Syncfusion® WinUI AI AssistView (SfAIAssistView) control draws LaTeX equations and Mermaid diagrams in AI responses.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Math and Diagrams in WinUI AI AssistView

The markdown viewer inside the AI AssistView draws LaTeX equations and Mermaid diagrams that appear in a response. You set no property for this. Your AI service only has to return the right Markdown.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. It replies to the two suggestions with a response that contains equations and a diagram. Replace the scripted reply in `Chat_PromptRequest` with a call to your own service.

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
                                   PromptRequest="Chat_PromptRequest"
                                   StopResponding="Chat_StopResponding" />
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.ObjectModel;
using System.Threading;
using System.Threading.Tasks;

namespace GettingStarted
{
    public sealed partial class MainWindow : Window
    {
        private const string Equations =
            "The area of a circle is $A = \\pi r^2$.\n\n" +
            "The Gaussian integral and the quadratic formula are display equations:\n\n" +
            "$$\n\\int_{-\\infty}^{\\infty} e^{-x^2}\\,dx = \\sqrt{\\pi}\n$$\n\n" +
            "$$\nx = \\frac{-b \\pm \\sqrt{b^2 - 4ac}}{2a}\n$$";

        private const string Diagram =
            "Here is the flow of a login request:\n\n" +
            "```mermaid\nflowchart TD\n    A[Start] --> B{Valid password?}\n    B -->|Yes| C[Open the app]\n    B -->|No| D[Show an error]\n```";

        private readonly ObservableCollection<object> chats = new ObservableCollection<object>();
        private CancellationTokenSource cancellation;

        public MainWindow()
        {
            this.InitializeComponent();

            chat.CurrentUser = new Author { Name = "John" };
            chat.Messages = chats;
            chat.PromptSuggestions = new ObservableCollection<string>
            {
                "Show the area of a circle and the quadratic formula",
                "Draw a flowchart of a login request"
            };
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            if (e.InputMessage is not ITextMessage message || string.IsNullOrWhiteSpace(message.Text))
                return;

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

            // Replace the rest of this method with a call to your AI service.
            // The service must return LaTeX and mermaid code blocks in the formats shown above.
            cancellation = new CancellationTokenSource();
            chat.ShowTypingIndicator = true;
            try
            {
                await Task.Delay(1000, cancellation.Token);
                string text = message.Text.Contains("flowchart", StringComparison.OrdinalIgnoreCase) ? Diagram : Equations;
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

For the suggestions and stop features, see [Suggestions](https://help.syncfusion.com/winui/ai-assistview/suggestions) and [Stop Responding](https://help.syncfusion.com/winui/ai-assistview/stop-responding).

## Equations

Write an equation in LaTeX. Use `$...$` for an inline equation. Use `$$...$$` on its own lines for a display equation.

```
The area of a circle is $A = \pi r^2$.

$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$
```

Use one `$$` block for each equation line instead of `\\` line breaks.

## Diagrams

Write a diagram in a fenced code block with the language `mermaid`.

````
```mermaid
flowchart TD
    A[Start] --> B{Condition?}
    B -->|Yes| C[Operation 1]
    B -->|No| D[End]
```
````

## Ask the AI service for this format

Add an instruction to the system prompt so that the service returns equations and diagrams in this format.

{% tabs %}

{% highlight c# %}

private const string SystemPrompt =
    "Use a fenced code block with the language `mermaid` for diagrams.\n" +
    "For math use LaTeX: $...$ for inline equations and $$...$$ on its own lines for display equations.\n" +
    "Write each LaTeX command with a single backslash. " +
    "Use a separate $$ block per equation line instead of \\\\ line breaks.";

{% endhighlight %}

{% endtabs %}