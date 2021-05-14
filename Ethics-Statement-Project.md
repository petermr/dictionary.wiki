## People
PMR, Daniel Meitchen, Shweata N. Hegde

## Vision 
Daniel Meitchen: _While the research ecosystem is moving towards increased openness, the speed of this shift varies. For example, the process of ethical review and appraisal of scholarly research remains largely hidden from the public and even from interested observers, which impedes standardization, harmonization and interoperability, both within and across communities. A recent development in parts of biomedicine and related fields has been the systematic addition of ethics statements in publications, so as to provide some information about the ethical aspects of the reported research. Here, we propose to mine such statements for information about the process and to convert this into structured information._

More on the idea here: https://github.com/Daniel-Mietchen/ideas/issues/499

## Directions (2021-05-07)
- Create a dictionary with commonly used phrases (engrams) in Ethics Statements
- Pull out identifiers from these statements
- Pull out Ethics Committees and add them to Wikidata

## Initial Exploration - Shweata
- I wanted to get a feel for how many papers have Ethics Statements. I tried an exploratory topic-wise breakdown on a corpus of 100. In some cases, the papers didn't have an explicit Ethics Statement section and were buried within the methods. 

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
Roughly 20-25% of the papers had Ethics Statements. 

#### Genetically Modified Crops

```
pygetpapers -q "genetically modified crops" -k 100 -o e_genetically_modified_crops -x
ami -p e_genetically_modified_crops section
```
Most of the hits were false positives (i.e., had nothing to do with GM crops). ~10-15 papers had Ethics Statement. 

#### Transgenic Plants
```
pygetpapers -q "transgenic plants" -k 100 -o e_transgenic_plants -x
ami -p e_transgenic_plants section
```
None had Ethics Statements. 
### Common Phrases in Ethics Statement:
- not required/ not applicable
```
-<notes>
<title>Declarations</title>
 -<notes id="FPar1">
 <title>Ethics approval and consent to participate</title>
<p id="Par41">Not applicable.</p>
```
- reviewed and approved by
- informed consent
- human participants
- animal study
- written informed consent
- potentially identifiable images  
...
```
<p>The studies involving human participants were reviewed and approved by the Research Ethics Committee of the Ninth People’s Hospital (approval NO. SH9H-2020-TK60-1).
 The patients/participants provided their written informed consent to participate in this study.
 The animal study was reviewed and approved by Animal Care and Use Committee of Shanghai Jiao Tong University Affiliated Ninth People’s Hospital (approval NO. SH9H-2020-A132-1).
Written informed consent was obtained from the individual(s) for the publication of any potentially identifiable images or data included in this article.</p>
```
_PMC8049442_
#### Hard to get structured information
- our institute committee (makes it hard to pull out the organization name)
```
<p>The study involving clinical outcome of human participants was reviewed and approved by Institutional Review Board. /
The patients/participants provided their written informed consent before treatment.</p>
```
_PMC8019941_
- national and institution requirements (which nation? which institute?)

## Resources:
- https://en.wikipedia.org/wiki/Ethics_committee_(European_Union)
- https://en.wikipedia.org/wiki/Institutional_review_board

### Meeting 2021-05-10
#### Build a manual dictionary with frequently used n-grams in Ethics Statements. 
