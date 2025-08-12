**Fix slow dropdown caused by clearing DisplayMemberPath & inefficient ItemsSource setting**

## 🔥 Why does your ComboBox dropdown become slow?

When you do this in your WPF ComboBox code:

```csharp
SharedComboBox.ClearValue(System.Windows.Controls.ComboBox.DisplayMemberPathProperty);
SharedComboBox.DisplayMemberPath = null;

if (SharedComboBox.ItemsSource != actions)
{
    SharedComboBox.ItemsSource = actions;
}
```

* **Problem #1:** Clearing `DisplayMemberPath` and setting it to `null` forces WPF to re-evaluate and regenerate UI elements, causing lag.
* **Problem #2:** Setting `ItemsSource` without proper checks or changing the structure dynamically also causes redraw delays.
* This results in **very slow dropdown opening**, especially when switching between different sets of items!

---

## 🚀 How to fix it: Keep `DisplayMemberPath` fixed + wrap strings in a simple object

### Step 1️⃣ Create a wrapper class

```csharp
public class StringWrapper
{
    public string Name { get; }
    public StringWrapper(string name) => Name = name;
    public override string ToString() => Name;
}
```

---

### Step 2️⃣ Wrap your string list into `ObservableCollection<StringWrapper>`

```csharp
var wrappedActions = new ObservableCollection<StringWrapper>(
    actions.Select(a => new StringWrapper(a))
);
```

---

### Step 3️⃣ Always set `DisplayMemberPath` to `"Name"`

```csharp
SharedComboBox.DisplayMemberPath = "Name";
```

---

### Step 4️⃣ Set the ItemsSource only if it changed

```csharp
if (SharedComboBox.ItemsSource != wrappedActions)
{
    SharedComboBox.ItemsSource = wrappedActions;
}
```

---

# 🧰 Example full method for child ComboBox dropdown (before)

```csharp
// Slow, resetting DisplayMemberPath to null
SharedComboBox.ClearValue(System.Windows.Controls.ComboBox.DisplayMemberPathProperty);
SharedComboBox.DisplayMemberPath = null;

if (SharedComboBox.ItemsSource != actions)
{
    SharedComboBox.ItemsSource = actions;
}
```

# ⚡️ Improved version (fast & smooth)

```csharp
var wrappedActions = new ObservableCollection<StringWrapper>(
    actions.Select(a => new StringWrapper(a))
);

if (SharedComboBox.ItemsSource != wrappedActions)
{
    SharedComboBox.ItemsSource = wrappedActions;
}

SharedComboBox.DisplayMemberPath = "Name"; // keep this always set
```

---

## 🎨 WPF Popup + ComboBox XAML setup (unchanged)

```xml
<Popup x:Name="SharedPopup"
       Placement="Bottom"
       StaysOpen="False"
       AllowsTransparency="True"
       PopupAnimation="Fade"
       Focusable="False">
    <Border Background="White" BorderBrush="Gray" BorderThickness="1" SnapsToDevicePixels="True" CornerRadius="2">
        <ComboBox x:Name="SharedComboBox"
                  VirtualizingStackPanel.IsVirtualizing="True"
                  VirtualizingStackPanel.VirtualizationMode="Standard"
                  ScrollViewer.IsDeferredScrollingEnabled="True"
                  Width="250"
                  MinHeight="28"
                  SelectionChanged="SharedComboBox_SelectionChanged"
                  KeyboardNavigation.TabNavigation="Once" />
    </Border>
</Popup>
```

---

# 🎯 Why this solution works so well

| Action                              | Effect                                                           |
| ----------------------------------- | ---------------------------------------------------------------- |
| **Keep DisplayMemberPath fixed**    | WPF doesn't rebuild the UI template unnecessarily, avoiding lag. |
| **Wrap strings in StringWrapper**   | You maintain consistent data types with `Name` property.         |
| **Set ItemsSource only if changed** | Avoids reloading items and UI redraw if not needed.              |

---

# 🔥 Extra Tips for super smooth ComboBox dropdown

* Enable virtualization for long lists (already done in your XAML with `VirtualizingStackPanel.IsVirtualizing="True"`).
* Use deferred scrolling (`ScrollViewer.IsDeferredScrollingEnabled="True"`) so UI updates are smooth.
* Avoid unnecessary clearing/resetting of bindings or templates in the dropdown code.

