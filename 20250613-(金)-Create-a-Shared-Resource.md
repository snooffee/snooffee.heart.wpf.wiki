## ✅ **1. Create a Shared Resource Dictionary File**

1. Right-click your project → **Add** → **New Item…** → **Resource Dictionary** → Name it e.g., `Styles.xaml`.

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <Style x:Key="StandingOutMenuItemStyle" TargetType="MenuItem">
        <Setter Property="Foreground" Value="White"/>
        <Setter Property="FontWeight" Value="Bold"/>
        <Setter Property="Padding" Value="10,5"/>
        <Setter Property="Background" Value="#FF3B82F6"/>
        <Setter Property="BorderBrush" Value="#FF1E40AF"/>
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="Cursor" Value="Hand"/>
        <Setter Property="Template">
            <Setter.Value>
                <ControlTemplate TargetType="MenuItem">
                    <Border Background="{TemplateBinding Background}"
                            BorderBrush="{TemplateBinding BorderBrush}"
                            BorderThickness="{TemplateBinding BorderThickness}"
                            CornerRadius="4"
                            Padding="{TemplateBinding Padding}">
                        <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center"/>
                    </Border>
                </ControlTemplate>
            </Setter.Value>
        </Setter>
        <Style.Triggers>
            <Trigger Property="IsMouseOver" Value="True">
                <Setter Property="Background" Value="#FF2563EB"/>
                <Setter Property="BorderBrush" Value="#FF1D4ED8"/>
            </Trigger>
        </Style.Triggers>
    </Style>

</ResourceDictionary>
```

---

## ✅ **2. Reference the Shared Resource in App.xaml**

In `App.xaml`, add a reference to that shared resource dictionary:

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="Styles.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

Now that style is available **globally** to **all XAML files in the project**.

---

## ✅ **3. Use the Style Anywhere**

Example in any XAML:

```xml
<MenuItem Header="TEST AZURE"
          Command="{Binding ApplyCommand}"
          Style="{StaticResource StandingOutMenuItemStyle}"/>
```

---

## 🏷 **Optional: Organizing Large Projects**

For larger apps, you can further organize:

* `Styles/Colors.xaml`
* `Styles/MenuStyles.xaml`
* `Styles/ButtonStyles.xaml`

Then merge multiple dictionaries in `App.xaml`.

---

# Improved Button Style
```xml
<Style x:Key="StandingOutMenuItemStyle" TargetType="MenuItem">
    <Setter Property="Foreground" Value="White"/>
    <Setter Property="FontWeight" Value="Bold"/>
    <Setter Property="Padding" Value="10,5"/>
    <Setter Property="Background" Value="#3B82F6"/> <!-- Tailwind blue-500 -->
    <Setter Property="BorderBrush" Value="#1E40AF"/>
    <Setter Property="BorderThickness" Value="1"/>
    <Setter Property="Cursor" Value="Hand"/>
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="MenuItem">
                <Border Background="{TemplateBinding Background}"
                        BorderBrush="{TemplateBinding BorderBrush}"
                        BorderThickness="{TemplateBinding BorderThickness}"
                        CornerRadius="4"
                        Padding="{TemplateBinding Padding}">
                    <Grid>
                        <ContentPresenter ContentSource="Header"
                                          HorizontalAlignment="Center"
                                          VerticalAlignment="Center"
                                          RecognizesAccessKey="True"/>
                    </Grid>
                </Border>
            </ControlTemplate>
        </Setter.Value>
    </Setter>
    <Style.Triggers>
        <Trigger Property="IsMouseOver" Value="True">
            <Setter Property="Background" Value="#2563EB"/> <!-- blue-600 -->
            <Setter Property="BorderBrush" Value="#1D4ED8"/> <!-- blue-700 -->
        </Trigger>
        <Trigger Property="IsEnabled" Value="False">
            <Setter Property="Opacity" Value="0.5"/>
        </Trigger>
    </Style.Triggers>
</Style>

