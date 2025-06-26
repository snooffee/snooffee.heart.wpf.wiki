## 📦 1. 💡Overview

| Feature                 | Description                                                                      |
| ----------------------- | -------------------------------------------------------------------------------- |
| 🔽 Predefined Selection | User can select from a dropdown: `40`, `48`, `50`, `60`                          |
| 📝 Custom Input         | User can also **type** any number into the ComboBox                              |
| 🔄 Real-Time Update     | Input changes will **trigger an event** (`TextChanged`)                          |
| 💾 Database Save        | Input is saved to a database dynamically via `DbHelper.UpdateDatabaseWhereAsync` |

---

## 📁 2. File Structure

```
YourProject/
├── App.xaml
├── MainWindow.xaml
├── Resources/
│   └── Styles/
│       └── ComboBoxStyle.xaml
```

In `App.xaml`, merge the resource:

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="Resources/Styles/ComboBoxStyle.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

---

## 🎨 3. Define ComboBox Style (`ComboBoxStyle.xaml`)

```xaml
<Style TargetType="{x:Type ComboBox}">
    <Setter Property="Background" Value="DarkSlateGray"/>
    <Setter Property="BorderBrush" Value="Gray"/>
    <Setter Property="Foreground" Value="White"/>
    <Setter Property="Padding" Value="6,3,5,3"/>
    <Setter Property="IsEditable" Value="True"/> <!-- 🧠 This makes ComboBox allow typing -->
</Style>

<Style TargetType="ComboBoxItem">
    <Setter Property="Foreground" Value="White"/>
    <Style.Triggers>
        <Trigger Property="IsSelected" Value="True">
            <Setter Property="Foreground" Value="White"/>
        </Trigger>
    </Style.Triggers>
</Style>
```

---

## 🧠 4. Why `IsEditable=True` and What is `PART_EditableTextBox`?

| Property               | Explanation                                                                                                                                                           |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `IsEditable="True"`    | Allows users to **type** inside the ComboBox manually (not just pick).                                                                                                |
| `PART_EditableTextBox` | Internal WPF name for the `<TextBox>` used inside an editable ComboBox. This is the **actual control** users type into. You can access it using `FindName()` in code. |
| Why we use it?         | To listen for `TextChanged` events or apply special behavior.                                                                                                         |

---

## 🧩 5. Add ComboBox to UI

In `MainWindow.xaml` or your user control:

```xml
<ComboBox x:Name="SangiNemakiChohen"
          Margin="10,1,10,5"
          Grid.Row="3"
          Grid.Column="0"
          IsEditable="True"
          IsReadOnly="False"
          Loaded="SangiNemakiChohen_Loaded"
          Text="{Binding SangiNemakiChohenText, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
```

| Attribute      | Explanation                                                            |
| -------------- | ---------------------------------------------------------------------- |
| `x:Name`       | This will be used as the column name in DB.                            |
| `Text` binding | `TwoWay` mode makes sure value flows both directions (UI ⇄ ViewModel). |
| `Loaded`       | Event we use to hook logic when the control is created.                |

---

## 🔧 6. Code-Behind Setup

### ✅ a) Find the Editable TextBox

```csharp
private TextBox GetComboBoxEditableTextBox(ComboBox comboBox)
{
    comboBox.ApplyTemplate(); // 🔍 Load internal template parts
    return comboBox.Template.FindName("PART_EditableTextBox", comboBox) as TextBox;
}
```

| Why needed?                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------- |
| WPF hides the internal `TextBox`. You must use `FindName("PART_EditableTextBox")` after applying the template to access it. |

---

### 🧷 b) OnLoaded: Set Items + Hook Event

```csharp
private void SangiNemakiChohen_Loaded(object sender, RoutedEventArgs e)
{
    if (sender is ComboBox comboBox)
    {
        comboBox.ItemsSource = new List<int> { 40, 48, 50, 60 }; // 🎯 Step 1: Predefined items

        var textBox = GetComboBoxEditableTextBox(comboBox);
        if (textBox != null)
        {
            textBox.TextChanged -= ComboTextBox_TextChanged; // Avoid duplicate attach
            textBox.TextChanged += ComboTextBox_TextChanged; // 📡 Step 2: Handle text input
        }
    }
}
```

---

### 💾 c) OnTextChanged: Save to DB

```csharp
private async void ComboTextBox_TextChanged(object sender, TextChangedEventArgs e)
{
    if (sender is TextBox textBox)
    {
        // 🔍 Step 1: Find the parent ComboBox
        var comboBox = FindParent<ComboBox>(textBox);
        if (comboBox == null) return;

        string fieldName = comboBox.Name; // 🧠 Use ComboBox name as DB column name
        string fieldValue = textBox.Text;

        if (sangiData != null)
        {
            await DbHelper.UpdateDatabaseWhereAsync<EnvKihonbuzaiModel>(
                new Dictionary<string, object>
                {
                    { fieldName, fieldValue }, // 🔄 Save input dynamically
                    { "IsEdited", 1 },
                    { "LastModified", DateTime.Now }
                },
                new Dictionary<string, object>
                {
                    { "Id", 1 }
                });
        }
    }
}
```

### 🧭 d) Utility: Find Parent Control

```csharp
public static T FindParent<T>(DependencyObject child) where T : DependencyObject
{
    DependencyObject parent = VisualTreeHelper.GetParent(child);
    if (parent == null) return null;
    return parent is T t ? t : FindParent<T>(parent);
}
```

\| Purpose | To find the `ComboBox` control that owns the `TextBox` (since `sender` is the textbox inside it) |

---

## 🗂️ Summary Table

| Step | What                     | How                                                 |
| ---- | ------------------------ | --------------------------------------------------- |
| 1️⃣  | Define predefined values | `ItemsSource = new List<int>()`                     |
| 2️⃣  | Allow custom input       | `IsEditable = true`                                 |
| 3️⃣  | Track user input         | Use `PART_EditableTextBox` and handle `TextChanged` |
| 4️⃣  | Save input               | Use ComboBox name as DB column key                  |

---

## 🧪 Example Output

✅ Shows dropdown:

```
▼ 40  
▼ 48  
▼ 50  
▼ 60  
```

🧑‍💻 User types: `45.5` → `TextChanged` fires → Database is updated with key `"SangiNemakiChohen"` and value `"45.5"`.

---

## 🧵 Bonus Tips

* Always bind `Text` to a ViewModel property (`TwoWay`) for MVVM.
* You can enhance UI by adding:

  ```xaml
  <ComboBox.ItemTemplate>
      <DataTemplate>
          <TextBlock Text="{Binding}" Foreground="White"/>
      </DataTemplate>
  </ComboBox.ItemTemplate>
  ```

---

