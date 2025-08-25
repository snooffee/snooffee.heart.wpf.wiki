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

# Revised Code 
```xaml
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
```
```csharp
private RelayCommand<object> _activateDocumentCommand;
public ICommand ActivateDocumentCommand =>
    _activateDocumentCommand ??= new RelayCommand<object>(
        param =>
        {
            if (param is DocumentContent doc)
            {
                // Find the LayoutDocument in AvalonDock that wraps this DocumentContent
                var layoutDoc = DockingManager.Layout.Descendents()
                    .OfType<AvalonDock.Layout.LayoutDocument>()
                    .FirstOrDefault(d => d.Content == doc);

                if (layoutDoc != null)
                {
                    layoutDoc.IsActive = true;

                    // --- Send an automatic mouse click to force content refresh ---
                    var window = Application.Current.MainWindow;
                    if (window != null)
                    {
                        // Simulate a left mouse click at (1,1) relative to the window
                        var pt = new Point(1, 1);
                        var inputElement = window.InputHitTest(pt) as UIElement;
                        if (inputElement != null)
                        {
                            var mouseEventArgs = new MouseButtonEventArgs(Mouse.PrimaryDevice, Environment.TickCount, MouseButton.Left)
                            {
                                RoutedEvent = UIElement.MouseLeftButtonDownEvent,
                                Source = inputElement
                            };
                            inputElement.RaiseEvent(mouseEventArgs);

                            var mouseUpEventArgs = new MouseButtonEventArgs(Mouse.PrimaryDevice, Environment.TickCount, MouseButton.Left)
                            {
                                RoutedEvent = UIElement.MouseLeftButtonUpEvent,
                                Source = inputElement
                            };
                            inputElement.RaiseEvent(mouseUpEventArgs);
                        }
                    }
                }
            }
        },
        param => param is DocumentContent
    );
```
```csharp
using Fw.AvalonDockUtil;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Linq;
using System.Windows;
using System.Windows.Input;
using System.Windows.Markup;

namespace Fw.AvalonDockUtil
{
    public class DocumentContent : INotifyPropertyChanged, IDisposable
    {
        public UIElement DisplayUI { get; set; }

        public event PropertyChangedEventHandler PropertyChanged;
        void RaisePropertyChanged(String prop)
        {
            var tmp = PropertyChanged;
            if (tmp != null)
            {
                tmp(this, new PropertyChangedEventArgs(prop));
            }
        }

        private bool disposed = false;

        public void Dispose()
        {
            Dispose(true);
            GC.SuppressFinalize(this);
        }

        protected virtual void Dispose(bool disposing)
        {
            if (!disposed)
            {
                if (disposing)
                {
                    // マネージドリソースの解放

                }
                // アンマネージドリソースの解放

                disposed = true;
            }
        }
        Guid m_guid;
        public Guid Guid
        {
            get { return m_guid; }
            set
            {
                if (m_guid == value) return;
                m_guid = value;
                RaisePropertyChanged("Guid");
                RaisePropertyChanged("ContentId");
            }
        }

        [ContentProperty]
        public string ContentId
        {
            get { return m_guid.ToString(); }
            set
            {
                var guid = Guid.Parse(value);
                Guid = guid;
            }
        }

        string m_title;
        [ContentProperty]
        public string Title
        {
            get { return m_title; }
            set
            {
                if (m_title == value) return;
                m_title = value;
                RaisePropertyChanged("Title");
            }
        }

        public DocumentContent()
            : this(Guid.NewGuid().ToString())
        {
            Title = "Untitled";
        }

        public DocumentContent(String contentId)
        {
            m_guid = Guid.Parse(contentId);
        }

        private bool _isActive;
        public bool IsActive
        {
            get => _isActive;
            set
            {
                if (_isActive == value) return;
                _isActive = value;
                RaisePropertyChanged(nameof(IsActive));
            }
        }
    }
}

```