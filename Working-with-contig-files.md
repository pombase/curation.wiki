
## Updating genome feature coordinates

1. Make the change in artemis
2. add `/controlled_curation="term=warning, gene structure updated; date=XXXXXX"`
3. include/ change PMID of the reference if necessary
4. Add a row for the change to be flagged in the website: https://github.com/pombase/curation/blob/master/data_files/gene-coordinate-change-data.tsv

## Annotating complementation with foreign gene

qualifier full or partial

```
/controlled_curation="term=complementation, functionally complemented by S. cerevisiae STE20; qualifier=full;
```

Can also be used for negative annotation of complementation:

```
FT                   /controlled_curation="term=complementation, does not
FT                   functionally complement S. cerevisiae CDC28;
```

## Adding an isoform to an existing gene

All features of the original gene can be copied with
   `Right-click > Edit > Copy Selected Features to`

Feature of each isoforms can then be edited with
   `Right-click > Edit > Selected Features in Editor`

Importantly, isoforms will need distinct systematic IDs, for example:

```
/systematic_id="SPBC25D12.05.2" 
```

This can be used to make annotations specific to one isoform in Artemis, for example: 

```
FT                   /controlled_curation="term=complementation, functionally complemented by S. cerevisiae RRM3; 
FT                   cv=complementation; date=20080901; systematic_id=SPBC887.14c.1; qualifier=partial; db_xref=PMID:18725402"
```

Isoform identifiers can also be used in GO annotations in Canto,
 using the **transcript_isoform_id** extension 
