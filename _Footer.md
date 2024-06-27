# Adding a new experimental condition 

Add a new term to the bottom of https://github.com/pombase/fypo/blob/master/fyeco.obo  
'id' should be the next number after the latest entry.
Definition and grouping term can be copied and adapted from a similar term.   
The initials used must be the initials used in Protege.

For example

[Term]  
id: FYECO:0000454  
name: + tetracycline  
def: "An experimental condition in which tetracycline was added to the medium or assay buffer in excess compared to standard medium or assay buffers." [PomBase:pc]  
is_a: FYECO:0000109 ! grouping excess  
created_by: pc  
creation_date: 2024-06-27T09:58:01Z