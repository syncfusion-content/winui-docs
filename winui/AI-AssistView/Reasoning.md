---
layout: post
title: Reasoning in WinUI AI AssistView | Syncfusion®
description: Learn how to show the model's reasoning and set the reasoning effort in the Syncfusion® WinUI AI AssistView (SfAIAssistView) control.
platform: WinUI
control: AI AssistView
documentation: ug
---

# Reasoning in WinUI AI AssistView

Some models think before they answer. The AI AssistView shows this thinking in a collapsible block above the response. The block shows "Thinking" while the reasoning streams, and collapses when the answer starts.

## Before you start

Create a WinUI app and install the Syncfusion.Chat.WinUI NuGet package, as described in [Getting Started](https://help.syncfusion.com/winui/ai-assistview/getting-started). The following sample runs without an AI service. It streams scripted reasoning and answers. Replace `GetChunksAsync` with the stream of your own service.

## Enable reasoning

Set `ShowReasoning` to `True` to show the reasoning block and the reasoning options in the composer. Set `ReasoningEffort` to `Low`, `Medium` or `High` to choose the default effort. The user can change both in the composer.

{% tabs %}

{% highlight xaml tabtitle="MainWindow.xaml" %}

<Window
    x:Class="Reasoning.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:syncfusion="using:Syncfusion.UI.Xaml.Chat">

    <Grid>
        <syncfusion:SfAIAssistView x:Name="chat"
                                   ShowReasoning="True"
                                   ReasoningEffort="Medium"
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

            chats.Add(new TextMessage { Text = message.Text, DateTime = DateTime.Now, Author = chat.CurrentUser });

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
            catch (OperationCanceledException)
            {
                // The user stopped the response, or a newer prompt replaced it.
            }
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

Run the app and select a prompt suggestion. The reasoning streams first, and then the answer.

## Stream the reasoning and the answer

`StreamResponseAsync` reads the chunks of your service. Each `AIResponseChunk` is either `Reasoning` or `Text`. The control puts reasoning chunks in the reasoning block and text chunks in the response.

To control the stream yourself, call `StartReasoning(message)`, `AppendReasoning(message, chunk)` and `CompleteReasoning(message)`.

## Read the user's choice

The `PromptRequest` event reports the effort that the user chose in `e.ReasoningEffort`. Send it to your AI service with the prompt. Set `e.Handled` to `True` because your code sends the prompt.

## Stop

Cancel the token in the `StopResponding` handler. See [Stop Responding](https://help.syncfusion.com/winui/ai-assistview/stop-responding).

![Reasoning in WinUI AI AssistView control](aiassistview_images/winui_aiassistview_reasoning.png)