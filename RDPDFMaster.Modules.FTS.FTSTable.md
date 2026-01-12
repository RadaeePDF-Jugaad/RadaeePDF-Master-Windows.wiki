---
title: RDPDFMaster.Modules.FTS.FTSTable

---

# RDPDFMaster::Modules::FTS::FTSTable





## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[CreateTable](RDPDFMaster.Modules.FTS.FTSTable#function-createtable)**() |
| void | **[Insert](RDPDFMaster.Modules.FTS.FTSTable#function-insert)**(SQLiteConnection db, [FTS](RDPDFMaster.Modules.FTS.FTS) fts) |
| void | **[Delete](RDPDFMaster.Modules.FTS.FTSTable#function-delete)**(string document) |
| bool | **[DoesFTSDocumentExist](RDPDFMaster.Modules.FTS.FTSTable#function-doesftsdocumentexist)**(string document) |
| List< [FTS](RDPDFMaster.Modules.FTS.FTS) > | **[SearchInDocument](RDPDFMaster.Modules.FTS.FTSTable#function-searchindocument)**(string document, string query) |
| List< [FTS](RDPDFMaster.Modules.FTS.FTS) > | **[SearchAllDocuments](RDPDFMaster.Modules.FTS.FTSTable#function-searchalldocuments)**(string query) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| readonly string | **[DBName](RDPDFMaster.Modules.FTS.FTSTable#variable-dbname)**  |

## Public Functions Documentation

### function CreateTable

```csharp
static void CreateTable()
```


### function Insert

```csharp
static void Insert(
    SQLiteConnection db,
    FTS fts
)
```


### function Delete

```csharp
static void Delete(
    string document
)
```


### function DoesFTSDocumentExist

```csharp
static bool DoesFTSDocumentExist(
    string document
)
```


### function SearchInDocument

```csharp
static List< FTS > SearchInDocument(
    string document,
    string query
)
```


### function SearchAllDocuments

```csharp
static List< FTS > SearchAllDocuments(
    string query
)
```


## Public Attributes Documentation

### variable DBName

```csharp
static readonly string DBName = "fts.db";
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100