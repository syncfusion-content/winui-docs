---
layout: post
title: Response Rendering in WinUI AI AssistView | Syncfusion®
description: Learn how the Syncfusion® WinUI AI AssistView (SfAIAssistView) control streams AI responses and renders Markdown, tables, LaTeX equations and Mermaid diagrams.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Response Rendering in WinUI AI AssistView

The AI AssistView controls how a response appears. It can reveal the text as it is written, which is called streaming. It also draws Markdown, such as tables, lists, code blocks, equations and diagrams.

## Streaming Response

When a response is streamed, the control shows it a few characters at a time, like a model that is still writing. The response toolbar stays hidden until the text is complete.

Two properties of `TextMessage` control streaming:

| Property | Description |
|----------|-------------|
| `IsStreamingEnabled` | Set it to `True` on a response to reveal its text step by step. The default is `False`, and the whole text appears at once. |
| `HasStreamingCompleted` | The control sets it to `True` when the last character is shown. Read it to know whether a response is still being revealed. |

To stream a response, add a `TextMessage` with `IsStreamingEnabled` set to `True` and with the full text in `Text`. The control reveals the text and sets `HasStreamingCompleted` at the end. When the user selects the stop button, the reveal stops and the text stays as it was. See [Stop Responding](https://help.syncfusion.com/winui/ai-assistview/stop-responding).

### Stream a response

The sample streams each response with `StreamResponseAsync`. It first sends the reasoning of the model, and then sends the answer word by word. The control sets `IsStreamingEnabled` on the response and shows the stop button while the text arrives.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="StreamingResponse.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:GettingStarted"
    xmlns:md="using:Syncfusion.UI.Xaml.Markdown"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">
    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat" PromptRequest="Chat_PromptRequest">
        </syncfusion:SfAIAssistView>
    </Grid>
</Window>

{% endhighlight %}

{% highlight c# tabtitle="MainWindow.xaml.cs" %}

using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Syncfusion.UI.Xaml.Chat;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

namespace StreamingResponse
{
    // The thread starts empty. Type a question or select a suggestion and send it: the reply then streams in word by word,
    // with a reasoning summary first. The Stop button is visible while the text is still arriving.
    public sealed partial class MainWindow : Window
    {
        private const string Answer =
            "A good **code review** has three parts:\n\n" +
            "1. **Correctness**: does the change do what it claims, and are edge cases handled?\n" +
            "2. **Readability**: can a new teammate follow it without asking questions?\n" +
            "3. **Tests**: do they fail without the change and pass with it?\n\n" +
            "Keep comments short, explain the reason behind each one, and praise what works well.";
        private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

        public MainWindow()
        {
            this.InitializeComponent();
            chat.Messages = messages;
            chat.Suggestions = new[] { "What makes a good code review?", "How do I write a clear commit message?" };
        }

        private async void Chat_PromptRequest(object sender, PromptRequestEventArgs e)
        {
            e.Handled = true;
            var prompt = e.InputMessage as TextMessage ??
                new TextMessage { Author = user, DateTime = DateTime.Now, Text = ((ITextMessage)e.InputMessage).Text };
            if (!messages.Contains(prompt))
                messages.Add(prompt);
            await Stream();
        }

        private async Task Stream()
        {
            var reply = new TextMessage { Author = bot, DateTime = DateTime.Now, IsStreamingEnabled = true };
            messages.Add(reply);
            await chat.StreamResponseAsync(reply, Chunks());
        }

        private static async IAsyncEnumerable<AIResponseChunk> Chunks([EnumeratorCancellation] CancellationToken ct = default)
        {
            foreach (var line in new[] { "- I will cover what reviewers check first.\n", "- Then I will keep the advice short and practical.\n" })
            {
                yield return new AIResponseChunk(AIResponseChunkKind.Reasoning, line);
                await Task.Delay(500, ct);
            }
            foreach (var word in Answer.Split(' '))
            {
                yield return new AIResponseChunk(AIResponseChunkKind.Text, word + " ");
                await Task.Delay(120, ct);
            }
        }
    }
}

{% endhighlight %}

{% endtabs %}

### Stream chunks from an AI service

Most AI services return the answer in pieces. In the sample, the `Chunks` method stands for such a service. Replace it with the stream of your own service, and return each piece as an `AIResponseChunk` of the kind `Reasoning` or `Text`.

![Streaming response in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_streaming_response.png)

## Markdown Rendering

The AI AssistView shows the text of a response as Markdown. You set no property for this. Your AI service only has to return the right Markdown, and the control draws it.

![Markdown response in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_markdown_response.webp)

### Tables

Write a table with pipes. The second row sets the columns.

```
| Plan  | Price per month | Users |
|-------|-----------------|-------|
| Basic | Free            | 1     |
| Team  | 12 USD          | 10    |
```

### Code blocks

Write the code in a fenced block, and add the language after the first fence.

````
```csharp
var total = items.Sum(i => i.Price);
```
````

### Equations

Write an equation in LaTeX. Use `$...$` for an inline equation. Use `$$...$$` on its own lines for a display equation.

```
The area of a circle is $A = \pi r^2$.

"$$\n\\int_{-\\infty}^{\\infty} e^{-x^2}\\,dx = \\sqrt{\\pi}\n" +
"$$" + "$$\nx = \\frac{-b \\pm \\sqrt{b^2 - 4ac}}{2a}\n" + "$$"
```

### Diagrams

Write a diagram in a fenced code block with the language `mermaid`.

````
```mermaid
flowchart TD
    A[Start] --> B{Condition?}
    B -->|Yes| C[Operation 1]
    B -->|No| D[End]
```
````

### Ask the AI service for this format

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

![Math and Diagrams in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_math_equations.png)