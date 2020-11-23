# entry
Container for a dictionary term and its attributes and child elements.

There is (currently) no semantic link between `entry`s

## attributes
In alphabetical order. Note XML does not preserve attribute order

### id
A unique ID for the entry.
Optional 

It is very difficult in a distributed diffuse community to have unique numeric IDs. We rely on Wikidata for uniqueness. If there is no Wikidata, then we rely on unique terms. Not happy about this. Maybe  the toolset can help solve this.

### name
The preferred noun phrase associated with the term, mainly for human readers. Will often be identical to the term but may be more verbose No semantics. Not used for searching (would need to be a `synonym`).

#### example
```
<entry term="India" name="The Republic of India"...>
``` 
Optional.  

## child elements
Note: recommended order

### bar
Optional, repeatable (`0,*`)
Deprecated
### plugh
Mandatory, repeatable (`1,*`)
