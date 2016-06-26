The data type for interactions is like:

```javascript
{
    "edges": [
        UniProtEntryName,
        UniProtEntryName
    ],
    "score": Double[0,1]
}
```

The data type for localizations is:

```javascript
{
    "geneName": UniProtPrimaryGeneName,
    "localizations": [
       ListOfLocalizations
    ],
    "uniprotId": UniProtProteinID,
    "proteinName": UniProtProteinName
}
```

The data type for localizations is:

```javascript
{
    "uniprotId": UniProtProteinID,
    "entryName": UniProtEntryName,
    "proteinName": UniProtProteinName,
    "geneName": UniProtPrimaryGeneName
}
```