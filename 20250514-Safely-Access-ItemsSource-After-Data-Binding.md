# 📘 **🧠 Safely Access ItemsSource After Data Binding**

---

## 🧩 **Goal of This Guide**

You want to:

✅ Load data into a WPF `DataGrid`
✅ Access the first item from that data (`ItemsSource`)
✅ Bind that first item to UI fields (like `TextBox`, `Label`, etc.)

But... 😕 When you try this:

```csharp
var items = TableControl.DataGrid.ItemsSource as IEnumerable<EnvKihonbuzaiModel>;
```

You get `null`, and your UI doesn't show any data.

Let’s fix that the right way — in a professional but simple way.

---

## 🔍 **Step-by-Step Explanation (With Analogies & Icons)**

### 🏗️ Step 1: Understand the Problem — “Why Is It Always Null?”

📦 Imagine your `DataGrid` is a box waiting for a delivery.
You’ve told it, “Here’s what to expect (via binding),”
but the **delivery (data)** hasn't arrived **yet**.

So when you check:

```csharp
var items = DataGrid.ItemsSource;
```

…it’s empty (`null`) because the truck (binding) hasn't finished delivering the items.

⛔ **Wrong Time to Check**: Immediately after `InitializeComponent()` or after `LoadDataToTable()`
✅ **Right Time to Check**: After data **arrives** and `ItemsSource` is no longer null.

---

### ⚙️ Step 2: Set Up Data Binding in XAML

Let’s say your `DataGrid` is declared like this:

```xml
<DataGrid x:Name="MyDataGrid"
          AutoGenerateColumns="True"
          ItemsSource="{Binding MyItems}" />
```

And your `MyItems` is an `ObservableCollection<EnvKihonbuzaiModel>` in your code-behind or ViewModel.

---

### 🧪 Step 3: Load the Data Programmatically

Let’s pretend this is your data loading method:

```csharp
public async Task LoadDataToTable()
{
    var list = await LoadFromJsonAsync(); // 📥 load from file, DB, etc.
    TableControl.DataGrid.ItemsSource = list; // 📨 send the data to the grid
}
```

Great — now the truck is on its way. But it still needs time to **arrive**.

---

### ⏳ Step 4: Wait Until ItemsSource Is Ready (Polling Method)

Here’s the magic part 🪄

After calling `LoadDataToTable()`, we use a short **loop with delays** to check every few milliseconds whether the data has arrived:

```csharp
private async Task WaitForItemsSourceAsync()
{
    int maxTries = 10;  // 🔁 how many times to retry
    int delay = 200;    // 🕰️ wait 200 ms between tries

    for (int i = 0; i < maxTries; i++)
    {
        var itemsSource = TableControl.DataGrid.ItemsSource as IEnumerable<EnvKihonbuzaiModel>;

        if (itemsSource != null && itemsSource.Any())
        {
            // 🎯 Success: we got data
            sangiData = itemsSource.FirstOrDefault();
            BindsangiDataToUI();
            return;
        }

        await Task.Delay(delay); // ⏳ wait and try again
    }

    // 🛑 Still no data — show an error
    MessageBox.Show("データの読み込みに失敗しました。", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
}
```

---

### 🧷 Step 5: Glue Everything Together

Call both methods **in sequence** like this:

```csharp
await LoadDataToTable();         // 🚚 load data into DataGrid
await WaitForItemsSourceAsync(); // ⌛ wait until it's safe to use ItemsSource
```

---

### 🧼 Step 6: Create the Method to Bind to the UI

For example, you want to show the first item in `TextBox` fields:

```csharp
private void BindsangiDataToUI()
{
    if (sangiData == null)
        return;

    MyTextBox_Name.Text = sangiData.Name;
    MyTextBox_Value.Text = sangiData.Value;
}
```

Simple and clean ✅

---

## 📌 Full Example Code Summary

```csharp
public async Task InitializeTableAndBind()
{
    await LoadDataToTable();         // Load data into DataGrid
    await WaitForItemsSourceAsync(); // Wait until ItemsSource has data
}

private async Task WaitForItemsSourceAsync()
{
    int maxTries = 10;
    int delay = 200;

    for (int i = 0; i < maxTries; i++)
    {
        var itemsSource = TableControl.DataGrid.ItemsSource as IEnumerable<EnvKihonbuzaiModel>;
        if (itemsSource != null && itemsSource.Any())
        {
            sangiData = itemsSource.FirstOrDefault();
            BindsangiDataToUI();
            return;
        }

        await Task.Delay(delay);
    }

    MessageBox.Show("データの読み込みに失敗しました。", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
}

private void BindsangiDataToUI()
{
    if (sangiData == null) return;

    MyTextBox_Name.Text = sangiData.Name;
    MyTextBox_Value.Text = sangiData.Value;
}
```

---

## 📚 Summary: What You Learned

| ✅  | Concept                                                    |
| -- | ---------------------------------------------------------- |
| 🎯 | Why `ItemsSource` is `null` right after binding            |
| ⏳  | How to wait for data to be loaded safely                   |
| 🧠 | How to bind the first item to other UI elements            |
| 🧩 | How to write clean and professional async UI loading logic |

---

## 🧑‍🏫 For Primary Schoolers: Fun Analogy 🎒

Imagine your `DataGrid` is like your **lunchbox** at school.

🍱 You told the teacher what lunch you want (binding).
🚚 But the lunch delivery (data) takes time.

So if you open the box immediately — it’s empty 😭

You have to **wait** a little bit and then open it — now the lunch is there! 🥪

That’s what we’re doing with `WaitForItemsSourceAsync()`. We’re just being **patient**!

---
