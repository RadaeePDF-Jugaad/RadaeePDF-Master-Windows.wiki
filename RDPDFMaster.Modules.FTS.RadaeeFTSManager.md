---
title: RDPDFMaster.Modules.FTS.RadaeeFTSManager

---

# RDPDFMaster::Modules::FTS::RadaeeFTSManager





## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Init](RDPDFMaster.Modules.FTS.RadaeeFTSManager#function-init)**()<br>Initializes the [FTS](RDPDFMaster.Modules.FTS.FTS) search mode, creates the [FTS](RDPDFMaster.Modules.FTS.FTS) DB and table if needed.  |
| async Task< string > | **[AddIndexAsync](RDPDFMaster.Modules.FTS.RadaeeFTSManager#function-addindexasync)**([PDFDoc](RDDLib.pdf.PDFDoc) doc, bool selRtoL)<br>Extracts the text from the given document and add it to the [FTS](RDPDFMaster.Modules.FTS.FTS) DB table.  |
| string | **[RemoveFromIndex](RDPDFMaster.Modules.FTS.RadaeeFTSManager#function-removefromindex)**([PDFDoc](RDDLib.pdf.PDFDoc) doc)<br>Removes the given document from the [FTS](RDPDFMaster.Modules.FTS.FTS) DB table.  |
| List< [FTS](RDPDFMaster.Modules.FTS.FTS) > | **[Search](RDPDFMaster.Modules.FTS.RadaeeFTSManager#function-search)**([PDFDoc](RDDLib.pdf.PDFDoc) document, string query) |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[SearchType](RDPDFMaster.Modules.FTS.RadaeeFTSManager#property-searchtype)**  |
| bool | **[FTSDocEnabled](RDPDFMaster.Modules.FTS.RadaeeFTSManager#property-ftsdocenabled)**  |
| string | **[SearchError](RDPDFMaster.Modules.FTS.RadaeeFTSManager#property-searcherror)**  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[FtsQueryMinLength](RDPDFMaster.Modules.FTS.RadaeeFTSManager#variable-ftsqueryminlength)**  |

## Public Functions Documentation

### function Init

```csharp
static void Init()
```

Initializes the [FTS](RDPDFMaster.Modules.FTS.FTS) search mode, creates the [FTS](RDPDFMaster.Modules.FTS.FTS) DB and table if needed. 

### function AddIndexAsync

```csharp
static async Task< string > AddIndexAsync(
    PDFDoc doc,
    bool selRtoL
)
```

Extracts the text from the given document and add it to the [FTS](RDPDFMaster.Modules.FTS.FTS) DB table. 

**Parameters**: 

  * **doc** The document opened object
  * **selRtoL** if true text selection starts from right to left


**Return**: error message in case of error

### function RemoveFromIndex

```csharp
static string RemoveFromIndex(
    PDFDoc doc
)
```

Removes the given document from the [FTS](RDPDFMaster.Modules.FTS.FTS) DB table. 

**Parameters**: 

  * **doc** The document opened object


**Return**: error message in case of error

### function Search

```csharp
static List< FTS > Search(
    PDFDoc document,
    string query
)
```


## Public Property Documentation

### property SearchType

```csharp
static int SearchType;
```


### property FTSDocEnabled

```csharp
static bool FTSDocEnabled;
```


### property SearchError

```csharp
static string SearchError;
```


## Public Attributes Documentation

### variable FtsQueryMinLength

```csharp
static const int FtsQueryMinLength = 3;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100