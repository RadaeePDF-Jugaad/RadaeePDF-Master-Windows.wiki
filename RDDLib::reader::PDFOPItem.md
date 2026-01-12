# class `RDDLib::reader::PDFOPItem` {#classRDDLib_1_1reader_1_1PDFOPItem}

```
class RDDLib::reader::PDFOPItem
  : public RDDLib::reader::IPDFOPItem
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public internal `[`__pad0__`](#classRDDLib_1_1reader_1_1PDFOPItem_1ab0376240c3ce7e39eb83e4d0264b50f4) | 
`public internal int `[`idx`](#classRDDLib_1_1reader_1_1PDFOPItem_1a1ff514b263eba9aa990898646ee40127) | 
`public  `[`m_idx`](#classRDDLib_1_1reader_1_1PDFOPItem_1a21171ebf3a3e3e53b1b424173bfdb531) | 
`public  `[`m_prev`](#classRDDLib_1_1reader_1_1PDFOPItem_1a11276cc545d894e088caf18f2480f853) | 
`public  `[`m_next`](#classRDDLib_1_1reader_1_1PDFOPItem_1a38cdcd4da77d97d0c1f7413aa1430c65) | 
`public int `[`m_pageno`](#classRDDLib_1_1reader_1_1PDFOPItem_1a53de4862ee604d3b7f76a385fb6624ab) | 
`public int `[`m_idx`](#classRDDLib_1_1reader_1_1PDFOPItem_1a909287a43b7258b1aa95fcf0bd7013e4) | 
`public `[`PDFOPItem`](#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_prev`](#classRDDLib_1_1reader_1_1PDFOPItem_1a66eda9c353638ab629ed40380571c3a1) | 
`public `[`PDFOPItem`](#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_next`](#classRDDLib_1_1reader_1_1PDFOPItem_1a7c4c7a89044c6a04fb99181713eccb28) | 
`public void `[`undo`](#classRDDLib_1_1reader_1_1PDFOPItem_1a834e574ae095c6511e20c8dd153e8925)`(PDFDoc^ doc)` | Perform an undo to last operation.
`public void `[`redo`](#classRDDLib_1_1reader_1_1PDFOPItem_1a633129389ce467392497bf13fd9552aa)`(PDFDoc^ doc)` | Perform an redo to last operation.
`public int `[`get_pgno`](#classRDDLib_1_1reader_1_1PDFOPItem_1aa93624ab5d0b5ac66d48ffc7e93cebd1)`(int idx)` | Get 0 based page index of specified operation.
`public inline virtual int `[`get_cur`](#classRDDLib_1_1reader_1_1PDFOPItem_1a62d4bdd471fea63c480cb31445439e9e)`()` | Get current operation.

## Members

#### `public internal `[`__pad0__`](#classRDDLib_1_1reader_1_1PDFOPItem_1ab0376240c3ce7e39eb83e4d0264b50f4) {#classRDDLib_1_1reader_1_1PDFOPItem_1ab0376240c3ce7e39eb83e4d0264b50f4}

#### `public internal int `[`idx`](#classRDDLib_1_1reader_1_1PDFOPItem_1a1ff514b263eba9aa990898646ee40127) {#classRDDLib_1_1reader_1_1PDFOPItem_1a1ff514b263eba9aa990898646ee40127}

#### `public  `[`m_idx`](#classRDDLib_1_1reader_1_1PDFOPItem_1a21171ebf3a3e3e53b1b424173bfdb531) {#classRDDLib_1_1reader_1_1PDFOPItem_1a21171ebf3a3e3e53b1b424173bfdb531}

#### `public  `[`m_prev`](#classRDDLib_1_1reader_1_1PDFOPItem_1a11276cc545d894e088caf18f2480f853) {#classRDDLib_1_1reader_1_1PDFOPItem_1a11276cc545d894e088caf18f2480f853}

#### `public  `[`m_next`](#classRDDLib_1_1reader_1_1PDFOPItem_1a38cdcd4da77d97d0c1f7413aa1430c65) {#classRDDLib_1_1reader_1_1PDFOPItem_1a38cdcd4da77d97d0c1f7413aa1430c65}

#### `public int `[`m_pageno`](#classRDDLib_1_1reader_1_1PDFOPItem_1a53de4862ee604d3b7f76a385fb6624ab) {#classRDDLib_1_1reader_1_1PDFOPItem_1a53de4862ee604d3b7f76a385fb6624ab}

#### `public int `[`m_idx`](#classRDDLib_1_1reader_1_1PDFOPItem_1a909287a43b7258b1aa95fcf0bd7013e4) {#classRDDLib_1_1reader_1_1PDFOPItem_1a909287a43b7258b1aa95fcf0bd7013e4}

#### `public `[`PDFOPItem`](#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_prev`](#classRDDLib_1_1reader_1_1PDFOPItem_1a66eda9c353638ab629ed40380571c3a1) {#classRDDLib_1_1reader_1_1PDFOPItem_1a66eda9c353638ab629ed40380571c3a1}

#### `public `[`PDFOPItem`](#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_next`](#classRDDLib_1_1reader_1_1PDFOPItem_1a7c4c7a89044c6a04fb99181713eccb28) {#classRDDLib_1_1reader_1_1PDFOPItem_1a7c4c7a89044c6a04fb99181713eccb28}

#### `public void `[`undo`](#classRDDLib_1_1reader_1_1PDFOPItem_1a834e574ae095c6511e20c8dd153e8925)`(PDFDoc^ doc)` {#classRDDLib_1_1reader_1_1PDFOPItem_1a834e574ae095c6511e20c8dd153e8925}

Perform an undo to last operation.

#### Parameters
* `doc` PDFDoc object to perform the undo operation

#### `public void `[`redo`](#classRDDLib_1_1reader_1_1PDFOPItem_1a633129389ce467392497bf13fd9552aa)`(PDFDoc^ doc)` {#classRDDLib_1_1reader_1_1PDFOPItem_1a633129389ce467392497bf13fd9552aa}

Perform an redo to last operation.

#### Parameters
* `doc` PDFDoc object to perform the redo operation

#### `public int `[`get_pgno`](#classRDDLib_1_1reader_1_1PDFOPItem_1aa93624ab5d0b5ac66d48ffc7e93cebd1)`(int idx)` {#classRDDLib_1_1reader_1_1PDFOPItem_1aa93624ab5d0b5ac66d48ffc7e93cebd1}

Get 0 based page index of specified operation.

#### Parameters
* `idx` Index of operation

#### Returns

#### `public inline virtual int `[`get_cur`](#classRDDLib_1_1reader_1_1PDFOPItem_1a62d4bdd471fea63c480cb31445439e9e)`()` {#classRDDLib_1_1reader_1_1PDFOPItem_1a62d4bdd471fea63c480cb31445439e9e}

Get current operation.

#### Returns

