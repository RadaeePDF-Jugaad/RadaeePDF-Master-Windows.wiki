# class `RDDOCXReader::DOCXReaderPage` {#classRDDOCXReader_1_1DOCXReaderPage}

```
class RDDOCXReader::DOCXReaderPage
  : public Page
  : public RDDLib::reader::IDOCXViewListener
  : public RDDLib::reader::IThumbListener
```  

可用于自身或导航至 Frame 内部的空白页。

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DOCXReaderPage`](#classRDDOCXReader_1_1DOCXReaderPage_1a68f9e67975ebc5d8abd47a78ca4f743d)`()` | 
`public inline void `[`OnDOCXScaleChanged`](#classRDDOCXReader_1_1DOCXReaderPage_1a08c2ec0a334290b46c6dca9304cd7ef9)`(double scale)` | 
`public inline void `[`OnDOCXPageChanged`](#classRDDOCXReader_1_1DOCXReaderPage_1af8c42cf9e59a108dc7e5df84ecca3782)`(int pageno)` | fired when page no changed.
`public inline void `[`OnDOCXSingleTapped`](#classRDDOCXReader_1_1DOCXReaderPage_1a680eda6643ebd289070fb390a47c3a19)`(float x,float y)` | fired when single tapped on page, without annotations.
`public inline void `[`OnDOCXPageTapped`](#classRDDOCXReader_1_1DOCXReaderPage_1abc780c5adea435a7971456509a74c9e8)`(int pageno)` | 
`public inline void `[`OnDOCXLongPressed`](#classRDDOCXReader_1_1DOCXReaderPage_1ad613129b640509f46d3597da6b55322f)`(float x,float y)` | 
`public inline void `[`OnDOCXFound`](#classRDDOCXReader_1_1DOCXReaderPage_1af701712ec8c0a4a58b531a0eb970df56)`(bool found)` | 
`public inline void `[`OnDOCXSelecting`](#classRDDOCXReader_1_1DOCXReaderPage_1a10fc82886967b3f8f3ffda14de691d54)`(Canvas canvas,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect1,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect2)` | 
`public inline void `[`OnDOCXSelected`](#classRDDOCXReader_1_1DOCXReaderPage_1ad0d6499dd4ae721b2ce67aa0448f761d)`()` | fired when text selected.
`public inline void `[`OnDOCXURI`](#classRDDOCXReader_1_1DOCXReaderPage_1a9e39245894c693d2263b1f0629748058)`(string uri)` | 
`public inline void `[`OnPageSelected`](#classRDDOCXReader_1_1DOCXReaderPage_1a34b101e63dd71d48b13374cae09e8ddb)`(int pageno)` | 
`protected inline override void `[`OnNavigatedTo`](#classRDDOCXReader_1_1DOCXReaderPage_1a5b5359b4b980995245b18cf8b955da9e)`(NavigationEventArgs e)` | 

## Members

#### `public inline  `[`DOCXReaderPage`](#classRDDOCXReader_1_1DOCXReaderPage_1a68f9e67975ebc5d8abd47a78ca4f743d)`()` {#classRDDOCXReader_1_1DOCXReaderPage_1a68f9e67975ebc5d8abd47a78ca4f743d}

#### `public inline void `[`OnDOCXScaleChanged`](#classRDDOCXReader_1_1DOCXReaderPage_1a08c2ec0a334290b46c6dca9304cd7ef9)`(double scale)` {#classRDDOCXReader_1_1DOCXReaderPage_1a08c2ec0a334290b46c6dca9304cd7ef9}

#### `public inline void `[`OnDOCXPageChanged`](#classRDDOCXReader_1_1DOCXReaderPage_1af8c42cf9e59a108dc7e5df84ecca3782)`(int pageno)` {#classRDDOCXReader_1_1DOCXReaderPage_1af8c42cf9e59a108dc7e5df84ecca3782}

fired when page no changed.

#### Parameters
* `pageno` page NO.

#### `public inline void `[`OnDOCXSingleTapped`](#classRDDOCXReader_1_1DOCXReaderPage_1a680eda6643ebd289070fb390a47c3a19)`(float x,float y)` {#classRDDOCXReader_1_1DOCXReaderPage_1a680eda6643ebd289070fb390a47c3a19}

fired when single tapped on page, without annotations.

#### Parameters
* `x` 
* `y` 

#### Returns

#### `public inline void `[`OnDOCXPageTapped`](#classRDDOCXReader_1_1DOCXReaderPage_1abc780c5adea435a7971456509a74c9e8)`(int pageno)` {#classRDDOCXReader_1_1DOCXReaderPage_1abc780c5adea435a7971456509a74c9e8}

#### `public inline void `[`OnDOCXLongPressed`](#classRDDOCXReader_1_1DOCXReaderPage_1ad613129b640509f46d3597da6b55322f)`(float x,float y)` {#classRDDOCXReader_1_1DOCXReaderPage_1ad613129b640509f46d3597da6b55322f}

#### `public inline void `[`OnDOCXFound`](#classRDDOCXReader_1_1DOCXReaderPage_1af701712ec8c0a4a58b531a0eb970df56)`(bool found)` {#classRDDOCXReader_1_1DOCXReaderPage_1af701712ec8c0a4a58b531a0eb970df56}

#### `public inline void `[`OnDOCXSelecting`](#classRDDOCXReader_1_1DOCXReaderPage_1a10fc82886967b3f8f3ffda14de691d54)`(Canvas canvas,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect1,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect2)` {#classRDDOCXReader_1_1DOCXReaderPage_1a10fc82886967b3f8f3ffda14de691d54}

#### `public inline void `[`OnDOCXSelected`](#classRDDOCXReader_1_1DOCXReaderPage_1ad0d6499dd4ae721b2ce67aa0448f761d)`()` {#classRDDOCXReader_1_1DOCXReaderPage_1ad0d6499dd4ae721b2ce67aa0448f761d}

fired when text selected.

using vGetSelText to get texts. using vSelEnd to end selecting status. using vSelMarkup to set markup annotation.

#### `public inline void `[`OnDOCXURI`](#classRDDOCXReader_1_1DOCXReaderPage_1a9e39245894c693d2263b1f0629748058)`(string uri)` {#classRDDOCXReader_1_1DOCXReaderPage_1a9e39245894c693d2263b1f0629748058}

#### `public inline void `[`OnPageSelected`](#classRDDOCXReader_1_1DOCXReaderPage_1a34b101e63dd71d48b13374cae09e8ddb)`(int pageno)` {#classRDDOCXReader_1_1DOCXReaderPage_1a34b101e63dd71d48b13374cae09e8ddb}

#### `protected inline override void `[`OnNavigatedTo`](#classRDDOCXReader_1_1DOCXReaderPage_1a5b5359b4b980995245b18cf8b955da9e)`(NavigationEventArgs e)` {#classRDDOCXReader_1_1DOCXReaderPage_1a5b5359b4b980995245b18cf8b955da9e}

