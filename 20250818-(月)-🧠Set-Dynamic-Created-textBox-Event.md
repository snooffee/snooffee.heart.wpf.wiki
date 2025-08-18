```csharp
public async Task TableControl_DataGridMouseLeftButtonUp(object sender, MouseButtonEventArgs e)
{
    var dataGrid = TableControl.DataGrid;
    if (dataGrid == null) return;

    // Ignore clicks on column index 2
    if (IsClickOnColumn(e.OriginalSource, 2)) return;

    if (dataGrid.SelectedItem is EnvTakasameyasuModel selectedItem)
    {
        // Update header with editable template
        Table2Title.HeaderTemplate = BuildHeaderTemplate(selectedItem);

        // Refresh Table2 data
        await LoadAndBindTable2DataAsync(selectedItem);
    }
}

private DataTemplate BuildHeaderTemplate(EnvTakasameyasuModel selectedItem)
{
    var template = new DataTemplate();

    var stackFactory = new FrameworkElementFactory(typeof(StackPanel));
    stackFactory.SetValue(StackPanel.OrientationProperty, Orientation.Horizontal);

    // Title
    var titleFactory = new FrameworkElementFactory(typeof(TextBlock));
    titleFactory.SetValue(TextBlock.TextProperty, selectedItem.Title + "　　　段数　");
    stackFactory.AppendChild(titleFactory);

    // TextBox (with binding, filters, events)
    var textBoxFactory = CreateDansuTextBoxFactory(selectedItem);
    textBoxFactory.SetValue(FrameworkElement.NameProperty, "DansuTextBox");
    stackFactory.AppendChild(textBoxFactory);

    template.VisualTree = stackFactory;
    return template;
}
```

```csharp
private FrameworkElementFactory CreateDansuTextBoxFactory(EnvTakasameyasuModel selectedItem)
{
    var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));

    // Binding with converter
    textBoxFactory.SetBinding(TextBox.TextProperty, new Binding(nameof(selectedItem.Dansu))
    {
        Source = selectedItem,
        Mode = BindingMode.TwoWay,
        UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged,
        Converter = new EmptyToZeroConverter()
    });

    // Input restrictions
    textBoxFactory.AddHandler(TextBox.PreviewTextInputEvent, new TextCompositionEventHandler(OnPreviewTextInput));
    textBoxFactory.AddHandler(DataObject.PastingEvent, new DataObjectPastingEventHandler(OnPaste));

    // Styling
    textBoxFactory.SetValue(TextBox.WidthProperty, 50.0);

    // Hook Dansu change
    selectedItem.PropertyChanged += (s, e) =>
    {
        if (e.PropertyName == nameof(selectedItem.Dansu))
        {
            UpdateTableDataAsync((int)selectedItem.Dansu, selectedItem);
        }
    };

    textBoxFactory.AddHandler(FrameworkElement.LoadedEvent, new RoutedEventHandler((s, e) =>
    {
        if (s is TextBox tb)
        {
            // Select all if initial value is 0
            if (int.TryParse(tb.Text, out int val) && val == 0)
            {
                tb.Focus();
                tb.SelectAll();
            }

            // Also handle runtime changes
            tb.TextChanged += (_, __) =>
            {
                if (int.TryParse(tb.Text, out int currentVal) && currentVal == 0)
                {
                    tb.SelectAll();
                }
            };
        }
    }));

    return textBoxFactory;
}
```