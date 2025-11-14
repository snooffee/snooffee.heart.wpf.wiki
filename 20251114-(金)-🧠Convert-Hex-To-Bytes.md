To use **hex string** (`89504E47...`) inside:

```csharp
Convert.FromBase64String("...")
```

👉 **You cannot put hex there.**
`Convert.FromBase64String()` only accepts **Base64 text**, NOT hex.

---

# ✅ **How to correctly convert hex → byte[]**

You must convert **hex string** into **byte array**, not Base64.

Example:

```csharp
string hex = "89504E470D0A1A0A..."; // your hex blob
byte[] bytes = ConvertHexToBytes(hex);
KoukanSingle = bytes;
```

Add this helper:

```csharp
public static byte[] ConvertHexToBytes(string hex)
{
    if (hex.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        hex = hex[2..];

    int length = hex.Length;
    byte[] bytes = new byte[length / 2];

    for (int i = 0; i < length; i += 2)
        bytes[i / 2] = Convert.ToByte(hex.Substring(i, 2), 16);

    return bytes;
}
```

---

# ✅ **✔ Full Working Example**

```csharp
string hexBlob = "89504E470D0A1A0A0000000D49484452..."; // HEX PNG
byte[] pngBytes = ConvertHexToBytes(hexBlob);

KoukanSingle = pngBytes;
```

---

# 🚫 **NOT Allowed (wrong)**

```csharp
KoukanSingle = Convert.FromBase64String("89504E47...");
```

Because `89504E47` is **not Base64**, it's **hex**.

---