```

---


1. ✅ **Icon + Text horizontally aligned**
2. ✅ **3D Button Effect (shadow, gradient, hover highlight)**

Here’s a **complete, ready-to-use improved style** with:

* **Left-aligned icon**
* **Right of it: Header text**
* **3D-ish look via shadows and gradients**
* **Hover glow**
* Works with commands

---

### 🎨 **Full XAML Style for “Standing Out” MenuItem with Icon + 3D Effect**

```xml
<Style x:Key="StandingOutMenuItemStyle" TargetType="MenuItem">
    <Setter Property="Foreground" Value="White"/>
    <Setter Property="FontWeight" Value="SemiBold"/>
    <Setter Property="Padding" Value="8,5"/>
    <Setter Property="Background" Value="#3B82F6"/> <!-- Base Blue -->
    <Setter Property="BorderBrush" Value="#1E40AF"/>
    <Setter Property="BorderThickness" Value="1"/>
    <Setter Property="Cursor" Value="Hand"/>
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="MenuItem">
                <Border Background="{TemplateBinding Background}"
                        BorderBrush="{TemplateBinding BorderBrush}"
                        BorderThickness="{TemplateBinding BorderThickness}"
                        CornerRadius="6"
                        Padding="{TemplateBinding Padding}">
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition Width="Auto"/>
                            <ColumnDefinition Width="*" />
                        </Grid.ColumnDefinitions>

                        <!-- 👈 Icon -->
                        <ContentPresenter Grid.Column="0"
                                          Content="{TemplateBinding Icon}"
                                          VerticalAlignment="Center"
                                          Margin="0,0,8,0"/>

                        <!-- 👉 Header text -->
                        <ContentPresenter Grid.Column="1"
                                          ContentSource="Header"
                                          VerticalAlignment="Center"
                                          HorizontalAlignment="Left"
                                          RecognizesAccessKey="True"
                                          />

                    </Grid>
                </Border>
            </ControlTemplate>
        </Setter.Value>
    </Setter>

    <!-- Hover / Press / Disabled Effects -->
    <Style.Triggers>
        <Trigger Property="IsMouseOver" Value="True">
            <Setter Property="Background" Value="#2563EB"/> <!-- blue-600 -->
            <Setter Property="BorderBrush" Value="#1D4ED8"/> <!-- blue-700 -->
            <Setter Property="Effect">
                <Setter.Value>
                    <DropShadowEffect Color="Black" BlurRadius="6" ShadowDepth="2" Opacity="0.3"/>
                </Setter.Value>
            </Setter>
        </Trigger>
        <Trigger Property="IsPressed" Value="True">
            <Setter Property="Background" Value="#1D4ED8"/> <!-- blue-700 -->
            <Setter Property="BorderBrush" Value="#1E3A8A"/> <!-- blue-800 -->
            <Setter Property="Effect">
                <Setter.Value>
                    <DropShadowEffect Color="Black" BlurRadius="3" ShadowDepth="1" Opacity="0.4"/>
                </Setter.Value>
            </Setter>
        </Trigger>
        <Trigger Property="IsEnabled" Value="False">
            <Setter Property="Opacity" Value="0.5"/>
        </Trigger>
    </Style.Triggers>
</Style>
```

---

### ✅ **Usage Example (with Icon)**

```xml
<Menu>
    <MenuItem Header="TEST AZURE"
              Command="{Binding ApplyCommand}"
              Icon="{StaticResource CloudIcon}" <!-- Your icon here -->
              Style="{StaticResource StandingOutMenuItemStyle}"/>
</Menu>
```

---

### 🎨 **Example Icon:**

Add this to your resources (or use your own icons):

```xml
<DrawingBrush x:Key="CloudIcon" Stretch="Uniform">
    <DrawingBrush.Drawing>
        <GeometryDrawing Brush="White">
            <GeometryDrawing.Geometry>
                <Geometry>F1 M 10,20 C 5,20 5,10 10,10 C 12,10 14,11 15,13 C 17,13 18,15 18,17 C 18,19 16,20 14,20 Z</Geometry>
            </GeometryDrawing.Geometry>
        </GeometryDrawing>
    </DrawingBrush.Drawing>
</DrawingBrush>
```

Or better yet—use a **Path Icon** or **Image Icon**.

---

## ✅ **Light Green “Standing Out” MenuItem Style**

```xml
<Style x:Key="StandingOutMenuItemLightGreenStyle" TargetType="MenuItem">
    <Setter Property="Foreground" Value="White"/>
    <Setter Property="FontWeight" Value="SemiBold"/>
    <Setter Property="Padding" Value="8,5"/>
    <Setter Property="Background" Value="#22C55E"/> <!-- Tailwind green-500 -->
    <Setter Property="BorderBrush" Value="#15803D"/> <!-- Tailwind green-800 -->
    <Setter Property="BorderThickness" Value="1"/>
    <Setter Property="Cursor" Value="Hand"/>
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="MenuItem">
                <Border Background="{TemplateBinding Background}"
                        BorderBrush="{TemplateBinding BorderBrush}"
                        BorderThickness="{TemplateBinding BorderThickness}"
                        CornerRadius="6"
                        Padding="{TemplateBinding Padding}">
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition Width="Auto"/>
                            <ColumnDefinition Width="*" />
                        </Grid.ColumnDefinitions>

                        <!-- 👈 Icon (Emoji) -->
                        <ContentPresenter Grid.Column="0"
                                          Content="{TemplateBinding Icon}"
                                          VerticalAlignment="Center"
                                          Margin="0,0,8,0"/>

                        <!-- 👉 Header text -->
                        <ContentPresenter Grid.Column="1"
                                          ContentSource="Header"
                                          VerticalAlignment="Center"
                                          HorizontalAlignment="Left"
                                          RecognizesAccessKey="True"/>
                    </Grid>
                </Border>
            </ControlTemplate>
        </Setter.Value>
    </Setter>

    <!-- Hover / Press / Disabled Effects -->
    <Style.Triggers>
        <Trigger Property="IsMouseOver" Value="True">
            <Setter Property="Background" Value="#16A34A"/> <!-- green-600 -->
            <Setter Property="BorderBrush" Value="#166534"/> <!-- green-700 -->
            <Setter Property="Effect">
                <Setter.Value>
                    <DropShadowEffect Color="Black" BlurRadius="6" ShadowDepth="2" Opacity="0.3"/>
                </Setter.Value>
            </Setter>
        </Trigger>
        <Trigger Property="IsPressed" Value="True">
            <Setter Property="Background" Value="#15803D"/> <!-- green-800 -->
            <Setter Property="BorderBrush" Value="#14532D"/> <!-- green-900 -->
            <Setter Property="Effect">
                <Setter.Value>
                    <DropShadowEffect Color="Black" BlurRadius="3" ShadowDepth="1" Opacity="0.4"/>
                </Setter.Value>
            </Setter>
        </Trigger>
        <Trigger Property="IsEnabled" Value="False">
            <Setter Property="Opacity" Value="0.5"/>
        </Trigger>
    </Style.Triggers>
