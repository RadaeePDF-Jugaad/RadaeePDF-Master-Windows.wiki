---
title: RDPDFSetting.ui.ColorPickerControl

---

# RDPDFSetting::ui::ColorPickerControl





Inherits from UserControl

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[ColorType](classRDPDFSetting.ui.ColorPickerControl#enum-colortype)** { TypeInk, TypeRect, TypeEllipse} |

## Public Events

|                | Name           |
| -------------- | -------------- |
| [OnColorPickerClosedHandler](namespaceRDPDFSetting.ui#function-oncolorpickerclosedhandler) | **[OnColorPickerClosed](classRDPDFSetting.ui.ColorPickerControl#event-oncolorpickerclosed)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ColorPickerControl](classRDPDFSetting.ui.ColorPickerControl#function-colorpickercontrol)**([ColorType](classRDPDFSetting.ui.ColorPickerControl#enum-colortype) type) |
| void | **[show](classRDPDFSetting.ui.ColorPickerControl#function-show)**() |
| void | **[dismiss](classRDPDFSetting.ui.ColorPickerControl#function-dismiss)**() |
| bool | **[isShown](classRDPDFSetting.ui.ColorPickerControl#function-isshown)**() |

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

Updated on 2026-01-12 at 11:46:16 +0100