---
layout: post
title: Tab Groups and Documents in WinUI DockingManager Control | Syncfusion®
description: Learn how to organize documents and tool windows using tab groups in the Syncfusion® WinUI DockingManager control.
platform: winui
control: DockingManager
documentation: ug
---

# Tab Groups and Documents

The DockingManager control allows multiple tool windows and documents to be organized into tab groups. This helps reduce workspace clutter and provides an efficient way to navigate between related content.

## Create Document Tabs

Document windows are automatically displayed as tabs when multiple panes are configured with the `Document` state.

{% tabs %}
{% highlight xaml %}

<Grid>
    <docking:SfDockingManager>

        <docking:DockPane Header="MainWindow.xaml"
                          DockState="Document">
            <TextBox Text="Main document editor..."
                     AcceptsReturn="True"/>
        </docking:DockPane>

        <docking:DockPane Header="App.xaml"
                          DockState="Document">
            <TextBox Text="Application resources..."
                     AcceptsReturn="True"/>
        </docking:DockPane>

    </docking:SfDockingManager>
</Grid>

{% endhighlight %}

{% highlight c# %}

DockPane documentPane1 = new DockPane()
{
    Header = "MainWindow.xaml",
    DockState = DockState.Document
};

DockPane documentPane2 = new DockPane()
{
    Header = "App.xaml",
    DockState = DockState.Document
};

dockingManager.Panes.Add(documentPane1);
dockingManager.Panes.Add(documentPane2);

{% endhighlight %}
{% endtabs %}

![Document Pane](Images/winui-document.png)

## Create Document Tab Groups

The DockingManager allows the document area to be split into multiple tab groups. This enables users to view and edit multiple documents side by side or stacked vertically.

To create document tab groups:
1. Add a [DocumentSplitContainer](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Docking.DocumentSplitContainer.html) to the [DocumentGroups](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Docking.SfDockingManager.html#Syncfusion_UI_Xaml_Docking_SfDockingManager_DocumentGroups) collection of `SfDockingManager`.
2. Set the [Orientation](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Docking.DocumentSplitContainer.html#Syncfusion_UI_Xaml_Docking_DocumentSplitContainer_Orientation) property of `DocumentSplitContainer` to `Horizontal` or `Vertical`.
3. Add [DocumentTabGroup](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Docking.DocumentTabGroup.html) instances to the `Items` collection of `DocumentSplitContainer`.
4. Add document `DockPane` elements to the `Items` collection of each `DocumentTabGroup`.

The `Orientation` property controls how the tab groups are arranged:
* `Horizontal`: Arranges tab groups side by side.
* `Vertical`: Arranges tab groups stacked top to bottom.

The following example creates three horizontal document tab groups using `DocumentSplitContainer`.

{% tabs %}
{% highlight xaml %}

<Grid>
    <docking:SfDockingManager x:Name="dockingManager">

        <docking:SfDockingManager.DocumentGroups>

            <docking:DocumentSplitContainer Orientation="Horizontal">

                <docking:DocumentTabGroup>
                    <docking:DockPane Header="MainViewModel.cs" DockState="Document">
                        <TextBox Text="ViewModel logic..." AcceptsReturn="True"/>
                    </docking:DockPane>
                </docking:DocumentTabGroup>

                <docking:DocumentSplitContainer Orientation="Vertical">
                    <docking:DocumentTabGroup>
                        <docking:DockPane Header="MainWindow.xaml"
                                DockState="Document">
                            <TextBox Text="Main document editor..."
                            AcceptsReturn="True"/>
                        </docking:DockPane>
                        <docking:DockPane Header="MainWindow.xaml.cs"
                                DockState="Document">
                            <TextBox Text="Main code-behind editor..."
                            AcceptsReturn="True"/>
                        </docking:DockPane>
                    </docking:DocumentTabGroup>

                    <docking:DocumentTabGroup>
                        <docking:DockPane Header="App.xaml"
                                DockState="Document">
                            <TextBox Text="Application resources..."
                            AcceptsReturn="True"/>
                        </docking:DockPane>
                    </docking:DocumentTabGroup>
                </docking:DocumentSplitContainer>
                
            </docking:DocumentSplitContainer>

        </docking:SfDockingManager.DocumentGroups>

    </docking:SfDockingManager>
</Grid>
{% endhighlight %}

{% highlight c# %}

  DocumentSplitContainer rightLeftSplitContainer = new DocumentSplitContainer()
 {
     Orientation = Orientation.Horizontal
 };
 DocumentSplitContainer topBottomSplitContainer = new DocumentSplitContainer()
 {
     Orientation = Orientation.Vertical
 };

 DocumentTabGroup documentTabGroup1 = new DocumentTabGroup();
 DockPane documentPane1 = new DockPane()
 {
     Header = "MainWindow.xaml",
     DockState = DockState.Document,
     Content = new TextBox()
     {
         Text = "Main document editor...",
         AcceptsReturn = true
     }
 };

 DockPane documentPane2 = new DockPane()
 {
     Header = "MainWindow.xaml.cs",
     DockState = DockState.Document,
     Content = new TextBox()
     {
         Text = "Main code-behind editor...",
         AcceptsReturn = true
     }
 };

 documentTabGroup1.Items.Add(documentPane1);
 documentTabGroup1.Items.Add(documentPane2);

 DocumentTabGroup documentTabGroup2 = new DocumentTabGroup();
 DockPane documentPane3 = new DockPane()
 {
     Header = "App.xaml",
     DockState = DockState.Document,
     Content = new TextBox()
     {
         Text = "Application resources...",
         AcceptsReturn = true
     }
 };

 documentTabGroup2.Items.Add(documentPane3);

 DocumentTabGroup documentTabGroup3 = new DocumentTabGroup();
 DockPane documentPane4 = new DockPane()
 {
     Header = "MainViewModel.cs",
     DockState = DockState.Document,
     Content = new TextBox()
     {
         Text = "ViewModel logic...",
         AcceptsReturn = true
     }
 };

 documentTabGroup3.Items.Add(documentPane4);

 topBottomSplitContainer.Items.Add(documentTabGroup1);
 topBottomSplitContainer.Items.Add(documentTabGroup2);
 rightLeftSplitContainer.Items.Add(documentTabGroup3);
 rightLeftSplitContainer.Items.Add(topBottomSplitContainer);

 dockingManager.DocumentGroups.Add(rightLeftSplitContainer);

{% endhighlight %}
{% endtabs %}

![Document Tabgroup](Images/document-tab-grouping.png)

### Runtime Tab Grouping

At runtime, users can manage document tab groups interactively:
* **Drag and drop**: Drag a document tab header over another document tab to display dock hint indicators. Drop onto the left, right, top, or bottom indicator to create a new tab group in that direction.
* **Context menu**: Right-click a document tab header and select **New Horizontal Tab Group** or **New Vertical Tab Group** to move that tab into a new group. Select **Move to Next Tab Group** or **Move to Previous Tab Group** to move the tab between existing groups.

![Document Tabgroup](Images/winui-document-grouping-contextmenu.png)

### Programmatically Split and Merge Document Tabs

The SfDockingManager control provides the [SplitDocumentPane](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Docking.SfDockingManager.html#Syncfusion_UI_Xaml_Docking_SfDockingManager_SplitDocumentPane_Syncfusion_UI_Xaml_Docking_DockPane_Syncfusion_UI_Xaml_Docking_DockPane_Syncfusion_UI_Xaml_Docking_Dock_) and [MergeDocumentPane](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Docking.SfDockingManager.html#Syncfusion_UI_Xaml_Docking_SfDockingManager_MergeDocumentPane_Syncfusion_UI_Xaml_Docking_DockPane_Syncfusion_UI_Xaml_Docking_DockPane_) methods to programmatically organize document tabs into groups at runtime.

**Split Document Tabs**

The `SplitDocumentPane(DockPane pane, DockPane relativeTo, Dock side)` method allows you to move a document tab from an existing `DocumentTabGroup` into a new tab group. The new group is created on the specified side of the group containing the reference pane.

The following example moves the **App.xaml** document tab into a new group positioned to the right of the group containing **MainWindow.xaml**.

{% highlight c# %}

dockingManager.SplitDocumentPane(appPane, mainWindowPane, Dock.Right);

{% endhighlight %}

**Merge Document Tabs**

The `MergeDocumentPane(DockPane newPane, DockPane targetPane)` method allows you to add a document tab to an existing `DocumentTabGroup`. The new pane is inserted into the same group as the specified target pane.

The following example adds the **App.xaml** document tab to the group containing **MainWindow.xaml**.

{% highlight c# %}

dockingManager.MergeDocumentPane(appPane, mainWindowPane);

{% endhighlight %}

## Create Tabbed Groups

Tool windows can be grouped into the same docking region and displayed as tabs. This allows users to switch between related windows without occupying additional layout space.

Use the [TargetNameInTabbedState](https://help.syncfusion.com/cr/winui/Syncfusion.UI.Xaml.Docking.DockPane.html#Syncfusion_UI_Xaml_Docking_DockPane_TargetNameInTabbedState) property to specify the pane with which the current pane should be grouped as a tab.

The following example groups the **Error List** pane with the **Output** pane.

{% tabs %}
{% highlight xaml %}

<Grid>
    <docking:SfDockingManager>

        <docking:DockPane x:Name="OutputPane"
                          Header="Output"
                          DockDirection="Bottom"
                          DockState="Docked">
            <TextBlock Text="Build Output Window"/>
        </docking:DockPane>

        <docking:DockPane Header="Error List"
                          DockDirection="Bottom"
                          DockState="Tabbed"
                          TargetNameInTabbedState="OutputPane">
            <TextBlock Text="Error List Content"/>
        </docking:DockPane>

    </docking:SfDockingManager>
</Grid>

{% endhighlight %}

{% highlight c# %}

DockPane outputPane = new DockPane()
{
    Name = "OutputPane",
    Header = "Output",
    DockDirection = Dock.Bottom,
    DockState = DockState.Docked
};

DockPane errorListPane = new DockPane()
{
    Header = "Error List",
    DockDirection = Dock.Bottom,
    DockState = DockState.Tabbed,
    TargetNameInTabbedState = "OutputPane"
};

dockingManager.Panes.Add(outputPane);
dockingManager.Panes.Add(errorListPane);

{% endhighlight %}
{% endtabs %}

![Document Tabgroup](Images/winui-document-tab-group.png)

N> [View Sample in GitHub](https://github.com/SyncfusionExamples/winui-sfdockingmanager-samples/tree/master/Samples/TabbedGroup)
