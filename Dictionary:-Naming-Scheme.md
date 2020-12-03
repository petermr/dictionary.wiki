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
