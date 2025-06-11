## ✅ **Problem Summary:**

* **`ReCreateBeams`** is a **`static event`**.
* **Each time the view is navigated to, `ReCreateBeams += ReCreateBeams;` is likely re-attached → causing multiple executions.**
* This makes **`LoadAndDrawBeamsAsync()`** called **multiple times** → duplicated beams.

---

## ✅ **Your Solution Improvements:**

1. **`await Beam.RemovePreviousUIElements();`**

   * 👍 Good — this ensures old UI elements are removed before redrawing.

2. **`await BeamHelper._clickLock.WaitAsync();`**

   * 👍 Smart — prevents **concurrent overlapping executions** of `LoadAndDrawBeamsAsync()` especially on rapid clicks or reentrancy.

3. **Try-Catch & MessageBox**

   * 👍 Proper user feedback and debug logging.

4. **`Dispatcher.Yield()`**

   * 👍 Helps release UI thread to update the canvas before new beams are drawn.

---

## ⚠ **Remaining issue: Event duplication**

However, **this still does not solve the multiple subscription problem** to `ReCreateBeams`. The improved `ReCreateBeams()` reduces *visual* duplication, but **the event will still fire multiple times unless managed**.

---

### ✅ **Recommended Complete Fix:**

Here’s what I suggest you do **in addition** to your improvements:

### 1️⃣ **Unsubscribe before subscribing to static event**

```csharp
Beam.ReCreateBeams -= ReCreateBeams;
Beam.ReCreateBeams += ReCreateBeams;
```

→ Do this **once** when your view is initialized (e.g., in `Loaded` or constructor).

### 2️⃣ **Or flag it**

```csharp
private static bool isReCreateBeamsSubscribed = false;

private void InitializeView()
{
    if (!isReCreateBeamsSubscribed)
    {
        Beam.ReCreateBeams += ReCreateBeams;
        isReCreateBeamsSubscribed = true;
    }
}
```

### 3️⃣ **Or unsubscribe on view cleanup**

```csharp
private void EnvKoukannokumiawaseView_Unloaded(object sender, RoutedEventArgs e)
{
    Beam.ReCreateBeams -= ReCreateBeams;
}
```

→ Then reattach on Loaded.

---

## ✅ Final Thoughts:

* **Your `ReCreateBeams()` improvement is very good.** It handles the *symptoms* (UI duplication).
* **But** to fix the **cause**, **you must also prevent multiple subscriptions** to `ReCreateBeams`.

