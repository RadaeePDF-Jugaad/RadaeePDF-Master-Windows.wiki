---
title: RDPDFReader.UIPageItem

---

# RDPDFReader::UIPageItem





Inherits from UserControl

## Public Events

|                | Name           |
| -------------- | -------------- |
| [OnPageClicked](namespaceRDPDFReader#function-onpageclicked) | **[PageClickedEvent](classRDPDFReader.UIPageItem#event-pageclickedevent)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[UIPageItem](classRDPDFReader.UIPageItem#function-uipageitem)**() |
| void | **[ui_init](classRDPDFReader.UIPageItem#function-ui-init)**(PDFDoc doc, int pageno, TappedEventHandler onDelete) |
| void | **[ui_destroy](classRDPDFReader.UIPageItem#function-ui-destroy)**() |
| void | **[ui_clear](classRDPDFReader.UIPageItem#function-ui-clear)**() |
| void | **[ui_setpos](classRDPDFReader.UIPageItem#function-ui-setpos)**(double x, double y) |
| void | **[ui_update](classRDPDFReader.UIPageItem#function-ui-update)**() |
| bool | **[bk_render](classRDPDFReader.UIPageItem#function-bk-render)**() |
| bool | **[bk_clear](classRDPDFReader.UIPageItem#function-bk-clear)**() |
| bool | **[ui_render_start](classRDPDFReader.UIPageItem#function-ui-render-start)**() |
| bool | **[ui_render_end](classRDPDFReader.UIPageItem#function-ui-render-end)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[m_rotate](classRDPDFReader.UIPageItem#variable-m-rotate)**  |
| bool | **[m_deleted](classRDPDFReader.UIPageItem#variable-m-deleted)**  |

## Public Events Documentation

### event PageClickedEvent

```csharp
OnPageClicked PageClickedEvent()
```


## Public Functions Documentation

### function UIPageItem

```csharp
UIPageItem()
```


### function ui_init

```csharp
void ui_init(
    PDFDoc doc,
    int pageno,
    TappedEventHandler onDelete
)
```


### function ui_destroy

```csharp
void ui_destroy()
```


### function ui_clear

```csharp
void ui_clear()
```


### function ui_setpos

```csharp
void ui_setpos(
    double x,
    double y
)
```


### function ui_update

```csharp
void ui_update()
```


### function bk_render

```csharp
bool bk_render()
```


### function bk_clear

```csharp
bool bk_clear()
```


### function ui_render_start

```csharp
bool ui_render_start()
```


### function ui_render_end

```csharp
bool ui_render_end()
```


## Public Attributes Documentation

### variable m_rotate

```csharp
int m_rotate;
```


### variable m_deleted

```csharp
bool m_deleted;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100