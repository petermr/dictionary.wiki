## People
PMR, Daniel Meitchen, Shweata N. Hegde

## Vision 
Daniel Meitchen: _While the research ecosystem is moving towards increased openness, the speed of this shift varies. For example, the process of ethical review and appraisal of scholarly research remains largely hidden from the public and even from interested observers, which impedes standardization, harmonization and interoperability, both within and across communities. A recent development in parts of biomedicine and related fields has been the systematic addition of ethics statements in publications, so as to provide some information about the ethical aspects of the reported research. Here, we propose to mine such statements for information about the process and to convert this into structured information._

## Directions (2021-05-07)
- Create a dictionary with commonly used phrases (engrams) in Ethics Statements
- Pull out identifiers from these statements
- Pull out Ethics Committees and add them to Wikidata

## Initial Exploration - Shweata
- I wanted to get a feel for how many papers have Ethics Statements. I tried an exploratory topic-wise breakdown on a corpus of 100.

#### Clinical Research related to cancer
```
pygetpapers -q "(PUB_TYPE:'Clinical Trial') AND ('cancer')" -k 100 -o e_cancer_clinical_trial -x   
ami -p e_cancer_clinical_trial section
```
From a rough skim through using Windows directory search bar, I found almost all the papers have Ethics Statements. However, the placement of the statement within the paper, varied. 

#### Stem Cell Research:
```
pygetpapers -q "stem cell" -k 100 -o e_stem_cell -x
ami -p e_stem_cell section
````
Roughly 25% of the papers had Ethic Statements. 


### Common Phrases in Ethics Statement:
- not required
- reviewed and approved by
- informed consent
- human participants

#### Hard to get structured information
- our institute committee (makes it hard to pull out the organization name)
- national and institution requirements (which nation? which institute?)