---

# 🔥 Detail Explanation on How to fix it: Keep `DisplayMemberPath` fixed + wrap strings in a simple object


## Step 1️⃣: Create a wrapper class

### What is it?

When your ComboBox is supposed to show a list of strings as the dropdown items, you might think you can just set the `ItemsSource` directly to a `List<string>` or `ObservableCollection<string>`. That usually works fine. But when you also set `DisplayMemberPath`, and then try to clear or reset it dynamically, WPF can get confused and slow down because it tries to recreate UI elements repeatedly.

### The solution:

Create a small **wrapper class** that contains the string as a property. This way:

* Your ComboBox always works with an **object** list, not raw strings.
* You can always set `DisplayMemberPath = "Name"` (or your property name).
* WPF’s internal binding logic becomes more efficient and consistent.

### The code:

```csharp
public class StringWrapper
{
    // This property is what DisplayMemberPath will show
    public string Name { get; }

    // Constructor to set the name
    public StringWrapper(string name) => Name = name;

    // Override ToString() so if you forget DisplayMemberPath, string still shows correctly
    public override string ToString() => Name;
}
```

---

### Why this works?

* **`Name` property** is a stable "display" property.
* The ComboBox’s data template can always expect an object with a `Name` property, making the visual tree more stable.
* The ToString override is a fallback to avoid blank display if `DisplayMemberPath` is unset.

---

## Step 2️⃣: Wrap your string list into `ObservableCollection<StringWrapper>`

### What to do?

Your original action list is something like:

```csharp
ObservableCollection<string> actions = new ObservableCollection<string> { "Action1", "Action2", ... };
```

To use the wrapper, convert each string into a `StringWrapper` object.

### How?

Use LINQ `.Select()` to project each string into a `StringWrapper`, then put all into an `ObservableCollection`:

```csharp
var wrappedActions = new ObservableCollection<StringWrapper>(
    actions.Select(a => new StringWrapper(a))
);
```

* `.Select(a => new StringWrapper(a))` transforms each string `a` into a `StringWrapper` object.
* `ObservableCollection<StringWrapper>(...)` makes it observable for UI updates.
* This new collection is what you assign to `ComboBox.ItemsSource`.

### Why wrap every time?

This ensures the ComboBox’s ItemsSource is always the same type (`StringWrapper`), so WPF does not need to rebuild UI templates because of type changes or inconsistent data.

---

## Step 3️⃣: Always set `DisplayMemberPath = "Name"`

### What is `DisplayMemberPath`?

* It's a **string property name** that tells WPF **which property to show as text** in the ComboBox dropdown and the selected item.
* Since we wrap strings in `StringWrapper` which has a property called `Name`, we set:

```csharp
SharedComboBox.DisplayMemberPath = "Name";
```

---

### Why "always set it"?

* If you clear or set this property dynamically, WPF triggers **template regeneration** internally.
* This is a **very expensive operation** and causes UI freezing/slowness.
* Keeping `DisplayMemberPath` fixed and **not clearing it** means WPF optimizes drawing, and your ComboBox dropdown opens fast every time.

---

### Summary of this step:

* Set `DisplayMemberPath` once and do not clear/reset it later.
* Bind your data to objects with the property name matching `DisplayMemberPath`.
* Avoid doing things like `SharedComboBox.DisplayMemberPath = null` or clearing it, which causes lag.

---

# 🎉 Result:

* Stable object list in ItemsSource (`ObservableCollection<StringWrapper>`)
* Fixed DisplayMemberPath ("Name")
* Fast ComboBox dropdown open and smooth UI experience

---

# Bonus: Visual analogy

| Without Wrapper & resetting DisplayMemberPath                 | With Wrapper & fixed DisplayMemberPath                       |
| ------------------------------------------------------------- | ------------------------------------------------------------ |
| ComboBox sees raw strings, switches templates, causes redraws | ComboBox sees stable objects with fixed property for display |
| UI freezes for 1+ seconds when dropdown opens                 | Dropdown instantly opens without freezing                    |

---

