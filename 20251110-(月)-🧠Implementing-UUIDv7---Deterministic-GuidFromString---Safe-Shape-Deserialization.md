# **Implementing UUIDv7 + Deterministic GuidFromString + Safe Shape Deserialization**


This guide explains:

1. **What UUIDv7 is and why you are using it**
2. How to create a **Uuid7Generator** class to generate **sortable + collision-safe** IDs
3. How to create **GuidFromString()** to deterministically convert old numeric IDs
4. How to **safely deserialize JWW Shape data** where IDs may be:

   * Missing
   * Numeric (legacy)
   * Invalid strings
5. How to ensure **no exceptions** occur while reading shapes

---

# =========================================================

# 1. Understanding UUIDv7 (What and Why)

# =========================================================

A **UUIDv4** is random.
A **UUIDv7** is *timestamp-ordered + random tail*.

UUIDv7 benefits in your CAD + PostgreSQL system:

| Feature                       | UUIDv4 | UUIDv7 |
| ----------------------------- | ------ | ------ |
| Chronological sortable        | No     | Yes    |
| Inserts in DB faster (B-Tree) | No     | Yes    |
| Collision resistance          | Yes    | Yes    |
| Good for CAD data streaming   | No     | Yes    |

UUIDv7 reduces index fragmentation and improves query and storage layout.

---

# =========================================================

# 2. Create the `Uuid7Generator` Class

# =========================================================

### Path Recommendation

```
/Fw.Common/Uuid/Uuid7Generator.cs
```

### Full Code (No omissions)

```csharp
using System;
using System.Security.Cryptography;
using System.Threading;

public static class Uuid7Generator
{
    private static readonly object _lock = new object();
    private static long _lastTimestamp = 0;
    private static ushort _counter = 0;

    public static Guid NewUuid7()
    {
        byte[] bytes = new byte[16];
        long timestamp;

        lock (_lock)
        {
            timestamp = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

            if (timestamp == _lastTimestamp)
            {
                _counter++;
                if (_counter == 0)
                {
                    do
                    {
                        Thread.Sleep(0);
                        timestamp = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
                    } while (timestamp == _lastTimestamp);

                    _counter = 0;
                    _lastTimestamp = timestamp;
                }
            }
            else
            {
                _counter = 0;
                _lastTimestamp = timestamp;
            }
        }

        bytes[0] = (byte)((timestamp >> 40) & 0xFF);
        bytes[1] = (byte)((timestamp >> 32) & 0xFF);
        bytes[2] = (byte)((timestamp >> 24) & 0xFF);
        bytes[3] = (byte)((timestamp >> 16) & 0xFF);
        bytes[4] = (byte)((timestamp >> 8) & 0xFF);
        bytes[5] = (byte)(timestamp & 0xFF);

        bytes[6] = (byte)((_counter >> 8) & 0xFF);
        bytes[7] = (byte)(_counter & 0xFF);

        using (var rng = RandomNumberGenerator.Create())
        {
            rng.GetBytes(bytes, 8, 8);
        }

        bytes[6] = (byte)((bytes[6] & 0x0F) | 0x70);
        bytes[8] = (byte)((bytes[8] & 0x3F) | 0x80);

        return new Guid(bytes);
    }
}
```

### Usage

```csharp
Guid id = Uuid7Generator.NewUuid7();
```

---

# =========================================================

# 3. Deterministic GUID from old numeric IDs

# =========================================================

This is used when:

* Historical shapes stored integer IDs
* You must convert them
* You want *stable* reproducible conversions

### Full Code

```csharp
using System;
using System.Security.Cryptography;
using System.Text;

public static class DeterministicGuid
{
    public static Guid FromString(string input)
    {
        using (var md5 = MD5.Create())
        {
            var hash = md5.ComputeHash(Encoding.UTF8.GetBytes(input));
            return new Guid(hash);
        }
    }
}
```

Example:

```csharp
var g1 = DeterministicGuid.FromString("94");
var g2 = DeterministicGuid.FromString("-3");
```

---

# =========================================================

# 4. Updating CadDataModel to use UUIDv7

# =========================================================

```csharp
public class CadDataModel : BaseViewModel, IHasId
{
    private Guid _id = Uuid7Generator.NewUuid7();

    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.None)]
    public Guid Id
    {
        get => _id;
        set => SetProperty(ref _id, value);
    }
}
```

This ensures **new rows** always have GUIDs.

---

# =========================================================

# 5. Safe JWW Shape Deserialization (NO startup migration)

# =========================================================

### Before (Causes exceptions)

```csharp
return shapesToken?.ToObject<List<CadDataModel>>();
```

### After (Safe conversion logic added)

```csharp
private List<CadDataModel> DeserializeShapes()
{
    var options = new JsonSerializerOptions
    {
        WriteIndented = true,
        Converters =
        {
            new ShapeDataJsonConverter<List<ShapeData>>(),
            new ShapeDataJsonConverter<List<List<ShapeData>>>()
        }
    };

    var json = JsonSerializer.Serialize(data, options);
    var jObject = JObject.Parse(json);

    var shapesToken = jObject["CadData"]?["ReadShapeData"]?["Shapes"];
    if (shapesToken == null)
        return new List<CadDataModel>();

    foreach (var shape in shapesToken.Children())
    {
        var idToken = shape["Id"];
        if (idToken == null) continue;

        if (idToken.Type == JTokenType.Integer)
        {
            shape["Id"] = Uuid7Generator.NewUuid7().ToString();
            continue;
        }

        if (idToken.Type == JTokenType.String &&
            !Guid.TryParse(idToken.Value<string>(), out _))
        {
            shape["Id"] = Uuid7Generator.NewUuid7().ToString();
        }
    }

    return shapesToken.ToObject<List<CadDataModel>>();
}
```

### Result

| Case              | Old Data                             | Fixed Behavior      |
| ----------------- | ------------------------------------ | ------------------- |
| Id is integer     | `94`                                 | Converted to UUIDv7 |
| Invalid Id string | `"abc"`                              | Converted to UUIDv7 |
| Missing Id        | Uses CadDataModel constructor UUIDv7 | OK                  |
| Valid Guid        | Kept                                 | OK                  |

---

# =========================================================

# 6. Performance Considerations

# =========================================================

* The migration loop is **O(n)** and is extremely fast.
* The change does **not** meaningfully slow down JWW reading.
* It only adds one type check and possibly one assignment.

This is acceptable for real-time CAD workloads.

---

# =========================================================

# Tutorial Complete

# =========================================================

If you want next:

* PostgreSQL migration from legacy INT → UUID
* Sorting query advice for UUIDv7
* Visual Studio automated refactor steps for 300 seed objects

