# 🖋 Displaying Text in 3D Using C++/CLI + Open CASCADE

## 🎯 Goal

We want to draw **text labels** in a 3D scene (like AutoCAD) and **handle Japanese Kanji and full-width Latin letters correctly**, avoiding encoding problems.

---

## 🧩 Step 1: What is `DrawTextBatch`?

Think of `DrawTextBatch` as a **magical pen** that writes multiple labels in 3D space.
We give it:

* 💠 Positions (x, y, z)
* 🅰️ Texts (Japanese, letters, numbers)
* 🎨 Color
* 🔢 Pixel size
* 🔄 Rotation
* 🔍 Transparency

…and it draws everything **perfectly** on your 3D viewer.

---

## 🔧 Step 2: Setting Up the Environment

1. Make sure your project is **C++/CLI**.
2. Add **Open CASCADE headers**:

```cpp
#include <AIS_TextLabel.hxx>
#include <Prs3d_TextAspect.hxx>
#include <Quantity_Color.hxx>
#include <gp_Pnt.hxx>
#include <gp_Trsf.hxx>
#include <gp_Dir.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <msclr/marshal.h>
```

3. Include **marshal** for converting `System::String^` → `wchar_t*`:

```cpp
#include <msclr/marshal.h>
using namespace msclr::interop;
```

4. Your class should have:

```cpp
ref class ShapeDrawer
{
public:
    static void DrawTextBatch(System::IntPtr viewerHandlePtr,
                              array<double>^ x,
                              array<double>^ y,
                              array<double>^ z,
                              array<System::String^>^ texts,
                              array<double>^ pixelHeights,
                              array<double>^ rotations,
                              array<int>^ r,
                              array<int>^ g,
                              array<int>^ b,
                              array<double>^ transparency);

private:
    static System::String^ NormalizeText(System::String^ input);
};
```

---

## 🔤 Step 3: Fixing Full-Width Characters (Normalization)

**Problem:** Full-width letters (Ａ, Ｂ, Ｃ) appear as "コ" or squares in 3D.

**Solution:** Convert **full-width Latin letters** and **full-width spaces** to normal ASCII. Kanji remains unchanged.

```cpp
System::String^ ShapeDrawer::NormalizeText(System::String^ input)
{
    System::Text::StringBuilder^ sb = gcnew System::Text::StringBuilder(input->Length);

    for each (wchar_t ch in input)
    {
        // Full-width A-Z → ASCII
        if (ch >= 0xFF21 && ch <= 0xFF3A) sb->Append((wchar_t)(ch - 0xFF21 + 0x41));
        // Full-width a-z → ASCII
        else if (ch >= 0xFF41 && ch <= 0xFF5A) sb->Append((wchar_t)(ch - 0xFF41 + 0x61));
        // Full-width 0-9 → ASCII
        else if (ch >= 0xFF10 && ch <= 0xFF19) sb->Append((wchar_t)(ch - 0xFF10 + 0x30));
        // Full-width space → normal space
        else if (ch == 0x3000) sb->Append(L' ');

        // Half-width Katakana symbols
        else if (ch >= 0xFF61 && ch <= 0xFF65)
        {
            switch (ch)
            {
            case 0xFF61: sb->Append(L'。'); break; // ｡
            case 0xFF62: sb->Append(L'「'); break; // ｢
            case 0xFF63: sb->Append(L'」'); break; // ｣
            case 0xFF64: sb->Append(L'、'); break; // ､
            case 0xFF65: sb->Append(L'・'); break; // ･  ✅ Middle dot
            case 0x30FB: sb->Append(L'・'); break; // ･  ✅ Middle dot
            }
        }
        // Half-width Katakana characters U+FF66–U+FF9D → full-width Katakana
        else if (ch >= 0xFF66 && ch <= 0xFF9D)
        {
            wchar_t full = ch - 0xFF66 + 0x30A6; // adjust start if needed
            sb->Append(full);
        }
        else sb->Append(ch); // Kanji, ASCII, punctuation remain
    }

    return sb->ToString();
}

```

✅ This ensures `ＤＯＴ` shows correctly instead of コココ.

---

## ✏ Step 4: Draw Text in 3D

