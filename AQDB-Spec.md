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
  "version": 1.0,
  "name": "DB Name",
  "tables": ["t1", "t2"]
}
```

## .table.metainfo.json
```json
{
  "version": 1.0,
  "name": "Table Name",
  "columns": ["c1", "c2"],
  "definition": {
   "c1": {
      "Type": "INT",
      "definition": "Primary key UNIQUE"...
   },
   "c2": {
      "Type": "STRING"
   }
}
```