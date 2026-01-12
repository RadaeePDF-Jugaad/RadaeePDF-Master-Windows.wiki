---
title: RDPDFSetting.ui.LineWidthControl

---

# RDPDFSetting::ui::LineWidthControl





Inherits from UserControl

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[LineType](classRDPDFSetting.ui.LineWidthControl#enum-linetype)** { TypeInk, TypeRect, TypeEllipse} |

## Public Events

|                | Name           |
| -------------- | -------------- |
| [OnLineWidthDialogClosedHandler](namespaceRDPDFSetting.ui#function-onlinewidthdialogclosedhandler) | **[OnLineWidthDialogClosed](classRDPDFSetting.ui.LineWidthControl#event-onlinewidthdialogclosed)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LineWidthControl](classRDPDFSetting.ui.LineWidthControl#function-linewidthcontrol)**([LineType](classRDPDFSetting.ui.LineWidthControl#enum-linetype) type) |
| void | **[show](classRDPDFSetting.ui.LineWidthControl#function-show)**() |
| void | **[dismiss](classRDPDFSetting.ui.LineWidthControl#function-dismiss)**() |

## Public Types Documentation

### enum LineType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TypeInk | |   |
| TypeRect | |   |
| TypeEllipse | |   |




## Public Events Documentation

### event OnLineWidthDialogClosed

```csharp
OnLineWidthDialogClosedHandler OnLineWidthDialogClosed()
```


## Public Functions Documentation

### function LineWidthControl

```csharp
LineWidthControl(
    LineType type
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


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100