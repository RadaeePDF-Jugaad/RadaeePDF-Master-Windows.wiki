---
title: RDPDFSetting.ui.ColorPickerControl

---

# RDPDFSetting::ui::ColorPickerControl





Inherits from UserControl

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[ColorType](RDPDFSetting.ui.ColorPickerControl#enum-colortype)** { TypeInk, TypeRect, TypeEllipse} |

## Public Events

|                | Name           |
| -------------- | -------------- |
| [OnColorPickerClosedHandler](RDPDFSetting.ui#function-oncolorpickerclosedhandler) | **[OnColorPickerClosed](RDPDFSetting.ui.ColorPickerControl#event-oncolorpickerclosed)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ColorPickerControl](RDPDFSetting.ui.ColorPickerControl#function-colorpickercontrol)**([ColorType](RDPDFSetting.ui.ColorPickerControl#enum-colortype) type) |
| void | **[show](RDPDFSetting.ui.ColorPickerControl#function-show)**() |
| void | **[dismiss](RDPDFSetting.ui.ColorPickerControl#function-dismiss)**() |
| bool | **[isShown](RDPDFSetting.ui.ColorPickerControl#function-isshown)**() |

## Public Types Documentation

### enum ColorType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TypeInk | |   |
| TypeRect | |   |
| TypeEllipse | |   |




## Public Events Documentation

### event OnColorPickerClosed

```csharp
OnColorPickerClosedHandler OnColorPickerClosed()
```


## Public Functions Documentation

### function ColorPickerControl

```csharp
ColorPickerControl(
    ColorType type
)
```


### function show

```csharp
void show()
```


### function dismiss

```csharp
void dismiss()
```


### function isShown

```csharp
bool isShown()
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100