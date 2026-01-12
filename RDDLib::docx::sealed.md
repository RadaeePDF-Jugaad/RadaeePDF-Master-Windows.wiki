# class `RDDLib::docx::sealed` {#classRDDLib_1_1docx_1_1sealed}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public property `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`MaxPageSize`](#classRDDLib_1_1docx_1_1sealed_1ac2a8949f6ca9290580d01093aaa7e197) | max width and max height of all pages.
`public `[`DOCX_DOC`](docs/wiki/DOCX_DOC.md#UWPDOCX_8h_1a26f900c7b368ed2c0c46007d7e640057)` `[`m_doc`](#classRDDLib_1_1docx_1_1sealed_1ae26591ecf81f3f8ce8395761e0afcc04) | 
`public DOCXStreamInner * `[`m_inner`](#classRDDLib_1_1docx_1_1sealed_1ac85da29539713e7e8be7aa4e4ee8e089) | 
`public inline int `[`GetCount`](#classRDDLib_1_1docx_1_1sealed_1a6063adcccf03295a078c04a9b305593c)`()` | Get find count in current page.
`public inline int `[`GetFirstChar`](#classRDDLib_1_1docx_1_1sealed_1acc8cf4e3e62f0493579287e57acc3246)`(int index)` | Get first char index.
`public inline int `[`GetLastChar`](#classRDDLib_1_1docx_1_1sealed_1ab97258eb34ecfde2baeef101507252ba)`(int index)` | Get last char index.
`public inline void `[`RenderPrepare`](#classRDDLib_1_1docx_1_1sealed_1ac87ba0be61547fd34a9cea9822acb7f3)`(RDDIB^ dib)` | prepare to render.
`public inline void `[`RenderPrepare`](#classRDDLib_1_1docx_1_1sealed_1ad634396ae6930e787e90245680471fc9)`()` | Prepare to render.
`public inline Boolean `[`Render`](#classRDDLib_1_1docx_1_1sealed_1addaec5f1275ac1b3c2de92e4717542f8)`(RDDIB^ dib,float scale,int orgx,int orgy,int quality)` | Render page to RDDIB object.
`public inline void `[`RenderCancel`](#classRDDLib_1_1docx_1_1sealed_1aa8b1b6d0d6feb58f0e3bcabc8c2f172d)`()` | set page status to cancelled and cancel render function.
`public inline Boolean `[`RenderIsFinished`](#classRDDLib_1_1docx_1_1sealed_1a6baf89b597423110f735f7f0c3d040d0)`()` | check if page rendering is finished.
`public inline void `[`ObjsStart`](#classRDDLib_1_1docx_1_1sealed_1ae24880787bd4701a7e86b37729b4cafd)`()` | get text objects to memory.
`public inline int `[`ObjsGetCharCount`](#classRDDLib_1_1docx_1_1sealed_1a14c3dbbc3706f9d64ac3f3465891dc78)`()` | get chars count in this page.
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`ObjsGetCharRect`](#classRDDLib_1_1docx_1_1sealed_1acf18b0568aa88a11769992899dcb5bea)`(int index)` | get char's box in PDF coordinate system, this can be invoked after ObjsStart
`public inline int `[`ObjsGetCharIndex`](#classRDDLib_1_1docx_1_1sealed_1aa0d6de91c272c24444e4e3843def3a8f)`(float x,float y)` | get char index nearest to point
`public inline int `[`ObjsAlignWord`](#classRDDLib_1_1docx_1_1sealed_1a8a39670133bb73da37bf79f214a00682)`(int index,int dir)` | get index aligned by word.
`public inline String `[`ObjsGetString`](#classRDDLib_1_1docx_1_1sealed_1aaeb049ed92558e9efc46aa9b5f8c8f7a)`(int from,int to)` | get string from range.
`public inline String `[`GetHLink`](#classRDDLib_1_1docx_1_1sealed_1adbef7c91593cee1e400dab64b5a90c23)`(float x,float y)` | 
`public inline `[`DOCXFinder`](docs/wiki/DOCXFinder.md#classRDDLib_1_1docx_1_1sealed_1a15d83d54b0a72344b1a950e761ea5098)` `[`GetFinder`](#classRDDLib_1_1docx_1_1sealed_1acb2188c4836ac7d31b3aee08cfdd1572)`(String^ key,Boolean match_case,Boolean whole_word)` | create a find session.
`public inline `[`DOCXFinder`](docs/wiki/DOCXFinder.md#classRDDLib_1_1docx_1_1sealed_1a15d83d54b0a72344b1a950e761ea5098)` `[`GetFinder`](#classRDDLib_1_1docx_1_1sealed_1ae4243afc34fe6272a417c28ff81b9f56)`(String^ key,Boolean match_case,Boolean whole_word,Boolean skip_blanks)` | create a find session.
`public inline  `[`DOCXDoc`](#classRDDLib_1_1docx_1_1sealed_1a8f79da3ab30a4833255fc133c542bef3)`()` | 
`public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`Open`](#classRDDLib_1_1docx_1_1sealed_1a5530f7cdff65e43fb8ab047a4956041c)`(IRandomAccessStream^ stream,String^ password)` | open document.
`public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenStream`](#classRDDLib_1_1docx_1_1sealed_1ada8aa0e6a0a9f6817c74ca7a0070aac0)`(`[`IRDStream`](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream)`^ stream,String^ password)` | Open a document in stream mode.
`public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenPath`](#classRDDLib_1_1docx_1_1sealed_1aa60d70f6425bc863c5cfbabdbbe7b299)`(String^ path,String ^ password)` | open document.
`public inline void `[`Close`](#classRDDLib_1_1docx_1_1sealed_1a089e008a9b5fea97a6f8842955fc047b)`()` | Close opened document.
`public inline  `[`~DOCXDoc`](#classRDDLib_1_1docx_1_1sealed_1a364326f6ceec18842ac14d33e9838c7b)`()` | 

## Members

#### `public property `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`MaxPageSize`](#classRDDLib_1_1docx_1_1sealed_1ac2a8949f6ca9290580d01093aaa7e197) {#classRDDLib_1_1docx_1_1sealed_1ac2a8949f6ca9290580d01093aaa7e197}

max width and max height of all pages.

#### `public `[`DOCX_DOC`](docs/wiki/DOCX_DOC.md#UWPDOCX_8h_1a26f900c7b368ed2c0c46007d7e640057)` `[`m_doc`](#classRDDLib_1_1docx_1_1sealed_1ae26591ecf81f3f8ce8395761e0afcc04) {#classRDDLib_1_1docx_1_1sealed_1ae26591ecf81f3f8ce8395761e0afcc04}

#### `public DOCXStreamInner * `[`m_inner`](#classRDDLib_1_1docx_1_1sealed_1ac85da29539713e7e8be7aa4e4ee8e089) {#classRDDLib_1_1docx_1_1sealed_1ac85da29539713e7e8be7aa4e4ee8e089}

#### `public inline int `[`GetCount`](#classRDDLib_1_1docx_1_1sealed_1a6063adcccf03295a078c04a9b305593c)`()` {#classRDDLib_1_1docx_1_1sealed_1a6063adcccf03295a078c04a9b305593c}

Get find count in current page.

#### Returns
Count or 0 if no found.

#### `public inline int `[`GetFirstChar`](#classRDDLib_1_1docx_1_1sealed_1acc8cf4e3e62f0493579287e57acc3246)`(int index)` {#classRDDLib_1_1docx_1_1sealed_1acc8cf4e3e62f0493579287e57acc3246}

Get first char index.

#### Parameters
* `index` 0 based index value. range:[0, FindGetCount()-1]

#### Returns
The first char index of texts, see: ObjsGetString. range:[0, [ObjsGetCharCount()](docs/wiki/ObjsGetCharCount.md#classRDDLib_1_1docx_1_1sealed_1a14c3dbbc3706f9d64ac3f3465891dc78)-1]

#### `public inline int `[`GetLastChar`](#classRDDLib_1_1docx_1_1sealed_1ab97258eb34ecfde2baeef101507252ba)`(int index)` {#classRDDLib_1_1docx_1_1sealed_1ab97258eb34ecfde2baeef101507252ba}

Get last char index.

#### Parameters
* `index` 0 based index value. range:[0, FindGetCount()-1]

#### Returns
The last char index of texts, see: ObjsGetString. range:[0, [ObjsGetCharCount()](docs/wiki/ObjsGetCharCount.md#classRDDLib_1_1docx_1_1sealed_1a14c3dbbc3706f9d64ac3f3465891dc78)-1]

#### `public inline void `[`RenderPrepare`](#classRDDLib_1_1docx_1_1sealed_1ac87ba0be61547fd34a9cea9822acb7f3)`(RDDIB^ dib)` {#classRDDLib_1_1docx_1_1sealed_1ac87ba0be61547fd34a9cea9822acb7f3}

prepare to render.

it reset dib pixels to white value, and reset page status.
 if dib is null, only to reset page status. 
#### Parameters
* `dib` DIB object to render. get from Global.dibGet() or null.

#### `public inline void `[`RenderPrepare`](#classRDDLib_1_1docx_1_1sealed_1ad634396ae6930e787e90245680471fc9)`()` {#classRDDLib_1_1docx_1_1sealed_1ad634396ae6930e787e90245680471fc9}

Prepare to render.

#### `public inline Boolean `[`Render`](#classRDDLib_1_1docx_1_1sealed_1addaec5f1275ac1b3c2de92e4717542f8)`(RDDIB^ dib,float scale,int orgx,int orgy,int quality)` {#classRDDLib_1_1docx_1_1sealed_1addaec5f1275ac1b3c2de92e4717542f8}

Render page to RDDIB object.

this function returned for cancelled or finished. Before render, [RenderPrepare()](docs/wiki/RenderPrepare.md#classRDDLib_1_1docx_1_1sealed_1ad634396ae6930e787e90245680471fc9) method must be invoked.

#### Parameters
* `dib` RDDIB object to render to

* `scale` Scale size which will be applied for rendering

* `orgx` Original x coordinate to start rendering

* `orgy` Original y coordinate to start rendering

* `quality` Render quality. Available values: 0: poor quality 1: normal quality 2: best quality

#### Returns
True if successed, otherwise false

#### `public inline void `[`RenderCancel`](#classRDDLib_1_1docx_1_1sealed_1aa8b1b6d0d6feb58f0e3bcabc8c2f172d)`()` {#classRDDLib_1_1docx_1_1sealed_1aa8b1b6d0d6feb58f0e3bcabc8c2f172d}

set page status to cancelled and cancel render function.

#### `public inline Boolean `[`RenderIsFinished`](#classRDDLib_1_1docx_1_1sealed_1a6baf89b597423110f735f7f0c3d040d0)`()` {#classRDDLib_1_1docx_1_1sealed_1a6baf89b597423110f735f7f0c3d040d0}

check if page rendering is finished.

#### Returns
true or false

#### `public inline void `[`ObjsStart`](#classRDDLib_1_1docx_1_1sealed_1ae24880787bd4701a7e86b37729b4cafd)`()` {#classRDDLib_1_1docx_1_1sealed_1ae24880787bd4701a7e86b37729b4cafd}

get text objects to memory.

a standard license is required for this method

#### `public inline int `[`ObjsGetCharCount`](#classRDDLib_1_1docx_1_1sealed_1a14c3dbbc3706f9d64ac3f3465891dc78)`()` {#classRDDLib_1_1docx_1_1sealed_1a14c3dbbc3706f9d64ac3f3465891dc78}

get chars count in this page.

this can be invoked after ObjsStart
 a standard license is required for this method 
#### Returns
count or 0 if ObjsStart not invoked.

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`ObjsGetCharRect`](#classRDDLib_1_1docx_1_1sealed_1acf18b0568aa88a11769992899dcb5bea)`(int index)` {#classRDDLib_1_1docx_1_1sealed_1acf18b0568aa88a11769992899dcb5bea}

get char's box in PDF coordinate system, this can be invoked after ObjsStart

#### Parameters
* `index` 0 based unicode index. 

* `vals` return 4 elements for PDF rectangle.

#### `public inline int `[`ObjsGetCharIndex`](#classRDDLib_1_1docx_1_1sealed_1aa0d6de91c272c24444e4e3843def3a8f)`(float x,float y)` {#classRDDLib_1_1docx_1_1sealed_1aa0d6de91c272c24444e4e3843def3a8f}

get char index nearest to point

#### Parameters
* `pt` point as [x,y] in PDF coordinate. 

#### Returns
char index or -1 failed.

#### `public inline int `[`ObjsAlignWord`](#classRDDLib_1_1docx_1_1sealed_1a8a39670133bb73da37bf79f214a00682)`(int index,int dir)` {#classRDDLib_1_1docx_1_1sealed_1a8a39670133bb73da37bf79f214a00682}

get index aligned by word.

this can be invoked after ObjsStart 
#### Parameters
* `from` 0 based unicode index. 

* `dir` if dir < 0, get start index of the word. otherwise get last index of the word. 

#### Returns
new index value.

#### `public inline String `[`ObjsGetString`](#classRDDLib_1_1docx_1_1sealed_1aaeb049ed92558e9efc46aa9b5f8c8f7a)`(int from,int to)` {#classRDDLib_1_1docx_1_1sealed_1aaeb049ed92558e9efc46aa9b5f8c8f7a}

get string from range.

this can be invoked after ObjsStart 
#### Parameters
* `from` 0 based unicode index. 

* `to` 0 based unicode index. 

#### Returns
string or null.

#### `public inline String `[`GetHLink`](#classRDDLib_1_1docx_1_1sealed_1adbef7c91593cee1e400dab64b5a90c23)`(float x,float y)` {#classRDDLib_1_1docx_1_1sealed_1adbef7c91593cee1e400dab64b5a90c23}

#### `public inline `[`DOCXFinder`](docs/wiki/DOCXFinder.md#classRDDLib_1_1docx_1_1sealed_1a15d83d54b0a72344b1a950e761ea5098)` `[`GetFinder`](#classRDDLib_1_1docx_1_1sealed_1acb2188c4836ac7d31b3aee08cfdd1572)`(String^ key,Boolean match_case,Boolean whole_word)` {#classRDDLib_1_1docx_1_1sealed_1acb2188c4836ac7d31b3aee08cfdd1572}

create a find session.

this can be invoked after ObjsStart 
#### Parameters
* `str` key string to find. 

* `match_case` match case? 

* `whole_word` match whole word? 

#### Returns
handle of find session, or 0 if no found.

#### `public inline `[`DOCXFinder`](docs/wiki/DOCXFinder.md#classRDDLib_1_1docx_1_1sealed_1a15d83d54b0a72344b1a950e761ea5098)` `[`GetFinder`](#classRDDLib_1_1docx_1_1sealed_1ae4243afc34fe6272a417c28ff81b9f56)`(String^ key,Boolean match_case,Boolean whole_word,Boolean skip_blanks)` {#classRDDLib_1_1docx_1_1sealed_1ae4243afc34fe6272a417c28ff81b9f56}

create a find session.

this can be invoked after ObjsStart
 this function treats line break as blank char. 
#### Parameters
* `str` key string to find. 

* `match_case` match case? 

* `whole_word` match whole word? 

* `skip_blank` skip blank? 

#### Returns
handle of find session, or 0 if no found.

#### `public inline  `[`DOCXDoc`](#classRDDLib_1_1docx_1_1sealed_1a8f79da3ab30a4833255fc133c542bef3)`()` {#classRDDLib_1_1docx_1_1sealed_1a8f79da3ab30a4833255fc133c542bef3}

#### `public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`Open`](#classRDDLib_1_1docx_1_1sealed_1a5530f7cdff65e43fb8ab047a4956041c)`(IRandomAccessStream^ stream,String^ password)` {#classRDDLib_1_1docx_1_1sealed_1a5530f7cdff65e43fb8ab047a4956041c}

open document.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `stream` IRandomAccessStream object. 

* `password` password or null. 

#### Returns
error code:
 0:succeeded, and continue
 -1:need input password
 -2:unknown encryption
 -3:damaged or invalid format
 -10:access denied or invalid file path
 others:unknown error

#### `public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenStream`](#classRDDLib_1_1docx_1_1sealed_1ada8aa0e6a0a9f6817c74ca7a0070aac0)`(`[`IRDStream`](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream)`^ stream,String^ password)` {#classRDDLib_1_1docx_1_1sealed_1ada8aa0e6a0a9f6817c74ca7a0070aac0}

Open a document in stream mode.

#### Parameters
* `stream` A [IRDStream](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream) which provides the document content

* `password` Password if the document is a password protected document

#### Returns
A [RD_ERROR](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f) which indicate the result of opening the document. Please refer to definition of [RD_ERROR](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f) class for more details

#### `public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenPath`](#classRDDLib_1_1docx_1_1sealed_1aa60d70f6425bc863c5cfbabdbbe7b299)`(String^ path,String ^ password)` {#classRDDLib_1_1docx_1_1sealed_1aa60d70f6425bc863c5cfbabdbbe7b299}

open document.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `path` PDF file to be open. 

* `password` password or null. 

#### Returns
error code:
 0:succeeded, and continue
 -1:need input password
 -2:unknown encryption
 -3:damaged or invalid format
 -10:access denied or invalid file path
 others:unknown error

#### `public inline void `[`Close`](#classRDDLib_1_1docx_1_1sealed_1a089e008a9b5fea97a6f8842955fc047b)`()` {#classRDDLib_1_1docx_1_1sealed_1a089e008a9b5fea97a6f8842955fc047b}

Close opened document.

#### `public inline  `[`~DOCXDoc`](#classRDDLib_1_1docx_1_1sealed_1a364326f6ceec18842ac14d33e9838c7b)`()` {#classRDDLib_1_1docx_1_1sealed_1a364326f6ceec18842ac14d33e9838c7b}

