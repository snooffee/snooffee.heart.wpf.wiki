```xaml
<Menu x:Name="MainMenu" Grid.Row="0">
    <!-- ... -->
    <MenuItem Header="ウィンドウ">
        <!-- ... -->
        <MenuItem Header="ウィンドウ選択" ItemsSource="{Binding Documents}">
            <MenuItem.ItemTemplate>
                <DataTemplate>
                    <MenuItem
                        Header="{Binding Title}"
                        Command="{Binding DataContext.ActivateDocumentCommand, ElementName=MainMenu}"
                        CommandParameter="{Binding}" />
                </DataTemplate>
            </MenuItem.ItemTemplate>
        </MenuItem>
    </MenuItem>
</Menu>

```

```csharp
// ViewModel
private RelayCommand<object> _activateDocumentCommand;
public ICommand ActivateDocumentCommand =>
    _activateDocumentCommand ??= new RelayCommand<object>(
        param =>
        {
            var doc = param as Display2DDocument;
            if (doc == null) return;
            DockingManager.ActiveContent = doc;
        },
        param => param is Display2DDocument
    );
```