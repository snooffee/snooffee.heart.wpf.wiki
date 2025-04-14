## 🧠 What is `RelayCommand` in WPF?

`RelayCommand` is a **helper class** that implements the `ICommand` interface, and it's used in **MVVM (Model-View-ViewModel)** applications to **bind button clicks (or any command actions) to methods in your ViewModel** — without using code-behind.

---

### ✅ Why Use `RelayCommand`?

In WPF, `Button`, `MenuItem`, `CheckBox`, etc., have a `Command` property. To react to user actions in a clean MVVM way, you use a `RelayCommand` like this:

```xaml
<Button Content="Save" Command="{Binding SaveCommand}" />
```

In your ViewModel:

```csharp
public RelayCommand<object> SaveCommand { get; }

public MyViewModel()
{
    SaveCommand = new RelayCommand<object>(_ => SaveData());
}

private void SaveData()
{
    // Save logic here
}
```

---

### 🧩 How `RelayCommand` Works:

1. **Implements `ICommand`**: So it can be used for WPF commands.
2. **Takes an `Action<T>`**: Defines what to do when the command is executed.
3. **Optional `Func<T, bool>`**: Allows enabling/disabling a button (`CanExecute`).
4. **CanExecuteChanged**: Notifies WPF to re-check if a button should be enabled/disabled.

---

### 🔁 Real-World Example:

#### XAML:
```xaml
<Button Content="Delete" Command="{Binding DeleteCommand}" />
```

#### ViewModel:
```csharp
public RelayCommand<object> DeleteCommand { get; }

public MyViewModel()
{
    DeleteCommand = new RelayCommand<object>(_ => Delete(), _ => CanDelete);
}

public bool CanDelete => SelectedItem != null;

private void Delete()
{
    // Delete logic
}
```

When `SelectedItem` is `null`, the button becomes disabled automatically.

---

### TL;DR

| 📝 Use Case | ✅ RelayCommand Helps With |
|------------|----------------------------|
| Execute a method when button is clicked | ✅ Yes |
| Enable/Disable button based on condition | ✅ Yes |
| Clean MVVM without code-behind | ✅ Yes |
| Custom command logic | ✅ Yes |

---

## 🔔 What's Causing the Warning?

The compiler warning:

```
CS0067: The event 'RelayCommand<T>.CanExecuteChanged' is never used
```

is triggered **because the `CanExecuteChanged` event is declared**, but **no code outside this class subscribes to it**, and **it's not connected to WPF's `CommandManager`**, which automatically handles UI updates for command execution state.

---

### ✅ How to Fix It (Recommended in WPF)

To make your command behave properly in WPF and avoid the warning, you should **hook up `CanExecuteChanged` to `CommandManager.RequerySuggested`** like this:

### 🔧 Modified `RelayCommand<T>` (with full comments)

```csharp
using System;
using System.Windows.Input;

namespace Fw.StaticMenu.DynamicMenuItem.ViewModels
{
    public class RelayCommand<T> : ICommand
    {
        private readonly Action<T> _execute;
        private readonly Func<T, bool> _canExecute;

        public RelayCommand(Action<T> execute, Func<T, bool> canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public bool CanExecute(object parameter)
        {
            return _canExecute == null || (parameter is T model && _canExecute(model));
        }

        public void Execute(object parameter)
        {
            if (parameter is T model)
            {
                _execute(model);
            }
            else
            {
                throw new InvalidCastException($"RelayCommand<{typeof(T).Name}>: Unable to cast parameter of type '{parameter?.GetType().Name}' to '{typeof(T).Name}'.");
            }
        }

        // Connect CanExecuteChanged to WPF CommandManager
        public event EventHandler CanExecuteChanged
        {
            add => CommandManager.RequerySuggested += value;
            remove => CommandManager.RequerySuggested -= value;
        }

        // Call this method manually if needed to refresh the UI
        public void RaiseCanExecuteChanged()
        {
            CommandManager.InvalidateRequerySuggested();
        }
    }
}
```

---