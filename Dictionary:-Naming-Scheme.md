## Communal naming scheme for dictionaries

#### Each dictionary title should contain: 
* **Name** of the dictionary. eg `title=`country`
* **Date** of creation if there are many versions (dd_mm_yy) eg. country_13_11_20.xml
PMR this should be in metadata

````
<dictionary title="country">
  <metadata date="2020-12-03" type="creation" author="AmbrineH"></metadata>
  <metadata date=""2020-12-03" type="query" author="AmbrineH">
    <query type="wikidata"> https:/// query goes here </query>
  </metadata>
...
````


Need a version scheme. very rough
````
dictionary/country/
    country.xml - the latest
    version20201203/
These are the working files
        country.xml - current version of this date
        update20201130.py
        update20201130.xml
            or maybe XML? deletions, adding children, adding entries, etc.
        update20201125.py or maybe XML?
        original.xml - original version
original -apply(update11111) - update22222 ... => final current version
        work/
            query.sparql
            country.sparql.xml

dictionary should contain query and records of edits
