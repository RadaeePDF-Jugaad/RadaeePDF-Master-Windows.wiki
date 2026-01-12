---
title: RDDOCXReader.DOCXReaderPage
summary: 可用于自身或导航至 Frame 内部的空白页。 

---

# RDDOCXReader::DOCXReaderPage



可用于自身或导航至 Frame 内部的空白页。 

Inherits from Page, [RDDLib::reader::IDOCXViewListener](RDDLib.reader.IDOCXViewListener), [RDDLib::reader::IThumbListener](RDDLib.reader.IThumbListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXReaderPage](RDDOCXReader.DOCXReaderPage#function-docxreaderpage)**() |
| void | **[OnDOCXScaleChanged](RDDOCXReader.DOCXReaderPage#function-ondocxscalechanged)**(double scale) |
| void | **[OnDOCXPageChanged](RDDOCXReader.DOCXReaderPage#function-ondocxpagechanged)**(int pageno)<br>fired when page no changed.  |
| void | **[OnDOCXSingleTapped](RDDOCXReader.DOCXReaderPage#function-ondocxsingletapped)**(float x, float y)<br>fired when single tapped on page, without annotations.  |
| void | **[OnDOCXPageTapped](RDDOCXReader.DOCXReaderPage#function-ondocxpagetapped)**(int pageno) |
| void | **[OnDOCXLongPressed](RDDOCXReader.DOCXReaderPage#function-ondocxlongpressed)**(float x, float y) |
| void | **[OnDOCXFound](RDDOCXReader.DOCXReaderPage#function-ondocxfound)**(bool found) |
| void | **[OnDOCXSelecting](RDDOCXReader.DOCXReaderPage#function-ondocxselecting)**(Canvas canvas, [RDRect](RDDLib.comm.RDRect) rect1, [RDRect](RDDLib.comm.RDRect) rect2) |
| void | **[OnDOCXSelected](RDDOCXReader.DOCXReaderPage#function-ondocxselected)**()<br>fired when text selected.  |
| void | **[OnDOCXURI](RDDOCXReader.DOCXReaderPage#function-ondocxuri)**(string uri) |
| void | **[OnPageSelected](RDDOCXReader.DOCXReaderPage#function-onpageselected)**(int pageno) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override void | **[OnNavigatedTo](RDDOCXReader.DOCXReaderPage#function-onnavigatedto)**(NavigationEventArgs e) |

## Public Functions Documentation

### function DOCXReaderPage

```csharp
DOCXReaderPage()
```


### function OnDOCXScaleChanged

```csharp
void OnDOCXScaleChanged(
    double scale
)
```


**Reimplements**: [RDDLib::reader::IDOCXViewListener::OnDOCXScaleChanged](RDDLib.reader.IDOCXViewListener#function-ondocxscalechanged)


### function OnDOCXPageChanged

```csharp
void OnDOCXPageChanged(
    int pageno
)
```

fired when page no changed. 

**Parameters**: 

  * **pageno** page NO.


**Reimplements**: [RDDLib::reader::IDOCXViewListener::OnDOCXPageChanged](RDDLib.reader.IDOCXViewListener#function-ondocxpagechanged)


### function OnDOCXSingleTapped

```csharp
void OnDOCXSingleTapped(
    float x,
    float y
)
```

fired when single tapped on page, without annotations. 

**Parameters**: 

  * **x** 
  * **y** 


**Return**: 

**Reimplements**: [RDDLib::reader::IDOCXViewListener::OnDOCXSingleTapped](RDDLib.reader.IDOCXViewListener#function-ondocxsingletapped)


### function OnDOCXPageTapped

```csharp
void OnDOCXPageTapped(
    int pageno
)
```


**Reimplements**: [RDDLib::reader::IDOCXViewListener::OnDOCXPageTapped](RDDLib.reader.IDOCXViewListener#function-ondocxpagetapped)


### function OnDOCXLongPressed

```csharp
void OnDOCXLongPressed(
    float x,
    float y
)
```


**Reimplements**: [RDDLib::reader::IDOCXViewListener::OnDOCXLongPressed](RDDLib.reader.IDOCXViewListener#function-ondocxlongpressed)


### function OnDOCXFound

```csharp
void OnDOCXFound(
    bool found
)
```


### function OnDOCXSelecting

```csharp
void OnDOCXSelecting(
    Canvas canvas,
    RDRect rect1,
    RDRect rect2
)
```


### function OnDOCXSelected

```csharp
void OnDOCXSelected()
```

fired when text selected. 

**Reimplements**: [RDDLib::reader::IDOCXViewListener::OnDOCXSelected](RDDLib.reader.IDOCXViewListener#function-ondocxselected)


using vGetSelText to get texts. using vSelEnd to end selecting status. using vSelMarkup to set markup annotation. 


### function OnDOCXURI

```csharp
void OnDOCXURI(
    string uri
)
```


### function OnPageSelected

```csharp
void OnPageSelected(
    int pageno
)
```


**Reimplements**: [RDDLib::reader::IThumbListener::OnPageSelected](RDDLib.reader.IThumbListener#function-onpageselected)


## Protected Functions Documentation

### function OnNavigatedTo

```csharp
override void OnNavigatedTo(
    NavigationEventArgs e
)
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100