</Style>
```

---

## ✅ **Example Usage with Emoji:**

```xml
<Menu>
    <MenuItem Header="TEST AZURE"
              Command="{Binding ApplyCommand}"
              Style="{StaticResource StandingOutMenuItemLightGreenStyle}">
        <MenuItem.Icon>
            <TextBlock Text="☁" FontSize="16" VerticalAlignment="Center" />
        </MenuItem.Icon>
    </MenuItem>
</Menu>
```

### 🖌️ **Want to use another emoji?**

Examples:

* ✅ `✔`
* ☁ `☁`
* 🔄 `🔄`
* 📡 `📡`
* 🚀 `🚀`

---

# Final Style
```xml
<Style x:Key="PotatoMenuItemStyle" TargetType="MenuItem">
    <Setter Property="FontFamily" Value="Segoe UI Semibold"/>
    <Setter Property="FontSize" Value="13"/>
    <Setter Property="Foreground" Value="DeepPink"/>
    <Setter Property="FontWeight" Value="SemiBold"/>
    <Setter Property="Padding" Value="5,3"/>
    <Setter Property="MinWidth" Value="110"/>
    <Setter Property="Cursor" Value="Hand"/>
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="MenuItem">
                <Border x:Name="Border"
                    Background="{TemplateBinding Background}"
                    BorderBrush="{TemplateBinding BorderBrush}"
                    BorderThickness="0"
                    CornerRadius="6"
                    Padding="{TemplateBinding Padding}"
                    RenderTransformOrigin="0.5,0.5">
                    <Border.RenderTransform>
                        <ScaleTransform ScaleX="1" ScaleY="1" />
                    </Border.RenderTransform>

                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition Width="Auto"/>
                            <ColumnDefinition Width="*" />
                        </Grid.ColumnDefinitions>

                        <!-- 👈 Emoji/Icon -->
                        <ContentPresenter Grid.Column="0"
                                      Content="{TemplateBinding Icon}"
                                      VerticalAlignment="Center"
                                      Margin="0,0,5,0"/>

                        <!-- 👉 Text -->
                        <ContentPresenter Grid.Column="1"
                                      ContentSource="Header"
                                      VerticalAlignment="Center"
                                      HorizontalAlignment="Left"
                                      RecognizesAccessKey="True"/>
                    </Grid>
                </Border>

                <!-- Animations -->
                <ControlTemplate.Triggers>
                    <Trigger Property="IsMouseOver" Value="True">
                        <Trigger.EnterActions>
                            <BeginStoryboard>
                                <Storyboard>
                                    <DoubleAnimation Storyboard.TargetName="Border"
                                                 Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleX)"
                                                 To="1.05" Duration="0:0:0.15" />
                                    <DoubleAnimation Storyboard.TargetName="Border"
                                                 Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleY)"
                                                 To="1.05" Duration="0:0:0.15" />
                                </Storyboard>
                            </BeginStoryboard>
                        </Trigger.EnterActions>
                        <Trigger.ExitActions>
                            <BeginStoryboard>
                                <Storyboard>
                                    <DoubleAnimation Storyboard.TargetName="Border"
                                                 Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleX)"
                                                 To="1" Duration="0:0:0.15" />
                                    <DoubleAnimation Storyboard.TargetName="Border"
                                                 Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleY)"
                                                 To="1" Duration="0:0:0.15" />
                                </Storyboard>
                            </BeginStoryboard>
                        </Trigger.ExitActions>
                    </Trigger>

                    <!-- Disabled -->
                    <Trigger Property="IsEnabled" Value="False">
                        <Setter Property="Opacity" Value="0.5"/>
                    </Trigger>
                </ControlTemplate.Triggers>
            </ControlTemplate>
        </Setter.Value>
    </Setter>

    <!-- Default Flat Background Gradient -->
    <Setter Property="Background">
        <Setter.Value>
            <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                <GradientStop Color="#4ADE80" Offset="0.0"/>
                <!-- green-400 -->
                <GradientStop Color="#22C55E" Offset="1.0"/>
                <!-- green-500 -->
            </LinearGradientBrush>
        </Setter.Value>
    </Setter>
</Style>
```
