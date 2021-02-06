# AQDB(anywhereQL DataBase) Spec

## file structure

```
RootDirectory (DB Name)
|- .db.metainfo.json (DB meta info)
|- directory ... (Tables)
|  |- .table.metainfo.json (Table meta info)
|  |- CSV files...
```
## .db.metainfo.json
```json
{
  version: 1.0,
  name: "DB Name",
  tables: [...]
}
```

## .table.metainfo.json
```json
{
  "version": 1.0,
  "name": "Table Name",
  "columns": [...],
  "definition": {
   "colName": {
      Type: INT...,
      definition: "Primary key UNIQUE"...
   },
}
```