```cpp
marshal_context ctx; // single conversion context

for (int i = 0; i < texts->Length; ++i)
{
    double wx = x[i];
    double wy = y[i];
    double wz = z[i];

    Handle(AIS_TextLabel) label = new AIS_TextLabel();
    gp_Pnt pt(wx, wy, wz + 0.001); // small Z offset
    label->SetPosition(pt);

    System::String^ normalized = NormalizeText(texts[i]);
    const wchar_t* wch = ctx.marshal_as<const wchar_t*>(normalized);
    label->SetText(TCollection_ExtendedString(wch));

    Handle(Prs3d_TextAspect) asp = label->Attributes()->TextAspect();
    asp->SetColor(Quantity_Color(r[i]/255.0, g[i]/255.0, b[i]/255.0, Quantity_TOC_RGB));
    asp->SetHorizontalJustification(Graphic3d_HTA_CENTER);
    asp->SetVerticalJustification(Graphic3d_VTA_CENTER);

    double modelHeight = ComputeModelTextHeight(view, pixelHeights[i]);
    asp->SetHeight(modelHeight);

    label->SetTransparency(transparency[i]);

    if (std::abs(rotations[i]) > 1e-6)
    {
        gp_Trsf tr;
        tr.SetRotation(gp_Ax1(pt, gp_Dir(0,0,1)), rotations[i]*M_PI/180.0);
        label->SetLocalTransformation(tr);
    }

    context->Display(label, Standard_False);
}
context->UpdateCurrentViewer();
view->Redraw();
```

---

## 🔹 Step 5: Quick Tips for Beginners

1. **📌 Always normalize full-width letters** to prevent weird symbols.
2. **💡 Keep `marshal_context` outside the loop** for efficiency.
3. **🎨 Adjust color and size** using `Quantity_Color` and `Prs3d_TextAspect`.
4. **🔄 Rotations** are in degrees; small Z offset avoids Z-fighting.

---

## 🖼 Example

Input:

```
texts = { "面木　15×15×20", "ＤＯＴ 建築設計事務所" }
x = {0, 0}; y = {0, 20}; z = {0, 0};
```

Output in 3D Viewer:

```
面木 15×15×20
DOT 建築設計事務所
```

✨ Kanji displayed correctly, full-width Latin converted → readable.

---

## 🎉 Step 6: Summary

* ✅ Encoding issue solved
* ✅ Full-width letters → normal ASCII
* ✅ Kanji preserved
* ✅ Works in Open CASCADE 3D viewer

This method can now **draw any text label in 3D**, perfect for CAD, BIM, or visualization apps.

---

# Full code of DrawTextBatch
```cpp
void ShapeDrawer::DrawTextBatch(
    System::IntPtr viewerHandlePtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<System::String^>^ texts,
    array<double>^ pixelHeights,       // desired screen pixel heights
    array<double>^ rotations,          // degrees
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return;

    OCCBridge::NativeViewerHandle* native =
        reinterpret_cast<OCCBridge::NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // Store pixel heights
    native->pixelHeights.clear();
    for (int i = 0; i < pixelHeights->Length; ++i)
        native->pixelHeights.push_back(pixelHeights[i] > 0.0 ? pixelHeights[i] : 14.0);

    // Plan view + FitAll
    view->SetProj(V3d_Zpos);
    view->SetTwist(0.0);
    view->FitAll();
    view->Redraw();

    marshal_context ctx; // declare once outside the loop

    int n = texts->Length;
    for (int i = 0; i < n; ++i)
    {
        double wx = x[i];
        double wy = y[i];
        double wz = z[i];

        Handle(AIS_TextLabel) label = new AIS_TextLabel();
        gp_Pnt pt(wx, wy, wz + 0.001); // small Z offset
        label->SetPosition(pt);

        System::String^ normalized = NormalizeText(texts[i]);
        const wchar_t* wch = ctx.marshal_as<const wchar_t*>(normalized);
        label->SetText(TCollection_ExtendedString(wch));

        Handle(Prs3d_TextAspect) asp = label->Attributes()->TextAspect();
        asp->SetColor(Quantity_Color(r[i] / 255.0, g[i] / 255.0, b[i] / 255.0, Quantity_TOC_RGB));
        asp->SetHorizontalJustification(Graphic3d_HTA_CENTER);
        asp->SetVerticalJustification(Graphic3d_VTA_CENTER);

        // Compute initial model-unit height
        double modelHeight = ComputeModelTextHeight(view, native->pixelHeights[i]);
        asp->SetHeight(modelHeight);

        label->SetTransparency(transparency[i]);

        if (std::abs(rotations[i]) > 1e-6)
        {
            gp_Trsf tr;
            tr.SetRotation(gp_Ax1(pt, gp_Dir(0, 0, 1)), rotations[i] * M_PI / 180.0);
            label->SetLocalTransformation(tr);
        }

        native->aisLabels.push_back(label);
        context->Display(label, Standard_False);
    }

    context->UpdateCurrentViewer();
    view->Redraw();
}
```