# 🥔Final code
```csharp
private void ParentTextBox_PreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    var tb = sender as TextBox;
    if (tb == null) return;

    e.Handled = true; // we handle the click to show popup
    _activeTextBox = tb;
    _activeRow = tb.DataContext as MenuBinding;
    _activeIsParentColumn = true;

    // lazy-load or set the items for the combo
    SharedComboBox.DisplayMemberPath = "Name"; // show MenuItemData.Name
    if (SharedComboBox.ItemsSource != _activeRow?.ParentMenus)
    {
        SharedComboBox.ItemsSource = _activeRow?.ParentMenus;
    }

    OpenPopupUnderTextBox(tb);
}
private void ChildTextBox_PreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    if (sender is not TextBox tb) return;

    e.Handled = true;
    _activeTextBox = tb;
    _activeRow = tb.DataContext as MenuBinding;
    _activeIsParentColumn = false;

    if (_activeRow == null) return;

    var parentName = _activeRow.SelectedParent;
    if (string.IsNullOrEmpty(parentName) || _parentActionsLookup == null)
        return;

    if (!_parentActionsLookup.TryGetValue(parentName, out var actions) || actions == null)
        return;

    // Set DisplayMemberPath only once or when needed (comment out if unnecessary)
    //SharedComboBox.ClearValue(System.Windows.Controls.ComboBox.DisplayMemberPathProperty);
    //SharedComboBox.DisplayMemberPath = null;

    // Set ItemsSource only if different
    //if (SharedComboBox.ItemsSource != actions)
    //{
    //    SharedComboBox.ItemsSource = actions;
    //}

    // Wrap strings so DisplayMemberPath = "Name" still works and no slowdown
    var wrappedActions = new ObservableCollection<StringWrapper>(actions.Select(a => new StringWrapper(a)));

    if (SharedComboBox.ItemsSource != wrappedActions)
    {
        SharedComboBox.ItemsSource = wrappedActions;
    }

    SharedComboBox.DisplayMemberPath = "Name";  // keep always set

    OpenPopupUnderTextBox(tb);
}




// Open the Popup placed under the provided TextBox
private void OpenPopupUnderTextBox(TextBox textBox)
{
    if (textBox == null) return;

    SharedPopup.PlacementTarget = textBox;
    SharedPopup.Placement = PlacementMode.Bottom;
    SharedPopup.HorizontalOffset = 0;
    SharedPopup.VerticalOffset = 0;

    // Set width before opening
    SharedComboBox.Width = Math.Max(textBox.ActualWidth, 120);

    // Use Dispatcher to delay opening popup
    if (!SharedPopup.IsOpen)
    {
        Dispatcher.BeginInvoke(new Action(() =>
        {
            SharedPopup.IsOpen = true;
            SharedComboBox.Focus();
            SharedComboBox.IsDropDownOpen = true;
        }), System.Windows.Threading.DispatcherPriority.Background);
    }
}



// When user picks an item in the shared ComboBox
private void SharedComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    if (_activeTextBox == null || _activeRow == null) return;

    var sel = SharedComboBox.SelectedItem;
    if (sel != null)
    {
        string chosenText = sel switch
        {
            ViewModels.MenuItem m => m.Name, // when parent list is shown
            string s => s,            // when child list (actions) is shown
            _ => sel.ToString()
        };

        // set the active TextBox text (updates binding)
        _activeTextBox.Text = chosenText;

        // update backing viewmodel property explicitly
        if (_activeIsParentColumn)
        {
            _activeRow.SelectedParent = chosenText;
            
        }
        else
        {
            _activeRow.SelectedChild = chosenText;
        }
    }

    // close/hide popup
    SharedComboBox.IsDropDownOpen = false;
    SharedPopup.IsOpen = false;

    // clear selection so next open starts fresh
    SharedComboBox.SelectedItem = null;

    _activeTextBox = null;
    _activeRow = null;
}
```
```csharp
using Fw.Helpers;
using Fw.Models;
using System.Collections.ObjectModel;

namespace Fw.StaticMenu.DynamicMenuItem.ViewModels
{
    public class MenuItem
    {
        public string Name { get; set; }
        public ObservableCollection<string> Actions { get; set; }
    }
    // MenuBinding used as DataContext for each row
    public class MenuBinding : System.ComponentModel.INotifyPropertyChanged
    {
        public string TargetLabel { get; set; }

        private string _selectedParent;
        public string SelectedParent
        {
            get => _selectedParent;
            set
            {
                if (_selectedParent != value)
                {
                    _selectedParent = value;
                    OnPropertyChanged(nameof(SelectedParent));
                    _ = UpdateModelAsync();  // fire-and-forget or handle carefully
                }
            }
        }


        private string _selectedChild;
        public string SelectedChild
        {
            get => _selectedChild;
            set
            {
                if (_selectedChild != value)
                {
                    _selectedChild = value;
                    OnPropertyChanged(nameof(SelectedChild));
                    _ = UpdateModelAsync();  // fire-and-forget or handle carefully
                }
            }
        }

        private async Task UpdateModelAsync()
        {
            var updateFields = new Dictionary<string, object>
            {
                { "IsEdited", 1 },
                { "LastModified", DateTime.Now }
            };

            if (!string.IsNullOrEmpty(TargetLabel))
            {
                switch (TargetLabel)
                {
                    case var s when s == "A":
                        updateFields["Akino1"] = SelectedParent;
                        updateFields["Akino2"] = SelectedChild;
                        break;
                    case var s when s == "B":
                        updateFields["Bkino1"] = SelectedParent;
                        updateFields["Bkino2"] = SelectedChild;
                        break;
                    case var s when s == "C":
                        updateFields["Ckino1"] = SelectedParent;
                        updateFields["Ckino2"] = SelectedChild;
                        break;
                    case var s when s == "D":
                        updateFields["Dkino1"] = SelectedParent;
                        updateFields["Dkino2"] = SelectedChild;
                        break;
                    case var s when s == "E":
                        updateFields["Ekino1"] = SelectedParent;
                        updateFields["Ekino2"] = SelectedChild;
                        break;
                    case var s when s == "F":
                        updateFields["Fkino1"] = SelectedParent;
                        updateFields["Fkino2"] = SelectedChild;
                        break;
                    case var s when s == "G":
                        updateFields["Gkino1"] = SelectedParent;
                        updateFields["Gkino2"] = SelectedChild;
                        break;
                    case var s when s == "H":
                        updateFields["Hkino1"] = SelectedParent;
                        updateFields["Hkino2"] = SelectedChild;
                        break;
                    case var s when s == "I":
                        updateFields["Ikino1"] = SelectedParent;
                        updateFields["Ikino2"] = SelectedChild;
                        break;
                    case var s when s == "J":
                        updateFields["Jkino1"] = SelectedParent;
                        updateFields["Jkino2"] = SelectedChild;
                        break;
                    case var s when s == "K":
                        updateFields["Kkino1"] = SelectedParent;
                        updateFields["Kkino2"] = SelectedChild;
                        break;
                    case var s when s == "L":
                        updateFields["Lkino1"] = SelectedParent;
                        updateFields["Lkino2"] = SelectedChild;
                        break;

                }
            }
            await DbHelper.UpdateDatabaseWhereAsync<EnvYokutsukaukinoModel>(
                updateFields,
                new Dictionary<string, object> { ["Id"] = 1 }
            );
        }

        // Parent menus (collection of MenuItemData objects)
        public ObservableCollection<MenuItem> ParentMenus { get; set; }

        // Child items for this row (strings)
        public ObservableCollection<string> ChildItems { get; set; } = new ObservableCollection<string>();

        public event System.ComponentModel.PropertyChangedEventHandler PropertyChanged;
        private void OnPropertyChanged(string name) =>
            PropertyChanged?.Invoke(this, new System.ComponentModel.PropertyChangedEventArgs(name));
    }


    public class EnvYokutsukaukinoViewmodel
    {
        public ObservableCollection<MenuItem> MenuItems { get; set; }
        public ObservableCollection<MenuBinding> MouseSettings { get; set; }

        public EnvYokutsukaukinoViewmodel()
        {
            MenuItems = new ObservableCollection<MenuItem>
            {
                new MenuItem { Name = "ファイル", Actions = new ObservableCollection<string>{ "新規作成", "開く", "読込", "書出", "印刷", "終了" } },
                new MenuItem { Name = "編集", Actions = new ObservableCollection<string>{ "戻る", "進む", "切取り", "コピー", "貼り付け" } },
                new MenuItem { Name = "表示", Actions = new ObservableCollection<string>{ "全体を表示", "前の倍率", "選択面に垂直", "前", "上", "右", "後", "下", "左", "斜め上", "躯体の中から", "躯体の外から", "2D表示方向反転", "2Dガイド表示切替", "正射投影", "透視投影", "ウォークスルー", "キープラン", "構成ツリー", "プロパティ", "データ入力", "ステータスバー", "作業面一覧", "印刷用図一覧" } },
                new MenuItem { Name = "設定", Actions = new ObservableCollection<string>{ "環境設定", "読込", "書出（全社共通）", "書出（工事毎）", "書出（個人毎）" } },
                new MenuItem { Name = "ウィンドウ", Actions = new ObservableCollection<string>{ "3Dｳｨﾝﾄﾞｳ追加", "左右に並べる", "上下に並べる" } },
                new MenuItem { Name = "ヘルプ", Actions = new ObservableCollection<string>{ "ヘルプ" } },
                new MenuItem { Name = "基準用形状", Actions = new ObservableCollection<string>{ "点", "直線", "平面" } },
                new MenuItem { Name = "2D形状作成", Actions = new ObservableCollection<string>{ "直線", "複線", "矩形", "円・円弧", "文字", "寸法", "2線", "点", "ハッチ", "塗りつぶし", "連続編集" } },
                new MenuItem { Name = "2D形状編集", Actions = new ObservableCollection<string>{ "コーナー", "伸縮", "削除", "複写", "移動", "拡大縮小", "回転・反転", "頂点編集" } },
                new MenuItem { Name = "3D形状編集", Actions = new ObservableCollection<string>{ "コーナー", "上端調整", "伸縮", "くり抜き", "削除", "複写", "階複写", "移動", "拡大縮小", "回転・反転", "頂点編集" } },
                new MenuItem { Name = "基礎作成", Actions = new ObservableCollection<string>{ "基礎", "基礎柱", "基礎大梁", "基礎小梁", "基礎壁", "ピットスラブ", "土間スラブ", "スラブ段差", "スイープ", "回転", "ロフト", "型枠除外物" } },
                new MenuItem { Name = "躯体作成", Actions = new ObservableCollection<string>{ "柱", "大梁", "小梁", "壁", "スラブ", "スラブ段差", "開口", "スイープ", "回転", "ロフト", "型枠除外物" } },
                new MenuItem { Name = "打設・工区", Actions = new ObservableCollection<string>{ "打設", "工区" } },
                new MenuItem { Name = "スラブ工法", Actions = new ObservableCollection<string>{ "スラブ工法指定" } },
                new MenuItem { Name = "面木・目地棒", Actions = new ObservableCollection<string>{ "面木・目地棒" } },
                new MenuItem { Name = "枠種・断熱材", Actions = new ObservableCollection<string>{ "枠種", "断熱材", "杉板" } },
                new MenuItem { Name = "取合編集", Actions = new ObservableCollection<string>{ "表示", "追加", "変更", "削除" } },
                new MenuItem { Name = "作業面選択", Actions = new ObservableCollection<string>{ "面選択" } },
                new MenuItem { Name = "型枠・セパレータ", Actions = new ObservableCollection<string>{ "型枠配置", "セパレータ", "命名・変更" } },
                new MenuItem { Name = "鋼管・金物", Actions = new ObservableCollection<string>{ "鋼管", "金物" } },
                new MenuItem { Name = "支保工", Actions = new ObservableCollection<string>{ "AXビーム", "大引・根太・ﾊﾟｲﾌﾟｻﾎﾟｰﾄ" } },
                new MenuItem { Name = "躯体積算", Actions = new ObservableCollection<string>{ "躯体面積" } },
                new MenuItem { Name = "部材積算", Actions = new ObservableCollection<string>{ "部材数量" } },
                new MenuItem { Name = "印刷用図", Actions = new ObservableCollection<string>{ "型枠加工図", "鋼管図", "スラブ図", "根巻図", "部材配布図", "平面図・断面図" } }
            };
        }
    }

    public class StringWrapper
    {
        public string Name { get; }
        public StringWrapper(string name) => Name = name;
        public override string ToString() => Name;
    }


}

```