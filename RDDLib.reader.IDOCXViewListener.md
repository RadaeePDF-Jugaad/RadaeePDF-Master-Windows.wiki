---
title: RDDLib.reader.IDOCXViewListener

---

# RDDLib::reader::IDOCXViewListener






`#include <DOCXViewer.h>`

Inherited by [RDDOCXReader.DOCXReaderPage](RDDOCXReader.DOCXReaderPage)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnDOCXScaleChanged](RDDLib.reader.IDOCXViewListener#function-ondocxscalechanged)**(double scale) |
| void | **[OnDOCXPageChanged](RDDLib.reader.IDOCXViewListener#function-ondocxpagechanged)**(int pageno)<br>fired when page no changed.  |
| void | **[OnDOCXSingleTapped](RDDLib.reader.IDOCXViewListener#function-ondocxsingletapped)**(float x, float y)<br>fired when single tapped on page, without annotations.  |
| void | **[OnDOCXPageTapped](RDDLib.reader.IDOCXViewListener#function-ondocxpagetapped)**(int pageno) |
| void | **[OnDOCXLongPressed](RDDLib.reader.IDOCXViewListener#function-ondocxlongpressed)**(float x, float y) |
| void | **[OnDOCXFound](RDDLib.reader.IDOCXViewListener#function-ondocxfound)**(Boolean found)<br>fired when text found.  |
| void | **[OnDOCXSelecting](RDDLib.reader.IDOCXViewListener#function-ondocxselecting)**(Canvas^ canvas, [RDRect](RDDLib.comm.RDRect) rect1, [RDRect](RDDLib.comm.RDRect) rect2)<br>fired when selecting.  |
| void | **[OnDOCXSelected](RDDLib.reader.IDOCXViewListener#function-ondocxselected)**()<br>fired when text selected.  |
| void | **[OnDOCXURI](RDDLib.reader.IDOCXViewListener#function-ondocxuri)**(String^ uri)<br>fired when uri link annotation performed.  |

## Public Functions Documentation

### function OnDOCXScaleChanged

```cpp
void OnDOCXScaleChanged(
    double scale
)
```


**Reimplemented by**: [RDDOCXReader::DOCXReaderPage::OnDOCXScaleChanged](RDDOCXReader.DOCXReaderPage#function-ondocxscalechanged)


### function OnDOCXPageChanged

```cpp
void OnDOCXPageChanged(
    int pageno
)
```

fired when page no changed. 

**Parameters**: 

  * **pageno** page NO.


**Reimplemented by**: [RDDOCXReader::DOCXReaderPage::OnDOCXPageChanged](RDDOCXReader.DOCXReaderPage#function-ondocxpagechanged)


### function OnDOCXSingleTapped

```cpp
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

**Reimplemented by**: [RDDOCXReader::DOCXReaderPage::OnDOCXSingleTapped](RDDOCXReader.DOCXReaderPage#function-ondocxsingletapped)


### function OnDOCXPageTapped

```cpp
void OnDOCXPageTapped(
    int pageno
)
```


**Reimplemented by**: [RDDOCXReader::DOCXReaderPage::OnDOCXPageTapped](RDDOCXReader.DOCXReaderPage#function-ondocxpagetapped)


### function OnDOCXLongPressed

```cpp
void OnDOCXLongPressed(
    float x,
    float y
)
```


**Reimplemented by**: [RDDOCXReader::DOCXReaderPage::OnDOCXLongPressed](RDDOCXReader.DOCXReaderPage#function-ondocxlongpressed)


### function OnDOCXFound

```cpp
void OnDOCXFound(
    Boolean found
)
```

fired when text found. 

**Parameters**: 

  * **found** true if found, false if end of document.


### function OnDOCXSelecting

```cpp
void OnDOCXSelecting(
    Canvas^ canvas,
    RDRect rect1,
    RDRect rect2
)
```

fired when selecting. 

**Parameters**: 

  * **canvas** Canvas object to draw.
  * **rect1** first char's location, in Canvas coordinate.
  * **rect2** last char's location, in Canvas coordinate.


### function OnDOCXSelected

```cpp
void OnDOCXSelected()
```

fired when text selected. 

**Reimplemented by**: [RDDOCXReader::DOCXReaderPage::OnDOCXSelected](RDDOCXReader.DOCXReaderPage#function-ondocxselected)


using vGetSelText to get texts. using vSelEnd to end selecting status. using vSelMarkup to set markup annotation. 


### function OnDOCXURI

```cpp
void OnDOCXURI(
    String^ uri
)
```

fired when uri link annotation performed. 

**Parameters**: 

  * **uri** uri address.


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100