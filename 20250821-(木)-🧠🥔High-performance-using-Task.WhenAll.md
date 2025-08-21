Got it ✅ You want to loop through multiple `titleData` values (`基礎, 柱, 梁, 壁, スラブ, 階段, 片側躯上外物`) and run the same logic for each — but your current code is written only for a single title.

Right now the performance issue is:

* You create `viewModelData` **per title** instead of once.
* You query twice per title (`titleData` and `titleData + "2"`).
* You do synchronous loops adding to `_contentCreators`.

👉 We can restructure so that we **batch** queries and process them in a single pass.

Here’s a **high-performance refactor** using `Task.WhenAll` to parallelize queries:

```csharp
// Titles to loop through
string[] titles =
{
    (string)Application.Current.Resources["str_kiso"],
    (string)Application.Current.Resources["str_hashira"],
    (string)Application.Current.Resources["str_hari"],
    (string)Application.Current.Resources["str_kabe"],
    (string)Application.Current.Resources["str_surabu"],
    (string)Application.Current.Resources["str_kaidan"],
    (string)Application.Current.Resources["str_katawakujogaibutsu"]
};

// Create ViewModel ONCE
var viewModelData = new EnvViewModel<EnvKutaiModel>(string.Empty);

// Build all query tasks in parallel
var tasks = titles.SelectMany(title => new[]
{
    viewModelData.LoadTableDataAsync(
        item => item.Spec2 == title && item.Deleteable != -1),
    viewModelData.LoadTableDataAsync(
        item => item.Spec2 == title + "2" && item.Deleteable != -1)
}).ToArray();

// Execute all in parallel
var results = await Task.WhenAll(tasks);

// Flatten and filter
var allItems = results.Where(r => r != null)
                      .SelectMany(r => r);

// Add to _contentCreators
int a = 1;
foreach (var item in allItems)
{
    _contentCreators.Add(
        "POTATOX" + a,
        (item.Title, "躯体の呼称で色分け表示")
    );
    a++;
}
```

### Why this is high-performance 🚀

1. **Single ViewModel instance** – no need to recreate for every title.
2. **Parallel fetching** – all queries (`title` + `title2`) run at once with `Task.WhenAll`.
3. **Flatten results** – one loop instead of nested loops.
4. **Minimal allocations** – avoids building lots of temporary lists.

---

Would you like me to also make this **thread-safe** in case `_contentCreators` is accessed from multiple threads? That way you won’t risk exceptions in parallel UI updates.



---

## Current slow coding
```csharp
var titleData = 
    (string)Application.Current.Resources["str_kiso"];
    (string)Application.Current.Resources["str_hashira"]
    (string)Application.Current.Resources["str_hari"]
    (string)Application.Current.Resources["str_kabe"]
    (string)Application.Current.Resources["str_surabu"]
    (string)Application.Current.Resources["str_kaidan"]
    (string)Application.Current.Resources["str_katawakujogaibutsu"]


var viewModelData = new EnvViewModel<EnvKutaiModel>(titleData);

var firstTableData = await viewModelData.LoadTableDataAsync(
    item => item.Spec2 == titleData && item.Deleteable != -1
) ?? Enumerable.Empty<EnvKutaiModel>();

string title2 = titleData + "2";

var secondTableData = await viewModelData.LoadTableDataAsync(
    item => item.Spec2 == title2 && item.Deleteable != -1
) ?? Enumerable.Empty<EnvKutaiModel>();

var a = 1;
if (firstTableData.Any())
{
    foreach (var item in firstTableData)
    {
        _contentCreators.Add(
            "POTATOX" + a,
            (item.Title, "躯体の呼称で色分け表示")
        );
        a++;
    }
}
if (secondTableData.Any())
{
    foreach (var item in secondTableData)
    {
        _contentCreators.Add(
            "POTATOX" + a,
            (item.Title, "躯体の呼称で色分け表示")
        );
        a++;
    }
}
```